# Présentation technique : Angular & NgRx (Store)

## Objectif

Donner une vue **technique et pratico-pratique** de :
- **Angular** (architecture, concepts clés, patterns)
- **NgRx** (gestion d’état à base de Store, flux unidirectionnel, effets)

Public visé : développeurs front (débutant → intermédiaire sur Angular), souhaitant structurer une application à état complexe.

---

## Agenda (45–60 min)

- Angular : architecture et briques fondamentales
- RxJS : pourquoi c’est central dans Angular
- NgRx : quand l’introduire, concepts, flux de données
- Patterns de structuration (feature-first), testing, performance
- Pièges courants + bonnes pratiques

---

## Angular : c’est quoi ?

- **Framework** (pas juste une librairie) pour construire des SPA/MPA
- Basé sur :
  - **TypeScript**
  - **Components** + templates (HTML)
  - **Dependency Injection**
  - **RxJS** (asynchronisme)
  - **Router** (navigation)
  - Outils : CLI, build, tests, i18n, SSR (Angular Universal), etc.

---

## Architecture Angular (conceptuellement)

Une app Angular se compose typiquement de :
- **Composants** : UI + logique de présentation
- **Services** : logique métier, orchestration, appels HTTP
- **Router** : pages/écrans, lazy-loading
- **State management** : local (component), service, ou global (NgRx)

---

## Composants : responsabilités

Bonnes pratiques :
- **Smart / container components** : orchestration + données (state, appels, navigation)
- **Dumb / presentational components** : UI pure, inputs/outputs

Points clés :
- `@Input()` / `@Output()` (ou signals / RxJS)
- templates déclaratifs
- styles encapsulés

---

## Standalone vs NgModules (Angular moderne)

Angular supporte :
- **Standalone components** (recommandé pour nouveaux projets) :
  - moins de boilerplate
  - imports explicites par composant/feature
- **NgModules** (historique, toujours supporté) :
  - utile pour certains patterns legacy

Idée : organiser par **features** et lazy-load au routeur.

---

## Injection de dépendances (DI)

Pourquoi :
- découplage, testabilité, substitution (mocks)

Niveaux de providers :
- `providedIn: 'root'` (singleton app)
- providers au niveau d’une route/feature
- providers au niveau d’un composant

---

## Change Detection : comprendre la performance

Concept :
- Angular met à jour la vue lorsqu’il détecte des changements

Bonnes pratiques :
- préférer `ChangeDetectionStrategy.OnPush` (composants UI)
- éviter les mutations silencieuses (muter des objets/arrays)
- utiliser `trackBy` dans les `*ngFor`
- pousser l’asynchronisme dans le template via `async` pipe

---

## RxJS : la colonne vertébrale

Angular s’appuie sur RxJS pour :
- HTTP (`HttpClient` retourne des `Observable`)
- événements (forms, router, DOM)
- patterns d’état réactif

Rappels :
- `Observable` = flux de valeurs dans le temps
- opérateurs : `map`, `switchMap`, `concatMap`, `mergeMap`, `catchError`, `shareReplay`

---

## Router : navigation et découpage en features

Bonnes pratiques :
- lazy-load au niveau des routes (performance)
- resolver/guard avec parcimonie (UX)
- privilégier des routes “feature-first”

Exemple (standalone + lazy) :

```ts
export const routes: Routes = [
  {
    path: 'tickets',
    loadChildren: () => import('./features/tickets/routes').then(m => m.TICKETS_ROUTES),
  },
];
```

---

## Forms : Template-driven vs Reactive Forms

En pratique :
- **Reactive Forms** est souvent préféré (testabilité, composition, validations)

Points clés :
- validateurs sync/async
- `valueChanges` (Observable)
- gestion des erreurs (UX)

---

## Testing Angular (essentiel)

Niveaux :
- **Unit tests** : services, reducers, selectors, pure functions
- **Component tests** : interactions + template
- **E2E** (Cypress/Playwright) : parcours utilisateur

Le but : tester la logique **sans DOM** quand c’est possible.

---

# NgRx : pourquoi / quand ?

## Le problème

Quand l’app grandit :
- trop de state “lifté” dans la hiérarchie
- services qui deviennent des “mini stores” non standardisés
- coordination de side-effects (HTTP, websockets, cache) difficile

## Quand NgRx est pertinent

NgRx est utile quand :
- état partagé entre plusieurs écrans/features
- règles métiers complexes, multiples sources d’événements
- besoin de **traçabilité** (time-travel, DevTools, audit)
- besoin d’isolation et de testabilité

NgRx est souvent **sur-dimensionné** pour :
- CRUD simple isolé dans une page
- formulaires locaux sans partage

---

## Les principes NgRx

- **Single source of truth** (Store)
- **Read-only state** : le state se lit via selectors
- **State changes via actions** : événements immuables
- **Reducers** : fonctions pures qui calculent le nouveau state
- **Side effects isolés** dans les **Effects**
- Flux unidirectionnel :
  - UI → dispatch(action) → reducer → state → UI (selectors)
  - UI → dispatch(action) → effect → API → actionSuccess → reducer → UI

---

## Les briques NgRx (Store)

- **Action** : “quelque chose s’est produit”
- **Reducer** : “comment le state change”
- **Selector** : “comment lire un slice efficacement”
- **Effect** : “orchestration async / side effects”
- (optionnel) **Entity** : collections normalisées + CRUD efficace

---

## Exemple minimal : Counter

### Actions

```ts
import { createAction } from '@ngrx/store';

export const increment = createAction('[Counter] Increment');
export const decrement = createAction('[Counter] Decrement');
export const reset = createAction('[Counter] Reset');
```

### Reducer

```ts
import { createReducer, on } from '@ngrx/store';
import * as CounterActions from './counter.actions';

export interface CounterState {
  count: number;
}

export const initialState: CounterState = { count: 0 };

export const counterReducer = createReducer(
  initialState,
  on(CounterActions.increment, (state) => ({ ...state, count: state.count + 1 })),
  on(CounterActions.decrement, (state) => ({ ...state, count: state.count - 1 })),
  on(CounterActions.reset, (state) => ({ ...state, count: 0 })),
);
```

### Selector

```ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { CounterState } from './counter.reducer';

export const selectCounter = createFeatureSelector<CounterState>('counter');
export const selectCount = createSelector(selectCounter, (s) => s.count);
```

### Composant

```ts
count$ = this.store.select(selectCount);

inc() { this.store.dispatch(increment()); }
dec() { this.store.dispatch(decrement()); }
```

---

## Effects : isoler l’asynchrone

But :
- aucun HTTP dans les reducers
- le composant déclenche une intention, l’effect fait le travail

Exemple (chargement) :

```ts
loadTickets$ = createEffect(() =>
  this.actions$.pipe(
    ofType(TicketsActions.loadTickets),
    switchMap(() =>
      this.api.getTickets().pipe(
        map((tickets) => TicketsActions.loadTicketsSuccess({ tickets })),
        catchError((error) => of(TicketsActions.loadTicketsFailure({ error }))),
      )
    ),
  )
);
```

Bonnes pratiques :
- gérer l’annulation via `switchMap` (recherche) vs `concatMap` (file) vs `mergeMap` (parallèle)
- centraliser le mapping d’erreurs
- limiter le nombre d’actions “techniques”

---

## Entity (collections) : normaliser

Problème :
- listes + éléments → duplication et mises à jour coûteuses

Solution :
- `@ngrx/entity` : adapter + dictionnaire (`entities`) + `ids`

Avantages :
- performance
- opérations CRUD standardisées
- selectors prêts à l’emploi

---

## Structuration des dossiers (feature-first)

Exemple (feature `tickets`) :

```
features/tickets/
  pages/
  components/
  data-access/
    +state/
      tickets.actions.ts
      tickets.effects.ts
      tickets.reducer.ts
      tickets.selectors.ts
      tickets.models.ts
    tickets.facade.ts
    tickets-api.service.ts
```

Principe :
- le code NgRx reste **au plus près** de la feature
- éviter un dossier global `store/` qui grossit

---

## Facade pattern (recommandé)

But :
- éviter que les composants connaissent trop NgRx
- créer une API stable pour la feature

Exemple :

```ts
@Injectable({ providedIn: 'root' })
export class TicketsFacade {
  readonly tickets$ = this.store.select(TicketsSelectors.selectAllTickets);
  readonly loading$ = this.store.select(TicketsSelectors.selectLoading);

  load() { this.store.dispatch(TicketsActions.loadTickets()); }
  select(id: string) { this.store.dispatch(TicketsActions.selectTicket({ id })); }

  constructor(private readonly store: Store) {}
}
```

---

## Testing NgRx

### Reducers
- tests unitaires simples (entrée state + action → state attendu)

### Selectors
- tester les projecteurs (fonctions pures)

### Effects
- tests avec marbles (RxJS TestScheduler) ou tests “simple observable”
- vérifier les actions émises (success/failure)

---

## Performance & bonnes pratiques NgRx

- **Immutabilité** : ne pas muter le state (toujours retourner de nouveaux objets)
- **Selectors mémorisés** : éviter de recalculer inutilement
- **Éviter les “mega states”** : découper par feature
- **Éviter de stocker du state dérivé** : préférer selectors
- **Ne pas stocker** : Observables, subscriptions, références DOM, objets non sérialisables

---

## Pièges fréquents

- Mettre trop de choses dans NgRx (over-engineering)
- Faire du HTTP dans un reducer
- Actions trop “techniques” et pas orientées métier
- State trop profond / non normalisé
- Effets en cascade difficiles à suivre (dépendances implicites)

---

## Angular moderne & état : Signals + NgRx

Tendance :
- Angular introduit des **signals** pour l’état local/derivé

Options :
- garder NgRx Store pour l’état global complexe
- utiliser `@ngrx/signals` (Signal Store) quand adapté
- combiner : signals en UI, store/effects pour orchestration

---

## Conclusion (takeaways)

- Angular : composants + DI + router + RxJS → architecture solide
- NgRx : utile pour apps **à état complexe** et besoin de traçabilité
- Commencer simple, introduire NgRx quand la complexité le justifie
- Structurer par **features**, isoler l’asynchrone dans **effects**, tester les fonctions pures

---

## Annexes : check-list d’introduction NgRx

- Définir clairement les **features** et leurs frontières
- Décider de la structure (standalone routes + lazy)
- Commencer par 1 feature critique (POC)
- Ajouter DevTools + conventions de nommage d’actions
- Mettre en place les tests unitaires (reducers/selectors)


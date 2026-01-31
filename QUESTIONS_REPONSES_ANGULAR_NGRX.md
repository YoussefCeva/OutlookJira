# Questions / Reponses: Angular et NgRx

Ce document propose un format "chat" avec des questions frequentes et des reponses courtes.

---

## Angular

**Q : Qu'est-ce qu'un composant Angular ?**  
**R :** C'est une classe TypeScript associee a un template et a des styles. Il controle une partie de l'interface utilisateur.

**Q : Quelle est la difference entre composant et directive ?**  
**R :** Un composant possede un template. Une directive modifie le comportement ou l'apparence d'un element existant.

**Q : Comment creer un composant via le CLI ?**  
**R :** `ng generate component user-card` (ou `ng g c user-card`).

**Q : Qu'est-ce que l'injection de dependances ?**  
**R :** C'est le mecanisme qui fournit automatiquement des services aux classes, via le constructeur.

**Q : Quels sont les hooks de cycle de vie les plus utilises ?**  
**R :** `ngOnInit`, `ngOnChanges`, `ngAfterViewInit`, `ngOnDestroy`.

**Q : Comment faire des appels HTTP ?**  
**R :** Avec `HttpClient`, qui renvoie des `Observable` (RxJS) pour gerer l'asynchrone.

**Q : Quand utiliser le change detection OnPush ?**  
**R :** Pour ameliorer les performances quand les donnees sont immuables ou mises a jour par flux.

---

## NgRx

**Q : A quoi sert NgRx ?**  
**R :** A gerer un etat global complexe, avec un flux de donnees previsible et des outils de debug.

**Q : Qu'est-ce qu'une action NgRx ?**  
**R :** Un objet decrivant un evenement (type + payload), cree avec `createAction`.

**Q : Qu'est-ce qu'un reducer ?**  
**R :** Une fonction pure qui calcule un nouvel etat a partir de l'etat precedent et d'une action.

**Q : A quoi servent les selectors ?**  
**R :** A lire des morceaux d'etat, avec memoisation via `createSelector`.

**Q : Qu'est-ce qu'un effect ?**  
**R :** Un flux RxJS qui gere les effets de bord (HTTP, navigation) et peut dispatcher d'autres actions.

**Q : Comment gerer des listes d'entites ?**  
**R :** Avec `@ngrx/entity`, qui fournit un adapter pour CRUD et selecteurs standard.

**Q : NgRx est-il indispensable ?**  
**R :** Non. Il est utile surtout pour des applications grandes ou tres collaboratives.

---

## Exemple de mini-chat

**Utilisateur :** Comment declencher un appel API avec NgRx ?  
**Assistant :** En general, tu dispatches une action "load", puis un effect fait l'appel HTTP et dispatch un "success" ou "failure".

**Utilisateur :** Et cote Angular ?  
**Assistant :** Tu souscris au selector pour afficher le resultat dans le template, en gardant les composants simples.

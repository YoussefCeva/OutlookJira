# Presentation technique sur ASP.NET Core

## Slide 1 - Objectifs

- Comprendre les briques essentielles d'ASP.NET Core
- Savoir structurer une API/web app robuste et maintenable
- Identifier les bonnes pratiques de securite, performance et observabilite
- Proposer une base de reference pour les projets d'equipe

---

## Slide 2 - Pourquoi ASP.NET Core

- Framework cross-platform (Linux, Windows, macOS)
- Performance elevee (Kestrel + pipeline optimise)
- Productivite (DI integree, configuration unifiee, outils CLI)
- Ecosysteme mature: EF Core, Identity, OpenTelemetry, Azure/AWS/GCP
- Adaptable: MVC, Razor Pages, Web API, Minimal API, gRPC

---

## Slide 3 - Vue d'ensemble de l'architecture

```
Client -> Kestrel -> Middleware Pipeline -> Endpoint Routing -> Controller/Minimal API
                                   |
                                   +-> Services (DI)
                                   +-> Configuration (appsettings, env vars, secrets)
                                   +-> Logging/Tracing/Metrics
                                   +-> Data Access (EF Core, Dapper, etc.)
```

- ASP.NET Core s'appuie sur l'inversion de controle (IoC)
- Le pipeline middleware definit le comportement transversal de la requete

---

## Slide 4 - Cycle de vie d'une requete HTTP

1. Requete recue par Kestrel
2. Passage dans les middlewares (auth, logs, cors, etc.)
3. Resolution de l'endpoint via routing
4. Execution du handler (Controller/Action ou Minimal API)
5. Serialisation de la reponse (JSON le plus souvent)
6. Retour client + logs/traces

Point cle: l'ordre des middlewares est critique.

---

## Slide 5 - Bootstrapping moderne (Program.cs)

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.Run();
```

- Le modele "minimal hosting" simplifie l'entree application
- Separation claire entre enregistrement de services et pipeline HTTP

---

## Slide 6 - Dependency Injection (DI)

- Conteneur DI natif et leger
- Lifetimes:
  - Singleton: une instance pour toute l'app
  - Scoped: une instance par requete HTTP
  - Transient: nouvelle instance a chaque resolution

Exemple:

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<IClock, SystemClock>();
```

Bonnes pratiques:
- Dependre d'interfaces
- Eviter la logique metier dans les controllers
- Rester attentif aux problemes de cycle de vie (capturing scoped in singleton)

---

## Slide 7 - Configuration et secrets

Sources de configuration (ordre de priorite):
1. appsettings.json
2. appsettings.{Environment}.json
3. Variables d'environnement
4. User Secrets (dev)
5. Azure Key Vault / secret manager cloud

Pattern recommande:
- Classes options + validation startup

```csharp
builder.Services
    .AddOptions<MailOptions>()
    .Bind(builder.Configuration.GetSection("Mail"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

---

## Slide 8 - Data access avec EF Core

- DbContext en scoped (par requete)
- Migrations versionnees dans le repo
- LINQ pour requetes typage fort
- Transactions explicites pour cas critiques

Exemple:

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
```

Points d'attention:
- Eviter le N+1 (Include, projection, pagination)
- Preferer AsNoTracking pour lecture seule
- Index DB alignes avec les requetes frequentes

---

## Slide 9 - Authentification et autorisation

- AuthN: qui est l'utilisateur ? (JWT, cookies, OpenID Connect)
- AuthZ: a quoi a-t-il droit ? (roles, policies, claims)

Exemple policy:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
});
```

Bonnes pratiques:
- Tokens courts + refresh token securise
- Validation stricte issuer/audience/signature
- Logs d'acces sensibles + audit trail

---

## Slide 10 - Observabilite (Logs, Metrics, Traces)

- Logging structure (Serilog ou providers natifs)
- Correlation ID entre services
- OpenTelemetry pour traces distribuees
- Metrics applicatives: latence, taux d'erreur, throughput

Objectif:
- Reduire le MTTR (Mean Time To Recovery)
- Diagnostiquer rapidement les regressions en production

---

## Slide 11 - Performance et scalabilite

- Async/await de bout en bout pour I/O
- Mise en cache (MemoryCache/Redis)
- Compression, HTTP/2, pooling de connexions
- Limitation de payload et pagination
- Rate limiting et protection anti-abus

Checklist rapide:
- Mesurer avant d'optimiser (profiling + benchmarks)
- Definir des SLO (latence p95/p99, erreurs)

---

## Slide 12 - Robustesse et resilience

- Timeouts et retries (Polly)
- Circuit breaker pour dependances externes
- Idempotence sur endpoints critiques
- Gestion centralisee des exceptions (ProblemDetails)

Exemple middleware d'erreur:

```csharp
app.UseExceptionHandler();
app.UseStatusCodePages();
```

---

## Slide 13 - Strategie de tests

- Unit tests: logique metier pure
- Integration tests: API + base test/containers
- Contract tests: schemas JSON/API clients
- Smoke tests post-deploiement

Outils courants:
- xUnit, FluentAssertions, Testcontainers, WebApplicationFactory

---

## Slide 14 - Deploiement et CI/CD

- Build + tests sur chaque PR
- Analyse statique et scans securite
- Packaging conteneur (Docker)
- Deploiement progressif (blue/green ou canary)
- Rollback automatise en cas de regression

Environnement:
- Variables et secrets externalises
- Health checks (`/health/live`, `/health/ready`)

---

## Slide 15 - Proposition de standards d'equipe

1. Architecture claire (API, Application, Domain, Infrastructure)
2. Conventions de nommage et structure projet
3. Definition of Done: tests + logs + metriques + docs
4. Revue de code orientee securite/performance
5. Templates de service reutilisables

---

## Slide 16 - Mini demo (suggestion)

- Creer une API `Orders`:
  - Endpoint `POST /orders`
  - Validation via FluentValidation/DataAnnotations
  - Persistance EF Core
  - Tracing + logs structures
  - Auth policy sur endpoint admin

Resultat attendu:
- Exemple concret alignant architecture, qualite et observabilite

---

## Slide 17 - Conclusion

- ASP.NET Core permet de livrer des services performants et maintainables
- La qualite depend surtout des pratiques d'equipe autour du framework
- Priorites: securite, observabilite, tests, deploiement maitrise

---

## Slide 18 - Q&A

- Questions techniques
- Choix d'architecture
- Prochaines etapes pour industrialiser les pratiques


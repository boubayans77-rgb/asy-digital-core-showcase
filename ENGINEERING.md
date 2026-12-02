# Méthodologie / Engineering decisions

| Décision / Decision | Justification / Rationale |
|---|---|
| Deux modes / Dual modes | Accès rapide ou exploration / Direct access or exploration |
| Chargement différé / Deferred loading | Limiter le coût initial de la 3D / Reduce initial 3D loading cost |
| Composants réutilisables / Reusable components | Cohérence des dossiers / Consistent dossiers |
| Liste de ressources autorisées / Static allowlist | Limiter les fichiers statiques déployés / Limit deployed static files |
| Déploiement manuel / Manual deployment | Validation avant publication / Validation before release |

```mermaid
flowchart LR
 A[Git local] --> B[ESLint and build]
 B --> C[Filtered output]
 C --> D[Netlify preview]
 D --> E[Manual approval]
 E --> F[Production]
 A --> G[Private GitHub backup]
```

La v1.1.1 a passé neuf tests de prévisualisation, une vérification SHA-256 des deux CV en production et un contrôle des en-têtes HTTP de base. / v1.1.1 passed nine preview tests, SHA-256 checks of both production CVs and baseline HTTP header checks.

Le filtrage statique ne garantit pas la confidentialité des données intégrées aux bundles JavaScript. Les contrôles de sécurité ne sont pas exhaustifs. / Static filtering does not guarantee confidentiality of data embedded in JavaScript bundles. Security checks are not exhaustive.

![Featured projects](assets/featured.webp)

![Additional project entries](assets/catalog.webp)

Les cartes de projets et les dossiers ne correspondent pas nécessairement un à un. / Project cards and dossiers do not necessarily map one-to-one.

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

## v1.1.2 — Validation

Cinq correctifs successifs et six passes Playwright ont accompagné la correction responsive. Les rapports finaux indiquent 340 mesures de non-régression, 300/300 contrôles de défilement et 12/12 scénarios des six stations (mobile FR 390 × 844 et ordinateur EN 1366 × 768). Aucun chevauchement scène/panneau ni déplacement involontaire des panneaux n’a été mesuré dans ces scénarios. Les deux CV publiés correspondent aux empreintes SHA-256 locales.

Five successive patches and six Playwright passes supported the responsive fixes. Final reported results: 340 regression measurements, 300/300 scrolling checks and 12/12 station scenarios (French mobile and English desktop at the dimensions above). No scene/panel overlap or unintended panel movement was measured in these scenarios. Both production CVs matched their local SHA-256 hashes.

Limites / Limitations: inspection visuelle ciblée, non exhaustive; huit avertissements GPU dans les deux dernières campagnes; couverture limitée aux configurations testées. / Targeted, non-exhaustive visual review; eight GPU warnings across the final two campaigns; coverage limited to tested configurations.

# Performance

## Mesures / Measurements

| Audit | Performance | Accessibility | Best Practices | SEO |
|---|---:|---:|---:|---:|
| v1.1.0 local | 99 | 100 | 100 | 100 |
| v1.1.0 production | 100 | 100 | 100 | 100 |
| v1.1.1 local | 99 | 100 | 100 | 100 |
| v1.1.1 production | 100 | 100 | 100 | 100 |

| v1.1.2 preview | 100 | 100 | 100 | 66 |
| v1.1.2 production | 100 | 100 | 100 | 100 |

![Lighthouse v1.1.2 production](assets/lighthouse-v112.webp)

Le score SEO de prévisualisation était affecté par `X-Robots-Tag: noindex`, absent en production. / Preview SEO was affected by `X-Robots-Tag: noindex`, absent in production.

Les mesures concernent la page d’accueil, pas tous les dossiers ou la scène 3D. / Measurements concern the landing page, not every dossier or the 3D scene.

## Optimisations / Optimizations

Chargement différé de la scène 3D et découpage automatique des bundles Vite. Le score local de référence est passé de 81 à 99 durant l’optimisation. / Deferred 3D loading and automatic Vite bundle splitting. The local reference score improved from 81 to 99 during optimization.

Limite connue : un bundle différé de 919,82 kB minifié (243,21 kB gzip) déclenche un avertissement Vite. / Known limitation: a deferred bundle of 919.82 kB minified (243.21 kB gzip) triggers a Vite warning.

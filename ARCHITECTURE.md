# Architecture logicielle / Software architecture

React, Vite, JavaScript, CSS, Three.js, React Three Fiber et WebGL constituent la pile du portfolio. Le diagramme suivant est une vue conceptuelle, non un graphe exhaustif des imports.

The following diagram is a conceptual view of the application, not a complete import graph.

```mermaid
flowchart TD
 A[Experience selection] --> B[Professional mode]
 A --> C[Immersive 3D mode]
 B --> D[Technical dossiers]
 C --> D
 B --> E[Skills and CVs]
 C --> E
 B --> F[Personal narrative]
 C --> F
```

La scène immersive est chargée de manière différée. Les dossiers techniques partagent des composants de présentation. Le mode professionnel restaure la position de défilement au retour des dossiers.

The immersive scene is deferred. Technical dossiers reuse presentation components. Professional navigation restores the previous scroll position when returning from dossiers.

![Immersive scene](assets/immersive.webp)

Le récit personnel comporte sept chapitres avec navigation dédiée. / The personal narrative contains seven chapters with dedicated navigation.

![Story navigation](assets/chapters.webp)

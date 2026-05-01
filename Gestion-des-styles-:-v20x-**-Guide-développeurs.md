## PR associé:
- [PR #1830](https://github.com/infra-geo-ouverte/igo2-lib/pull/1830)

## Objectif

Ce changement introduit une architecture de stylage par moteurs (engines) pour les couches vectorielles et vector tile.

L'objectif est de:
- supporter plusieurs formats de style de façon uniforme;
- découpler la logique de conversion de style;
- préparer l'ajout de nouveaux moteurs sans modifier le service principal.

## Ce qui change

### 1. Nouveau service de style basé sur des engines
Le service central délègue maintenant la résolution du style à des engines enregistrés.

Comportement:
- Si le style est déjà un style OpenLayers (StyleLike ou FlatStyleLike), il est appliqué tel quel.
- Si le style est un style "moteur" (ex: Geostyler, Mapbox), le service trouve l'engine compatible via `supports()` puis appelle `getStyle()`.
- Si aucun engine ne supporte le style, un style aléatoire de repli est appliqué.

Fichiers de référence:
- [packages/geo/src/lib/style/style.service.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/style.service.ts)
- [packages/geo/src/lib/style/shared/style-engine.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/shared/style-engine.interface.ts)
- [packages/geo/src/lib/style/style.provider.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/style.provider.ts)

### 2. Configuration applicative par providers
L'activation des moteurs se fait explicitement au démarrage de l'application.

Exemple:

```ts
provideStyle(withGeostyler(), withMapbox())
```

Référence demo:
- [projects/demo/src/app/app.config.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/demo/src/app/app.config.ts#L69)

### 3. Nouveau modèle de types pour `layer.style`
Les couches `VectorLayer` et `VectorTileLayer` acceptent maintenant `AnyStyle`:
- styles OpenLayers natifs;
- styles moteur basés sur un contrat commun (`BaseLayerStyle`).

Références:
- [packages/geo/src/lib/style/shared/style.types.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/shared/style.types.ts)
- [packages/geo/src/lib/layer/shared/layers/vector-layer.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/layer/shared/layers/vector-layer.interface.ts)
- [packages/geo/src/lib/layer/shared/layers/vectortile-layer.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/layer/shared/layers/vectortile-layer.interface.ts)

### 4. Geostyler engine
Ajout du moteur Geostyler:
- conversion GeoStyler -> OpenLayers;
- génération de légende SVG.

Références:
- [packages/geo/src/lib/style/geostyler/geostyler.service.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/geostyler/geostyler.service.ts)
- [packages/geo/src/lib/style/geostyler/geostyler.provider.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/geostyler/geostyler.provider.ts)

### 5. Mapbox engine
Ajout du moteur Mapbox:
- lecture d'un style JSON via URL;
- résolution de sprite URL/JSON;
- application via `ol-mapbox-style`;
- exige la couche OL en 2e argument (`Vector` ou `VectorTile`).

Références:
- [packages/geo/src/lib/style/mapbox/mapbox.service.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/mapbox/mapbox.service.ts)
- [packages/geo/src/lib/style/mapbox/mapbox.provider.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/mapbox/mapbox.provider.ts)

### 6. Nettoyage/structuration du module style
- Suppression de l'ancien `style-list`.
- Suppression de l'ancien `style-service/style.service.ts` (ancienne implémentation).
- Déplacement de `draw-style-service`.
- Ajout de guards/utilitaires de style centralisés.

Références:
- [packages/geo/src/lib/style/index.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/index.ts)
- [packages/geo/src/lib/style/shared/style.utils.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/shared/style.utils.ts)

## Exemples d'utilisation

### A. Style Geostyler sur couche vector tile

```ts
style: {
  type: 'Geostyler',
  editable: false,
  style: {
    name: 'Routes',
    rules: [
      {
        name: 'Autoroutes',
        symbolizers: [
          { kind: 'Line', color: '#e20a16', width: 4 }
        ]
      }
    ]
  }
}
```

Exemple concret:
- [projects/demo/src/app/geo/layer/layer.component.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/demo/src/app/geo/layer/layer.component.ts#L236)

### B. Style Mapbox sur couche vector / vector tile

```ts
style: {
  type: 'Mapbox',
  editable: false,
  style: {
    url: 'https://.../style.json',
    source: 'nom_source_dans_le_style'
  }
}
```

Exemples concrets:
- [projects/demo/src/app/geo/feature/feature.component.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/demo/src/app/geo/feature/feature.component.ts#L191)
- [projects/demo/src/app/geo/query/query.component.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/demo/src/app/geo/query/query.component.ts#L196)

## Impact sur le bouton "Modifier le style" (UI)
Le bouton d'édition de style de couche est visible si:
- la couche est `VectorLayer` ou `VectorTileLayer`;
- la couche est visible;
- le style courant est de type `FlatStyleLike`.

Référence:
- [packages/integration/src/lib/map/map-tools/map-tools.component.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/integration/src/lib/map/map-tools/map-tools.component.ts#L379)

Conséquence:
- les styles Mapbox/Geostyler ne sont pas modifiés par la fenêtre simple d'édition (palette) tant qu'ils ne sont pas transformés en style plat editable.

## Migration recommandée
1. Déclarer les engines au bootstrap avec `provideStyle(...)`.
2. Remplacer les anciens styles "liste" par des définitions `Geostyler` ou `Mapbox` (ou conserver un style OL natif).
3. Vérifier que chaque `source` Mapbox (`style.source`) correspond au nom de source défini dans le JSON Mapbox.
4. Tester la légende:
  - Geostyler: légende générée;
  - Mapbox: pas de légende HTML générée par ce moteur.
5. Pour conserver l'édition utilisateur avec la palette, utiliser un style OpenLayers de type `FlatStyleLike` sur les couches ciblées.

## Points d'attention
- `MapboxService.getStyle()` échoue sans couche OL fournie.
- En l'absence d'engine compatible, un style aléatoire est appliqué (fallback) pour éviter une couche non stylable.
- Le mode editable dépend du type de style réel chargé sur la couche au moment de l'affichage.

## Styles d'overlay globaux: queryOverlayStyle et searchOverlayStyle

### Portée
Ces deux styles ne sont pas des `layer.style` de contexte. Ils sont définis dans la configuration applicative (`igo`), par exemple dans `environment.ts`.

Ils peuvent être fournis depuis deux sources:
- `environment.ts` (config compilée);
- `config.json` runtime (fusionnée au démarrage).

Exemple client (runtime):
- [projects/client/src/app/app.config.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/client/src/app/app.config.ts#L69)

Références:
- [packages/geo/src/lib/environment/environment.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/environment/environment.interface.ts#L48)
- [projects/client/src/environments/environment.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/client/src/environments/environment.ts)

### Type attendu
Les deux propriétés utilisent `ConfigurableStylesOptions`:
- `base?: AnyOlStyle`
- `selection?: AnyOlStyle`
- `focus?: AnyOlStyle`

Nuance de sérialisation:
- En TypeScript (`environment.ts`), `AnyOlStyle` peut inclure des fonctions/objets OpenLayers non sérialisables.
- En JSON runtime (`config.json`), seules des structures JSON sérialisables sont possibles (pas de fonctions).

Important:
- ces styles sont limités à des styles OpenLayers (`AnyOlStyle`), pas à Geostyler/Mapbox;
- ils servent aux overlays de résultats (query/search), pas au style d'une couche métier.

Référence type:
- [packages/geo/src/lib/style/shared/style.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/style/shared/style.interface.ts)

### Comportement runtime

`searchOverlayStyle`:
- `base` style tous les résultats affichés;
- `focus` style le résultat focalisé;
- `selection` style le résultat sélectionné.

Référence:
- [packages/integration/src/lib/search/search-results-tool/search-results-tool.component.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/integration/src/lib/search/search-results-tool/search-results-tool.component.ts#L192)

`queryOverlayStyle`:
- utilise principalement `selection` pour les couches de sélection workspace (WMS/WFS/Feature).

Références:
- [packages/geo/src/lib/workspace/shared/wms-workspace.service.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/workspace/shared/wms-workspace.service.ts#L262)
- [packages/geo/src/lib/workspace/shared/wfs-workspace.service.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/workspace/shared/wfs-workspace.service.ts#L123)
- [packages/geo/src/lib/workspace/shared/feature-workspace.service.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/workspace/shared/feature-workspace.service.ts#L111)

### Breaking changes vs `next` (spécifique query/search overlay)
- Changement de type config: `OverlayStyleOptions` -> `ConfigurableStylesOptions` dans l'interface d'environnement.
- Suppression des variantes internes `searchOverlayStyleSelection`, `searchOverlayStyleFocus` et `queryOverlayStyleSelection/queryOverlayStyleFocus` dans les states, remplacées par un objet unique.
- Passage d'une logique de conversion "common vector style" à une application directe de styles OL (via `Overlay` et helpers `SearchResultsOlStyleFunction`, `SelectionOlStyle`).

Références:
- [packages/geo/src/lib/environment/environment.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/environment/environment.interface.ts#L48)
- [packages/integration/src/lib/search/search.state.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/integration/src/lib/search/search.state.ts)
- [packages/integration/src/lib/search/query.state.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/integration/src/lib/search/query.state.ts)
- [packages/integration/src/lib/search/search-results-tool/search-results-tool.component.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/integration/src/lib/search/search-results-tool/search-results-tool.component.ts#L192)

### Procédure de migration (technique)
1. Remplacer les imports/types legacy d'overlay par `ConfigurableStylesOptions`.
2. Migrer les payloads vers des styles OpenLayers directement exploitables.
3. Pour `searchOverlayStyle`, conserver la structure `base/focus/selection`.
4. Pour `queryOverlayStyle`, définir au minimum `selection` (cas workspace).
5. Si la config vient de `config.json`, retirer toute fonction et ne garder que du JSON sérialisable.
6. Valider le rendu en situation:
  - recherche (3 états);
  - sélection workspace WMS/WFS/Feature.

### Mini bloc Avant / Après

Avant (pattern legacy à migrer):

```ts
// Etat interne dérivé depuis une config d'overlay plus ancienne
searchOverlayStyleSelection = ...
searchOverlayStyleFocus = ...
queryOverlayStyleSelection = ...
```

Après (pattern cible):

```ts
igo: {
  searchOverlayStyle: {
    base: {
      'stroke-color': '#00a1de',
      'stroke-width': 2,
      'fill-color': 'rgba(0, 161, 222, 0.15)'
    },
    focus: {
      'stroke-color': '#0bdce4',
      'stroke-width': 4,
      'fill-color': 'rgba(207, 222, 0, 0.15)'
    },
    selection: {
      'stroke-color': '#00ffff',
      'stroke-width': 4,
      'fill-color': 'rgba(0, 161, 222, 0.15)'
    }
  },
  queryOverlayStyle: {
    selection: {
      'stroke-color': '#00ffff',
      'stroke-width': 3,
      'fill-color': 'rgba(0, 161, 222, 0.15)'
    }
  }
}
```

Note:
- en `environment.ts`, vous pouvez aussi fournir un style/fonction OL;
- en `config.json`, restez sur des objets JSON sérialisables.

### Exemple de configuration

```ts
igo: {
  queryOverlayStyle: {
    selection: {
      'stroke-color': '#00ffff',
      'stroke-width': 3,
      'fill-color': 'rgba(0, 161, 222, 0.15)'
    }
  },
  searchOverlayStyle: {
    base: {
      'stroke-color': '#00a1de',
      'stroke-width': 2,
      'fill-color': 'rgba(0, 161, 222, 0.15)'
    },
    focus: {
      'stroke-color': '#0bdce4',
      'stroke-width': 4,
      'fill-color': 'rgba(207, 222, 0, 0.15)'
    },
    selection: {
      'stroke-color': '#00ffff',
      'stroke-width': 4,
      'fill-color': 'rgba(0, 161, 222, 0.15)'
    }
  }
}
```

Conseil de migration:
- conserver les overlays en style OL simple;
- réserver Geostyler/Mapbox pour `layer.style` des couches vectorielles.

## Résumé technique
Le PR #1830 remplace une logique monolithique de stylage par un système extensible de moteurs, avec activation explicite par providers et support natif de Geostyler/Mapbox, tout en conservant la compatibilité OpenLayers directe.

## Public cible
Ce guide s'adresse aux pilotes/super users qui configurent des contextes de carte dans `public/contexts/*.json`.

## Ce qui a changé après la version 20.x
Le champ `style` d'une couche vectorielle peut maintenant prendre:
- un style OpenLayers simple = OlFlatStyle (éditable via l'UI);
- un style Geostyler (avancé, piloté par JSON);
- un style Mapbox (avancé, piloté par JSON).

En pratique, vous choisissez le niveau de contrôle:
- rapide et éditable en interface: style OpenLayers simple;
- avancé et standardisé: style Geostyler ou Mapbox.

## Où configurer le style
Dans un contexte JSON, le style se met dans chaque couche, au niveau de `layer.style`.

Exemple de structure:

```json
{
	"layers": [
		{
			"title": "Ma couche",
			"sourceOptions": {
				"type": "vector",
				"url": "https://..."
			},
			"style": {
				"...": "..."
			}
		}
	]
}
```

## Cas spécial: queryOverlayStyle et searchOverlayStyle
Ces deux styles ne se configurent pas dans `public/contexts/*.json`.

Ils sont globaux à l'application et se configurent sous `igo`, soit:
- dans `environment.ts`;
- dans la config runtime `config.json`.

Exemple client (chargement runtime):
- [projects/client/src/app/app.config.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/client/src/app/app.config.ts#L69)

Clés à définir:
- `igo.queryOverlayStyle`
- `igo.searchOverlayStyle`

Exemple d'emplacement:
- [projects/client/src/environments/environment.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/projects/client/src/environments/environment.ts)

Exemple de fichier runtime JSON:
- `./config/config.json`

Référence type:
- [packages/geo/src/lib/environment/environment.interface.ts](https://github.com/infra-geo-ouverte/igo2-lib/blob/master/packages/geo/src/lib/environment/environment.interface.ts#L48)

### À quoi ils servent
- `queryOverlayStyle`: style des entités de sélection dans les workflows de requête/workspace (principalement `selection`).
- `searchOverlayStyle`: style des résultats de recherche avec 3 états:
	- `base` = résultat normal;
	- `focus` = résultat survolé/focalisé;
	- `selection` = résultat sélectionné.

### Ce qui change:
- le type attendu passe d'options de style "abstraites" vers des styles OpenLayers directs;
- searchOverlayStyle et queryOverlayStyle est dorénavant géré par des objet de styles openlayers

```
    searchOverlayStyle  OU queryOverlayStyle: {
        base?: AnyOlStyle; 
        selection?: AnyOlStyle; 
        focus?: AnyOlStyle;  
    }

```

Impact pratique:
- une ancienne config basée sur des clés "legacy" peut ne plus produire le rendu attendu;
- il faut fournir des styles OL valides (objets JSON en runtime, ou style/fonction OL en TS).

### Procédure de migration (query/search overlay)
1. Repérer dans votre config actuelle les blocs `igo.queryOverlayStyle` et `igo.searchOverlayStyle`.
2. Convertir les valeurs en style OpenLayers valide:
	- pour JSON: objets sérialisables (`stroke-color`, `fill-color`, `stroke-width`, etc.);
	- pour TS: objets OL ou fonctions OL possibles.
3. Vérifier la structure:
	- `searchOverlayStyle.base`, `searchOverlayStyle.focus`, `searchOverlayStyle.selection`;
	- `queryOverlayStyle.selection` (prioritaire pour les sélections workspace).
4. Supprimer/éviter les anciennes clés de style qui ne correspondent pas au format OL actuel.

### Mini bloc Avant / Après

Avant (ancien schéma à remplacer):

```ts
searchOverlayStyleSelection = ...
searchOverlayStyleFocus = ...
queryOverlayStyleSelection = ...
```

Après (schéma cible):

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
- en `environment.ts`, vous pouvez aller plus loin (objets/fonctions OL);
- en `config.json`, gardez uniquement du JSON sérialisable.

### Exemple prêt à copier (environment.ts)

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

### Règle importante: TS vs JSON
- Si vous configurez en `environment.ts` (TypeScript), vous pouvez utiliser des objets OL avancés et des fonctions de style.
- Si vous configurez en `config.json`, vous devez fournir uniquement des objets JSON sérialisables (pas de fonction JavaScript/TypeScript).

En pratique:
- `environment.ts` = maximalement flexible;
- `config.json` = idéal pour surcharge runtime sans rebuild, avec objets JSON seulement.

Important:
- ces styles d'overlay doivent rester en style OpenLayers simple;
- Geostyler/Mapbox s'appliquent plutôt au `layer.style` des couches vectorielles. Non pas aux comportements de query/search

## Cas 1 - Style simple éditable (UI)
Utilisez ce mode si vous voulez que l'utilisateur puisse ajuster la couche avec l'icône palette.

```json
{
	"title": "Points d'interet",
	"sourceOptions": {
		"type": "vector",
		"url": "https://exemple.org/poi.geojson"
	},
	"style": {
		"stroke-color": "#005a9c",
		"stroke-width": 2,
		"fill-color": "rgba(0,90,156,0.25)",
		"circle-radius": 6,
		"circle-stroke-color": "#005a9c",
		"circle-stroke-width": 2,
		"circle-fill-color": "rgba(0,90,156,0.40)",
		"text-value": ["case", ["has", "nom"], ["get", "nom"], ""],
		"text-font": "12px Calibri,sans-serif",
		"text-fill-color": "#000",
		"text-stroke-color": "#fff",
		"text-stroke-width": 3
	}
}
```

Quand utiliser ce mode:
- couche opérationnelle à ajuster rapidement;
- besoin de personnalisation terrain sans redéploiement.

## Cas 2 - Style Geostyler (avancé)
Utilisez ce mode pour des règles de symbologie métier, classes, filtres, légende plus riche.

```json
{
	"title": "Reseau routier",
	"sourceOptions": {
		"type": "mvt",
		"url": "https://.../{z}/{x}/{-y}.pbf"
	},
	"style": {
		"type": "Geostyler",
		"editable": false,
		"style": {
			"name": "Routes",
			"rules": [
				{
					"name": "Autoroutes",
					"symbolizers": [
						{ "kind": "Line", "color": "#e20a16", "width": 4 }
					],
					"filter": ["==", "classe", "Autoroute"]
				}
			]
		}
	}
}
```

Important:
- ce style est géré par configuration;
- la palette d'édition simple n'est généralement pas le bon outil pour ce type.

## Cas 3 - Style Mapbox (avancé)
Utilisez ce mode si vous avez déjà un style Mapbox externe.

```json
{
	"title": "Couches vecteur stylisees Mapbox",
	"sourceOptions": {
		"type": "mvt",
		"url": "https://.../{z}/{x}/{-y}.pbf"
	},
	"style": {
		"type": "Mapbox",
		"editable": false,
		"style": {
			"url": "https://exemple.org/styles/transport.json",
			"source": "transport_source"
		}
	}
}
```

Point critique:
- `style.source` doit correspondre exactement au nom de source déclaré dans le JSON Mapbox.

## Ce que l'utilisateur verra dans l'interface

### Bouton "Modifier le style" (palette)
Le bouton apparaît surtout quand:
- la couche est visible;
- la couche est vectorielle;
- le style courant est un style simple éditable.

### Pourquoi le bouton n'apparaît pas toujours
Si la couche est en Geostyler/Mapbox piloté par JSON, c'est normal que l'édition simple ne soit pas offerte.

## Diagnostic rapide (pilotes)

### Symptômes: "Le style ne s'applique pas"
Vérifier:
1. le bloc `style` est au bon niveau (dans la couche, pas dans `sourceOptions`);
2. le JSON est valide (virgules, guillemets, crochets);
3. pour Mapbox: l'URL est accessible et `source` est correct.

### Symptômes: "Pas de légende"
- Geostyler: une légende peut être générée;
- Mapbox et Openlayers: aucune légende.


### Symptômes: "L'icône palette n'apparaît pas"
Vérifier:
1. la couche est visible;
2. la couche est vectorielle;
3. le style est simple (Openlayers flat style).


## Résumé
Pour les pilotes:
- style simple = édition rapide en interface;
- Geostyler/Mapbox = configuration robuste, centralisée, plus avancée.

Le choix dépend du niveau de contrôle attendu et du mode d'exploitation (autonomie terrain vs gouvernance centrale).

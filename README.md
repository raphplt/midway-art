# midway-art

Sources graphiques du jeu **Midway**. Ce dépôt ne contient **aucun fichier Unity** :
il héberge les fichiers de travail (`.blend`, `.psd`, rendus haute résolution) et les
exports destinés au dépôt `midway`.

## Arborescence

| Dossier | Contenu |
|---|---|
| `_Reference/` | Setups de référence — dont `lighting_setup.blend`, socle du raccord pré-rendu / temps réel |
| `Blender/` | Sources `.blend`, rangées par famille (`Props/`, `Stands/`) |
| `Textures/` | Sources 2D (`.psd`, `.tif`) |
| `Renders/` | Rendus haute résolution, avant réduction |
| `Exports/` | Ce qui part vers `midway` : `Models/` (FBX), `Prerendered/` (PNG), `UI/` (PNG) |

## Règles d'export vers `midway`

- **Objets de gameplay** — FBX, échelle en mètres, Y vers le haut, origine au pivot logique.
  Low-poly, un matériau si possible. Pas d'armature : le mouvement vient de la physique.
- **Lots, menus, icônes** — PNG avec alpha, résolution double de l'affichage cible.
- **Interface** — PNG en 9-slice quand pertinent ; le regroupement en Sprite Atlas se fait côté Unity.

Aucun asset définitif n'est produit tant que le test de raccord d'éclairage
(`_Reference/lighting_setup.blend` ↔ `Assets/_Midway/Scenes/_LightingReference.unity`)
n'est pas validé.

## Git LFS

Obligatoire. Après clonage :

```bash
git lfs install
```

Tous les binaires (`.blend`, `.psd`, images, audio, polices) passent par LFS — voir `.gitattributes`.

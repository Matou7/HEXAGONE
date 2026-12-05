# Synthèse transversale I-003 — Socle géographique D-013 (2026-12-05)

- **Emprise de référence :** `D-013` (`X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, `1 000 m × 1 000 m`, Place de la République / Paris 75011) ; `D-012` marquée `Remplacée` ; `D-010` et `D-011` conservées.
- **Statut des phases et issues :** `Phase 0` **clôturée avec réserves** ; `I-003` **ouverte** ; `I-009` **ouverte** ; `Phase 1` **verrouillée / non démarrée** ; branche `main` intacte ; zéro téléchargement massif, zéro extraction Overpass/PBF, zéro achat et zéro import Unreal Engine 5.

## 1. État consolidé des cinq audits

| Source / Contrôle | Licence & cadre | Preuves locales relevées sur D-013 | Limites & inconnues non levées | Statut |
|---|---|---|---|---|
| `BD ORTHO` | Licence Ouverte Etalab 2.0 | Prise de vue `27-08-2024`, résolution `20 cm`, `EPSG:2154`, `cpaut.png` | `RCQ_BDORTHO.zip` (20 rapports départementaux) sans rapport `75` / `Paris` / `D75` ; précision planimétrique absolue non certifiée | Vérifiée avec réserves |
| `BD TOPO` | Licence Ouverte Etalab 2.0 | Version `3.5` (`cartes.gouv.fr`, mise à jour continue / trimestrielle) ; `BATIMENT0000000245187724` (précision `3,0 m`) et `TRONROUT0000000338279029` (précision `20,0 m`) | Millésime global unique non affiché ; précision hétérogène selon objets ; précision absolue non certifiée | Vérifiée avec réserves |
| `LiDAR HD` | Licence Ouverte Etalab 2.0 | `MNS` visible sur `D-013` ; fiche XML `IGNF_MNT-LIDAR-HD` ; `MNT` raster non interrogeable au clic (`info.jpg`) | Dalle `1 km × 1 km`, campagne et date de vol locales inconnues ; disponibilité `LAZ`/`COPC` et densité locale non confirmées | Vérifiée avec réserves |
| `OSM` | `ODbL 1.0` (isolée d'Etalab 2.0) | `node 338489577` reprojeté `EPSG:2154` ; `way` cyclable Boulevard de Magenta (`#16`) ; `way 63645082` Bâtiment (`#8`) | ID du `way` cyclable et coordonnées des deux `way` absents des captures ponctuelles ; précision contributive non certifiée | Vérifiée avec réserves |
| `Géodésie` (transversal) | Paris Data `ODbL` (repères) / IGN | 8 repères `EN SERVICE` (`2011`) autour de République sur `D-013` ; `ALTITUDE_NVP` et `ALTITUDE_IGN69` séparés (`+0,332 m`) ; 2 croisements `BD TOPO` indicatifs | Précision `XY` cartographique non certifiée ; présence physique en 2026 non vérifiée ; pas de rattachement géodésique IGN complet ; croisements indicatifs uniquement | Vérifiée avec réserves |

## 2. Grille d'arbitrage des réserves sous I-003 ouverte

- **Précision absolue `XY` et `Z` :** non certifiée sur `D-013` ; les recouvrements inter-couches mesurent des écarts relatifs et les écarts altimétriques inférieurs à `2,5 m` (passage Vendôme `+0,935 m` ; caserne Vérines `-0,738 m`, `-0,331 m`, `-0,200 m`) n'indiquent pas d'incompatibilité grossière au regard des incertitudes annoncées, sans valoir certification topographique ni preuve de présence physique des repères en 2026.
- **Disponibilités locales et complétude :** identifiant de dalle `LiDAR HD` et campagne locale `D-013` non confirmés sans téléchargement ; disponibilité effective `LAZ`/`COPC` non confirmée ; ID du `way` cyclable et coordonnées des deux `way` `OSM` manquants sur captures ponctuelles.
- **Décision maintenue :** `I-003` reste **ouverte** tant que ces réserves ne sont pas arbitrées ou complétées ; `Phase 1` reste **verrouillée / non démarrée**.

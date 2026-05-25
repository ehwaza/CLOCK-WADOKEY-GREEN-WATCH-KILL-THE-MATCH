# Anneau Spectral — Édition Cosmologique

**Une horloge spectrale vivante qui visualise le cycle solaire en longueur d’onde réelle.**



### Concept

L’**Anneau Spectral** transforme le temps solaire réel en une expérience visuelle et scientifique :  
À chaque instant, le ciel est représenté par sa **longueur d’onde dominante** (en nanomètres), du rouge profond du nadir jusqu’au vert 555 nm au zénith, en passant par l’aube et le crépuscule.

C’est à la fois une œuvre artistique, un outil de méditation cosmique et une démonstration technique de calculs astronomiques précis.

## Fonctionnalités

- **Calcul solaire réel** : Heure solaire vraie, équation du temps, déclinaison, azimuth
- **Longueur d’onde dynamique** : Passage continu de ~380 nm à 700 nm+ (et au-delà en IR/UV)
- **Anneau spectral** : Texture procédurale qui change selon la position du Soleil
- **Phase lunaire** en temps réel avec orbite elliptique
- **Spirale annuelle** montrant la progression dans l’année (depuis l’aphélie 2025)
- **Effets visuels** : Unreal Bloom, lumières dynamiques, plumbob orbital
- **Décalage temporel interactif** : Voyagez dans le temps tout en gardant une cohérence astronomique (Soleil + Lune + année)
- **Interface minimaliste** en mode "console cosmique"

## Contrôles

| Touche              | Action                          |
|---------------------|---------------------------------|
| `← →`               | ±1° (décalage temporel)         |
| `Shift + ← →`       | ±15°                            |
| `Ctrl + ← →`        | ±1 jour                         |
| `0`                 | Reset à aujourd’hui             |
| `Espace`            | Activer/Désactiver rotation auto|
| Souris              | OrbitControls (Three.js)        |

## Comment ça marche ?

Le programme calcule en continu :
- La **Julian Date** avec offset
- La position réelle du Soleil (GMST, ascension droite, déclinaison)
- La **longueur d’onde dominante** via interpolation Catmull-Rom sur le cycle jour/nuit
- La phase lunaire et l’anomalie moyenne

Tout est synchronisé : déplacer le temps affecte à la fois le Soleil, la Lune et la spirale annuelle.

## Technologies

- **Three.js** (r3f style vanilla)
- Calculs astronomiques faits main (pas d’API externe)
- Post-processing (UnrealBloomPass)
- Textures procédurales générées en temps réel
- HTML5 + Vanilla JS (un seul fichier)


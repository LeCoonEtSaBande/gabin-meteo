# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 01/12/2026 08:47 (Europe/Paris)
- Fichiers générés le : 2026-12-01T08:48:53+01:00
- Collecte prévue 3 fois par jour (vers 7h30, 13h30 et 19h30, une heure plus tôt en hiver). GitHub la retarde parfois de plusieurs heures : se fier à la date de collecte ci-dessus.
- Carte : https://lecoonetsabande.github.io/gabin-meteo/
- Archive des prévisions de la veille à 23 h (AROME HD et ICON-CH1 bruts) : https://raw.githubusercontent.com/LeCoonEtSaBande/gabin-meteo/archive-previsions/index.md

Pour le détail heure par heure d'un spot (vent moyen, rafales, direction, pluie, nuages des courbes AROMEIFS et ICONGFS), lire son fichier dans la liste ci-dessous.

> Unités : vent moyen et rafales en nœuds (nds), direction = d'où vient le vent (degrés et rose des vents), pluie en mm tombés pendant l'heure qui précède, nuages en % (nébulosité perçue), heures en Europe/Paris.
> Créneau navigable : au moins 3 h de vent moyen > 10 nds entre 8 h et 20 h ; s'il y en a plusieurs, le plus proche du pic de vent moyen.
> Courbes : `AROMEIFS` = AROMEHD → ARPEGE → IFS ; `ICONGFS` = ICONCH1 → ICONCH2 → ICON13KM → GFS (à un instant donné, le modèle le plus court terme encore disponible ; colonne `modèle`).

## Spots

| Spot | Zone | Modèle court terme | Fichier détaillé |
|---|---|---|---|
| Plage de la pointe - Messery (`messery`) | Leman - Grand Lac (Yvoire) | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/messery.md |
| Plage d'Excenevex (`excenevex`) | Leman - Grand Lac (Yvoire) | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/excenevex.md |
| Plage du Vengeron (`vengeron`) | Leman - Petit Lac (Genève) | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/vengeron.md |
| Plage d'Hermance (`hermance`) | Leman - Petit Lac (Genève) | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/hermance.md |
| Lac d'Annecy - Plage de Sévrier (`plage_de_sevrier`) | Lac d'Annecy | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/plage_de_sevrier.md |
| Lac du Bourget - Cap des Séselets (`cap_des_seselets`) | Lac du Bourget | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/cap_des_seselets.md |
| Grand Lac de Laffrey - Parking du pré de la rencontre (`parking_pre_rencontre`) | Grand Lac de Laffrey | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/parking_pre_rencontre.md |
| Lac du Monteynard - Treffort - Parking du camping de la Plage (`treffort`) | Lac du Monteynard-Avignonet | ICONCH1 | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/treffort.md |
| Portes-lès-Valence - Parking des Surfeurs (`portes_les_valence`) | Valence | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/portes_les_valence.md |
| La Roche-de-Glun - Base Nautique (`roche_de_glun`) | Valence | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/roche_de_glun.md |
| Cruas - Nuclear Spot (`cruas`) | Montélimar | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/cruas.md |
| Centrale de Saint-Alban-du-Rhône (`st_alban_du_rhone`) | Saint-Alban-du-Rhône | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/st_alban_du_rhone.md |
| Nord du Pont de Chavanay (`pont_de_chavanay`) | Saint-Alban-du-Rhône | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/pont_de_chavanay.md |
| Loire-sur-Rhône / Chasse-sur-Rhône (`loire_sur_rhone`) | Chasse-sur-Rhône | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/loire_sur_rhone.md |
| Saint-Cyr-sur-le-Rhône (`st_cyr_sur_le_rhone`) | Chasse-sur-Rhône | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/st_cyr_sur_le_rhone.md |
| Saint-Romain-des-Iles (`st_romain_des_iles`) | Saône - Nord de Villefranche | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/st_romain_des_iles.md |
| Nord du Pont d'Arciat (`pont_darciat`) | Saône - Nord de Villefranche | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/pont_darciat.md |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu (`wwmeyzieu`) | Réservoir du Grand Large - Meyzieu | AROMEHD | https://lecoonetsabande.github.io/gabin-meteo/llm/spots/wwmeyzieu.md |

## Tendances journalières (données des puces de la carte)

Courbe des puces : AROMEIFS pour les spots AROME HD, ICONIFS (ICON-CH1 → ICON-CH2 → ICON Global → IFS) pour les spots ICON-CH1. Format : vent moyen max / rafale au même moment, créneau, icône, température à 15 h.

### mar. 01/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 223° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 241° OSO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 277° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 4 | 153° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 162° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 195° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 9 | 190° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 180° S | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 10 | 6° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 339° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 7 | 14 | 19° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 5 | 356° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 2 | 4 | 356° N | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 111° ESE | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 9° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 7 | 183° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 7 | 183° S | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 45° NE | aucun | couvert | 0.0 | 5°C |

### mer. 02/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 201° SSO | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 6 | 240° OSO | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 2 | 3 | 275° O | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 2 | 4 | 184° S | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 293° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 2 | 76° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 170° S | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 3 | 149° SSE | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 12 | 201° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 2 | 2 | 284° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 5 | 11 | 211° SSO | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 2 | 246° OSO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 1 | 3 | 117° ESE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 123° ESE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 225° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 5 | 180° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 6 | 185° S | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 354° N | aucun | couvert | 0.0 | 5°C |

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 55° NE | aucun | couvert | 0.1 | 8°C |
| Plage d'Excenevex | 12 | 15 | 39° NE | 17h-20h | couvert | 0.0 | 8°C |
| Plage du Vengeron | 5 | 6 | 14° NNE | aucun | couvert | 0.1 | 8°C |
| Plage d'Hermance | 6 | 8 | 84° E | aucun | couvert | 0.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 357° N | aucun | couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 357° N | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 5 | 55° NE | aucun | couvert | 0.3 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 3 | 204° SSO | aucun | couvert | 0.2 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 5 | 22° NNE | aucun | couvert | 0.4 | 6°C |
| La Roche-de-Glun - Base Nautique | 5 | 7 | 348° NNO | aucun | couvert | 0.2 | 6°C |
| Cruas - Nuclear Spot | 5 | 9 | 13° NNE | aucun | couvert | 0.3 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 5 | 25° NNE | aucun | couvert | 0.6 | 6°C |
| Nord du Pont de Chavanay | 3 | 5 | 25° NNE | aucun | couvert | 0.6 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 9° N | aucun | couvert | 0.5 | 5°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 9° N | aucun | couvert | 0.5 | 5°C |
| Saint-Romain-des-Iles | 2 | 4 | 31° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 4 | 31° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 3 | 103° ESE | aucun | couvert | 0.1 | 5°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 101° E | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 9 | 12 | 70° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 3 | 225° SO | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 6 | 9 | 81° E | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 342° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 360° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 184° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 337° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 11 | 9° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 12 | 338° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 6 | 11 | 21° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 21° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 6 | 10 | 21° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 360° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 7 | 360° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 5 | 17° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 5 | 17° NNE | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 335° NNO | aucun | couvert | 0.2 | 7°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 53° NE | 12h-20h | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 19 | 25 | 23° NNE | 08h-20h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 12 | 16 | 43° NE | 16h-20h | couvert | 0.0 | 5°C |
| Plage d'Hermance | 11 | 17 | 46° NE | 15h-20h | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 310° NO | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 8 | 9 | 15° NNE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 8 | 6° N | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 12 | 346° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 10° N | 11h-20h | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 10° N | aucun | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 12 | 26 | 18° NNE | 12h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 23° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 16 | 23° NNE | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 11° N | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 18° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 7 | 13 | 355° N | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 7 | 13 | 355° N | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 2° N | aucun | couvert | 0.0 | 3°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 18° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 8 | 18° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 4 | 8 | 18° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 8 | 18° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 3 | 344° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 360° N | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 352° N | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 4 | 34° NE | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 6° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 357° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 10 | 22 | 20° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 6 | 12 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 13° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 4 | 8 | 11° N | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 4 | 8 | 11° N | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 342° NNO | aucun | couvert | 0.0 | 3°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 37° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 6 | 9 | 37° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 6 | 9 | 37° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 6 | 9 | 37° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 308° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 8 | 6° N | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 315° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 3 | 209° SSO | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 8° N | 10h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 359° N | 12h-16h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 12 | 28 | 17° NNE | 08h-20h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 10° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 17 | 10° N | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 13 | 348° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 359° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 4 | 10 | 1° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 4 | 10 | 1° N | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 338° NNO | aucun | soleil-couvert | 0.0 | 1°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 320° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 3 | 4 | 320° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 3 | 4 | 320° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 3 | 4 | 320° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 3 | 146° SE | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 299° ONO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 14 | 335° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 10° N | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 5° N | aucun | couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 3 | 11 | 326° NO | aucun | couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 6 | 18 | 29° NNE | aucun | couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 8 | 81° E | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 2 | 8 | 81° E | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 61° ENE | aucun | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 69° ENE | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 6 | 126° SE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 2 | 6 | 126° SE | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 6 | 150° SSE | aucun | couvert | 0.0 | 1°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 18° NNE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 8 | 29° NNE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 5 | 8 | 18° NNE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 5 | 8 | 18° NNE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 312° NO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 17° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 126° SE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 122° ESE | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 185° S | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 188° S | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 4 | 9 | 238° OSO | aucun | couvert | 0.6 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 156° SSE | aucun | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 11 | 156° SSE | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 201° SSO | aucun | soleil | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 153° SSE | aucun | soleil | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 117° ESE | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 6 | 117° ESE | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 196° SSO | aucun | soleil | 0.0 | 4°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 10 | 36° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 5 | 9 | 31° NNE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 5 | 10 | 36° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 5 | 10 | 36° NE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 319° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 17° NNE | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 174° S | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 171° S | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 5° N | aucun | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 332° NNO | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 8 | 18 | 24° NNE | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 46° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 3 | 9 | 46° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 39° NE | aucun | soleil | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 36° NE | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 1 | 4 | 291° ONO | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 1 | 4 | 291° ONO | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 328° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 22° NNE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 8 | 11 | 29° NNE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 10 | 15 | 22° NNE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 10 | 15 | 22° NNE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 336° NNO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 241° OSO | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 5 | 176° S | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 174° S | aucun | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 360° N | 11h-15h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 352° N | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 11 | 25 | 27° NNE | 08h-16h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 40° NE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 5 | 13 | 40° NE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 360° N | aucun | soleil | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 22° NNE | aucun | soleil | 0.0 | 3°C |
| Saint-Romain-des-Iles | 6 | 12 | 346° NNO | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 6 | 12 | 346° NNO | aucun | soleil | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 340° NNO | aucun | soleil | 0.0 | 3°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 12 | 35° NE | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 5 | 10 | 38° NE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 6 | 12 | 35° NE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 6 | 12 | 35° NE | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 312° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 11° N | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 180° S | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 9° N | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 8° N | aucun | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 4 | 11 | 335° NNO | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 8 | 20 | 23° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 58° ENE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 3 | 9 | 58° ENE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 51° NE | aucun | soleil | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 46° NE | aucun | soleil | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 6 | 76° ENE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 6 | 76° ENE | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 23° NNE | aucun | soleil | 0.0 | 2°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 330° NNO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 6 | 51° NE | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 3 | 5 | 330° NNO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 3 | 5 | 330° NNO | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 87° E | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 15° NNE | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 168° SSE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 153° SSE | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 7 | 8° N | aucun | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 2 | 6 | 332° NNO | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 3 | 9 | 5° N | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 6 | 23° NNE | aucun | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 1 | 6 | 23° NNE | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 80° E | aucun | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 1 | 5 | 29° NNE | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 5 | 121° ESE | aucun | soleil | 0.0 | 7°C |
| Nord du Pont d'Arciat | 2 | 5 | 121° ESE | aucun | soleil | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 156° SSE | aucun | soleil | 0.0 | 5°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 283° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 5 | 237° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 5 | 283° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 5 | 283° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 256° OSO | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 184° S | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 11 | 358° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 11 | 351° N | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 333° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 8 | 18 | 19° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 37° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 3 | 8 | 37° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 56° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 32° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 1 | 4 | 85° E | aucun | soleil-couvert | 0.1 | 7°C |
| Nord du Pont d'Arciat | 1 | 4 | 85° E | aucun | soleil-couvert | 0.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 335° NNO | aucun | soleil-couvert | 0.0 | 6°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 14 | 210° SSO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 10 | 18 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 8 | 14 | 210° SSO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 8 | 14 | 210° SSO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 1 | 6 | 97° E | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 163° SSE | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 23 | 347° NNO | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 24 | 346° NNO | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 9° N | 09h-13h | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 24 | 8° N | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 11 | 25 | 18° NNE | 09h-13h | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 354° N | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 4 | 11 | 354° N | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 4° N | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 349° N | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 4 | 10 | 298° ONO | aucun | couvert | 0.6 |  |
| Nord du Pont d'Arciat | 4 | 10 | 298° ONO | aucun | couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 326° NO | aucun | soleil-couvert | 0.0 |  |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 04/12/2026 15:01 (Europe/Paris)
- Fichiers générés le : 2026-12-04T15:02:44+01:00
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

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 10 | 83° E | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 9 | 10 | 48° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 6 | 7 | 55° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 7 | 9 | 82° E | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 340° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 26° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 18° NNE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 8 | 347° NNO | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 9 | 14° NNE | aucun | soleil | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 7 | 339° NNO | aucun | soleil | 0.0 | 9°C |
| Cruas - Nuclear Spot | 6 | 11 | 20° NNE | aucun | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 8 | 14° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 5 | 8 | 22° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 360° N | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 39° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 4 | 347° NNO | aucun | couvert | 0.1 | 7°C |
| Nord du Pont d'Arciat | 3 | 5 | 13° NNE | aucun | couvert | 0.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 51° NE | aucun | couvert | 0.0 | 5°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 10 | 57° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 9 | 14 | 34° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 6 | 7 | 83° E | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 8 | 10 | 62° ENE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 343° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 36° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 5 | 13° NNE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 10 | 345° NNO | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 24 | 2° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 338° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 14 | 29 | 18° NNE | 09h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 30° NNE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 10 | 17 | 29° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 360° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 20° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 8 | 12 | 29° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 8 | 12 | 25° NNE | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 2° N | aucun | couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 49° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 15 | 16 | 35° NE | 15h-20h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 12 | 46° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 9 | 13 | 49° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 5 | 343° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 2° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 35° NE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 338° NNO | aucun | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 4° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 11 | 18 | 1° N | 14h-19h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 15 | 29 | 23° NNE | 08h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 19 | 27° NNE | 11h-14h | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 12 | 20 | 31° NNE | 11h-14h | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 9° N | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 9° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 8 | 13 | 43° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 8 | 12 | 34° NE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 9 | 343° NNO | aucun | couvert | 0.0 | 2°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 26 | 63° ENE | 08h-18h | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 18 | 26 | 36° NE | 08h-14h | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 10 | 14 | 56° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 13 | 20 | 59° ENE | 08h-12h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 360° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 191° S | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 6 | 338° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 17 | 357° N | aucun | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 8 | 12 | 333° NNO | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 10 | 19 | 23° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 12 | 22° NNE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 7 | 12 | 22° NNE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 10° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 10 | 10° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 5 | 8 | 9° N | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 5 | 8 | 9° N | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 358° N | aucun | soleil-couvert | 0.0 | 2°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 212° SSO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 5 | 225° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 2 | 2 | 230° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 3 | 4 | 110° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 352° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 162° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 16 | 41° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 210° SSO | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 20 | 358° N | 10h-14h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 343° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 9 | 19 | 18° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 7 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 22° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 22° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 4 | 317° NO | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 4 | 317° NO | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 337° NNO | aucun | couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 250° OSO | aucun | couvert | 0.1 | 5°C |
| Plage d'Excenevex | 7 | 12 | 250° OSO | aucun | couvert | 0.1 | 5°C |
| Plage du Vengeron | 7 | 12 | 250° OSO | aucun | couvert | 0.1 | 5°C |
| Plage d'Hermance | 7 | 12 | 250° OSO | aucun | couvert | 0.1 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 165° SSE | aucun | couvert | 0.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 108° ESE | aucun | couvert | 0.1 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 331° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 21° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 11° N | 12h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 10° N | 14h-18h | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 14 | 32 | 15° NNE | 13h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 21° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 8 | 17 | 21° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 13 | 21° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 15° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 4 | 10 | 335° NNO | aucun | soleil-couvert | 0.1 | 3°C |
| Nord du Pont d'Arciat | 4 | 10 | 335° NNO | aucun | soleil-couvert | 0.1 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 344° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 37° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 7 | 12 | 37° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 7 | 12 | 37° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 7 | 12 | 37° NE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 317° NO | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 330° NNO | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 15 | 327° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 16 | 358° N | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 26 | 15° NNE | 10h-15h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 13° NNE | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 13 | 29 | 15° NNE | 08h-18h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 22° NNE | aucun | couvert | 0.1 | 8°C |
| Nord du Pont de Chavanay | 6 | 13 | 22° NNE | aucun | couvert | 0.1 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 65° ENE | aucun | couvert | 0.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 15° NNE | aucun | couvert | 0.1 | 7°C |
| Saint-Romain-des-Iles | 3 | 6 | 177° S | aucun | couvert | 0.7 | 7°C |
| Nord du Pont d'Arciat | 3 | 6 | 177° S | aucun | couvert | 0.7 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 357° N | aucun | couvert | 0.2 | 7°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 205° SSO | aucun | pluie | 4.4 | 8°C |
| Plage d'Excenevex | 10 | 17 | 218° SO | aucun | pluie | 2.1 | 8°C |
| Plage du Vengeron | 9 | 13 | 205° SSO | aucun | pluie | 4.4 | 8°C |
| Plage d'Hermance | 9 | 13 | 205° SSO | aucun | pluie | 4.4 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 315° NO | aucun | pluie | 2.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 184° S | aucun | pluie | 4.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 17 | 325° NO | aucun | pluie | 1.9 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 17 | 356° N | aucun | pluie | 1.8 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 351° N | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 5 | 10 | 6° N | aucun | pluie | 1.2 | 10°C |
| Cruas - Nuclear Spot | 6 | 14 | 357° N | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 14° NNE | aucun | pluie | 1.2 | 10°C |
| Nord du Pont de Chavanay | 3 | 8 | 14° NNE | aucun | pluie | 1.2 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 346° NNO | aucun | pluie | 1.8 | 10°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 356° N | aucun | pluie | 2.4 | 10°C |
| Saint-Romain-des-Iles | 7 | 13 | 285° ONO | aucun | pluie | 1.3 | 9°C |
| Nord du Pont d'Arciat | 7 | 13 | 285° ONO | aucun | pluie | 1.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 7 | 312° NO | aucun | pluie | 1.8 | 9°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 207° SSO | aucun | pluie | 2.6 | 8°C |
| Plage d'Excenevex | 9 | 15 | 213° SSO | aucun | pluie | 1.3 | 8°C |
| Plage du Vengeron | 7 | 12 | 207° SSO | aucun | pluie | 2.6 | 8°C |
| Plage d'Hermance | 7 | 12 | 207° SSO | aucun | pluie | 2.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 281° O | aucun | pluie | 1.3 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 326° NO | aucun | pluie | 3.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 22 | 345° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 22 | 339° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 360° N | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 9 | 16 | 359° N | aucun | pluie | 1.2 | 9°C |
| Cruas - Nuclear Spot | 9 | 20 | 4° N | aucun | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 358° N | aucun | pluie | 4.8 | 8°C |
| Nord du Pont de Chavanay | 5 | 12 | 358° N | aucun | pluie | 4.8 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 352° N | aucun | pluie | 3.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 352° N | aucun | pluie | 3.6 | 8°C |
| Saint-Romain-des-Iles | 4 | 13 | 344° NNO | aucun | pluie | 2.4 | 7°C |
| Nord du Pont d'Arciat | 4 | 13 | 344° NNO | aucun | pluie | 2.4 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 12 | 355° N | aucun | pluie | 1.8 | 8°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 37° NE | 08h-17h | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 11 | 17 | 25° NNE | 10h-15h | soleil | 0.0 | 4°C |
| Plage du Vengeron | 12 | 18 | 37° NE | 08h-17h | soleil | 0.0 | 4°C |
| Plage d'Hermance | 12 | 18 | 37° NE | 08h-17h | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 326° NO | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 27° NNE | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 14 | 358° N | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 14 | 339° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 7° N | 08h-12h | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 357° N | aucun | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 11 | 26 | 15° NNE | 08h-13h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 2° N | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 5 | 13 | 2° N | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 321° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 347° NNO | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 5 | 11 | 349° N | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 5 | 11 | 349° N | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 12 | 343° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 10 | 29° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 5 | 11 | 47° NE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 5 | 10 | 29° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 5 | 10 | 29° NNE | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 38° NE | aucun | soleil | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 23° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 13 | 160° SSE | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 12 | 160° SSE | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 1 | 6 | 149° SSE | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 2 | 6 | 111° ESE | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 2 | 5 | 308° NO | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 134° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 10 | 134° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 256° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 133° SE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 8 | 213° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 8 | 213° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 140° SE | aucun | soleil | 0.0 | 7°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 242° OSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 6 | 8 | 205° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 9 | 12 | 242° OSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 9 | 12 | 242° OSO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 203° SSO | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 261° O | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 181° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 186° S | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 184° S | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 197° SSO | 13h-20h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 6 | 14 | 199° SSO | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 28 | 182° S | 16h-20h | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 12 | 28 | 182° S | 16h-20h | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 30 | 175° S | 13h-20h | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 13 | 29 | 180° S | 15h-20h | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 9 | 16 | 179° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 9 | 16 | 179° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 28 | 186° S | 16h-20h | couvert | 0.0 | 10°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 242° OSO | 09h-14h | pluie | 1.6 | 10°C |
| Plage d'Excenevex | 7 | 8 | 242° OSO | aucun | pluie | 5.1 | 10°C |
| Plage du Vengeron | 11 | 14 | 242° OSO | 09h-14h | pluie | 1.6 | 10°C |
| Plage d'Hermance | 11 | 14 | 242° OSO | 09h-14h | pluie | 1.6 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 12 | 156° SSE | aucun | pluie | 3.2 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 240° OSO | aucun | pluie | 5.6 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 19 | 176° S | aucun | couvert | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 170° S | aucun | couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 22 | 197° SSO | aucun | couvert | 0.0 | 13°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 197° SSO | 08h-16h | couvert | 0.0 | 13°C |
| Cruas - Nuclear Spot | 5 | 13 | 227° SO | aucun | couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 30 | 178° S | 08h-16h | couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 12 | 30 | 178° S | 08h-16h | couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 34 | 173° S | 08h-20h | couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 13 | 32 | 173° S | 08h-17h | couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 11 | 21 | 182° S | 08h-11h | pluie | 1.2 | 10°C |
| Nord du Pont d'Arciat | 11 | 21 | 182° S | 08h-11h | pluie | 1.2 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 27 | 189° S | 08h-19h | couvert | 0.6 | 12°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 13 | 190° S | aucun | pluie | 14.6 | 9°C |
| Plage d'Excenevex | 6 | 17 | 191° S | aucun | pluie | 13.7 | 9°C |
| Plage du Vengeron | 6 | 13 | 190° S | aucun | pluie | 14.6 | 9°C |
| Plage d'Hermance | 6 | 13 | 190° S | aucun | pluie | 14.6 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 19 | 140° SE | aucun | pluie | 13.3 | 7°C |
| Lac du Bourget - Cap des Séselets | 1 | 12 | 103° ESE | aucun | orage | 31.7 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 174° S | aucun | pluie | 3.1 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 22 | 174° S | aucun | pluie | 2.5 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 194° SSO | 08h-11h | couvert | 0.4 | 12°C |
| La Roche-de-Glun - Base Nautique | 14 | 30 | 200° SSO | 08h-14h | couvert | 0.2 | 13°C |
| Cruas - Nuclear Spot | 9 | 20 | 183° S | aucun | pluie | 1.8 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 183° S | 08h-14h | couvert | 0.7 | 13°C |
| Nord du Pont de Chavanay | 12 | 29 | 183° S | 08h-14h | couvert | 0.7 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 34 | 179° S | 08h-16h | couvert | 0.3 | 13°C |
| Saint-Cyr-sur-le-Rhône | 15 | 34 | 174° S | 08h-14h | couvert | 0.7 | 12°C |
| Saint-Romain-des-Iles | 9 | 17 | 180° S | aucun | pluie | 1.2 | 12°C |
| Nord du Pont d'Arciat | 9 | 17 | 180° S | aucun | pluie | 1.2 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 29 | 188° S | 08h-16h | couvert | 0.6 | 13°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 16 | 209° SSO | 08h-11h | pluie | 1.6 | 8°C |
| Plage d'Excenevex | 14 | 19 | 222° SO | 08h-13h | pluie | 1.8 | 8°C |
| Plage du Vengeron | 11 | 16 | 209° SSO | 08h-11h | pluie | 1.6 | 8°C |
| Plage d'Hermance | 11 | 16 | 209° SSO | 08h-11h | pluie | 1.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 14 | 146° SE | aucun | pluie | 1.8 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 201° SSO | aucun | soleil-couvert | 0.6 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 69° ENE | aucun | soleil-couvert | 0.6 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 63° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 156° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 155° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 2 | 7 | 234° SO | aucun | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 154° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 4 | 11 | 154° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 183° S | aucun | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 157° SSE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 5 | 10 | 176° S | aucun | couvert | 0.6 | 10°C |
| Nord du Pont d'Arciat | 5 | 10 | 176° S | aucun | couvert | 0.6 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 180° S | aucun | soleil-couvert | 0.0 | 10°C |

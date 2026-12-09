# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 09/12/2026 03:48 (Europe/Paris)
- Fichiers générés le : 2026-12-09T03:52:32+01:00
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

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 233° SO | aucun | pluie | 1.2 | 3°C |
| Plage d'Excenevex | 4 | 8 | 221° SO | aucun | pluie | 2.1 | 3°C |
| Plage du Vengeron | 5 | 6 | 268° O | aucun | pluie | 1.5 | 3°C |
| Plage d'Hermance | 6 | 8 | 227° SO | aucun | pluie | 1.4 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 6° N | aucun | couvert | 0.8 | 4°C |
| Lac du Bourget - Cap des Séselets | 9 | 11 | 17° NNE | aucun | soleil-couvert | 0.5 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 354° N | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 25 | 332° NNO | 11h-18h | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 26 | 5° N | 08h-16h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 326° NO | aucun | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 18 | 37 | 15° NNE | 08h-17h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 18° NNE | aucun | couvert | 0.2 | 4°C |
| Nord du Pont de Chavanay | 7 | 12 | 26° NNE | aucun | couvert | 0.3 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 326° NO | aucun | pluie | 1.1 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 18° NNE | aucun | pluie | 1.1 | 3°C |
| Saint-Romain-des-Iles | 4 | 6 | 199° SSO | aucun | couvert | 0.4 | 1°C |
| Nord du Pont d'Arciat | 5 | 8 | 208° SSO | aucun | couvert | 0.6 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 221° SO | aucun | pluie | 1.6 | 3°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 200° SSO | 08h-20h | pluie | 4.8 | 8°C |
| Plage d'Excenevex | 16 | 21 | 195° SSO | 13h-20h | pluie | 2.9 | 9°C |
| Plage du Vengeron | 13 | 19 | 192° SSO | 16h-20h | pluie | 4.0 | 9°C |
| Plage d'Hermance | 14 | 21 | 179° S | 17h-20h | pluie | 3.8 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 134° SE | aucun | pluie | 7.6 | 8°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 161° SSE | aucun | orage | 9.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 356° N | aucun | pluie | 3.7 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 327° NNO | aucun | pluie | 1.9 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 16 | 4° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 325° NO | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 11 | 22 | 21° NNE | 11h-15h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 4 | 187° S | aucun | pluie | 0.8 | 8°C |
| Nord du Pont de Chavanay | 2 | 4 | 189° S | aucun | pluie | 0.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 123° ESE | aucun | pluie | 1.2 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 9 | 240° OSO | aucun | pluie | 1.4 | 8°C |
| Saint-Romain-des-Iles | 7 | 10 | 164° SSE | aucun | pluie | 3.5 | 8°C |
| Nord du Pont d'Arciat | 8 | 13 | 204° SSO | aucun | pluie | 2.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 200° SSO | aucun | pluie | 4.5 | 5°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 205° SSO | aucun | couvert | 0.2 | 9°C |
| Plage d'Excenevex | 10 | 12 | 221° SO | aucun | couvert | 0.5 | 9°C |
| Plage du Vengeron | 7 | 9 | 204° SSO | aucun | couvert | 0.6 | 10°C |
| Plage d'Hermance | 7 | 11 | 196° SSO | aucun | pluie | 1.1 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 20° NNE | aucun | couvert | 0.4 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 27° NNE | aucun | couvert | 0.3 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 9° N | 08h-20h | couvert | 0.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 3° N | 08h-17h | couvert | 0.6 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 24 | 12° NNE | 08h-20h | soleil-couvert | 0.2 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 21 | 8° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 29 | 15° NNE | 09h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 14 | 360° N | aucun | soleil-couvert | 0.5 | 8°C |
| Nord du Pont de Chavanay | 9 | 14 | 360° N | aucun | soleil-couvert | 0.5 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 358° N | aucun | couvert | 0.9 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 358° N | aucun | couvert | 0.9 | 7°C |
| Saint-Romain-des-Iles | 9 | 15 | 319° NO | aucun | couvert | 0.7 | 8°C |
| Nord du Pont d'Arciat | 9 | 15 | 319° NO | aucun | couvert | 0.7 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 3 | 110° ESE | aucun | pluie | 1.0 | 6°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 37° NE | 11h-17h | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 14 | 18 | 29° NNE | 11h-18h | soleil | 0.0 | 6°C |
| Plage du Vengeron | 13 | 17 | 38° NE | 12h-17h | soleil | 0.0 | 7°C |
| Plage d'Hermance | 12 | 17 | 42° NE | 12h-16h | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 295° ONO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 2° N | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 21 | 20° NNE | aucun | couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 354° N | 11h-17h | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 345° NNO | 08h-20h | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 18 | 335° NNO | 16h-20h | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 15 | 29 | 4° N | 08h-20h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 36° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 10 | 17 | 36° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 353° N | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 353° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 6 | 10 | 39° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 6 | 10 | 39° NE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 351° N | aucun | couvert | 0.0 | 2°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 234° SO | aucun | pluie | 0.9 | 5°C |
| Plage d'Excenevex | 10 | 14 | 244° OSO | aucun | pluie | 0.9 | 5°C |
| Plage du Vengeron | 6 | 8 | 231° SO | aucun | pluie | 0.9 | 5°C |
| Plage d'Hermance | 8 | 12 | 235° SO | aucun | pluie | 0.9 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 137° SE | aucun | pluie | 0.7 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 24° NNE | aucun | pluie | 0.9 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 36° NE | aucun | pluie | 0.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 13 | 335° NNO | aucun | soleil-couvert | 0.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 18 | 356° N | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 5 | 13 | 337° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 9 | 22 | 13° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 56° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 2 | 7 | 56° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 113° ESE | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 71° ENE | aucun | couvert | 0.1 | 5°C |
| Saint-Romain-des-Iles | 4 | 7 | 163° SSE | aucun | couvert | 0.4 | 4°C |
| Nord du Pont d'Arciat | 4 | 7 | 163° SSE | aucun | couvert | 0.4 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 7 | 120° ESE | aucun | couvert | 0.7 | 3°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 12 | 235° SO | aucun | pluie | 3.7 | 10°C |
| Plage d'Excenevex | 6 | 12 | 235° SO | aucun | pluie | 3.7 | 10°C |
| Plage du Vengeron | 6 | 12 | 235° SO | aucun | pluie | 3.7 | 10°C |
| Plage d'Hermance | 6 | 12 | 235° SO | aucun | pluie | 3.7 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 10 | 126° SE | aucun | pluie | 1.2 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 112° ESE | aucun | couvert | 0.9 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 11 | 327° NNO | aucun | pluie | 0.9 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 10° N | aucun | couvert | 0.3 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 30 | 4° N | 12h-18h | couvert | 0.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 2° N | 13h-16h | couvert | 0.4 | 8°C |
| Cruas - Nuclear Spot | 11 | 28 | 9° N | 14h-18h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 16 | 1° N | aucun | pluie | 3.3 | 8°C |
| Nord du Pont de Chavanay | 5 | 16 | 1° N | aucun | pluie | 3.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 353° N | aucun | pluie | 4.8 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 360° N | aucun | pluie | 4.2 | 7°C |
| Saint-Romain-des-Iles | 2 | 5 | 282° ONO | aucun | pluie | 4.0 | 8°C |
| Nord du Pont d'Arciat | 2 | 5 | 282° ONO | aucun | pluie | 4.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 14° NNE | aucun | pluie | 7.2 | 6°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Plage d'Excenevex | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Plage du Vengeron | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Plage d'Hermance | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 135° SE | aucun | pluie | 4.5 | 11°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 101° E | aucun | pluie | 1.2 | 12°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 14 | 331° NNO | aucun | couvert | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 349° N | aucun | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 26 | 11° N | 10h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 1° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 30 | 10° N | 08h-19h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 19° NNE | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 6 | 14 | 19° NNE | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 41° NE | aucun | couvert | 0.6 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 17° NNE | aucun | couvert | 0.6 | 9°C |
| Saint-Romain-des-Iles | 3 | 6 | 326° NO | aucun | couvert | 0.6 | 9°C |
| Nord du Pont d'Arciat | 3 | 6 | 326° NO | aucun | couvert | 0.6 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 11 | 355° N | aucun | couvert | 0.6 | 9°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 209° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 2 | 5 | 219° SO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 9 | 209° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 9 | 209° SSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 127° SE | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 27° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 170° S | aucun | couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 192° SSO | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 172° S | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 153° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 3 | 9 | 180° S | aucun | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 158° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 9 | 158° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 163° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 159° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 9 | 181° S | aucun | couvert | 0.1 | 7°C |
| Nord du Pont d'Arciat | 4 | 9 | 181° S | aucun | couvert | 0.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 7 | 116° ESE | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 14 | 205° SSO | aucun | pluie | 9.4 | 5°C |
| Plage d'Excenevex | 9 | 13 | 236° SO | aucun | pluie | 7.4 | 6°C |
| Plage du Vengeron | 8 | 14 | 205° SSO | aucun | pluie | 9.4 | 5°C |
| Plage d'Hermance | 8 | 14 | 205° SSO | aucun | pluie | 9.4 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 162° SSE | aucun | pluie | 6.6 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 213° SSO | aucun | pluie | 7.9 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 360° N | aucun | pluie | 12.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 351° N | aucun | pluie | 10.6 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 21 | 3° N | aucun | soleil-couvert | 0.6 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 356° N | aucun | pluie | 1.2 | 8°C |
| Cruas - Nuclear Spot | 9 | 24 | 358° N | aucun | pluie | 3.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 18 | 337° NNO | aucun | pluie | 1.8 | 8°C |
| Nord du Pont de Chavanay | 7 | 18 | 337° NNO | aucun | pluie | 1.8 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 323° NO | aucun | pluie | 1.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 327° NNO | aucun | pluie | 2.4 | 7°C |
| Saint-Romain-des-Iles | 10 | 19 | 310° NO | 14h-18h | soleil-couvert | 0.5 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 310° NO | 14h-18h | soleil-couvert | 0.5 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 317° NO | aucun | pluie | 1.8 | 6°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 237° OSO | 14h-20h | pluie | 7.6 | 6°C |
| Plage d'Excenevex | 12 | 20 | 234° SO | aucun | pluie | 7.2 | 6°C |
| Plage du Vengeron | 14 | 20 | 237° OSO | 14h-20h | pluie | 7.6 | 6°C |
| Plage d'Hermance | 14 | 20 | 237° OSO | 14h-20h | pluie | 7.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 24 | 135° SE | aucun | pluie | 8.3 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 19 | 190° S | aucun | pluie | 7.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 149° SSE | aucun | pluie | 4.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 142° SE | aucun | pluie | 4.5 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 26 | 176° S | 16h-20h | pluie | 1.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 31 | 188° S | 16h-20h | pluie | 1.6 | 7°C |
| Cruas - Nuclear Spot | 12 | 25 | 179° S | 17h-20h | pluie | 1.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 170° S | 17h-20h | pluie | 1.5 | 6°C |
| Nord du Pont de Chavanay | 12 | 29 | 170° S | 17h-20h | pluie | 1.5 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 34 | 172° S | 15h-20h | pluie | 2.2 | 6°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 168° SSE | 16h-20h | pluie | 1.8 | 6°C |
| Saint-Romain-des-Iles | 14 | 28 | 181° S | 14h-20h | pluie | 7.1 | 5°C |
| Nord du Pont d'Arciat | 14 | 28 | 181° S | 14h-20h | pluie | 7.1 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 33 | 188° S | 15h-20h | pluie | 3.2 | 6°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 24 | 212° SSO | 08h-20h | pluie | 10.5 | 8°C |
| Plage d'Excenevex | 22 | 29 | 219° SO | 08h-20h | pluie | 6.6 | 8°C |
| Plage du Vengeron | 16 | 24 | 212° SSO | 08h-20h | pluie | 10.5 | 8°C |
| Plage d'Hermance | 16 | 24 | 212° SSO | 08h-20h | pluie | 10.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 18 | 136° SE | aucun | pluie | 8.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 165° SSE | aucun | pluie | 9.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 21 | 151° SSE | aucun | pluie | 12.4 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 142° SE | aucun | pluie | 10.7 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 15 | 202° SSO | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 19 | 209° SSO | aucun | pluie | 1.3 | 9°C |
| Cruas - Nuclear Spot | 4 | 10 | 203° SSO | aucun | couvert | 0.7 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 21 | 165° SSE | aucun | pluie | 2.4 | 8°C |
| Nord du Pont de Chavanay | 10 | 21 | 165° SSE | aucun | pluie | 2.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 156° SSE | 16h-20h | couvert | 0.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 19 | 158° SSE | aucun | pluie | 2.5 | 8°C |
| Saint-Romain-des-Iles | 6 | 11 | 180° S | aucun | pluie | 8.5 | 8°C |
| Nord du Pont d'Arciat | 6 | 11 | 180° S | aucun | pluie | 8.5 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 24 | 208° SSO | aucun | pluie | 12.8 | 8°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 22 | 203° SSO | 08h-20h | pluie | 8.0 | 7°C |
| Plage d'Excenevex | 17 | 30 | 231° SO | 08h-20h | pluie | 4.0 | 8°C |
| Plage du Vengeron | 14 | 22 | 203° SSO | 08h-20h | pluie | 8.0 | 7°C |
| Plage d'Hermance | 14 | 22 | 203° SSO | 08h-20h | pluie | 8.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 38 | 283° ONO | aucun | pluie | 12.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 5 | 40 | 254° OSO | aucun | pluie | 6.9 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 33 | 18° NNE | aucun | pluie | 9.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 33 | 358° N | aucun | pluie | 7.3 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 48° NE | aucun | pluie | 1.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 5 | 14 | 360° N | aucun | pluie | 1.1 | 9°C |
| Cruas - Nuclear Spot | 9 | 22 | 347° NNO | aucun | pluie | 1.1 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 19 | 330° NNO | aucun | pluie | 1.5 | 9°C |
| Nord du Pont de Chavanay | 6 | 19 | 330° NNO | aucun | pluie | 1.5 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 27 | 302° ONO | aucun | pluie | 1.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 25 | 316° NO | aucun | pluie | 1.4 | 8°C |
| Saint-Romain-des-Iles | 12 | 28 | 284° ONO | 08h-13h | couvert | 0.6 | 8°C |
| Nord du Pont d'Arciat | 12 | 28 | 284° ONO | 08h-13h | couvert | 0.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 32 | 296° ONO | aucun | pluie | 1.8 | 8°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 209° SSO | aucun | pluie | 2.0 | 7°C |
| Plage d'Excenevex | 13 | 19 | 231° SO | aucun | pluie | 1.3 | 7°C |
| Plage du Vengeron | 10 | 15 | 209° SSO | aucun | pluie | 2.0 | 7°C |
| Plage d'Hermance | 10 | 15 | 209° SSO | aucun | pluie | 2.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 20 | 303° ONO | aucun | couvert | 0.6 | 3°C |
| Lac du Bourget - Cap des Séselets | 6 | 16 | 308° NO | aucun | pluie | 4.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 29 | 351° N | aucun | pluie | 9.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 28 | 349° N | aucun | pluie | 6.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 9° N | 09h-17h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 358° N | 10h-15h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 12 | 27 | 2° N | 10h-17h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 345° NNO | aucun | soleil-couvert | 0.6 | 7°C |
| Nord du Pont de Chavanay | 10 | 23 | 345° NNO | aucun | soleil-couvert | 0.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 330° NNO | aucun | couvert | 0.6 | 7°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 338° NNO | 11h-15h | couvert | 0.3 | 6°C |
| Saint-Romain-des-Iles | 12 | 19 | 308° NO | 08h-14h | couvert | 0.6 | 6°C |
| Nord du Pont d'Arciat | 12 | 19 | 308° NO | 08h-14h | couvert | 0.6 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 19 | 321° NO | aucun | couvert | 0.6 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 228° SO | 09h-20h | pluie | 2.9 | 9°C |
| Plage d'Excenevex | 16 | 20 | 225° SO | 10h-20h | pluie | 2.1 | 10°C |
| Plage du Vengeron | 13 | 18 | 228° SO | 09h-20h | pluie | 2.9 | 9°C |
| Plage d'Hermance | 13 | 18 | 228° SO | 09h-20h | pluie | 2.9 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 15 | 125° SE | aucun | pluie | 1.9 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 148° SSE | aucun | pluie | 2.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 11 | 108° ESE | aucun | pluie | 1.9 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 11 | 137° SE | aucun | pluie | 1.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 9 | 198° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 210° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 2 | 7 | 220° SO | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 147° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 6 | 14 | 147° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 157° SSE | aucun | couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 147° SSE | aucun | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 7 | 16 | 180° S | aucun | pluie | 1.2 | 9°C |
| Nord du Pont d'Arciat | 7 | 16 | 180° S | aucun | pluie | 1.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 174° S | aucun | couvert | 0.7 | 11°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 18 | 234° SO | 08h-13h | couvert | 0.0 |  |
| Plage d'Excenevex | 13 | 24 | 226° SO | 08h-13h | couvert | 0.0 |  |
| Plage du Vengeron | 10 | 18 | 234° SO | 08h-13h | couvert | 0.0 |  |
| Plage d'Hermance | 10 | 18 | 234° SO | 08h-13h | couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 136° SE | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 143° SE | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 15 | 360° N | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 15 | 358° N | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 6 | 348° NNO | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 300° ONO | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 6 | 14 | 12° NNE | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 2 | 5 | 250° OSO | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 2 | 5 | 250° OSO | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 191° S | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 223° SO | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 3 | 6 | 161° SSE | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 3 | 6 | 161° SSE | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 8 | 173° S | aucun | couvert | 0.0 |  |

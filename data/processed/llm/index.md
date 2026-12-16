# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 16/12/2026 17:09 (Europe/Paris)
- Fichiers générés le : 2026-12-16T17:13:03+01:00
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

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 212° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 4 | 233° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 0 | 225° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 7 | 213° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 341° NNO | aucun | couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 143° SE | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 32 | 200° SSO | 10h-20h | soleil-couvert | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 183° S | 17h-20h | couvert | 0.0 | 14°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 26 | 197° SSO | 10h-20h | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 10 | 23 | 177° S | aucun | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 10 | 18 | 198° SSO | aucun | couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 26 | 169° S | 11h-20h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 14 | 26 | 171° S | 12h-18h | soleil | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 38 | 175° S | 10h-20h | soleil | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 15 | 33 | 198° SSO | 11h-20h | soleil | 0.0 | 12°C |
| Saint-Romain-des-Iles | 8 | 13 | 193° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 9 | 12 | 209° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 26 | 192° SSO | 13h-20h | soleil | 0.0 | 11°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 98° E | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 10 | 105° ESE | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 14° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 8 | 10 | 77° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 186° S | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 141° SE | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 40 | 196° SSO | 08h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 203° SSO | 10h-16h | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 24 | 208° SSO | 10h-17h | couvert | 0.5 | 13°C |
| La Roche-de-Glun - Base Nautique | 13 | 32 | 177° S | 13h-17h | couvert | 0.1 | 14°C |
| Cruas - Nuclear Spot | 9 | 20 | 193° SSO | aucun | pluie | 1.1 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 185° S | 09h-20h | soleil-couvert | 0.0 | 13°C |
| Nord du Pont de Chavanay | 17 | 29 | 188° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 29 | 179° S | 11h-16h | soleil-couvert | 0.0 | 13°C |
| Saint-Cyr-sur-le-Rhône | 16 | 35 | 190° S | 10h-20h | soleil-couvert | 0.0 | 13°C |
| Saint-Romain-des-Iles | 12 | 19 | 195° SSO | aucun | soleil-couvert | 0.0 | 13°C |
| Nord du Pont d'Arciat | 9 | 14 | 202° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 16 | 186° S | aucun | soleil-couvert | 0.0 | 11°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 198° SSO | aucun | pluie | 1.1 | 8°C |
| Plage d'Excenevex | 8 | 10 | 204° SSO | aucun | pluie | 1.1 | 8°C |
| Plage du Vengeron | 9 | 12 | 205° SSO | aucun | pluie | 0.9 | 8°C |
| Plage d'Hermance | 6 | 8 | 184° S | aucun | pluie | 0.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 26° NNE | aucun | couvert | 0.6 | 10°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 30° NNE | aucun | couvert | 0.1 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 22 | 43 | 172° S | 08h-20h | pluie | 3.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 20 | 176° S | aucun | pluie | 1.3 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 26 | 206° SSO | 11h-19h | pluie | 6.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 16 | 29 | 200° SSO | 13h-20h | orage | 6.1 | 11°C |
| Cruas - Nuclear Spot | 11 | 21 | 181° S | aucun | pluie | 11.6 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 24 | 178° S | 08h-18h | pluie | 1.2 | 11°C |
| Nord du Pont de Chavanay | 14 | 30 | 179° S | 11h-18h | pluie | 1.2 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 34 | 192° SSO | 09h-20h | pluie | 1.5 | 11°C |
| Saint-Cyr-sur-le-Rhône | 16 | 34 | 192° SSO | 13h-20h | pluie | 1.5 | 11°C |
| Saint-Romain-des-Iles | 15 | 24 | 178° S | 08h-17h | soleil-couvert | 0.9 | 11°C |
| Nord du Pont d'Arciat | 16 | 24 | 181° S | 09h-17h | couvert | 0.9 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 19 | 31 | 189° S | 10h-20h | couvert | 0.6 | 11°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 23 | 228° SO | 08h-13h | pluie | 2.8 | 8°C |
| Plage d'Excenevex | 15 | 19 | 244° OSO | 08h-12h | pluie | 1.7 | 8°C |
| Plage du Vengeron | 12 | 16 | 224° SO | aucun | pluie | 6.5 | 9°C |
| Plage d'Hermance | 14 | 21 | 224° SO | aucun | pluie | 6.8 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 13 | 150° SSE | aucun | pluie | 2.1 | 10°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 204° SSO | aucun | orage | 8.1 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 25 | 49 | 163° SSE | 08h-20h | pluie | 2.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 141° SE | 11h-15h | couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 33 | 193° SSO | 08h-20h | orage | 8.7 | 10°C |
| La Roche-de-Glun - Base Nautique | 19 | 32 | 193° SSO | 08h-20h | pluie | 4.1 | 10°C |
| Cruas - Nuclear Spot | 16 | 29 | 170° S | 16h-20h | orage | 5.5 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 29 | 176° S | 08h-20h | orage | 10.2 | 11°C |
| Nord du Pont de Chavanay | 16 | 29 | 176° S | 08h-20h | orage | 10.2 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 36 | 189° S | 08h-20h | orage | 8.5 | 10°C |
| Saint-Cyr-sur-le-Rhône | 19 | 36 | 189° S | 08h-20h | orage | 8.5 | 10°C |
| Saint-Romain-des-Iles | 22 | 34 | 184° S | 08h-19h | pluie | 3.0 | 11°C |
| Nord du Pont d'Arciat | 22 | 34 | 184° S | 08h-19h | pluie | 3.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 32 | 193° SSO | 08h-18h | pluie | 6.2 | 10°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 198° SSO | aucun | pluie | 4.5 | 7°C |
| Plage d'Excenevex | 5 | 11 | 7° N | aucun | pluie | 4.5 | 7°C |
| Plage du Vengeron | 7 | 8 | 220° SO | aucun | pluie | 4.2 | 8°C |
| Plage d'Hermance | 3 | 5 | 344° NNO | aucun | pluie | 3.7 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 17 | 130° SE | aucun | orage | 5.6 | 10°C |
| Lac du Bourget - Cap des Séselets | 10 | 12 | 143° SE | aucun | pluie | 2.7 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 34 | 181° S | 08h-20h | pluie | 5.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 13 | 168° SSE | aucun | pluie | 4.5 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 21 | 190° S | 11h-17h | soleil-couvert | 0.4 | 12°C |
| La Roche-de-Glun - Base Nautique | 14 | 24 | 186° S | 11h-18h | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 9 | 15 | 163° SSE | aucun | orage | 9.9 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 24 | 170° S | 13h-17h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 14 | 24 | 170° S | 13h-17h | soleil-couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 27 | 186° S | 12h-18h | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 14 | 27 | 186° S | 12h-18h | soleil-couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 13 | 19 | 182° S | 14h-18h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont d'Arciat | 13 | 19 | 182° S | 14h-18h | soleil-couvert | 0.0 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 27 | 189° S | 12h-18h | soleil-couvert | 0.3 | 11°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 217° SO | aucun | pluie | 1.5 | 8°C |
| Plage d'Excenevex | 10 | 13 | 230° SO | aucun | pluie | 1.3 | 8°C |
| Plage du Vengeron | 10 | 13 | 216° SO | aucun | pluie | 1.4 | 8°C |
| Plage d'Hermance | 9 | 14 | 219° SO | aucun | pluie | 1.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 356° N | aucun | pluie | 2.2 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 120° ESE | aucun | pluie | 3.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 23° NNE | aucun | pluie | 10.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 5° N | aucun | pluie | 2.4 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 43° NE | aucun | pluie | 3.3 | 7°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 95° E | aucun | pluie | 4.2 | 6°C |
| Cruas - Nuclear Spot | 6 | 17 | 43° NE | aucun | couvert | 0.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 331° NNO | aucun | pluie | 5.7 | 8°C |
| Nord du Pont de Chavanay | 6 | 15 | 331° NNO | aucun | pluie | 5.7 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 314° NO | aucun | pluie | 3.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 318° NO | aucun | pluie | 4.8 | 8°C |
| Saint-Romain-des-Iles | 13 | 23 | 305° NO | 08h-14h | pluie | 3.0 | 7°C |
| Nord du Pont d'Arciat | 13 | 23 | 305° NO | 08h-14h | pluie | 3.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 17 | 307° NO | aucun | pluie | 4.5 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 16 | 238° OSO | aucun | pluie | 3.3 | 7°C |
| Plage d'Excenevex | 10 | 16 | 238° OSO | aucun | pluie | 3.3 | 7°C |
| Plage du Vengeron | 10 | 16 | 238° OSO | aucun | pluie | 3.3 | 7°C |
| Plage d'Hermance | 10 | 16 | 238° OSO | aucun | pluie | 3.3 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 12 | 136° SE | aucun | pluie | 4.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 119° ESE | aucun | pluie | 5.4 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 7° N | aucun | pluie | 3.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 19 | 358° N | aucun | pluie | 1.8 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 31 | 3° N | 11h-20h | couvert | 0.3 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 357° N | 11h-20h | couvert | 0.3 | 6°C |
| Cruas - Nuclear Spot | 13 | 34 | 4° N | 12h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 336° NNO | aucun | pluie | 2.5 | 6°C |
| Nord du Pont de Chavanay | 10 | 22 | 336° NNO | aucun | pluie | 2.5 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 22 | 338° NNO | 12h-20h | pluie | 1.1 | 6°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 333° NNO | 14h-20h | couvert | 0.7 | 6°C |
| Saint-Romain-des-Iles | 9 | 18 | 332° NNO | aucun | pluie | 1.3 | 6°C |
| Nord du Pont d'Arciat | 9 | 18 | 332° NNO | aucun | pluie | 1.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 343° NNO | 12h-16h | couvert | 0.5 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 39° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 13 | 19 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 12 | 18 | 39° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 12 | 18 | 39° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 24° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 7 | 20 | 33° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 22 | 341° NNO | aucun | couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 25 | 348° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 44 | 7° N | 08h-20h | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 16 | 35 | 3° N | 08h-20h | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 18 | 42 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 350° N | 08h-17h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 12 | 29 | 350° N | 08h-17h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 27 | 347° NNO | 09h-16h | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 12 | 28 | 346° NNO | 09h-16h | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 10 | 18 | 351° N | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 10 | 18 | 351° N | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 347° NNO | 10h-15h | soleil-couvert | 0.0 | 5°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 25° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 15 | 20 | 23° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Plage du Vengeron | 13 | 17 | 25° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Plage d'Hermance | 13 | 17 | 25° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 20 | 15° NNE | aucun | couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 19 | 33° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 27 | 357° N | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 23 | 351° N | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 38 | 1° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 16 | 34 | 4° N | 08h-20h | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 19 | 42 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 28 | 352° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 12 | 28 | 352° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 28 | 353° N | 08h-19h | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 13 | 27 | 353° N | 08h-20h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 10 | 19 | 349° N | 11h-14h | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 349° N | 11h-14h | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 27 | 354° N | 09h-18h | soleil-couvert | 0.0 | 6°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 8 | 15 | 28° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 324° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 11 | 30° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 34° NE | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 22° NNE | aucun | couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 31 | 10° N | 08h-17h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 9° N | 08h-14h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 13 | 31 | 16° NNE | 08h-17h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 5° N | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 19 | 5° N | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 354° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 356° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 5 | 13 | 322° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 13 | 322° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 15 | 344° NNO | aucun | couvert | 0.0 | 4°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 206° SSO | 12h-17h | couvert | 0.4 | 7°C |
| Plage d'Excenevex | 13 | 17 | 219° SO | 09h-20h | pluie | 0.5 | 7°C |
| Plage du Vengeron | 10 | 13 | 206° SSO | 12h-17h | couvert | 0.4 | 7°C |
| Plage d'Hermance | 10 | 13 | 206° SSO | 12h-17h | couvert | 0.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 161° SSE | aucun | pluie | 1.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 201° SSO | aucun | pluie | 1.3 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 19 | 348° NNO | aucun | couvert | 0.2 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 348° NNO | aucun | couvert | 0.1 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 22 | 360° N | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 8 | 19 | 4° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 9 | 21 | 10° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 18° NNE | aucun | pluie | 1.3 | 6°C |
| Nord du Pont de Chavanay | 3 | 7 | 18° NNE | aucun | pluie | 1.3 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 345° NNO | aucun | couvert | 0.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 7° N | aucun | pluie | 1.3 | 6°C |
| Saint-Romain-des-Iles | 4 | 9 | 287° ONO | aucun | pluie | 2.0 | 7°C |
| Nord du Pont d'Arciat | 4 | 9 | 287° ONO | aucun | pluie | 2.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 288° ONO | aucun | pluie | 1.4 | 6°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 47° NE | aucun | pluie | 2.4 | 6°C |
| Plage d'Excenevex | 8 | 12 | 24° NNE | aucun | couvert | 0.6 | 6°C |
| Plage du Vengeron | 5 | 8 | 47° NE | aucun | pluie | 2.4 | 6°C |
| Plage d'Hermance | 5 | 8 | 47° NE | aucun | pluie | 2.4 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 343° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 27° NNE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 28 | 347° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 30 | 347° NNO | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 36 | 8° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 33 | 3° N | 08h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 17 | 37 | 10° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 351° N | 08h-16h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 12 | 27 | 351° N | 08h-16h | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 23 | 350° N | 11h-15h | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 349° N | 09h-16h | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 9 | 18 | 343° NNO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 9 | 18 | 343° NNO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 350° N | aucun | soleil-couvert | 0.6 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 119° ESE | aucun | couvert | 0.7 | 6°C |
| Plage d'Excenevex | 3 | 7 | 66° ENE | aucun | couvert | 0.7 | 7°C |
| Plage du Vengeron | 4 | 6 | 119° ESE | aucun | couvert | 0.7 | 6°C |
| Plage d'Hermance | 4 | 6 | 119° ESE | aucun | couvert | 0.7 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 11 | 63° ENE | aucun | couvert | 0.1 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 50° NE | aucun | couvert | 0.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 16 | 10° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 352° N | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 16° NNE | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 25 | 5° N | 09h-20h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 15 | 33 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 358° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 8 | 18 | 358° N | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 341° NNO | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 350° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 6 | 11 | 360° N | aucun | couvert | 0.6 | 7°C |
| Nord du Pont d'Arciat | 6 | 11 | 360° N | aucun | couvert | 0.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 344° NNO | aucun | couvert | 0.0 | 7°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 49° NE | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 8 | 41° NE | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 49° NE | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 6 | 8 | 49° NE | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 277° O | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 21° NNE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 11 | 167° SSE | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 172° S | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 9° N | 08h-17h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 4° N | 08h-12h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 14 | 32 | 16° NNE | 08h-16h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 1° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 17 | 1° N | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 15 | 351° N | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 7 | 17 | 355° N | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 7 | 13 | 1° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 7 | 13 | 1° N | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 2° N | aucun | soleil-couvert | 0.0 | 10°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 27° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 6 | 49° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 6 | 27° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 6 | 27° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 55° NE | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 184° S | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 192° SSO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 14 | 182° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 190° S | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 4 | 15 | 22° NNE | aucun | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 182° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 5 | 12 | 182° S | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 164° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 168° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 8 | 163° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 8 | 163° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 10 | 133° SE | aucun | soleil | 0.0 | 7°C |

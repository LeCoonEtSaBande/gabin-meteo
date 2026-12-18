# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 18/12/2026 12:28 (Europe/Paris)
- Fichiers générés le : 2026-12-18T12:32:37+01:00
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

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 225° SO | aucun | couvert | 0.2 | 7°C |
| Plage d'Excenevex | 9 | 14 | 229° SO | aucun | couvert | 0.3 | 8°C |
| Plage du Vengeron | 9 | 12 | 219° SO | aucun | pluie | 0.9 | 7°C |
| Plage d'Hermance | 10 | 13 | 225° SO | aucun | couvert | 0.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 13 | 354° N | aucun | soleil-couvert | 0.3 | 10°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 63° ENE | aucun | couvert | 0.1 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 26 | 54 | 176° S | 08h-20h | pluie | 2.2 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 23 | 192° SSO | aucun | pluie | 0.9 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 25 | 202° SSO | 12h-15h | pluie | 1.8 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 24 | 182° S | aucun | pluie | 4.1 | 11°C |
| Cruas - Nuclear Spot | 11 | 22 | 187° S | aucun | pluie | 6.1 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 22 | 175° S | 09h-17h | couvert | 0.3 | 12°C |
| Nord du Pont de Chavanay | 11 | 20 | 187° S | 08h-11h | couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 180° S | aucun | soleil-couvert | 0.3 | 12°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 194° SSO | aucun | soleil-couvert | 0.2 | 12°C |
| Saint-Romain-des-Iles | 13 | 20 | 180° S | 12h-16h | pluie | 2.1 | 12°C |
| Nord du Pont d'Arciat | 12 | 18 | 180° S | 12h-16h | pluie | 1.7 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 23 | 184° S | 16h-20h | soleil-couvert | 0.4 | 11°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 21 | 227° SO | 08h-12h | pluie | 3.9 | 9°C |
| Plage d'Excenevex | 9 | 13 | 241° OSO | aucun | orage | 28.0 | 9°C |
| Plage du Vengeron | 12 | 15 | 176° S | aucun | orage | 21.9 | 9°C |
| Plage d'Hermance | 13 | 17 | 224° SO | aucun | orage | 22.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 17 | 165° SSE | aucun | pluie | 6.5 | 11°C |
| Lac du Bourget - Cap des Séselets | 16 | 22 | 223° SO | 08h-18h | pluie | 4.3 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 38 | 191° S | 08h-20h | pluie | 7.9 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 198° SSO | 15h-18h | pluie | 0.6 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 202° SSO | 08h-17h | couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 12 | 28 | 189° S | 08h-15h | couvert | 0.0 | 13°C |
| Cruas - Nuclear Spot | 8 | 15 | 199° SSO | aucun | orage | 8.9 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 27 | 177° S | 08h-17h | couvert | 0.4 | 12°C |
| Nord du Pont de Chavanay | 16 | 28 | 179° S | 08h-17h | pluie | 1.3 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 41 | 174° S | 08h-17h | orage | 6.3 | 12°C |
| Saint-Cyr-sur-le-Rhône | 15 | 34 | 195° SSO | 08h-16h | couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 18 | 28 | 181° S | 08h-16h | orage | 9.2 | 11°C |
| Nord du Pont d'Arciat | 20 | 29 | 185° S | 08h-17h | orage | 9.5 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 23 | 41 | 188° S | 08h-18h | orage | 7.2 | 12°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 19 | 24 | 209° SSO | 13h-20h | pluie | 1.6 | 10°C |
| Plage d'Excenevex | 17 | 28 | 203° SSO | 12h-20h | pluie | 6.1 | 9°C |
| Plage du Vengeron | 20 | 28 | 205° SSO | 12h-18h | orage | 6.9 | 10°C |
| Plage d'Hermance | 17 | 25 | 207° SSO | 13h-20h | pluie | 2.8 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 16 | 124° SE | aucun | pluie | 4.2 | 10°C |
| Lac du Bourget - Cap des Séselets | 16 | 21 | 181° S | 11h-16h | pluie | 1.8 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 36 | 169° S | 08h-17h | orage | 6.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 20 | 144° SE | aucun | pluie | 6.1 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 195° SSO | 09h-17h | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 16 | 26 | 189° S | 09h-18h | pluie | 0.9 | 10°C |
| Cruas - Nuclear Spot | 10 | 18 | 186° S | aucun | pluie | 2.8 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 24 | 171° S | 11h-16h | pluie | 0.7 | 10°C |
| Nord du Pont de Chavanay | 14 | 24 | 171° S | 11h-16h | pluie | 0.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 30 | 183° S | 08h-17h | pluie | 1.1 | 9°C |
| Saint-Cyr-sur-le-Rhône | 15 | 30 | 183° S | 09h-17h | pluie | 1.1 | 9°C |
| Saint-Romain-des-Iles | 16 | 24 | 177° S | 08h-17h | pluie | 2.9 | 10°C |
| Nord du Pont d'Arciat | 16 | 24 | 177° S | 08h-17h | pluie | 2.9 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 27 | 178° S | 08h-18h | pluie | 2.0 | 9°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 221° SO | 10h-19h | couvert | 0.6 | 8°C |
| Plage d'Excenevex | 10 | 13 | 225° SO | aucun | pluie | 0.7 | 8°C |
| Plage du Vengeron | 12 | 16 | 202° SSO | 15h-18h | couvert | 0.0 | 8°C |
| Plage d'Hermance | 10 | 15 | 226° SO | aucun | couvert | 0.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 58° ENE | aucun | pluie | 2.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 140° SE | aucun | pluie | 2.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 18° NNE | 11h-14h | couvert | 0.1 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 358° N | aucun | soleil-couvert | 0.6 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 16 | 346° NNO | aucun | soleil-couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 13 | 342° NNO | aucun | soleil-couvert | 0.2 | 8°C |
| Cruas - Nuclear Spot | 10 | 21 | 10° N | 12h-15h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 345° NNO | aucun | pluie | 1.7 | 8°C |
| Nord du Pont de Chavanay | 8 | 15 | 345° NNO | aucun | pluie | 1.7 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 3 | 195° SSO | aucun | pluie | 1.6 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 3 | 195° SSO | aucun | pluie | 1.6 | 7°C |
| Saint-Romain-des-Iles | 6 | 8 | 191° S | aucun | pluie | 1.3 | 8°C |
| Nord du Pont d'Arciat | 6 | 8 | 191° S | aucun | pluie | 1.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 4 | 124° SE | aucun | pluie | 2.4 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 220° SO | 08h-11h | pluie | 2.6 | 5°C |
| Plage d'Excenevex | 12 | 16 | 222° SO | aucun | pluie | 4.3 | 6°C |
| Plage du Vengeron | 6 | 8 | 145° SE | aucun | pluie | 2.6 | 5°C |
| Plage d'Hermance | 8 | 13 | 191° S | aucun | pluie | 3.7 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 11 | 319° NO | aucun | pluie | 14.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 344° NNO | aucun | pluie | 8.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 29 | 360° N | 11h-20h | orage | 25.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 26 | 3° N | 12h-20h | pluie | 6.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 32 | 3° N | 13h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 356° N | 14h-20h | soleil-couvert | 0.3 | 7°C |
| Cruas - Nuclear Spot | 15 | 33 | 9° N | 13h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 20 | 341° NNO | 17h-20h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 20 | 341° NNO | 17h-20h | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 329° NNO | aucun | pluie | 4.4 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 27 | 331° NNO | 16h-20h | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 14 | 24 | 311° NO | 10h-17h | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 14 | 24 | 311° NO | 10h-17h | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 26 | 219° SO | aucun | pluie | 3.5 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 41° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 9 | 14 | 41° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 9 | 14 | 41° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 9 | 14 | 41° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 339° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 347° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 12 | 335° NNO | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 15 | 360° N | aucun | soleil-couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 9° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 6° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 17 | 37 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 9 | 21 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 17 | 354° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 353° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 6 | 12 | 333° NNO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 6 | 12 | 333° NNO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 352° N | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 18° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 7 | 18° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 7 | 18° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 7 | 18° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 309° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 351° N | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 18 | 329° NNO | aucun | soleil | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 18 | 2° N | aucun | soleil | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 10° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 8° N | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 12 | 29 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 13 | 22° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 13 | 22° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 86° E | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 13 | 8° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 7 | 189° S | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 3 | 7 | 189° S | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 125° SE | aucun | couvert | 0.0 | 5°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 19 | 26 | 24° NNE | 13h-20h | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 18 | 25 | 29° NNE | 13h-20h | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 19 | 26 | 24° NNE | 13h-20h | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 19 | 26 | 24° NNE | 13h-20h | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 18 | 11° N | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 22 | 21° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 8 | 325° NO | aucun | pluie | 1.2 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 340° NNO | aucun | pluie | 1.2 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 1° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 356° N | 08h-18h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 14 | 30 | 9° N | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 347° NNO | 08h-17h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 12 | 27 | 347° NNO | 08h-17h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 25 | 348° NNO | 10h-17h | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 345° NNO | 08h-17h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 12 | 23 | 13° NNE | 09h-20h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 12 | 23 | 13° NNE | 09h-20h | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 360° N | 12h-15h | couvert | 0.0 | 6°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 18 | 41° NE | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 11 | 17 | 30° NNE | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 11 | 18 | 41° NE | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 11 | 18 | 41° NE | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 349° N | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 7 | 18 | 35° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 5 | 201° SSO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 194° SSO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 11° N | 09h-16h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 9 | 22 | 4° N | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 10 | 26 | 30° NNE | 08h-16h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 17° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 7 | 16 | 17° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 335° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 3° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 5 | 10 | 340° NNO | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 10 | 340° NNO | aucun | soleil | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 14 | 337° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 29° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 6 | 10 | 24° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 12 | 29° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 12 | 29° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 270° O | aucun | soleil | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 220° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 160° SSE | aucun | soleil | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 169° S | aucun | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 2° N | 11h-17h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 354° N | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 11 | 25 | 23° NNE | 10h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 15 | 34° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 7 | 15 | 34° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 13 | 352° N | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 22° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 6 | 12 | 356° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 6 | 12 | 356° N | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 354° N | aucun | couvert | 0.0 | 2°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 14 | 38° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 8 | 12 | 28° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 8 | 14 | 38° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 8 | 14 | 38° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 309° NO | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 11° N | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 349° N | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 319° NO | aucun | soleil-couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 8° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 1° N | 10h-15h | soleil-couvert | 0.0 | 1°C |
| Cruas - Nuclear Spot | 13 | 30 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 8° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 17 | 8° N | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 345° NNO | aucun | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 357° N | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 6 | 11 | 352° N | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 6 | 11 | 352° N | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 344° NNO | aucun | couvert | 0.0 | 1°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 1 | 5 | 148° SSE | aucun | couvert | 0.0 | 0°C |
| Plage d'Excenevex | 4 | 7 | 319° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Plage du Vengeron | 1 | 5 | 148° SSE | aucun | couvert | 0.0 | 0°C |
| Plage d'Hermance | 1 | 5 | 148° SSE | aucun | couvert | 0.0 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 267° O | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 233° SO | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 11 | 340° NNO | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 333° NNO | aucun | soleil-couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 7° N | 10h-16h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 357° N | aucun | soleil-couvert | 0.0 | 1°C |
| Cruas - Nuclear Spot | 11 | 25 | 12° NNE | 08h-20h | soleil | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 11° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 7 | 16 | 11° N | aucun | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 350° N | aucun | couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 358° N | aucun | couvert | 0.0 | 0°C |
| Saint-Romain-des-Iles | 5 | 10 | 321° NO | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 5 | 10 | 321° NO | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 313° NO | aucun | couvert | 0.0 | 0°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 222° SO | aucun | soleil-couvert | 0.6 | 0°C |
| Plage d'Excenevex | 3 | 7 | 233° SO | aucun | soleil-couvert | 0.0 | 0°C |
| Plage du Vengeron | 5 | 9 | 222° SO | aucun | soleil-couvert | 0.6 | 0°C |
| Plage d'Hermance | 5 | 9 | 222° SO | aucun | soleil-couvert | 0.6 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 247° OSO | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 233° SO | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 16° NNE | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 5° N | aucun | soleil-couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 16° NNE | 08h-15h | couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 16° NNE | aucun | couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 12 | 29 | 20° NNE | 08h-17h | soleil-couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 29° NNE | aucun | couvert | 0.7 | 1°C |
| Nord du Pont de Chavanay | 6 | 14 | 29° NNE | aucun | couvert | 0.7 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 22° NNE | aucun | couvert | 0.7 | 1°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 21° NNE | aucun | couvert | 0.7 | 1°C |
| Saint-Romain-des-Iles | 2 | 4 | 157° SSE | aucun | pluie | 1.3 | 1°C |
| Nord du Pont d'Arciat | 2 | 4 | 157° SSE | aucun | pluie | 1.3 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 10° N | aucun | couvert | 0.7 | 2°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 218° SO | 10h-20h | pluie | 3.2 | 5°C |
| Plage d'Excenevex | 18 | 24 | 224° SO | 13h-20h | pluie | 2.5 | 6°C |
| Plage du Vengeron | 13 | 17 | 218° SO | 10h-20h | pluie | 3.2 | 5°C |
| Plage d'Hermance | 13 | 17 | 218° SO | 10h-20h | pluie | 3.2 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 11 | 133° SE | aucun | pluie | 3.9 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 258° OSO | aucun | pluie | 4.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 174° S | aucun | pluie | 2.5 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 173° S | aucun | pluie | 1.9 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 180° S | aucun | pluie | 2.4 | 2°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 187° S | 11h-17h | pluie | 1.5 | 2°C |
| Cruas - Nuclear Spot | 4 | 12 | 206° SSO | aucun | pluie | 2.4 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 23 | 170° S | 12h-15h | couvert | 0.6 | 2°C |
| Nord du Pont de Chavanay | 11 | 23 | 170° S | 12h-15h | couvert | 0.6 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 26 | 171° S | 09h-17h | pluie | 1.9 | 2°C |
| Saint-Cyr-sur-le-Rhône | 12 | 24 | 172° S | 11h-16h | pluie | 1.2 | 1°C |
| Saint-Romain-des-Iles | 9 | 16 | 186° S | aucun | pluie | 3.7 | 2°C |
| Nord du Pont d'Arciat | 9 | 16 | 186° S | aucun | pluie | 3.7 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 26 | 188° S | 10h-19h | pluie | 3.4 | 2°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 197° SSO | 08h-20h | pluie | 4.7 | 6°C |
| Plage d'Excenevex | 18 | 25 | 211° SSO | 08h-20h | pluie | 2.8 | 7°C |
| Plage du Vengeron | 14 | 20 | 197° SSO | 08h-20h | pluie | 4.7 | 6°C |
| Plage d'Hermance | 14 | 20 | 197° SSO | 08h-20h | pluie | 4.7 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 140° SE | aucun | pluie | 5.4 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 177° S | aucun | pluie | 7.2 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 355° N | aucun | pluie | 5.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 23 | 355° N | aucun | pluie | 3.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 16° NNE | aucun | pluie | 1.2 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 34° NE | aucun | soleil-couvert | 0.1 | 7°C |
| Cruas - Nuclear Spot | 9 | 22 | 3° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 12 | 337° NNO | aucun | soleil-couvert | 0.8 | 7°C |
| Nord du Pont de Chavanay | 4 | 12 | 337° NNO | aucun | soleil-couvert | 0.8 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 312° NO | aucun | pluie | 1.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 18 | 314° NO | aucun | pluie | 1.5 | 7°C |
| Saint-Romain-des-Iles | 11 | 18 | 295° ONO | 09h-13h | soleil-couvert | 0.5 | 6°C |
| Nord du Pont d'Arciat | 11 | 18 | 295° ONO | 09h-13h | soleil-couvert | 0.5 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 299° ONO | aucun | pluie | 2.6 | 7°C |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 14/12/2026 23:59 (Europe/Paris)
- Fichiers générés le : 2026-12-15T00:03:30+01:00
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

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 1° N | 12h-20h | soleil-couvert | 0.1 | 12°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 349° N | aucun | couvert | 0.2 | 11°C |
| Cruas - Nuclear Spot | 14 | 30 | 12° NNE | 09h-20h | soleil | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 11 | 355° N | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 10 | 349° N | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 342° NNO | aucun | couvert | 0.4 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 357° N | aucun | soleil-couvert | 0.5 | 10°C |
| Saint-Romain-des-Iles | 4 | 4 | 177° S | aucun | couvert | 0.1 | 10°C |
| Nord du Pont d'Arciat | 5 | 7 | 199° SSO | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 90° E | aucun | soleil-couvert | 0.2 | 7°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 194° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 208° SSO | aucun | soleil | 0.0 | 9°C |
| Plage du Vengeron | 3 | 5 | 247° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 7 | 226° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 11° N | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 3 | 5 | 163° SSE | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 10 | 205° SSO | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 4 | 166° SSE | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 16 | 9° N | aucun | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 345° NNO | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 13 | 25 | 19° NNE | 08h-13h | soleil | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 333° NNO | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 13 | 327° NNO | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 292° ONO | aucun | soleil | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 40° NE | aucun | soleil | 0.0 | 11°C |
| Saint-Romain-des-Iles | 3 | 6 | 113° ESE | aucun | soleil | 0.0 | 11°C |
| Nord du Pont d'Arciat | 4 | 6 | 186° S | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 72° ENE | aucun | soleil-couvert | 0.0 | 6°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 250° OSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 5 | 71° ENE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 7 | 9 | 177° S | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 2 | 3 | 250° OSO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 330° NNO | aucun | couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 62° ENE | aucun | soleil-couvert | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 28 | 177° S | 09h-20h | soleil-couvert | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 162° SSE | aucun | soleil-couvert | 0.0 | 13°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 204° SSO | 08h-18h | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 11 | 19 | 198° SSO | aucun | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 8 | 14 | 197° SSO | aucun | couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 24 | 163° SSE | 12h-18h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 13 | 24 | 167° SSE | 12h-18h | soleil-couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 36 | 174° S | 11h-20h | soleil | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 14 | 32 | 195° SSO | 11h-20h | soleil | 0.0 | 12°C |
| Saint-Romain-des-Iles | 9 | 13 | 185° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 9 | 13 | 185° S | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 28 | 191° S | 13h-20h | soleil | 0.0 | 11°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 69° ENE | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 9 | 113° ESE | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 5 | 7 | 30° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 8 | 46° NE | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 72° ENE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 39° NE | aucun | couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 22 | 43 | 169° S | 08h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 180° S | aucun | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 22 | 216° SO | 08h-20h | couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 15 | 26 | 207° SSO | 08h-20h | couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 9 | 15 | 188° S | aucun | pluie | 2.9 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 30 | 184° S | 08h-20h | couvert | 0.0 | 13°C |
| Nord du Pont de Chavanay | 17 | 30 | 184° S | 08h-20h | couvert | 0.0 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 35 | 191° S | 10h-20h | couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 17 | 35 | 191° S | 10h-20h | couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 12 | 17 | 177° S | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 12 | 17 | 177° S | aucun | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 19 | 198° SSO | aucun | couvert | 0.0 | 12°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 16 | 184° S | aucun | orage | 7.1 | 8°C |
| Plage d'Excenevex | 11 | 14 | 210° SSO | aucun | pluie | 8.2 | 8°C |
| Plage du Vengeron | 12 | 14 | 217° SO | aucun | orage | 7.3 | 10°C |
| Plage d'Hermance | 9 | 13 | 185° S | aucun | orage | 8.1 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 344° NNO | aucun | orage | 5.5 | 10°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 54° NE | aucun | pluie | 1.9 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 29 | 58 | 171° S | 08h-20h | orage | 7.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 28 | 185° S | 10h-14h | couvert | 0.3 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 21 | 32 | 191° S | 08h-17h | orage | 10.8 | 11°C |
| La Roche-de-Glun - Base Nautique | 18 | 33 | 192° SSO | 08h-17h | orage | 9.1 | 11°C |
| Cruas - Nuclear Spot | 17 | 31 | 170° S | 08h-15h | pluie | 5.8 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 20 | 37 | 183° S | 08h-17h | pluie | 3.2 | 13°C |
| Nord du Pont de Chavanay | 20 | 37 | 183° S | 08h-17h | pluie | 3.2 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 40 | 190° S | 08h-17h | pluie | 3.3 | 12°C |
| Saint-Cyr-sur-le-Rhône | 20 | 40 | 190° S | 08h-17h | pluie | 3.3 | 12°C |
| Saint-Romain-des-Iles | 21 | 33 | 183° S | 09h-16h | pluie | 1.8 | 12°C |
| Nord du Pont d'Arciat | 21 | 33 | 183° S | 09h-16h | pluie | 1.8 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 31 | 194° SSO | 09h-17h | pluie | 2.0 | 12°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 23 | 37 | 194° SSO | 08h-20h | pluie | 5.5 | 8°C |
| Plage d'Excenevex | 21 | 36 | 186° S | 17h-20h | pluie | 4.0 | 8°C |
| Plage du Vengeron | 15 | 27 | 198° SSO | aucun | orage | 9.2 | 9°C |
| Plage d'Hermance | 16 | 30 | 185° S | 13h-16h | pluie | 2.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 13 | 143° SE | aucun | pluie | 3.8 | 10°C |
| Lac du Bourget - Cap des Séselets | 13 | 17 | 206° SSO | 09h-14h | pluie | 2.4 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 37 | 164° SSE | 08h-20h | pluie | 1.3 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 144° SE | aucun | soleil-couvert | 0.2 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 185° S | 09h-15h | pluie | 1.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 31 | 191° S | 08h-20h | pluie | 2.1 | 9°C |
| Cruas - Nuclear Spot | 7 | 17 | 187° S | aucun | pluie | 6.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 37 | 183° S | 08h-18h | pluie | 2.3 | 8°C |
| Nord du Pont de Chavanay | 16 | 37 | 183° S | 08h-18h | pluie | 2.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 42 | 173° S | 08h-20h | pluie | 4.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 18 | 40 | 180° S | 08h-20h | pluie | 5.2 | 8°C |
| Saint-Romain-des-Iles | 15 | 28 | 185° S | 08h-20h | pluie | 3.0 | 8°C |
| Nord du Pont d'Arciat | 15 | 28 | 185° S | 08h-20h | pluie | 3.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 37 | 186° S | 08h-20h | pluie | 4.2 | 9°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 347° NNO | aucun | pluie | 5.7 | 7°C |
| Plage d'Excenevex | 4 | 7 | 347° NNO | aucun | pluie | 5.7 | 7°C |
| Plage du Vengeron | 4 | 7 | 347° NNO | aucun | pluie | 5.7 | 7°C |
| Plage d'Hermance | 4 | 7 | 347° NNO | aucun | pluie | 5.7 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 12 | 122° ESE | aucun | orage | 11.1 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 9 | 99° E | aucun | pluie | 2.7 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 10 | 155° SSE | aucun | orage | 12.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 8 | 191° S | aucun | pluie | 4.9 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 180° S | 12h-19h | pluie | 2.2 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 181° S | 12h-20h | pluie | 2.1 | 9°C |
| Cruas - Nuclear Spot | 9 | 19 | 180° S | aucun | pluie | 1.6 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 30 | 177° S | 09h-17h | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 13 | 30 | 177° S | 09h-17h | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 33 | 175° S | 08h-19h | pluie | 2.1 | 8°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 178° S | 08h-18h | pluie | 3.2 | 8°C |
| Saint-Romain-des-Iles | 14 | 25 | 178° S | 08h-11h | pluie | 1.6 | 7°C |
| Nord du Pont d'Arciat | 14 | 25 | 178° S | 08h-11h | pluie | 1.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 28 | 188° S | 08h-19h | pluie | 3.0 | 8°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 207° SSO | aucun | pluie | 2.6 | 5°C |
| Plage d'Excenevex | 10 | 16 | 226° SO | 16h-20h | pluie | 1.7 | 6°C |
| Plage du Vengeron | 10 | 15 | 207° SSO | aucun | pluie | 2.6 | 5°C |
| Plage d'Hermance | 10 | 15 | 207° SSO | aucun | pluie | 2.6 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 185° S | aucun | pluie | 1.7 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 199° SSO | aucun | pluie | 1.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 18 | 333° NNO | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 18 | 357° N | aucun | couvert | 0.3 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 13 | 31° NNE | aucun | soleil-couvert | 0.6 | 9°C |
| La Roche-de-Glun - Base Nautique | 5 | 10 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 6 | 14 | 27° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 8 | 355° N | aucun | pluie | 1.9 | 8°C |
| Nord du Pont de Chavanay | 2 | 8 | 355° N | aucun | pluie | 1.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 299° ONO | aucun | pluie | 1.3 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 312° NO | aucun | pluie | 1.9 | 8°C |
| Saint-Romain-des-Iles | 7 | 12 | 268° O | aucun | pluie | 1.2 | 7°C |
| Nord du Pont d'Arciat | 7 | 12 | 268° O | aucun | pluie | 1.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 288° ONO | aucun | pluie | 2.4 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 216° SO | aucun | pluie | 0.9 | 6°C |
| Plage d'Excenevex | 8 | 12 | 241° OSO | aucun | pluie | 0.7 | 7°C |
| Plage du Vengeron | 8 | 12 | 216° SO | aucun | pluie | 0.9 | 6°C |
| Plage d'Hermance | 8 | 12 | 216° SO | aucun | pluie | 0.9 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 129° SE | aucun | pluie | 0.6 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 299° ONO | aucun | pluie | 1.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 2° N | aucun | pluie | 0.8 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 353° N | aucun | pluie | 0.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 9 | 355° N | aucun | couvert | 0.1 | 7°C |
| La Roche-de-Glun - Base Nautique | 2 | 7 | 325° NO | aucun | couvert | 0.8 | 7°C |
| Cruas - Nuclear Spot | 4 | 11 | 360° N | aucun | pluie | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 182° S | aucun | couvert | 0.9 | 7°C |
| Nord du Pont de Chavanay | 4 | 8 | 182° S | aucun | couvert | 0.9 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 170° S | aucun | pluie | 2.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 176° S | aucun | couvert | 0.7 | 7°C |
| Saint-Romain-des-Iles | 7 | 11 | 179° S | aucun | pluie | 6.7 | 6°C |
| Nord du Pont d'Arciat | 7 | 11 | 179° S | aucun | pluie | 6.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 7 | 159° SSE | aucun | pluie | 3.3 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 15° NNE | aucun | pluie | 1.8 | 4°C |
| Plage d'Excenevex | 11 | 16 | 12° NNE | 15h-20h | couvert | 0.0 | 5°C |
| Plage du Vengeron | 8 | 12 | 15° NNE | aucun | pluie | 1.8 | 4°C |
| Plage d'Hermance | 8 | 12 | 15° NNE | aucun | pluie | 1.8 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 1° N | aucun | couvert | 0.6 | 2°C |
| Lac du Bourget - Cap des Séselets | 6 | 16 | 11° N | aucun | soleil-couvert | 0.6 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 27 | 345° NNO | aucun | pluie | 1.2 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 29 | 342° NNO | aucun | couvert | 0.6 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 38 | 4° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 16 | 33 | 0° N | 08h-20h | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 18 | 39 | 9° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 27 | 351° N | 10h-19h | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 13 | 27 | 351° N | 10h-19h | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 347° NNO | 11h-17h | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 347° NNO | 10h-18h | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 10 | 18 | 335° NNO | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 10 | 18 | 335° NNO | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 346° NNO | 12h-15h | couvert | 0.0 | 5°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 29° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 15 | 21 | 29° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 14 | 19 | 29° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 14 | 19 | 29° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 8° N | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 14° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 24° NNE | aucun | couvert | 0.7 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 354° N | aucun | couvert | 0.1 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 2° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 1° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 16 | 36 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 352° N | 12h-17h | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 10 | 24 | 352° N | 12h-17h | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 346° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 348° NNO | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 9 | 16 | 348° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 9 | 16 | 348° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 345° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 24 | 34° NE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 18 | 25 | 33° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 17 | 24 | 34° NE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 17 | 24 | 34° NE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 13° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 7 | 19 | 21° NNE | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 33° NNE | aucun | couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 360° N | aucun | couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 5° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 15 | 31 | 360° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 18 | 40 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 26 | 353° N | 08h-18h | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 12 | 26 | 353° N | 08h-18h | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 24 | 352° N | 09h-14h | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 349° N | 08h-16h | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 11 | 20 | 344° NNO | 09h-16h | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 11 | 20 | 344° NNO | 09h-16h | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 24 | 355° N | aucun | soleil-couvert | 0.0 | 3°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 24 | 23° NNE | 08h-17h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 16 | 22 | 25° NNE | 08h-16h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 17 | 24 | 23° NNE | 08h-17h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 17 | 24 | 23° NNE | 08h-17h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 22° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 29° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 9 | 27° NNE | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 249° OSO | aucun | soleil-couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 5° N | 08h-15h | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 1° N | 08h-12h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 15 | 33 | 14° NNE | 08h-17h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 18 | 13° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 18 | 13° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 337° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 18 | 358° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 7 | 15 | 353° N | aucun | soleil | 0.0 | 3°C |
| Nord du Pont d'Arciat | 7 | 15 | 353° N | aucun | soleil | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 328° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 265° O | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 4 | 9 | 47° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 5 | 265° O | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 5 | 265° O | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 237° OSO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 20° NNE | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 15° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 157° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 8° N | aucun | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 332° NNO | aucun | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 6 | 16 | 3° N | aucun | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 62° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 3 | 8 | 62° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 81° E | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 62° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 3 | 6 | 110° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 3 | 6 | 110° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 6 | 189° S | aucun | couvert | 0.0 | 1°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 80° E | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 6 | 56° NE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 80° E | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 5 | 80° E | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 307° NO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 330° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 13 | 8° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 12 | 344° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 8° N | 10h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 352° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 10 | 25 | 7° N | 08h-11h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 24° NNE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 5 | 13 | 24° NNE | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 20° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 14° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 8 | 319° NO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 3 | 8 | 319° NO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 11 | 331° NNO | aucun | couvert | 0.0 | 7°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 3 | 5 | 22° NNE | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 3 | 5 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 3 | 5 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 1 | 6 | 281° O | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 9° N | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 198° SSO | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 191° S | aucun | couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 14 | 10° N | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 2 | 10 | 356° N | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 4 | 19 | 29° NNE | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 142° SE | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 2 | 7 | 142° SE | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 151° SSE | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 157° SSE | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 3 | 8 | 154° SSE | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 3 | 8 | 154° SSE | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 111° ESE | aucun | couvert | 0.0 |  |

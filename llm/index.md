# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 16/12/2026 02:24 (Europe/Paris)
- Fichiers générés le : 2026-12-16T02:33:07+01:00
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
| Plage de la pointe - Messery | 6 | 8 | 237° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 5 | 232° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 4 | 262° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 5 | 236° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 336° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 141° SE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 32 | 201° SSO | 11h-20h | soleil-couvert | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 167° SSE | 17h-20h | couvert | 0.0 | 14°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 26 | 197° SSO | 09h-20h | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 199° SSO | aucun | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 9 | 18 | 195° SSO | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 25 | 170° S | 11h-20h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 14 | 25 | 173° S | 12h-18h | soleil | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 37 | 173° S | 09h-20h | soleil | 0.0 | 13°C |
| Saint-Cyr-sur-le-Rhône | 15 | 33 | 197° SSO | 11h-20h | soleil | 0.0 | 13°C |
| Saint-Romain-des-Iles | 8 | 12 | 188° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 8 | 12 | 189° S | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 27 | 193° SSO | 12h-20h | soleil | 0.0 | 12°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 52° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 8 | 10 | 83° E | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 11° N | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 5 | 8 | 49° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 68° ENE | aucun | soleil-couvert | 0.0 | 12°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 340° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 36 | 173° S | 08h-20h | couvert | 0.2 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 178° S | 12h-16h | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 216° SO | 10h-15h | couvert | 0.1 | 12°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 188° S | 14h-17h | couvert | 0.1 | 14°C |
| Cruas - Nuclear Spot | 7 | 14 | 200° SSO | aucun | pluie | 2.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 181° S | 08h-20h | couvert | 0.0 | 13°C |
| Nord du Pont de Chavanay | 14 | 26 | 188° S | 08h-20h | couvert | 0.0 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 22 | 175° S | aucun | soleil-couvert | 0.0 | 13°C |
| Saint-Cyr-sur-le-Rhône | 14 | 31 | 195° SSO | 12h-16h | couvert | 0.0 | 13°C |
| Saint-Romain-des-Iles | 10 | 17 | 189° S | aucun | soleil-couvert | 0.0 | 13°C |
| Nord du Pont d'Arciat | 9 | 14 | 192° SSO | aucun | soleil-couvert | 0.0 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 16 | 187° S | aucun | soleil-couvert | 0.0 | 10°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 229° SO | aucun | couvert | 0.1 | 8°C |
| Plage d'Excenevex | 5 | 8 | 119° ESE | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 205° SSO | aucun | couvert | 0.1 | 8°C |
| Plage d'Hermance | 3 | 6 | 164° SSE | aucun | couvert | 0.1 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 354° N | aucun | soleil-couvert | 0.1 | 11°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 68° ENE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 25 | 50 | 171° S | 08h-20h | couvert | 0.7 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 25 | 177° S | 10h-15h | couvert | 0.1 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 28 | 199° SSO | 08h-20h | couvert | 0.7 | 12°C |
| La Roche-de-Glun - Base Nautique | 18 | 30 | 196° SSO | 08h-20h | couvert | 0.4 | 12°C |
| Cruas - Nuclear Spot | 14 | 24 | 181° S | 12h-17h | soleil-couvert | 0.4 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 19 | 33 | 186° S | 08h-20h | couvert | 0.3 | 12°C |
| Nord du Pont de Chavanay | 19 | 33 | 186° S | 08h-20h | couvert | 0.3 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 37 | 195° SSO | 09h-20h | soleil-couvert | 0.3 | 11°C |
| Saint-Cyr-sur-le-Rhône | 18 | 37 | 195° SSO | 09h-20h | soleil-couvert | 0.3 | 11°C |
| Saint-Romain-des-Iles | 16 | 23 | 184° S | 13h-20h | soleil-couvert | 0.4 | 12°C |
| Nord du Pont d'Arciat | 16 | 23 | 184° S | 13h-20h | soleil-couvert | 0.4 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 19 | 32 | 200° SSO | 11h-20h | couvert | 0.0 | 11°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 217° SO | aucun | couvert | 0.2 | 10°C |
| Plage d'Excenevex | 10 | 12 | 227° SO | aucun | couvert | 0.6 | 10°C |
| Plage du Vengeron | 14 | 17 | 221° SO | 13h-17h | couvert | 0.0 | 11°C |
| Plage d'Hermance | 10 | 15 | 224° SO | aucun | couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 10 | 348° NNO | aucun | couvert | 0.1 | 11°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 29° NNE | aucun | couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 25 | 50 | 171° S | 08h-20h | pluie | 0.7 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 27 | 176° S | 11h-17h | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 24 | 36 | 191° S | 08h-20h | pluie | 2.6 | 11°C |
| La Roche-de-Glun - Base Nautique | 22 | 38 | 189° S | 08h-20h | pluie | 2.1 | 11°C |
| Cruas - Nuclear Spot | 15 | 26 | 179° S | 08h-16h | pluie | 1.5 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 24 | 43 | 182° S | 08h-20h | pluie | 1.2 | 12°C |
| Nord du Pont de Chavanay | 24 | 43 | 182° S | 08h-20h | pluie | 1.2 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 23 | 48 | 189° S | 08h-20h | pluie | 2.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 23 | 48 | 189° S | 08h-20h | pluie | 2.0 | 11°C |
| Saint-Romain-des-Iles | 26 | 40 | 184° S | 08h-20h | pluie | 3.4 | 11°C |
| Nord du Pont d'Arciat | 26 | 40 | 184° S | 08h-20h | pluie | 3.4 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 28 | 48 | 187° S | 08h-20h | pluie | 3.3 | 10°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 177° S | aucun | orage | 15.7 | 6°C |
| Plage d'Excenevex | 6 | 9 | 153° SSE | aucun | orage | 19.8 | 6°C |
| Plage du Vengeron | 11 | 14 | 135° SE | aucun | orage | 14.9 | 6°C |
| Plage d'Hermance | 7 | 10 | 153° SSE | aucun | orage | 16.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 62° ENE | aucun | orage | 21.9 | 6°C |
| Lac du Bourget - Cap des Séselets | 13 | 17 | 202° SSO | aucun | orage | 9.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 176° S | aucun | orage | 14.9 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 8 | 182° S | aucun | orage | 13.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 192° SSO | aucun | pluie | 1.2 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 176° S | aucun | soleil-couvert | 0.8 | 11°C |
| Cruas - Nuclear Spot | 5 | 12 | 224° SO | aucun | soleil-couvert | 0.3 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 152° SSE | aucun | pluie | 2.5 | 9°C |
| Nord du Pont de Chavanay | 5 | 12 | 152° SSE | aucun | pluie | 2.5 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 157° SSE | aucun | pluie | 1.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 185° S | aucun | pluie | 3.6 | 9°C |
| Saint-Romain-des-Iles | 8 | 16 | 173° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 8 | 16 | 173° S | aucun | soleil-couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 12 | 129° SE | aucun | soleil-couvert | 0.1 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 205° SSO | aucun | pluie | 1.5 | 8°C |
| Plage d'Excenevex | 6 | 9 | 205° SSO | aucun | pluie | 1.5 | 8°C |
| Plage du Vengeron | 6 | 9 | 205° SSO | aucun | pluie | 1.5 | 8°C |
| Plage d'Hermance | 6 | 9 | 205° SSO | aucun | pluie | 1.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 110° ESE | aucun | pluie | 1.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 85° E | aucun | couvert | 0.9 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 10 | 330° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 10 | 3° N | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 16 | 29° NNE | aucun | soleil-couvert | 0.9 | 9°C |
| La Roche-de-Glun - Base Nautique | 5 | 15 | 26° NNE | aucun | pluie | 1.3 | 8°C |
| Cruas - Nuclear Spot | 6 | 21 | 6° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 19 | 336° NNO | aucun | pluie | 1.9 | 8°C |
| Nord du Pont de Chavanay | 6 | 19 | 336° NNO | aucun | pluie | 1.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 307° NO | aucun | pluie | 1.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 22 | 308° NO | aucun | pluie | 1.5 | 8°C |
| Saint-Romain-des-Iles | 12 | 25 | 300° ONO | 08h-16h | pluie | 4.5 | 7°C |
| Nord du Pont d'Arciat | 12 | 25 | 300° ONO | 08h-16h | pluie | 4.5 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 301° ONO | aucun | pluie | 3.6 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 19 | 240° OSO | aucun | pluie | 6.6 | 5°C |
| Plage d'Excenevex | 11 | 19 | 240° OSO | aucun | pluie | 6.6 | 5°C |
| Plage du Vengeron | 11 | 19 | 240° OSO | aucun | pluie | 6.6 | 5°C |
| Plage d'Hermance | 11 | 19 | 240° OSO | aucun | pluie | 6.6 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 182° S | aucun | pluie | 9.2 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 177° S | aucun | pluie | 17.5 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 23 | 337° NNO | aucun | pluie | 17.5 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 27 | 354° N | aucun | pluie | 10.7 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 4° N | 12h-20h | soleil-couvert | 0.8 | 7°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 4° N | 13h-20h | soleil-couvert | 0.7 | 7°C |
| Cruas - Nuclear Spot | 13 | 30 | 2° N | 12h-20h | soleil-couvert | 0.8 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 335° NNO | aucun | soleil-couvert | 0.7 | 6°C |
| Nord du Pont de Chavanay | 10 | 23 | 335° NNO | aucun | soleil-couvert | 0.7 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 23 | 324° NO | 11h-16h | couvert | 0.3 | 5°C |
| Saint-Cyr-sur-le-Rhône | 11 | 25 | 328° NNO | 12h-16h | soleil-couvert | 0.5 | 5°C |
| Saint-Romain-des-Iles | 13 | 22 | 307° NO | 08h-16h | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 13 | 22 | 307° NO | 08h-16h | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 299° ONO | aucun | pluie | 1.3 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 67° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 8 | 11 | 40° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 8 | 67° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 8 | 67° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 12° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 105° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 19 | 7° N | aucun | couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 17 | 358° N | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 33 | 10° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 6° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 15 | 34 | 11° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 20 | 341° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 9 | 20 | 341° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 340° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 336° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 4 | 11 | 321° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 4 | 11 | 321° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 340° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 162° SSE | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 6 | 78° ENE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 5 | 162° SSE | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 5 | 162° SSE | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 287° ONO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 14 | 3° N | aucun | soleil | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 140° SE | aucun | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 22 | 350° N | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 333° NNO | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 10 | 26 | 21° NNE | 12h-15h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 15° NNE | aucun | couvert | 0.6 | 5°C |
| Nord du Pont de Chavanay | 4 | 10 | 15° NNE | aucun | couvert | 0.6 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 15° NNE | aucun | couvert | 0.6 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 12° NNE | aucun | couvert | 0.6 | 4°C |
| Saint-Romain-des-Iles | 2 | 4 | 147° SSE | aucun | pluie | 1.2 | 4°C |
| Nord du Pont d'Arciat | 2 | 4 | 147° SSE | aucun | pluie | 1.2 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 5 | 297° ONO | aucun | couvert | 0.0 | 4°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 73° ENE | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 7 | 55° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 7 | 73° ENE | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 4 | 7 | 73° ENE | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 320° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 43° NE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 12 | 90° E | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 11 | 142° SE | aucun | soleil | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 28 | 6° N | 08h-19h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 2° N | 09h-14h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 12 | 28 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 2° N | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 17 | 2° N | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 343° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 349° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 7 | 340° NNO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 4 | 7 | 340° NNO | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 334° NNO | aucun | couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 243° OSO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 4 | 137° SE | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 243° OSO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 243° OSO | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 120° ESE | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 360° N | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 183° S | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 189° S | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 18 | 180° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 21 | 188° S | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 4 | 14 | 204° SSO | aucun | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 176° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 6 | 12 | 176° S | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 13 | 176° S | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 175° S | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 5 | 12 | 174° S | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 5 | 12 | 174° S | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 11 | 179° S | aucun | soleil-couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 225° SO | aucun | pluie | 6.0 | 5°C |
| Plage d'Excenevex | 8 | 14 | 236° SO | aucun | pluie | 6.6 | 6°C |
| Plage du Vengeron | 8 | 13 | 225° SO | aucun | pluie | 6.0 | 5°C |
| Plage d'Hermance | 8 | 13 | 225° SO | aucun | pluie | 6.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 9° N | aucun | pluie | 6.6 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 200° SSO | aucun | pluie | 7.8 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 4° N | aucun | pluie | 5.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 354° N | aucun | pluie | 4.9 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 25 | 5° N | 14h-20h | pluie | 2.4 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 22 | 357° N | 16h-20h | pluie | 1.6 | 5°C |
| Cruas - Nuclear Spot | 12 | 26 | 14° NNE | 13h-20h | pluie | 3.6 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 19 | 340° NNO | aucun | pluie | 12.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 19 | 340° NNO | aucun | pluie | 12.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 338° NNO | aucun | pluie | 11.4 | 5°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 337° NNO | aucun | pluie | 11.4 | 5°C |
| Saint-Romain-des-Iles | 9 | 15 | 339° NNO | aucun | pluie | 7.8 | 6°C |
| Nord du Pont d'Arciat | 9 | 15 | 339° NNO | aucun | pluie | 7.8 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 344° NNO | aucun | pluie | 10.2 | 5°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 108° ESE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 12 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 8 | 108° ESE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 4 | 8 | 108° ESE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 298° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 250° OSO | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 12 | 25° NNE | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 188° S | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 8° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 353° N | 08h-13h | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 13 | 29 | 16° NNE | 08h-20h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 355° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 8 | 18 | 355° N | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 351° N | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 8 | 17 | 351° N | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 4 | 12 | 327° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 12 | 327° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 353° N | aucun | soleil-couvert | 0.0 | 5°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 215° SO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 9 | 206° SSO | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 5 | 9 | 215° SO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 9 | 215° SO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 281° O | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 360° N | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 220° SO | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 201° SSO | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 356° N | 10h-16h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 348° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 11 | 25 | 15° NNE | 09h-17h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 28° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 4 | 11 | 28° NNE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 66° ENE | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 5 | 107° ESE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 2 | 5 | 107° ESE | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 5 | 298° ONO | aucun | couvert | 0.0 | 3°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 220° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 15 | 19 | 232° SO | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 13 | 17 | 220° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 13 | 17 | 220° SO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 202° SSO | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 234° SO | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 180° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 180° S | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 186° S | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 199° SSO | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 5 | 13 | 189° S | aucun | soleil | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 7 | 20 | 142° SE | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 7 | 20 | 142° SE | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 160° SSE | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 150° SSE | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 5 | 10 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont d'Arciat | 5 | 10 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 189° S | aucun | soleil-couvert | 0.0 |  |

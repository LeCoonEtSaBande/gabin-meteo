# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 29/12/2026 23:45 (Europe/Paris)
- Fichiers générés le : 2026-12-29T23:48:33+01:00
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

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 216° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 8 | 11 | 220° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Plage du Vengeron | 8 | 10 | 190° S | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 7 | 10 | 233° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 349° N | aucun | couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 343° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 22 | 3° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 351° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 24 | 9° N | 09h-17h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 356° N | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 16 | 31 | 21° NNE | 08h-20h | soleil | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 343° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 8 | 14 | 332° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 334° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 358° N | aucun | soleil-couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 4 | 10 | 307° NO | aucun | soleil-couvert | 0.1 | 10°C |
| Nord du Pont d'Arciat | 3 | 5 | 176° S | aucun | pluie | 0.8 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 349° N | aucun | soleil-couvert | 0.0 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 21 | 214° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 14 | 249° OSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 15 | 19 | 209° SSO | 17h-20h | couvert | 0.0 | 9°C |
| Plage d'Hermance | 15 | 19 | 205° SSO | 17h-20h | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 14 | 350° N | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 191° S | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 32 | 197° SSO | 12h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 153° SSE | aucun | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 197° SSO | 11h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 25 | 198° SSO | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 10 | 17 | 199° SSO | aucun | pluie | 0.7 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 21 | 32 | 174° S | 15h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 16 | 29 | 179° S | 15h-20h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 38 | 182° S | 14h-20h | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 15 | 32 | 197° SSO | 14h-20h | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 6 | 9 | 189° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 6 | 10 | 199° SSO | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 22 | 37 | 195° SSO | 15h-20h | couvert | 0.0 | 10°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 24 | 34 | 237° OSO | 08h-20h | pluie | 2.8 | 8°C |
| Plage d'Excenevex | 21 | 27 | 229° SO | 08h-16h | pluie | 3.2 | 8°C |
| Plage du Vengeron | 17 | 23 | 243° OSO | 08h-20h | pluie | 3.9 | 8°C |
| Plage d'Hermance | 19 | 28 | 237° OSO | 08h-20h | pluie | 3.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 20 | 227° SO | 10h-13h | pluie | 1.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 185° S | aucun | pluie | 2.4 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 15 | 164° SSE | aucun | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 11 | 292° ONO | aucun | soleil | 0.5 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 18 | 214° SO | aucun | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 8 | 20 | 195° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 8 | 13 | 192° SSO | aucun | couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 179° S | aucun | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 9 | 16 | 138° SE | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 17 | 296° ONO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 197° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 8 | 13 | 252° OSO | aucun | couvert | 0.6 | 9°C |
| Nord du Pont d'Arciat | 9 | 22 | 213° SSO | aucun | pluie | 0.9 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 18 | 195° SSO | aucun | couvert | 0.7 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 33 | 50 | 215° SO | 08h-20h | orage | 19.2 | 6°C |
| Plage d'Excenevex | 28 | 42 | 213° SSO | 08h-20h | orage | 13.3 | 6°C |
| Plage du Vengeron | 28 | 41 | 206° SSO | 08h-20h | pluie | 10.9 | 6°C |
| Plage d'Hermance | 26 | 46 | 215° SO | 08h-20h | orage | 10.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 16 | 24 | 166° SSE | 10h-20h | orage | 16.7 | 6°C |
| Lac du Bourget - Cap des Séselets | 22 | 30 | 151° SSE | 10h-20h | pluie | 5.8 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 26 | 51 | 154° SSE | 11h-20h | orage | 17.3 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 21 | 37 | 132° SE | 12h-20h | orage | 16.4 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 30 | 46 | 180° S | 08h-20h | pluie | 4.2 | 7°C |
| La Roche-de-Glun - Base Nautique | 27 | 45 | 182° S | 08h-20h | pluie | 3.5 | 7°C |
| Cruas - Nuclear Spot | 20 | 37 | 179° S | 10h-19h | pluie | 1.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 28 | 49 | 172° S | 08h-19h | pluie | 1.4 | 6°C |
| Nord du Pont de Chavanay | 28 | 49 | 172° S | 08h-19h | pluie | 1.4 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 26 | 53 | 180° S | 08h-20h | pluie | 1.8 | 6°C |
| Saint-Cyr-sur-le-Rhône | 26 | 53 | 180° S | 08h-20h | pluie | 1.8 | 6°C |
| Saint-Romain-des-Iles | 29 | 46 | 174° S | 08h-20h | orage | 10.1 | 7°C |
| Nord du Pont d'Arciat | 29 | 46 | 174° S | 08h-20h | orage | 10.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 32 | 53 | 187° S | 08h-19h | pluie | 3.9 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 228° SO | 08h-11h | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 8 | 10 | 240° OSO | aucun | pluie | 3.7 | 5°C |
| Plage du Vengeron | 12 | 16 | 212° SSO | aucun | pluie | 3.5 | 6°C |
| Plage d'Hermance | 9 | 13 | 208° SSO | aucun | pluie | 3.1 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 144° SE | aucun | pluie | 8.4 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 200° SSO | aucun | pluie | 7.5 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 158° SSE | aucun | pluie | 10.7 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 4° N | aucun | pluie | 8.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 17 | 20° NNE | aucun | pluie | 1.5 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 15 | 14° NNE | aucun | pluie | 2.0 | 8°C |
| Cruas - Nuclear Spot | 11 | 21 | 23° NNE | aucun | pluie | 1.3 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 13 | 34° NE | aucun | pluie | 2.0 | 7°C |
| Nord du Pont de Chavanay | 8 | 13 | 34° NE | aucun | pluie | 2.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 351° N | aucun | pluie | 1.9 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 351° N | aucun | pluie | 1.9 | 6°C |
| Saint-Romain-des-Iles | 6 | 11 | 325° NO | aucun | couvert | 0.8 | 7°C |
| Nord du Pont d'Arciat | 6 | 11 | 325° NO | aucun | couvert | 0.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 239° OSO | aucun | pluie | 2.6 | 7°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 9° N | 13h-18h | couvert | 0.2 | 5°C |
| Plage d'Excenevex | 16 | 22 | 41° NE | 08h-19h | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 14 | 20 | 10° N | 13h-19h | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 12 | 20 | 11° N | 13h-18h | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 16 | 332° NNO | aucun | soleil-couvert | 0.4 | 4°C |
| Lac du Bourget - Cap des Séselets | 17 | 23 | 342° NNO | 11h-19h | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 24 | 40 | 351° N | 08h-20h | pluie | 10.9 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 19 | 33 | 352° N | 08h-20h | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 40 | 355° N | 08h-20h | couvert | 0.6 | 4°C |
| La Roche-de-Glun - Base Nautique | 16 | 35 | 352° N | 08h-20h | pluie | 1.2 | 3°C |
| Cruas - Nuclear Spot | 18 | 41 | 358° N | 09h-20h | soleil-couvert | 0.4 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 335° NNO | 08h-16h | couvert | 0.6 | 3°C |
| Nord du Pont de Chavanay | 12 | 27 | 335° NNO | 08h-16h | couvert | 0.6 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 25 | 336° NNO | 08h-16h | couvert | 0.9 | 2°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 331° NNO | 08h-20h | pluie | 1.3 | 2°C |
| Saint-Romain-des-Iles | 13 | 23 | 331° NNO | 09h-16h | soleil-couvert | 0.3 | 3°C |
| Nord du Pont d'Arciat | 13 | 23 | 331° NNO | 09h-16h | soleil-couvert | 0.3 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 22 | 341° NNO | 09h-12h | pluie | 1.0 | 3°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 5 | 8 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 5 | 8 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 5 | 8 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 117° ESE | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 87° E | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 123° ESE | aucun | couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 209° SSO | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 18 | 5° N | aucun | soleil-couvert | 0.6 | 4°C |
| La Roche-de-Glun - Base Nautique | 7 | 12 | 195° SSO | aucun | soleil-couvert | 0.6 | 4°C |
| Cruas - Nuclear Spot | 10 | 23 | 2° N | aucun | pluie | 1.3 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 172° S | aucun | couvert | 0.6 | 4°C |
| Nord du Pont de Chavanay | 8 | 16 | 172° S | aucun | couvert | 0.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 163° SSE | aucun | pluie | 3.6 | 3°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 168° SSE | aucun | couvert | 0.6 | 3°C |
| Saint-Romain-des-Iles | 10 | 17 | 174° S | aucun | couvert | 0.7 | 3°C |
| Nord du Pont d'Arciat | 10 | 17 | 174° S | aucun | couvert | 0.7 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 15 | 165° SSE | aucun | pluie | 1.8 | 3°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 4° N | aucun | pluie | 5.8 | 2°C |
| Plage d'Excenevex | 5 | 8 | 4° N | aucun | pluie | 5.8 | 2°C |
| Plage du Vengeron | 5 | 8 | 4° N | aucun | pluie | 5.8 | 2°C |
| Plage d'Hermance | 5 | 8 | 4° N | aucun | pluie | 5.8 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 126° SE | aucun | pluie | 10.6 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 98° E | aucun | pluie | 12.8 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 10 | 120° ESE | aucun | pluie | 25.9 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 10 | 201° SSO | aucun | pluie | 26.3 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 31° NNE | aucun | soleil-couvert | 0.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 83° E | aucun | soleil-couvert | 0.6 | 6°C |
| Cruas - Nuclear Spot | 6 | 14 | 344° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 13 | 317° NO | aucun | pluie | 5.5 | 6°C |
| Nord du Pont de Chavanay | 3 | 13 | 317° NO | aucun | pluie | 5.5 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 19 | 296° ONO | aucun | pluie | 1.2 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 305° NO | aucun | pluie | 5.5 | 6°C |
| Saint-Romain-des-Iles | 13 | 25 | 280° O | 08h-20h | pluie | 1.3 | 7°C |
| Nord du Pont d'Arciat | 13 | 25 | 280° O | 08h-20h | pluie | 1.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 21 | 291° ONO | aucun | pluie | 3.6 | 7°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 231° SO | aucun | pluie | 2.3 | 6°C |
| Plage d'Excenevex | 7 | 9 | 228° SO | aucun | pluie | 1.6 | 6°C |
| Plage du Vengeron | 9 | 14 | 231° SO | aucun | pluie | 2.3 | 6°C |
| Plage d'Hermance | 9 | 14 | 231° SO | aucun | pluie | 2.3 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 124° SE | aucun | pluie | 2.9 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 63° ENE | aucun | pluie | 4.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 22 | 357° N | aucun | pluie | 3.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 23 | 353° N | aucun | pluie | 3.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 3° N | aucun | pluie | 2.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 10° N | aucun | pluie | 2.5 | 8°C |
| Cruas - Nuclear Spot | 9 | 21 | 2° N | aucun | pluie | 1.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 178° S | aucun | pluie | 4.3 | 6°C |
| Nord du Pont de Chavanay | 4 | 8 | 178° S | aucun | pluie | 4.3 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 165° SSE | aucun | pluie | 3.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 172° S | aucun | pluie | 4.3 | 6°C |
| Saint-Romain-des-Iles | 9 | 14 | 186° S | aucun | pluie | 4.5 | 6°C |
| Nord du Pont d'Arciat | 9 | 14 | 186° S | aucun | pluie | 4.5 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 139° SE | aucun | pluie | 3.8 | 6°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 215° SO | 12h-17h | pluie | 8.2 | 8°C |
| Plage d'Excenevex | 13 | 17 | 221° SO | 12h-20h | pluie | 8.1 | 9°C |
| Plage du Vengeron | 10 | 13 | 215° SO | 12h-17h | pluie | 8.2 | 8°C |
| Plage d'Hermance | 10 | 13 | 215° SO | 12h-17h | pluie | 8.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 127° SE | aucun | pluie | 18.8 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 178° S | aucun | pluie | 17.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 21 | 360° N | aucun | pluie | 19.1 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 20 | 342° NNO | aucun | pluie | 16.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 6° N | aucun | pluie | 0.5 | 12°C |
| La Roche-de-Glun - Base Nautique | 4 | 7 | 77° ENE | aucun | pluie | 1.1 | 10°C |
| Cruas - Nuclear Spot | 8 | 22 | 360° N | aucun | couvert | 0.3 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 10° N | aucun | pluie | 3.9 | 11°C |
| Nord du Pont de Chavanay | 3 | 10 | 10° N | aucun | pluie | 3.9 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 17 | 338° NNO | aucun | pluie | 4.8 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 341° NNO | aucun | pluie | 4.3 | 10°C |
| Saint-Romain-des-Iles | 10 | 21 | 332° NNO | aucun | pluie | 6.1 | 11°C |
| Nord du Pont d'Arciat | 10 | 21 | 332° NNO | aucun | pluie | 6.1 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 20 | 350° N | aucun | pluie | 5.5 | 10°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 73° ENE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 8 | 12 | 55° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 8 | 12 | 73° ENE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 8 | 12 | 73° ENE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 38° NE | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 14 | 47° NE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 344° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 26 | 339° NNO | aucun | soleil | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 39 | 3° N | 08h-20h | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 18 | 36 | 357° N | 08h-20h | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 15 | 33 | 15° NNE | 08h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 350° N | 11h-20h | soleil | 0.0 | 7°C |
| Nord du Pont de Chavanay | 12 | 27 | 350° N | 11h-20h | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 24 | 351° N | 11h-20h | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 347° NNO | 11h-20h | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 9 | 18 | 359° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 9 | 18 | 359° N | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 353° N | 13h-20h | soleil | 0.0 | 6°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 7 | 10 | 47° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 8 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 8 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 311° NO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 10 | 5° N | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 15 | 360° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 14 | 164° SSE | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 10° N | 08h-20h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 3° N | 13h-16h | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 15 | 36 | 14° NNE | 08h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 22° NNE | aucun | soleil | 0.0 | 7°C |
| Nord du Pont de Chavanay | 7 | 17 | 22° NNE | aucun | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 350° N | aucun | soleil | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 7° N | aucun | soleil | 0.0 | 7°C |
| Saint-Romain-des-Iles | 5 | 10 | 346° NNO | aucun | soleil | 0.0 | 7°C |
| Nord du Pont d'Arciat | 5 | 10 | 346° NNO | aucun | soleil | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 11 | 342° NNO | aucun | soleil | 0.0 | 6°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 311° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 2 | 6 | 128° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 4 | 311° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 2 | 4 | 311° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 262° O | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 27° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 167° SSE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 7 | 180° S | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 13 | 6° N | aucun | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 337° NNO | aucun | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 5 | 13 | 39° NE | aucun | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 7 | 98° E | aucun | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 1 | 7 | 98° E | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 80° E | aucun | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 84° E | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 1 | 4 | 135° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 1 | 4 | 135° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 40° NE | aucun | soleil | 0.0 | 6°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 237° OSO | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 5 | 203° SSO | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 7 | 9 | 237° OSO | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 7 | 9 | 237° OSO | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 139° SE | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 7° N | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 15 | 183° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 189° S | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 188° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 191° S | 11h-19h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 4 | 10 | 210° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 26 | 172° S | 12h-20h | soleil | 0.0 | 8°C |
| Nord du Pont de Chavanay | 12 | 26 | 172° S | 12h-20h | soleil | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 177° S | 12h-20h | soleil | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 12 | 25 | 172° S | 12h-20h | soleil | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 13 | 185° S | aucun | soleil | 0.0 | 6°C |
| Nord du Pont d'Arciat | 6 | 13 | 185° S | aucun | soleil | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 173° S | aucun | soleil | 0.0 | 9°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 13 | 229° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 11 | 204° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 13 | 229° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 6 | 13 | 229° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 113° ESE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 11° N | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 172° S | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 162° SSE | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 16 | 194° SSO | aucun | pluie | 2.9 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 191° S | aucun | pluie | 1.5 | 10°C |
| Cruas - Nuclear Spot | 9 | 20 | 180° S | aucun | pluie | 5.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 176° S | 13h-20h | couvert | 0.7 | 10°C |
| Nord du Pont de Chavanay | 10 | 24 | 176° S | 13h-20h | couvert | 0.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 175° S | 12h-18h | couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 173° S | 12h-20h | couvert | 0.1 | 10°C |
| Saint-Romain-des-Iles | 5 | 9 | 199° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 5 | 9 | 199° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 184° S | aucun | couvert | 0.1 | 11°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 267° O | aucun | pluie | 3.6 |  |
| Plage d'Excenevex | 2 | 6 | 48° NE | aucun | couvert | 0.6 |  |
| Plage du Vengeron | 2 | 4 | 267° O | aucun | pluie | 3.6 |  |
| Plage d'Hermance | 2 | 4 | 267° O | aucun | pluie | 3.6 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 127° SE | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 352° N | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 11 | 146° SE | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 148° SSE | aucun | couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 13 | 209° SSO | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 7 | 17 | 206° SSO | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 6 | 17 | 220° SO | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 8 | 22 | 185° S | aucun | pluie | 1.2 |  |
| Nord du Pont de Chavanay | 8 | 22 | 185° S | aucun | pluie | 1.2 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 18 | 179° S | aucun | couvert | 0.6 |  |
| Saint-Cyr-sur-le-Rhône | 8 | 22 | 180° S | aucun | pluie | 1.2 |  |
| Saint-Romain-des-Iles | 6 | 11 | 9° N | aucun | pluie | 9.6 |  |
| Nord du Pont d'Arciat | 6 | 11 | 9° N | aucun | pluie | 9.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 167° SSE | aucun | pluie | 1.2 |  |

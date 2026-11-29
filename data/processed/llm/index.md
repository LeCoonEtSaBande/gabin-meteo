# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 29/11/2026 15:25 (Europe/Paris)
- Fichiers générés le : 2026-11-29T15:26:41+01:00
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

### dim. 29/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 63° ENE | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 3 | 5 | 54° NE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 2 | 4 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 4 | 5 | 36° NE | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 356° N | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 176° S | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 358° N | aucun | couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 325° NO | aucun | couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 11 | 218° SO | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 2 | 4 | 355° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 4 | 7 | 45° NE | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 2 | 342° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 1 | 2 | 360° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 306° NO | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 232° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 6 | 186° S | aucun | pluie | 1.4 | 6°C |
| Nord du Pont d'Arciat | 6 | 7 | 186° S | aucun | pluie | 1.5 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 3 | 307° NO | aucun | couvert | 0.3 | 6°C |

### lun. 30/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 44° NE | aucun | soleil | 0.0 | 10°C |
| Plage d'Excenevex | 11 | 16 | 31° NNE | 17h-20h | soleil | 0.0 | 9°C |
| Plage du Vengeron | 4 | 5 | 27° NNE | aucun | soleil | 0.0 | 9°C |
| Plage d'Hermance | 7 | 10 | 58° ENE | aucun | soleil | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 336° NNO | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 9° N | aucun | soleil | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 14 | 6° N | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 13 | 346° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 4° N | 08h-18h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 344° NNO | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 15 | 29 | 17° NNE | 08h-19h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 13° NNE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 8 | 13 | 27° NNE | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 316° NO | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 355° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 7 | 12 | 357° N | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 7 | 11 | 348° NNO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 341° NNO | aucun | couvert | 0.0 | 5°C |

### mar. 01/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 53° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 8 | 12 | 30° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 3 | 190° S | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 2 | 4 | 99° E | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 343° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 219° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 175° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 208° SSO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 7 | 12° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 3 | 312° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 6 | 13 | 23° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 5 | 192° SSO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 5 | 189° S | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 117° ESE | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 326° NO | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 8 | 186° S | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 8 | 186° S | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 283° ONO | aucun | couvert | 0.0 | 5°C |

### mer. 02/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 215° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 3 | 4 | 238° OSO | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 2 | 3 | 225° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 2 | 3 | 197° SSO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 307° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 148° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 9 | 173° S | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 8 | 191° S | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 2 | 29° NNE | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 105° ESE | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 4 | 4 | 13° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 156° SSE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 7 | 156° SSE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 193° SSO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 193° SSO | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 5 | 9 | 201° SSO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 5 | 9 | 201° SSO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 349° N | aucun | couvert | 0.0 | 5°C |

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 66° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 13 | 17 | 34° NE | 15h-20h | soleil | 0.0 | 9°C |
| Plage du Vengeron | 8 | 10 | 38° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 8 | 13 | 61° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 309° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 339° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 8 | 47° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 7 | 177° S | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 18 | 351° N | aucun | soleil | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 9 | 14 | 343° NNO | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 8 | 16 | 7° N | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 14 | 352° N | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 5 | 14 | 352° N | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 5° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 4° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 2 | 6 | 33° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 2 | 6 | 33° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 2° N | aucun | soleil-couvert | 0.0 | 10°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 30° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 7 | 11 | 30° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 11 | 30° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 7 | 11 | 30° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 329° NNO | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 312° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 4 | 126° SE | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 5 | 227° SO | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 9 | 354° N | aucun | couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 5 | 10 | 333° NNO | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 5 | 10 | 13° NNE | aucun | pluie | 1.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 8 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 15° NNE | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 3° N | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 7 | 11° N | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 7 | 11° N | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 351° N | aucun | soleil-couvert | 0.0 | 8°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 104° ESE | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 63° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 117° ESE | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 4 | 211° SSO | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 11° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 354° N | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 6 | 16 | 39° NE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 35° NE | aucun | soleil | 0.0 | 5°C |
| Nord du Pont de Chavanay | 4 | 10 | 35° NE | aucun | soleil | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 23° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 78° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 6 | 78° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 3° N | aucun | soleil-couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 30° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 5 | 8 | 40° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 4 | 7 | 30° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 4 | 7 | 30° NNE | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 108° ESE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 281° O | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 126° SE | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 225° SO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 11 | 20° NNE | aucun | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 331° NNO | aucun | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 5 | 13 | 28° NNE | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 350° N | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 3 | 9 | 350° N | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 47° NE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 26° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 3 | 7 | 92° E | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 7 | 92° E | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 343° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 8 | 27° NNE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 8 | 38° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 3 | 8 | 27° NNE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 3 | 8 | 27° NNE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 276° O | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 246° OSO | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 180° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 164° SSE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 11° N | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 337° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 5 | 12 | 21° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 29° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 10 | 29° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 35° NE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 18° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 7 | 32° NNE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 7 | 32° NNE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 7 | 347° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 8 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 4 | 7 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 4 | 7 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 264° O | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 231° SO | aucun | couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 360° N | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 207° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 4° N | aucun | couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 355° N | aucun | couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 8 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 36° NE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 6 | 15 | 36° NE | aucun | couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 11° N | aucun | couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 23° NNE | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 4 | 8 | 15° NNE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 4 | 8 | 15° NNE | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 11 | 338° NNO | aucun | couvert | 0.0 | 0°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 211° SSO | aucun | couvert | 0.7 | 3°C |
| Plage d'Excenevex | 10 | 14 | 224° SO | aucun | couvert | 0.6 | 4°C |
| Plage du Vengeron | 9 | 13 | 211° SSO | aucun | couvert | 0.7 | 3°C |
| Plage d'Hermance | 9 | 13 | 211° SSO | aucun | couvert | 0.7 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 246° OSO | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 215° SO | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 8 | 15° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 348° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 8° N | aucun | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 357° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 6 | 13 | 31° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 54° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 10 | 54° NE | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 34° NE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 39° NE | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 4 | 8 | 304° NO | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 4 | 8 | 304° NO | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 329° NNO | aucun | couvert | 0.0 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 21 | 21° NNE | 16h-20h | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 14 | 20 | 18° NNE | 16h-20h | couvert | 0.0 | 3°C |
| Plage du Vengeron | 15 | 21 | 21° NNE | 16h-20h | couvert | 0.0 | 3°C |
| Plage d'Hermance | 15 | 21 | 21° NNE | 16h-20h | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 298° ONO | aucun | couvert | 0.7 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 52° NE | aucun | soleil-couvert | 0.9 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 10 | 12° NNE | aucun | soleil-couvert | 0.7 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 6° N | aucun | soleil-couvert | 0.7 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 4° N | aucun | couvert | 0.7 | 4°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 352° N | aucun | couvert | 0.7 | 4°C |
| Cruas - Nuclear Spot | 9 | 18 | 10° N | aucun | couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 345° NNO | aucun | pluie | 1.5 | 3°C |
| Nord du Pont de Chavanay | 6 | 13 | 345° NNO | aucun | pluie | 1.5 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 345° NNO | aucun | couvert | 0.9 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 14 | 345° NNO | aucun | pluie | 1.5 | 2°C |
| Saint-Romain-des-Iles | 9 | 15 | 359° N | aucun | couvert | 0.8 | 2°C |
| Nord du Pont d'Arciat | 9 | 15 | 359° N | aucun | couvert | 0.8 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 353° N | aucun | couvert | 0.7 | 3°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 22 | 31 | 34° NE | 08h-20h | couvert | 0.0 | 2°C |
| Plage d'Excenevex | 24 | 33 | 31° NNE | 08h-20h | couvert | 0.0 | 2°C |
| Plage du Vengeron | 22 | 31 | 34° NE | 08h-20h | couvert | 0.0 | 2°C |
| Plage d'Hermance | 22 | 31 | 34° NE | 08h-20h | couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 29 | 16° NNE | 10h-20h | couvert | 0.6 | -1°C |
| Lac du Bourget - Cap des Séselets | 12 | 32 | 25° NNE | 10h-20h | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 25 | 342° NNO | aucun | pluie | 1.4 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 25 | 338° NNO | aucun | pluie | 1.3 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 22 | 46 | 355° N | 08h-20h | couvert | 0.6 | 2°C |
| La Roche-de-Glun - Base Nautique | 21 | 42 | 349° N | 08h-20h | couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 21 | 46 | 3° N | 08h-20h | couvert | 0.6 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 40 | 344° NNO | 08h-20h | couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 18 | 40 | 344° NNO | 08h-20h | couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 37 | 348° NNO | 08h-20h | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 17 | 39 | 345° NNO | 08h-20h | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 16 | 30 | 0° N | 08h-20h | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 16 | 30 | 0° N | 08h-20h | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 36 | 349° N | 08h-20h | couvert | 0.0 | 2°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 28 | 35° NE | 08h-13h | soleil | 0.0 | 0°C |
| Plage d'Excenevex | 19 | 30 | 29° NNE | 08h-14h | soleil-couvert | 0.0 | 0°C |
| Plage du Vengeron | 16 | 28 | 35° NE | 08h-13h | soleil | 0.0 | 0°C |
| Plage d'Hermance | 16 | 28 | 35° NE | 08h-13h | soleil | 0.0 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 24 | 13° NNE | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Bourget - Cap des Séselets | 8 | 26 | 25° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 347° NNO | aucun | couvert | 0.6 | -7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 21 | 339° NNO | aucun | couvert | 0.6 | -6°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 43 | 1° N | 08h-20h | soleil-couvert | 0.1 | -1°C |
| La Roche-de-Glun - Base Nautique | 18 | 41 | 355° N | 08h-20h | soleil-couvert | 0.1 | -1°C |
| Cruas - Nuclear Spot | 21 | 46 | 9° N | 08h-20h | soleil | 0.0 | -1°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 34 | 343° NNO | 08h-15h | couvert | 0.0 | -2°C |
| Nord du Pont de Chavanay | 14 | 34 | 343° NNO | 08h-15h | couvert | 0.0 | -2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 30 | 343° NNO | 08h-14h | couvert | 0.0 | -2°C |
| Saint-Cyr-sur-le-Rhône | 13 | 34 | 339° NNO | 08h-15h | couvert | 0.0 | -2°C |
| Saint-Romain-des-Iles | 12 | 24 | 344° NNO | 08h-12h | soleil-couvert | 0.0 | -2°C |
| Nord du Pont d'Arciat | 12 | 24 | 344° NNO | 08h-12h | soleil-couvert | 0.0 | -2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 27 | 346° NNO | 08h-14h | soleil-couvert | 0.0 | -2°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 209° SSO | 08h-20h | pluie | 5.2 | 4°C |
| Plage d'Excenevex | 15 | 24 | 214° SO | 08h-20h | pluie | 3.1 | 5°C |
| Plage du Vengeron | 12 | 18 | 209° SSO | 08h-20h | pluie | 5.2 | 4°C |
| Plage d'Hermance | 12 | 18 | 209° SSO | 08h-20h | pluie | 5.2 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 193° SSO | aucun | pluie | 6.4 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 221° SO | aucun | pluie | 6.8 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 12 | 37° NE | aucun | pluie | 8.4 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 76° ENE | aucun | pluie | 6.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 10 | 336° NNO | aucun | couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 4 | 7 | 201° SSO | aucun | couvert | 0.2 | 3°C |
| Cruas - Nuclear Spot | 3 | 15 | 360° N | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 176° S | aucun | pluie | 1.4 | 3°C |
| Nord du Pont de Chavanay | 2 | 7 | 176° S | aucun | pluie | 1.4 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 149° SSE | aucun | pluie | 3.6 | 2°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 173° S | aucun | pluie | 1.7 | 2°C |
| Saint-Romain-des-Iles | 3 | 7 | 204° SSO | aucun | pluie | 5.9 | 2°C |
| Nord du Pont d'Arciat | 3 | 7 | 204° SSO | aucun | pluie | 5.9 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 163° SSE | aucun | pluie | 4.9 | 2°C |

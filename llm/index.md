# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 23/12/2026 13:30 (Europe/Paris)
- Fichiers générés le : 2026-12-23T13:34:25+01:00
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

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 8 | 329° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 0 | 270° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 5 | 193° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 186° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 297° ONO | aucun | couvert | 0.1 | 7°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 30° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 38 | 355° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 30 | 356° N | 13h-20h | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 15° NNE | 08h-20h | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 6° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 17 | 35 | 10° N | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 360° N | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 13 | 13° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 353° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 27° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 5 | 225° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 6 | 10 | 331° NNO | aucun | soleil-couvert | 0.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 7°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 222° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 5 | 221° SO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 247° OSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 6 | 212° SSO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 170° S | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 176° S | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 26 | 345° NNO | 08h-19h | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 308° NO | 08h-15h | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 359° N | 10h-20h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 342° NNO | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 28 | 23° NNE | 08h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 9 | 20° NNE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 5 | 10 | 45° NE | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 10° N | aucun | soleil | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 39° NE | aucun | soleil | 0.0 | 10°C |
| Saint-Romain-des-Iles | 2 | 5 | 184° S | aucun | soleil | 0.0 | 9°C |
| Nord du Pont d'Arciat | 4 | 4 | 180° S | aucun | soleil | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 61° ENE | aucun | soleil-couvert | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 6 | 88° E | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 8° N | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 4 | 6 | 20° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 261° O | aucun | soleil-couvert | 0.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 323° NO | 16h-20h | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 33° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 342° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 30 | 3° N | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 14 | 23 | 4° N | 11h-20h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 22 | 42 | 5° N | 08h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 19 | 27° NNE | 13h-19h | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 11 | 19 | 27° NNE | 13h-19h | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 2° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 2° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 7 | 12 | 358° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 7 | 12 | 358° N | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 327° NNO | aucun | couvert | 0.0 | 7°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 209° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 5 | 240° OSO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 5 | 167° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 188° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 352° N | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 347° NNO | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 6 | 180° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 10 | 191° S | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 356° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 14 | 340° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 10 | 25 | 24° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 7 | 29° NNE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 7 | 29° NNE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 27° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 5 | 27° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 6 | 8 | 174° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 6 | 8 | 174° S | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 132° SE | aucun | couvert | 0.0 | 6°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 12° NNE | 13h-16h | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 16 | 22 | 20° NNE | 12h-20h | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 14 | 19 | 23° NNE | 12h-16h | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 12 | 18 | 15° NNE | 13h-16h | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 14 | 22 | 341° NNO | 12h-17h | soleil-couvert | 0.5 | 7°C |
| Lac du Bourget - Cap des Séselets | 17 | 22 | 325° NO | 12h-17h | couvert | 0.2 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 38 | 353° N | 08h-20h | pluie | 12.7 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 18 | 32 | 358° N | 08h-20h | pluie | 2.1 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 21 | 45 | 2° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 19 | 39 | 359° N | 11h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 19 | 41 | 10° N | 10h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 33 | 349° N | 13h-19h | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 14 | 33 | 349° N | 13h-19h | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 28 | 348° NNO | 14h-17h | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 14 | 31 | 346° NNO | 14h-18h | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 12 | 24 | 341° NNO | aucun | soleil-couvert | 0.1 | 7°C |
| Nord du Pont d'Arciat | 12 | 24 | 341° NNO | aucun | soleil-couvert | 0.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 30 | 350° N | aucun | soleil-couvert | 0.2 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 258° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 5 | 8 | 258° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 8 | 258° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 8 | 258° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 129° SE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 112° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 16 | 332° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 18 | 360° N | aucun | soleil | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 358° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 343° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 11 | 28 | 23° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 27° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 10 | 27° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 80° E | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 27° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 4 | 157° SSE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 2 | 4 | 157° SSE | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 6 | 102° ESE | aucun | couvert | 0.0 | 4°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 222° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 222° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 5 | 7 | 222° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 7 | 222° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 124° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 118° ESE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 13 | 322° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 15 | 2° N | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 15 | 7° N | aucun | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 4 | 11 | 357° N | aucun | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 6 | 15 | 28° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 80° E | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 2 | 7 | 80° E | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 172° S | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 80° E | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 5 | 185° S | aucun | couvert | 0.3 | 7°C |
| Nord du Pont d'Arciat | 2 | 5 | 185° S | aucun | couvert | 0.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 8 | 168° SSE | aucun | couvert | 0.0 | 6°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 28 | 236° SO | 08h-19h | pluie | 10.2 | 7°C |
| Plage d'Excenevex | 17 | 28 | 236° SO | 08h-20h | pluie | 10.6 | 8°C |
| Plage du Vengeron | 17 | 28 | 236° SO | 08h-19h | pluie | 10.2 | 7°C |
| Plage d'Hermance | 17 | 28 | 236° SO | 08h-19h | pluie | 10.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 12 | 169° S | aucun | pluie | 9.8 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 155° SSE | aucun | pluie | 10.9 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 19 | 156° SSE | aucun | pluie | 2.8 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 196° SSO | aucun | pluie | 2.7 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 16 | 178° S | aucun | pluie | 4.2 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 188° S | aucun | pluie | 2.3 | 7°C |
| Cruas - Nuclear Spot | 5 | 12 | 191° S | aucun | couvert | 0.7 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 158° SSE | aucun | pluie | 1.5 | 7°C |
| Nord du Pont de Chavanay | 7 | 16 | 158° SSE | aucun | pluie | 1.5 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 160° SSE | aucun | pluie | 1.3 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 14 | 159° SSE | aucun | pluie | 2.7 | 7°C |
| Saint-Romain-des-Iles | 5 | 10 | 157° SSE | aucun | pluie | 3.6 | 7°C |
| Nord du Pont d'Arciat | 5 | 10 | 157° SSE | aucun | pluie | 3.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 172° S | aucun | pluie | 3.1 | 7°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 204° SSO | 15h-20h | pluie | 1.6 | 4°C |
| Plage d'Excenevex | 13 | 17 | 215° SO | 17h-20h | couvert | 0.3 | 4°C |
| Plage du Vengeron | 12 | 17 | 204° SSO | 15h-20h | pluie | 1.6 | 4°C |
| Plage d'Hermance | 12 | 17 | 204° SSO | 15h-20h | pluie | 1.6 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 180° S | aucun | pluie | 3.7 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 207° SSO | aucun | pluie | 3.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 16 | 346° NNO | aucun | pluie | 2.7 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 17 | 325° NO | aucun | pluie | 1.9 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 13 | 348° NNO | aucun | pluie | 1.8 | 5°C |
| La Roche-de-Glun - Base Nautique | 3 | 10 | 172° S | aucun | pluie | 1.2 | 4°C |
| Cruas - Nuclear Spot | 4 | 15 | 348° NNO | aucun | pluie | 2.4 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 143° SE | aucun | pluie | 1.8 | 4°C |
| Nord du Pont de Chavanay | 4 | 10 | 143° SE | aucun | pluie | 1.8 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 146° SE | aucun | pluie | 15.3 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 144° SE | aucun | pluie | 2.4 | 3°C |
| Saint-Romain-des-Iles | 5 | 12 | 182° S | aucun | pluie | 3.0 | 2°C |
| Nord du Pont d'Arciat | 5 | 12 | 182° S | aucun | pluie | 3.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 11 | 168° SSE | aucun | pluie | 4.2 | 3°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 16 | 207° SSO | aucun | pluie | 6.9 | 3°C |
| Plage d'Excenevex | 10 | 20 | 181° S | aucun | pluie | 4.4 | 3°C |
| Plage du Vengeron | 8 | 16 | 207° SSO | aucun | pluie | 6.9 | 3°C |
| Plage d'Hermance | 8 | 16 | 207° SSO | aucun | pluie | 6.9 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 126° SE | aucun | pluie | 10.5 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 23 | 207° SSO | aucun | pluie | 11.1 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 29 | 322° NO | aucun | pluie | 8.9 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 33 | 317° NO | aucun | pluie | 10.1 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 224° SO | aucun | pluie | 7.3 | 1°C |
| La Roche-de-Glun - Base Nautique | 8 | 20 | 208° SSO | aucun | pluie | 8.7 | 0°C |
| Cruas - Nuclear Spot | 5 | 11 | 253° OSO | aucun | pluie | 9.6 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 23 | 180° S | 11h-14h | pluie | 3.3 | 2°C |
| Nord du Pont de Chavanay | 11 | 23 | 180° S | 11h-14h | pluie | 3.3 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 165° SSE | 10h-13h | pluie | 3.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 12 | 23 | 174° S | 10h-14h | pluie | 4.1 | 2°C |
| Saint-Romain-des-Iles | 16 | 33 | 306° NO | 17h-20h | pluie | 2.7 | 1°C |
| Nord du Pont d'Arciat | 16 | 33 | 306° NO | 17h-20h | pluie | 2.7 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 27 | 305° NO | aucun | pluie | 5.4 | 2°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 19 | 195° SSO | 08h-13h | soleil-couvert | 0.6 | 3°C |
| Plage d'Excenevex | 14 | 22 | 209° SSO | 08h-14h | couvert | 0.7 | 2°C |
| Plage du Vengeron | 11 | 19 | 195° SSO | 08h-13h | soleil-couvert | 0.6 | 3°C |
| Plage d'Hermance | 11 | 19 | 195° SSO | 08h-13h | soleil-couvert | 0.6 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 83° E | aucun | pluie | 1.8 | -3°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 205° SSO | aucun | pluie | 1.2 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 15 | 344° NNO | aucun | couvert | 0.6 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 18 | 343° NNO | aucun | couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 24° NNE | aucun | soleil | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 40° NE | aucun | soleil | 0.0 | 1°C |
| Cruas - Nuclear Spot | 12 | 25 | 10° N | 16h-20h | soleil | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 15 | 353° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 15 | 353° N | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 16 | 318° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 337° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 7 | 13 | 306° NO | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 7 | 13 | 306° NO | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 349° N | aucun | soleil-couvert | 0.0 | 2°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 27° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Plage d'Excenevex | 7 | 12 | 25° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Plage du Vengeron | 9 | 13 | 27° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Plage d'Hermance | 9 | 13 | 27° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 6 | 86° E | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 13° NNE | aucun | soleil-couvert | 0.0 | -3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 8 | 182° S | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 180° S | aucun | soleil-couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 10° N | aucun | soleil-couvert | 0.0 | 0°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 3° N | aucun | soleil-couvert | 0.0 | -1°C |
| Cruas - Nuclear Spot | 12 | 28 | 18° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | -1°C |
| Nord du Pont de Chavanay | 3 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | -1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 201° SSO | aucun | soleil-couvert | 0.0 | -3°C |
| Saint-Cyr-sur-le-Rhône | 3 | 11 | 198° SSO | aucun | couvert | 0.0 | -2°C |
| Saint-Romain-des-Iles | 5 | 8 | 209° SSO | aucun | soleil-couvert | 0.0 | -1°C |
| Nord du Pont d'Arciat | 5 | 8 | 209° SSO | aucun | soleil-couvert | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 159° SSE | aucun | couvert | 0.0 | -1°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 230° SO | 15h-20h | pluie | 5.5 | 4°C |
| Plage d'Excenevex | 11 | 15 | 231° SO | aucun | pluie | 10.3 | 4°C |
| Plage du Vengeron | 12 | 18 | 230° SO | 15h-20h | pluie | 5.5 | 4°C |
| Plage d'Hermance | 12 | 18 | 230° SO | 15h-20h | pluie | 5.5 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 18 | 155° SSE | aucun | pluie | 17.9 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 214° SO | aucun | pluie | 11.4 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 21 | 166° SSE | aucun | pluie | 7.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 19 | 159° SSE | aucun | pluie | 8.1 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 195° SSO | aucun | pluie | 1.9 | 4°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 197° SSO | 08h-20h | pluie | 1.8 | 4°C |
| Cruas - Nuclear Spot | 4 | 14 | 250° OSO | aucun | pluie | 4.2 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 32 | 175° S | 08h-20h | pluie | 3.0 | 5°C |
| Nord du Pont de Chavanay | 14 | 32 | 175° S | 08h-20h | pluie | 3.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 34 | 170° S | 08h-20h | pluie | 5.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 15 | 35 | 172° S | 08h-20h | pluie | 6.0 | 4°C |
| Saint-Romain-des-Iles | 12 | 22 | 175° S | 08h-16h | pluie | 5.4 | 4°C |
| Nord du Pont d'Arciat | 12 | 22 | 175° S | 08h-16h | pluie | 5.4 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 31 | 184° S | 08h-20h | pluie | 15.5 | 4°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 19 | 211° SSO | aucun | pluie | 1.2 | 6°C |
| Plage d'Excenevex | 12 | 25 | 224° SO | aucun | soleil-couvert | 0.6 | 6°C |
| Plage du Vengeron | 10 | 19 | 211° SSO | aucun | pluie | 1.2 | 6°C |
| Plage d'Hermance | 10 | 19 | 211° SSO | aucun | pluie | 1.2 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 16 | 291° ONO | aucun | pluie | 3.7 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 14 | 294° ONO | aucun | soleil-couvert | 0.7 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 29 | 348° NNO | aucun | pluie | 4.8 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 30 | 344° NNO | aucun | pluie | 3.6 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 27 | 3° N | 10h-16h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 352° N | 11h-15h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 10 | 23 | 358° N | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 342° NNO | 11h-15h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 25 | 342° NNO | 11h-15h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 330° NNO | 09h-14h | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 337° NNO | 10h-15h | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 13 | 26 | 305° NO | 08h-15h | soleil-couvert | 0.6 | 5°C |
| Nord du Pont d'Arciat | 13 | 26 | 305° NO | 08h-15h | soleil-couvert | 0.6 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 321° NO | aucun | soleil-couvert | 0.0 | 5°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 219° SO | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 5 | 7 | 182° S | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 6 | 8 | 219° SO | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 6 | 8 | 219° SO | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 80° E | aucun | couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 39° NE | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 19 | 55° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 12 | 122° ESE | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 4° N | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 347° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 9 | 24 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 8 | 50° NE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 2 | 8 | 50° NE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 108° ESE | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 64° ENE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 3 | 6 | 168° SSE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 3 | 6 | 168° SSE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 337° NNO | aucun | couvert | 0.0 | 3°C |

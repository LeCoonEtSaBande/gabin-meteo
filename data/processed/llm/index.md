# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 03/12/2026 19:55 (Europe/Paris)
- Fichiers générés le : 2026-12-03T19:56:19+01:00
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

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 56° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 6 | 0 | 49° NE | aucun | couvert | 0.1 | 6°C |
| Plage du Vengeron | 6 | 0 | 38° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 6 | 0 | 50° NE | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 342° NNO | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 7 | 8 | 25° NNE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 0 | 15° NNE | aucun | couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 4 | 146° SE | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 8 | 7° N | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 341° NNO | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 7 | 12 | 51° NE | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 30° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 5 | 9 | 23° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 4° N | aucun | soleil-couvert | 0.3 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 29° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 2 | 7 | 61° ENE | aucun | couvert | 0.1 | 7°C |
| Nord du Pont d'Arciat | 3 | 3 | 228° SO | aucun | soleil-couvert | 0.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 311° NO | aucun | couvert | 0.0 | 5°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 88° E | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 8 | 8 | 52° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 27° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 7 | 9 | 84° E | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 5 | 344° NNO | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 6 | 25° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 5 | 183° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 347° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 7 | 16° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 2 | 4 | 346° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 7 | 14 | 44° NE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 6 | 13° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 3 | 5 | 20° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 15° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 10° N | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 7 | 18° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 6 | 29° NNE | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 5 | 58° ENE | aucun | couvert | 0.0 | 4°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 70° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 11 | 12 | 42° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 5 | 6 | 24° NNE | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 6 | 8 | 82° E | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 345° NNO | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 346° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 6 | 41° NE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 8 | 333° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 353° N | 11h-20h | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 18 | 338° NNO | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 12 | 24 | 26° NNE | 15h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 13° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 17 | 31° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 10° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 10° N | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 7 | 12 | 31° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 12 | 26° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 2° N | aucun | couvert | 0.0 | 3°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 46° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 16 | 18 | 35° NE | 17h-20h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 12 | 48° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 10 | 14 | 56° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 5° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 360° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 28° NNE | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 8 | 334° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 359° N | 08h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 355° N | 14h-17h | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 12 | 24 | 21° NNE | 08h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 15° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 9 | 15 | 15° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 9° N | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 9° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 8 | 12 | 35° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 8 | 12 | 35° NE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 356° N | aucun | couvert | 0.0 | 2°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 50° NE | 08h-12h | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 18 | 22 | 29° NNE | 08h-13h | couvert | 0.0 | 3°C |
| Plage du Vengeron | 12 | 17 | 49° NE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 13 | 20 | 53° NE | 08h-11h | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 317° NO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 6 | 355° N | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 180° S | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 9 | 343° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 20 | 355° N | 08h-17h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 9 | 15 | 347° NNO | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 11 | 22 | 21° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 23° NNE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 8 | 14 | 23° NNE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 7° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 7° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 6 | 9 | 360° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 6 | 9 | 360° N | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 360° N | aucun | soleil-couvert | 0.0 | 1°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 291° ONO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 6 | 291° ONO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 4 | 6 | 291° ONO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 6 | 291° ONO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 137° SE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 5 | 138° SE | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 55° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 189° S | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 7° N | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 11 | 333° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 4 | 10 | 359° N | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 19° NNE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 3 | 9 | 19° NNE | aucun | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 47° NE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 16° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 3 | 7 | 92° E | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 7 | 92° E | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 336° NNO | aucun | couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 229° SO | 11h-16h | pluie | 3.3 | 5°C |
| Plage d'Excenevex | 12 | 19 | 229° SO | 11h-16h | pluie | 3.3 | 5°C |
| Plage du Vengeron | 12 | 19 | 229° SO | 11h-16h | pluie | 3.3 | 5°C |
| Plage d'Hermance | 12 | 19 | 229° SO | 11h-16h | pluie | 3.3 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 167° SSE | aucun | pluie | 4.8 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 135° SE | aucun | pluie | 4.2 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 344° NNO | aucun | pluie | 2.4 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 11 | 9° N | aucun | pluie | 2.4 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 357° N | aucun | pluie | 1.9 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 333° NNO | aucun | pluie | 1.9 | 4°C |
| Cruas - Nuclear Spot | 7 | 16 | 11° N | aucun | pluie | 1.9 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 358° N | aucun | pluie | 2.5 | 2°C |
| Nord du Pont de Chavanay | 3 | 10 | 358° N | aucun | pluie | 2.5 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 55° NE | aucun | pluie | 3.1 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 350° N | aucun | pluie | 3.1 | 2°C |
| Saint-Romain-des-Iles | 2 | 4 | 125° SE | aucun | pluie | 6.7 | 1°C |
| Nord du Pont d'Arciat | 2 | 4 | 125° SE | aucun | pluie | 6.7 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 328° NNO | aucun | pluie | 3.7 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 335° NNO | aucun | couvert | 0.5 | 5°C |
| Plage d'Excenevex | 4 | 5 | 335° NNO | aucun | couvert | 0.5 | 5°C |
| Plage du Vengeron | 4 | 5 | 335° NNO | aucun | couvert | 0.5 | 5°C |
| Plage d'Hermance | 4 | 5 | 335° NNO | aucun | couvert | 0.5 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 110° ESE | aucun | couvert | 0.9 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 104° ESE | aucun | pluie | 1.8 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 11 | 150° SSE | aucun | pluie | 1.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 192° SSO | aucun | couvert | 0.7 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 35 | 5° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 16 | 31 | 356° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 18 | 40 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 347° NNO | 08h-19h | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 13 | 29 | 347° NNO | 08h-19h | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 348° NNO | 08h-18h | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 345° NNO | 08h-19h | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 13 | 25 | 349° N | 08h-20h | soleil | 0.0 | 1°C |
| Nord du Pont d'Arciat | 13 | 25 | 349° N | 08h-20h | soleil | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 27 | 351° N | 08h-18h | soleil-couvert | 0.0 | 2°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 22 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Plage d'Excenevex | 14 | 21 | 24° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Plage du Vengeron | 15 | 22 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Plage d'Hermance | 15 | 22 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 326° NO | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 40° NE | aucun | soleil-couvert | 0.0 | -1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 356° N | aucun | couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 333° NNO | aucun | couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 10° N | 08h-19h | soleil | 0.0 | 0°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 1° N | 10h-15h | soleil | 0.0 | -1°C |
| Cruas - Nuclear Spot | 12 | 32 | 23° NNE | 08h-20h | soleil | 0.0 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 7° N | aucun | soleil-couvert | 0.0 | -1°C |
| Nord du Pont de Chavanay | 7 | 16 | 7° N | aucun | soleil-couvert | 0.0 | -1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 334° NNO | aucun | soleil-couvert | 0.0 | -1°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 352° N | aucun | soleil-couvert | 0.0 | -1°C |
| Saint-Romain-des-Iles | 8 | 15 | 332° NNO | aucun | soleil | 0.0 | -2°C |
| Nord du Pont d'Arciat | 8 | 15 | 332° NNO | aucun | soleil | 0.0 | -2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 325° NO | aucun | soleil-couvert | 0.0 | -2°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 16 | 35° NE | aucun | soleil | 0.0 | 0°C |
| Plage d'Excenevex | 8 | 16 | 28° NNE | aucun | soleil | 0.0 | 0°C |
| Plage du Vengeron | 8 | 16 | 35° NE | aucun | soleil | 0.0 | 0°C |
| Plage d'Hermance | 8 | 16 | 35° NE | aucun | soleil | 0.0 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 318° NO | aucun | soleil | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 5 | 199° SSO | aucun | soleil | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 225° SO | aucun | soleil | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 360° N | aucun | soleil | 0.0 | 0°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 345° NNO | aucun | soleil | 0.0 | 0°C |
| Cruas - Nuclear Spot | 9 | 21 | 23° NNE | aucun | soleil | 0.0 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 12 | 21° NNE | aucun | soleil | 0.0 | 0°C |
| Nord du Pont de Chavanay | 4 | 12 | 21° NNE | aucun | soleil | 0.0 | 0°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 9 | 14° NNE | aucun | soleil | 0.0 | -1°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 18° NNE | aucun | soleil | 0.0 | -1°C |
| Saint-Romain-des-Iles | 2 | 5 | 339° NNO | aucun | soleil | 0.0 | -2°C |
| Nord du Pont d'Arciat | 2 | 5 | 339° NNO | aucun | soleil | 0.0 | -2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 354° N | aucun | soleil | 0.0 | -1°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 37° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 5 | 8 | 36° NE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 5 | 8 | 37° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 5 | 8 | 37° NE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 311° NO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 32° NNE | aucun | soleil | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 5 | 167° SSE | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 163° SSE | aucun | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 360° N | aucun | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 343° NNO | aucun | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 10 | 23 | 19° NNE | 17h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 34° NE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 5 | 12 | 34° NE | aucun | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 10° N | aucun | soleil | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 23° NNE | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 7 | 28° NNE | aucun | soleil | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 7 | 28° NNE | aucun | soleil | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 329° NNO | aucun | soleil | 0.0 | 2°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 18° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 6 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 3 | 6 | 18° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 3 | 6 | 18° NNE | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 282° ONO | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 234° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 197° SSO | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 186° S | aucun | soleil | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 2° N | aucun | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 347° NNO | aucun | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 11 | 24 | 21° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 33° NNE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 5 | 13 | 33° NNE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 32° NNE | aucun | soleil | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 25° NNE | aucun | soleil | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 7 | 40° NE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 7 | 40° NE | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 334° NNO | aucun | soleil | 0.0 | 3°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 262° O | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 2 | 4 | 328° NNO | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 2 | 5 | 262° O | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 2 | 5 | 262° O | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 277° O | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 297° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 193° SSO | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 188° S | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 1° N | aucun | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 341° NNO | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 8 | 19 | 26° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 38° NE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 3 | 9 | 38° NE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 62° ENE | aucun | soleil | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 37° NE | aucun | soleil | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 6 | 122° ESE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 6 | 122° ESE | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 10° N | aucun | soleil | 0.0 | 2°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 138° SE | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 2 | 4 | 24° NNE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 5 | 138° SE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 5 | 138° SE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 276° O | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 193° SSO | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 40° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 7 | 180° S | aucun | soleil-couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 359° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 345° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 9 | 21 | 20° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 37° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 4 | 11 | 37° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 43° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 29° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 1 | 5 | 102° ESE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 1 | 5 | 102° ESE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 331° NNO | aucun | couvert | 0.0 | 4°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 6 | 29° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 6 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 6 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 292° ONO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 56° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 200° SSO | aucun | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 197° SSO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 6° N | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 337° NNO | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 6 | 17 | 41° NE | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 39° NE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 3 | 7 | 39° NE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 47° NE | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 31° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 4 | 335° NNO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 2 | 4 | 335° NNO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 351° N | aucun | couvert | 0.0 | 5°C |

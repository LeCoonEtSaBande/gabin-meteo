# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 02/12/2026 15:30 (Europe/Paris)
- Fichiers générés le : 2026-12-02T15:31:28+01:00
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

### mer. 02/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 231° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 6 | 245° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 4 | 275° O | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 4 | 6 | 190° S | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 351° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 170° S | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 173° S | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 4 | 300° ONO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 16 | 198° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 3 | 7 | 167° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 6 | 12 | 203° SSO | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 3 | 144° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 2 | 300° ONO | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 128° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 230° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 7 | 192° SSO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 5 | 9 | 193° SSO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 95° E | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 56° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 5 | 236° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 3 | 265° O | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 4 | 34° NE | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 5 | 351° N | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 19° NNE | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 3 | 360° N | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 2 | 50° NE | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 6 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 5 | 349° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 6 | 12 | 52° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 350° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 3 | 5 | 13° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 354° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 14° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 6 | 18° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 3 | 5 | 24° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 3 | 331° NNO | aucun | couvert | 0.0 | 4°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 88° E | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 7 | 10 | 50° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 33° NNE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 4 | 7 | 77° ENE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 347° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 1 | 2 | 180° S | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 6 | 156° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 7 | 339° NNO | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 4 | 340° NNO | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 2 | 4 | 318° NO | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 6 | 12 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 4 | 17° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 3 | 4 | 17° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 9° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 5 | 9° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 5 | 49° NE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 5 | 49° NE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 41° NE | aucun | soleil-couvert | 0.0 | 4°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 187° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 7 | 8 | 62° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 4 | 238° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 5 | 104° ESE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 3° N | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 358° N | aucun | soleil | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 14 | 36° NE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 11 | 334° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 21 | 343° NNO | 11h-20h | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 12 | 18 | 329° NNO | 13h-20h | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 10 | 18 | 10° N | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 13° NNE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 13° NNE | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 4 | 6 | 41° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 4 | 6 | 41° NE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 7 | 353° N | aucun | couvert | 0.0 | 3°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 52° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 14 | 18 | 25° NNE | 16h-20h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 12 | 53° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 9 | 13 | 65° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 313° NO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 349° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 2 | 203° SSO | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 8 | 342° NNO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 5° N | 08h-14h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 2° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 12 | 26 | 18° NNE | 08h-14h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 34° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 15 | 34° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 25° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 25° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 8 | 13 | 24° NNE | aucun | soleil-couvert | 0.2 | 3°C |
| Nord du Pont d'Arciat | 8 | 13 | 24° NNE | aucun | soleil-couvert | 0.2 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 354° N | aucun | couvert | 0.0 | 3°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 25° NNE | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 6 | 25° NNE | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 4 | 6 | 25° NNE | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 6 | 25° NNE | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 353° N | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 360° N | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 2 | 360° N | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 3 | 193° SSO | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 5° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 346° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 8 | 18 | 34° NE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 27° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 6 | 14 | 27° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 26° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 20° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 7 | 56° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 7 | 56° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 355° N | aucun | couvert | 0.0 | 2°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 351° N | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 4 | 351° N | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 4 | 351° N | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 4 | 351° N | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 124° SE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 321° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 10 | 347° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 35° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 10° N | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 340° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 7 | 16 | 32° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 40° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 10 | 40° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 35° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 35° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 7 | 123° ESE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 2 | 7 | 123° ESE | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 360° N | aucun | couvert | 0.0 | 2°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 222° SO | aucun | couvert | 0.1 | 5°C |
| Plage d'Excenevex | 8 | 13 | 225° SO | aucun | couvert | 0.1 | 6°C |
| Plage du Vengeron | 8 | 13 | 222° SO | aucun | couvert | 0.1 | 5°C |
| Plage d'Hermance | 8 | 13 | 222° SO | aucun | couvert | 0.1 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 1 | 180° S | aucun | soleil-couvert | 0.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 347° NNO | aucun | soleil-couvert | 0.2 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 353° N | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 340° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 18 | 353° N | aucun | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 327° NNO | aucun | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 9 | 23 | 13° NNE | aucun | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 32° NNE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 9 | 32° NNE | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 37° NE | aucun | couvert | 0.1 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 25° NNE | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 5 | 160° SSE | aucun | couvert | 0.8 | 2°C |
| Nord du Pont d'Arciat | 3 | 5 | 160° SSE | aucun | couvert | 0.8 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 330° NNO | aucun | couvert | 0.2 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 212° SSO | 11h-17h | couvert | 0.4 | 8°C |
| Plage d'Excenevex | 14 | 20 | 224° SO | 08h-20h | pluie | 1.0 | 8°C |
| Plage du Vengeron | 11 | 14 | 212° SSO | 11h-17h | couvert | 0.4 | 8°C |
| Plage d'Hermance | 11 | 14 | 212° SSO | 11h-17h | couvert | 0.4 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 215° SO | aucun | pluie | 1.6 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 247° OSO | aucun | pluie | 1.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 22 | 353° N | aucun | soleil-couvert | 0.1 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 24 | 351° N | aucun | soleil-couvert | 0.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 15° NNE | 16h-20h | couvert | 0.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 21 | 23° NNE | 17h-20h | couvert | 0.1 | 9°C |
| Cruas - Nuclear Spot | 10 | 24 | 8° N | 13h-17h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 19° NNE | aucun | pluie | 1.5 | 7°C |
| Nord du Pont de Chavanay | 8 | 17 | 19° NNE | aucun | pluie | 1.5 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 352° N | aucun | pluie | 1.3 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 7° N | aucun | pluie | 1.5 | 6°C |
| Saint-Romain-des-Iles | 6 | 18 | 294° ONO | aucun | soleil-couvert | 0.1 | 7°C |
| Nord du Pont d'Arciat | 6 | 18 | 294° ONO | aucun | soleil-couvert | 0.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 307° NO | aucun | couvert | 0.9 | 6°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 24° NNE | 16h-20h | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 14 | 19 | 27° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Plage du Vengeron | 12 | 17 | 24° NNE | 16h-20h | soleil | 0.0 | 5°C |
| Plage d'Hermance | 12 | 17 | 24° NNE | 16h-20h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 19 | 13° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 7 | 16 | 36° NE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 25 | 351° N | aucun | couvert | 0.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 25 | 345° NNO | aucun | couvert | 0.6 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 8° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 15 | 31 | 3° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 18 | 39 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 354° N | 11h-20h | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 11 | 25 | 354° N | 11h-20h | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 353° N | 12h-17h | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 352° N | 11h-20h | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 9 | 15 | 351° N | aucun | couvert | 0.6 | 5°C |
| Nord du Pont d'Arciat | 9 | 15 | 351° N | aucun | couvert | 0.6 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 353° N | aucun | soleil-couvert | 0.0 | 5°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 12 | 20 | 25° NNE | 08h-12h | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 11 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 11 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 335° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 38° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 16° NNE | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 5° N | aucun | couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 8° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 4° N | 08h-20h | couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 15 | 35 | 19° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 353° N | 08h-16h | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 11 | 24 | 353° N | 08h-16h | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 349° N | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 349° N | 08h-16h | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 9 | 17 | 352° N | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 9 | 17 | 352° N | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 352° N | aucun | couvert | 0.0 | 2°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 53° NE | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 7 | 11 | 44° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 9 | 13 | 53° NE | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 9 | 13 | 53° NE | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 283° ONO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 223° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 0 | 7 | 292° ONO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 230° SO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 17° NNE | 08h-18h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 11° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 13 | 32 | 24° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 24° NNE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 7 | 16 | 24° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 13 | 315° NO | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 9° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 9 | 15 | 334° NNO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 9 | 15 | 334° NNO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 14 | 331° NNO | aucun | soleil-couvert | 0.0 | 6°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 93° E | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 5 | 7 | 50° NE | aucun | soleil | 0.0 | 7°C |
| Plage du Vengeron | 4 | 6 | 93° E | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 4 | 6 | 93° E | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 311° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 29° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 8 | 27° NNE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 0 | 4 | 191° S | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 7° N | 10h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 360° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 13 | 29 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 14° NNE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 5 | 12 | 14° NNE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 327° NNO | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 2° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 8 | 316° NO | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 4 | 8 | 316° NO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 348° NNO | aucun | soleil-couvert | 0.0 | 6°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 27° NNE | 12h-20h | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 13 | 18 | 21° NNE | 12h-20h | couvert | 0.0 | 7°C |
| Plage du Vengeron | 14 | 19 | 27° NNE | 12h-20h | couvert | 0.0 | 7°C |
| Plage d'Hermance | 14 | 19 | 27° NNE | 12h-20h | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 330° NNO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 159° SSE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 15 | 20° NNE | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 12° NNE | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 33 | 6° N | 08h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 9° N | 08h-20h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 34 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 348° NNO | 11h-16h | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 11 | 24 | 348° NNO | 11h-16h | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 346° NNO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 343° NNO | 11h-16h | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 9 | 16 | 356° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 9 | 16 | 356° N | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 347° NNO | aucun | couvert | 0.0 | 8°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 14 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 3 | 14 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 3 | 14 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 3 | 14 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 270° O | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 3° N | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 174° S | aucun | couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 180° S | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 11 | 177° S | aucun | couvert | 0.3 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 191° S | aucun | couvert | 0.3 | 7°C |
| Cruas - Nuclear Spot | 7 | 21 | 22° NNE | aucun | couvert | 0.4 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 180° S | aucun | couvert | 0.1 | 5°C |
| Nord du Pont de Chavanay | 6 | 15 | 180° S | aucun | couvert | 0.1 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 157° SSE | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 181° S | aucun | couvert | 0.1 | 5°C |
| Saint-Romain-des-Iles | 5 | 11 | 172° S | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 5 | 11 | 172° S | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 11 | 153° SSE | aucun | couvert | 0.0 | 4°C |

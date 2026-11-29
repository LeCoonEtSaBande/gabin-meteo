# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 30/11/2026 00:13 (Europe/Paris)
- Fichiers générés le : 2026-11-30T00:14:11+01:00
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

### lun. 30/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 50° NE | aucun | soleil | 0.0 | 9°C |
| Plage d'Excenevex | 11 | 15 | 33° NNE | 16h-20h | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 4 | 6 | 39° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 7 | 9 | 61° ENE | aucun | soleil | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 333° NNO | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 17° NNE | aucun | soleil | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 15 | 3° N | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 347° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 10° N | 08h-17h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 337° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 15 | 29 | 17° NNE | 08h-19h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 6° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 15 | 18° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 319° NO | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 8 | 13 | 3° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 8 | 12 | 357° N | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 9 | 356° N | aucun | couvert | 0.0 | 4°C |

### mar. 01/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 76° ENE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 11 | 14 | 36° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 8 | 62° ENE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 7 | 11 | 78° ENE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 305° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 180° S | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 6 | 177° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 8 | 198° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 9 | 19° NNE | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 6 | 63° ENE | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 8 | 16 | 24° NNE | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 4 | 274° O | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 2 | 3 | 315° NO | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 360° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 5° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 5 | 158° SSE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 5 | 129° SE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 27° NNE | aucun | couvert | 0.0 | 3°C |

### mer. 02/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 219° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 3 | 4 | 252° OSO | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 2 | 2 | 247° OSO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 2 | 3 | 193° SSO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 311° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 2 | 127° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 180° S | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 6 | 207° SSO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 13 | 197° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 13 | 189° S | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 3 | 2 | 17° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 9 | 159° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 5 | 9 | 159° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 185° S | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 14 | 185° S | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 4 | 8 | 207° SSO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 8 | 207° SSO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 320° NO | aucun | soleil-couvert | 0.0 | 7°C |

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 57° ENE | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 13 | 38° NE | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 5 | 6 | 358° N | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 7 | 88° E | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 3° N | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 6 | 9 | 346° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 18 | 41° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 341° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 6 | 3° N | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 5 | 340° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 5 | 8 | 349° N | aucun | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 4 | 25° NNE | aucun | couvert | 0.1 | 6°C |
| Nord du Pont de Chavanay | 3 | 4 | 25° NNE | aucun | couvert | 0.1 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 360° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 2 | 5 | 360° N | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 4 | 6 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 6 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 3 | 294° ONO | aucun | couvert | 0.0 | 4°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 83° E | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 11 | 15 | 36° NE | 08h-11h | couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 9 | 51° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 8 | 11 | 80° E | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 335° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 335° NNO | aucun | soleil | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 8 | 188° S | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 183° S | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 7 | 8° N | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 3 | 4 | 320° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 5 | 10 | 30° NNE | aucun | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 4 | 333° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 2 | 4 | 333° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 25° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 333° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 2 | 4 | 353° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 2 | 4 | 353° N | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 349° N | aucun | soleil-couvert | 0.0 | 8°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 39° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 5 | 8 | 39° NE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 8 | 39° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 8 | 39° NE | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 304° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 305° NO | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 356° N | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 8 | 36° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 17 | 14° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 7 | 16 | 22° NNE | aucun | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 349° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 10 | 349° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 9° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 19° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 4 | 8 | 20° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 8 | 20° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 355° N | aucun | couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 333° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 5 | 333° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 333° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 5 | 333° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 104° ESE | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 5 | 98° E | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 4 | 115° ESE | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 5 | 219° SO | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 6° N | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 354° N | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 10 | 22 | 31° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 6 | 13 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 14° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 20° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 3 | 8 | 38° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 8 | 38° NE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 358° N | aucun | couvert | 0.0 | 3°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 39° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 9 | 49° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 4 | 8 | 39° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 4 | 8 | 39° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 276° O | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 26° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 25° NNE | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 5° N | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 17 | 12° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 4 | 12 | 354° N | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 5 | 16 | 29° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 9 | 38° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 2 | 9 | 38° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 58° ENE | aucun | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 29° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 8 | 129° SE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 3 | 8 | 129° SE | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 140° SE | aucun | soleil-couvert | 0.0 | 3°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 7 | 27° NNE | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 4 | 8 | 35° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 7 | 27° NNE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 7 | 27° NNE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 277° O | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 16° NNE | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 156° SSE | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 143° SE | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 7 | 11° N | aucun | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 2 | 6 | 339° NNO | aucun | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 3 | 6 | 23° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 360° N | aucun | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 2 | 6 | 360° N | aucun | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 29° NNE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 343° NNO | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 6 | 131° SE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 2 | 6 | 131° SE | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 340° NNO | aucun | couvert | 0.0 | 2°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 23 | 18° NNE | 10h-20h | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 13 | 19 | 19° NNE | 11h-20h | soleil | 0.0 | 4°C |
| Plage du Vengeron | 16 | 23 | 18° NNE | 10h-20h | soleil | 0.0 | 5°C |
| Plage d'Hermance | 16 | 23 | 18° NNE | 10h-20h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 332° NNO | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 234° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 342° NNO | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 7 | 309° NO | aucun | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 6° N | 11h-17h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 355° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 11 | 26 | 19° NNE | 13h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 14° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 7 | 16 | 14° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 343° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 356° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 7 | 14 | 348° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 7 | 14 | 348° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 335° NNO | aucun | soleil-couvert | 0.0 | 1°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 20 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 11 | 18 | 26° NNE | 08h-14h | couvert | 0.0 | 2°C |
| Plage du Vengeron | 12 | 20 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 12 | 20 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 311° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 246° OSO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 5° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 214° SO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 7° N | 08h-15h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 356° N | aucun | soleil-couvert | 0.0 | 1°C |
| Cruas - Nuclear Spot | 11 | 25 | 18° NNE | 08h-13h | soleil | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 24° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 16 | 24° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 358° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 8° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 6 | 12 | 342° NNO | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 6 | 12 | 342° NNO | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 11 | 338° NNO | aucun | soleil-couvert | 0.0 | 0°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 9 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 9 | 30° NNE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 4 | 9 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 4 | 9 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 283° ONO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 24° NNE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 9 | 159° SSE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 173° S | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 11 | 13° NNE | aucun | soleil | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 3 | 7 | 13° NNE | aucun | soleil | 0.0 | 2°C |
| Cruas - Nuclear Spot | 5 | 14 | 20° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 34° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 2 | 7 | 34° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 49° NE | aucun | soleil-couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 36° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 3 | 7 | 155° SSE | aucun | soleil-couvert | 0.0 | -1°C |
| Nord du Pont d'Arciat | 3 | 7 | 155° SSE | aucun | soleil-couvert | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 6 | 175° S | aucun | soleil-couvert | 0.0 | 0°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 193° SSO | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 5 | 8 | 201° SSO | aucun | soleil | 0.0 | 7°C |
| Plage du Vengeron | 7 | 11 | 193° SSO | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 7 | 11 | 193° SSO | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 253° OSO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 202° SSO | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 23° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 45° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 8 | 9° N | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 3 | 6 | 327° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 3 | 8 | 340° NNO | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 332° NNO | aucun | soleil | 0.0 | 4°C |
| Nord du Pont de Chavanay | 2 | 6 | 332° NNO | aucun | soleil | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 71° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 79° E | aucun | soleil | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 6 | 117° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 6 | 117° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 319° NO | aucun | soleil-couvert | 0.0 | 2°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 216° SO | aucun | pluie | 1.2 | 5°C |
| Plage d'Excenevex | 9 | 14 | 224° SO | aucun | couvert | 0.9 | 6°C |
| Plage du Vengeron | 9 | 14 | 216° SO | aucun | pluie | 1.2 | 5°C |
| Plage d'Hermance | 9 | 14 | 216° SO | aucun | pluie | 1.2 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 227° SO | aucun | soleil-couvert | 0.6 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 189° S | aucun | couvert | 0.6 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 24 | 346° NNO | aucun | soleil-couvert | 0.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 26 | 345° NNO | aucun | soleil-couvert | 0.8 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 5° N | aucun | soleil-couvert | 0.6 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 346° NNO | aucun | soleil-couvert | 0.6 | 4°C |
| Cruas - Nuclear Spot | 10 | 24 | 20° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 27° NNE | aucun | soleil-couvert | 0.7 | 3°C |
| Nord du Pont de Chavanay | 3 | 9 | 27° NNE | aucun | soleil-couvert | 0.7 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 77° ENE | aucun | couvert | 0.6 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 25° NNE | aucun | soleil-couvert | 0.7 | 3°C |
| Saint-Romain-des-Iles | 3 | 6 | 307° NO | aucun | pluie | 1.3 | 3°C |
| Nord du Pont d'Arciat | 3 | 6 | 307° NO | aucun | pluie | 1.3 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 355° N | aucun | pluie | 1.2 | 2°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 202° SSO | aucun | couvert | 0.0 |  |
| Plage d'Excenevex | 9 | 13 | 213° SSO | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 9 | 13 | 202° SSO | aucun | couvert | 0.0 |  |
| Plage d'Hermance | 9 | 13 | 202° SSO | aucun | couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 253° OSO | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 211° SSO | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 19 | 356° N | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 20 | 350° N | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 14° NNE | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 12° NNE | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 13 | 29 | 11° N | 08h-13h | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 6 | 16 | 3° N | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 6 | 16 | 3° N | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 348° NNO | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 357° N | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 2 | 6 | 301° ONO | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 2 | 6 | 301° ONO | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 356° N | aucun | couvert | 0.0 |  |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 05/12/2026 15:33 (Europe/Paris)
- Fichiers générés le : 2026-12-05T15:34:34+01:00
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

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 46° NE | 17h-20h | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 14 | 17 | 27° NNE | 17h-20h | couvert | 0.0 | 5°C |
| Plage du Vengeron | 11 | 14 | 49° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 11 | 16 | 46° NE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 7 | 341° NNO | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 29° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 10 | 11° N | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 342° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 6° N | 11h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 344° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 12 | 25 | 23° NNE | 10h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 18° NNE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 15 | 21° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 5° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 8 | 12 | 35° NE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 12 | 30° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 6° N | aucun | couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 44° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 12 | 14 | 35° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 8 | 10 | 50° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 9 | 12 | 52° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 6 | 342° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 32° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 6 | 9° N | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 10 | 341° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 5° N | 10h-20h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 350° N | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 14 | 27 | 23° NNE | 08h-20h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 25° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 18 | 31° NNE | 12h-15h | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 9° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 26° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 7 | 12 | 40° NE | aucun | couvert | 0.3 | 3°C |
| Nord du Pont d'Arciat | 8 | 12 | 33° NNE | aucun | couvert | 0.1 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 354° N | aucun | couvert | 0.0 | 4°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 58° ENE | 08h-14h | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 16 | 19 | 35° NE | 08h-12h | couvert | 0.0 | 5°C |
| Plage du Vengeron | 10 | 13 | 47° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 11 | 17 | 55° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 360° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 6° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 29° NNE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 223° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 20 | 348° NNO | 08h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 335° NNO | 15h-20h | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 12 | 24 | 25° NNE | 08h-14h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 8 | 14 | 29° NNE | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 20° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 20° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 5 | 8 | 69° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 5 | 8 | 69° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 9° N | aucun | soleil-couvert | 0.0 | 2°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 219° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 5 | 6 | 248° OSO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 2 | 2 | 201° SSO | aucun | couvert | 0.0 | 2°C |
| Plage d'Hermance | 3 | 4 | 165° SSE | aucun | couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 346° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 45° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 36° NE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 219° SO | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 352° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 356° N | 11h-20h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 15 | 29 | 10° N | 11h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 9 | 16 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 24° NNE | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 24° NNE | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 6 | 67° ENE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 6 | 67° ENE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 9° N | aucun | couvert | 0.0 | 2°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 231° SO | 11h-20h | pluie | 4.8 | 5°C |
| Plage d'Excenevex | 11 | 14 | 253° OSO | aucun | pluie | 2.4 | 5°C |
| Plage du Vengeron | 6 | 8 | 166° SSE | aucun | pluie | 4.1 | 6°C |
| Plage d'Hermance | 12 | 19 | 187° S | 15h-18h | pluie | 3.3 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 10 | 149° SSE | aucun | pluie | 5.5 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 184° S | aucun | pluie | 5.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 32° NNE | aucun | pluie | 3.1 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 347° NNO | aucun | pluie | 2.5 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 345° NNO | 08h-15h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 10 | 15 | 328° NNO | aucun | couvert | 0.4 | 4°C |
| Cruas - Nuclear Spot | 18 | 35 | 5° N | 08h-17h | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 35° NE | aucun | pluie | 1.1 | 4°C |
| Nord du Pont de Chavanay | 9 | 16 | 35° NE | aucun | pluie | 1.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 39° NE | aucun | pluie | 1.3 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 7 | 39° NE | aucun | pluie | 1.1 | 3°C |
| Saint-Romain-des-Iles | 7 | 11 | 166° SSE | aucun | pluie | 1.3 | 3°C |
| Nord du Pont d'Arciat | 7 | 11 | 166° SSE | aucun | pluie | 1.3 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 136° SE | aucun | pluie | 2.0 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 235° SO | aucun | pluie | 11.0 | 8°C |
| Plage d'Excenevex | 8 | 13 | 235° SO | aucun | pluie | 11.0 | 8°C |
| Plage du Vengeron | 8 | 13 | 235° SO | aucun | pluie | 11.0 | 8°C |
| Plage d'Hermance | 8 | 13 | 235° SO | aucun | pluie | 11.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 141° SE | aucun | pluie | 6.5 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 141° SE | aucun | pluie | 11.8 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 12 | 342° NNO | aucun | pluie | 10.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 358° N | aucun | pluie | 8.7 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 7° N | aucun | couvert | 0.1 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 336° NNO | aucun | couvert | 0.1 | 9°C |
| Cruas - Nuclear Spot | 6 | 15 | 6° N | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 163° SSE | aucun | pluie | 0.8 | 9°C |
| Nord du Pont de Chavanay | 4 | 9 | 163° SSE | aucun | pluie | 0.8 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 176° S | aucun | pluie | 1.4 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 173° S | aucun | pluie | 1.1 | 8°C |
| Saint-Romain-des-Iles | 4 | 11 | 193° SSO | aucun | pluie | 4.3 | 8°C |
| Nord du Pont d'Arciat | 4 | 11 | 193° SSO | aucun | pluie | 4.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 197° SSO | aucun | pluie | 2.4 | 8°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 23 | 38 | 36° NE | 09h-20h | pluie | 6.2 | 5°C |
| Plage d'Excenevex | 23 | 38 | 36° NE | 09h-20h | pluie | 6.2 | 5°C |
| Plage du Vengeron | 23 | 38 | 36° NE | 09h-20h | pluie | 6.2 | 5°C |
| Plage d'Hermance | 23 | 38 | 36° NE | 09h-20h | pluie | 6.2 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 339° NNO | aucun | pluie | 10.6 | 1°C |
| Lac du Bourget - Cap des Séselets | 5 | 10 | 318° NO | aucun | orage | 22.6 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 318° NO | aucun | pluie | 14.8 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 12 | 329° NNO | aucun | pluie | 13.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 41 | 1° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 16 | 34 | 356° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 18 | 40 | 11° N | 08h-20h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 349° N | 11h-20h | soleil-couvert | 0.3 | 5°C |
| Nord du Pont de Chavanay | 13 | 29 | 349° N | 11h-20h | soleil-couvert | 0.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 350° N | 11h-20h | couvert | 0.3 | 5°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 348° NNO | 11h-20h | couvert | 0.3 | 5°C |
| Saint-Romain-des-Iles | 12 | 22 | 352° N | 11h-20h | soleil-couvert | 0.3 | 6°C |
| Nord du Pont d'Arciat | 12 | 22 | 352° N | 11h-20h | soleil-couvert | 0.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 26 | 354° N | 10h-20h | soleil-couvert | 0.4 | 5°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 21 | 33 | 31° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 21 | 33 | 31° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 21 | 33 | 31° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 21 | 33 | 31° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 19 | 6° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 10 | 29 | 23° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 13 | 323° NO | aucun | couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 5° N | aucun | couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 42 | 2° N | 08h-20h | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 16 | 35 | 360° N | 08h-20h | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 19 | 42 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 32 | 347° NNO | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 14 | 32 | 347° NNO | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 31 | 350° N | 08h-19h | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 15 | 32 | 347° NNO | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 15 | 26 | 2° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 15 | 26 | 2° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 29 | 356° N | 08h-18h | soleil-couvert | 0.0 | 4°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 25° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 12 | 18 | 21° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 13 | 19 | 25° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 13 | 19 | 25° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 333° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 41° NE | aucun | couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 10 | 18° NNE | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 331° NNO | aucun | couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 8° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 1° N | 08h-19h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 15 | 33 | 19° NNE | 08h-20h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 354° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 9 | 21 | 354° N | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 338° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 349° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 9 | 18 | 6° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 9 | 18 | 6° N | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 16 | 337° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 13 | 33° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 4 | 12 | 43° NE | aucun | soleil | 0.0 | 2°C |
| Plage du Vengeron | 4 | 13 | 33° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 4 | 13 | 33° NNE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 305° NO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 22° NNE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 184° S | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 7 | 175° S | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 16 | 7° N | aucun | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 3 | 12 | 325° NO | aucun | soleil | 0.0 | 2°C |
| Cruas - Nuclear Spot | 6 | 22 | 28° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 7 | 70° ENE | aucun | soleil | 0.0 | 1°C |
| Nord du Pont de Chavanay | 1 | 7 | 70° ENE | aucun | soleil | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 7 | 35° NE | aucun | soleil | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 1 | 7 | 60° ENE | aucun | soleil | 0.0 | 1°C |
| Saint-Romain-des-Iles | 2 | 7 | 142° SE | aucun | soleil | 0.0 | 0°C |
| Nord du Pont d'Arciat | 2 | 7 | 142° SE | aucun | soleil | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 3° N | aucun | soleil | 0.0 | 1°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 7 | 22° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 7 | 45° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 7 | 22° NNE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 3 | 7 | 22° NNE | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 297° ONO | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 18° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 180° S | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 163° SSE | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 7 | 11° N | aucun | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 3 | 6 | 328° NNO | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 2 | 7 | 346° NNO | aucun | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 343° NNO | aucun | soleil | 0.0 | 5°C |
| Nord du Pont de Chavanay | 2 | 6 | 343° NNO | aucun | soleil | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 101° E | aucun | soleil | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 332° NNO | aucun | soleil | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 115° ESE | aucun | soleil | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 6 | 115° ESE | aucun | soleil | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 344° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 29° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 7 | 54° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 6 | 29° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 6 | 29° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 264° O | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 197° SSO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 163° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 4 | 169° S | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 4° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 338° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 6 | 16 | 39° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 35° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 4 | 10 | 35° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 54° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 5 | 295° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 5 | 295° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 350° N | aucun | soleil-couvert | 0.0 | 2°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 7 | 44° NE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 3 | 6 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 3 | 6 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 286° ONO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 167° SSE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 163° SSE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 12 | 16° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 2 | 8 | 352° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 5 | 13 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 30° NNE | aucun | soleil | 0.0 | 1°C |
| Nord du Pont de Chavanay | 2 | 6 | 30° NNE | aucun | soleil | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 45° NE | aucun | couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 27° NNE | aucun | soleil | 0.0 | 1°C |
| Saint-Romain-des-Iles | 2 | 7 | 149° SSE | aucun | soleil-couvert | 0.0 | -1°C |
| Nord du Pont d'Arciat | 2 | 7 | 149° SSE | aucun | soleil-couvert | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 141° SE | aucun | soleil-couvert | 0.0 | 0°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 3° N | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 2 | 6 | 35° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 5 | 3° N | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 2 | 5 | 3° N | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 255° OSO | aucun | soleil | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 13° NNE | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 139° SE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 139° SE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 174° S | aucun | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 174° S | aucun | soleil | 0.0 | 8°C |
| Cruas - Nuclear Spot | 2 | 7 | 190° S | aucun | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 152° SSE | aucun | soleil | 0.0 | 7°C |
| Nord du Pont de Chavanay | 3 | 10 | 152° SSE | aucun | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 163° SSE | aucun | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 163° SSE | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 6 | 217° SO | aucun | soleil | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 6 | 217° SO | aucun | soleil | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 128° SE | aucun | soleil | 0.0 | 6°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 244° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 5 | 94° E | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 6 | 244° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 244° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 226° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 236° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 169° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 189° S | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 13 | 185° S | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 194° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 4 | 10 | 219° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 19 | 165° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 9 | 19 | 165° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 17 | 177° S | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 20 | 164° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 11 | 169° S | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 11 | 169° S | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 17 | 178° S | aucun | soleil-couvert | 0.0 | 9°C |

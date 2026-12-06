# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 06/12/2026 15:33 (Europe/Paris)
- Fichiers générés le : 2026-12-06T15:34:25+01:00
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

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 40° NE | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 12 | 13 | 27° NNE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 10 | 61° ENE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 10 | 13 | 46° NE | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 0 | 338° NNO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 24° NNE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 9 | 8° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 335° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 7° N | 09h-20h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 349° N | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 13 | 27 | 21° NNE | 08h-20h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 24° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 17 | 32° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 360° N | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 23° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 6 | 10 | 31° NNE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 7 | 10 | 33° NNE | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 351° N | aucun | couvert | 0.0 | 3°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 60° ENE | 08h-12h | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 13 | 18 | 31° NNE | 08h-12h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 11 | 48° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 11 | 14 | 50° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 6 | 336° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 40° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 16° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 353° N | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 15° NNE | 08h-19h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 353° N | aucun | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 11 | 22 | 27° NNE | 09h-14h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 36° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 6 | 12 | 47° NE | aucun | soleil | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 28° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 32° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 5 | 8 | 38° NE | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 9 | 41° NE | aucun | soleil | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 21° NNE | aucun | soleil-couvert | 0.0 | 3°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 231° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 5 | 243° OSO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 3 | 4 | 256° OSO | aucun | couvert | 0.0 | 2°C |
| Plage d'Hermance | 3 | 4 | 203° SSO | aucun | couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 360° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 353° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 34° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 325° NO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 24 | 355° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 354° N | 14h-19h | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 17 | 33 | 5° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 10 | 17 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 15° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 15° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 4 | 59° ENE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 4 | 59° ENE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 3° N | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 217° SO | 12h-20h | pluie | 4.3 | 5°C |
| Plage d'Excenevex | 10 | 13 | 256° OSO | aucun | pluie | 2.2 | 5°C |
| Plage du Vengeron | 7 | 10 | 161° SSE | aucun | pluie | 3.2 | 6°C |
| Plage d'Hermance | 10 | 14 | 195° SSO | aucun | pluie | 3.9 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 130° SE | aucun | pluie | 3.5 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 140° SE | aucun | pluie | 4.9 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 26° NNE | 09h-16h | pluie | 1.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 337° NNO | aucun | pluie | 3.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 21 | 353° N | 08h-20h | pluie | 1.8 | 5°C |
| La Roche-de-Glun - Base Nautique | 9 | 13 | 333° NNO | aucun | pluie | 2.6 | 6°C |
| Cruas - Nuclear Spot | 18 | 35 | 2° N | 08h-17h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 33° NNE | aucun | pluie | 3.2 | 5°C |
| Nord du Pont de Chavanay | 6 | 10 | 33° NNE | aucun | pluie | 3.2 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 79° E | aucun | pluie | 4.6 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 5 | 79° E | aucun | pluie | 4.6 | 4°C |
| Saint-Romain-des-Iles | 13 | 22 | 307° NO | aucun | pluie | 2.8 | 3°C |
| Nord du Pont d'Arciat | 13 | 22 | 307° NO | aucun | pluie | 2.8 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 129° SE | aucun | pluie | 6.5 | 3°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 214° SO | 14h-20h | pluie | 2.3 | 8°C |
| Plage d'Excenevex | 11 | 14 | 202° SSO | aucun | pluie | 1.8 | 8°C |
| Plage du Vengeron | 12 | 16 | 211° SSO | aucun | pluie | 2.2 | 9°C |
| Plage d'Hermance | 12 | 18 | 188° S | aucun | pluie | 2.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 142° SE | aucun | pluie | 1.4 | 8°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 197° SSO | aucun | soleil-couvert | 0.6 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 23 | 19° NNE | 08h-12h | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 360° N | 13h-16h | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 21 | 13° NNE | 08h-13h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 18 | 7° N | aucun | couvert | 0.4 | 8°C |
| Cruas - Nuclear Spot | 14 | 30 | 9° N | 08h-13h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 14 | 17° NNE | aucun | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 7 | 14 | 17° NNE | aucun | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 165° SSE | aucun | pluie | 2.4 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 170° S | aucun | pluie | 1.8 | 8°C |
| Saint-Romain-des-Iles | 5 | 8 | 192° SSO | aucun | pluie | 6.3 | 8°C |
| Nord du Pont d'Arciat | 5 | 8 | 192° SSO | aucun | pluie | 6.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 156° SSE | aucun | pluie | 3.6 | 6°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 23 | 28° NNE | 15h-20h | pluie | 1.4 | 7°C |
| Plage d'Excenevex | 17 | 23 | 28° NNE | 15h-20h | pluie | 1.4 | 7°C |
| Plage du Vengeron | 17 | 23 | 28° NNE | 15h-20h | pluie | 1.4 | 7°C |
| Plage d'Hermance | 17 | 23 | 28° NNE | 15h-20h | pluie | 1.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 18 | 354° N | aucun | pluie | 7.8 | 5°C |
| Lac du Bourget - Cap des Séselets | 11 | 26 | 9° N | aucun | pluie | 8.1 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 30 | 341° NNO | 14h-20h | couvert | 0.9 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 30 | 345° NNO | 13h-20h | pluie | 1.4 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 8° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 1° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 13 | 31 | 15° NNE | 11h-20h | soleil-couvert | 0.6 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 23 | 352° N | 09h-14h | couvert | 0.5 | 6°C |
| Nord du Pont de Chavanay | 11 | 23 | 352° N | 09h-14h | couvert | 0.5 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 342° NNO | aucun | soleil-couvert | 0.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 346° NNO | 09h-14h | couvert | 0.5 | 6°C |
| Saint-Romain-des-Iles | 9 | 18 | 348° NNO | aucun | soleil-couvert | 0.3 | 6°C |
| Nord du Pont d'Arciat | 9 | 18 | 348° NNO | aucun | soleil-couvert | 0.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 354° N | 10h-13h | couvert | 0.1 | 6°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 51° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 9 | 14 | 51° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 14 | 51° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 14 | 51° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 320° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 322° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 20 | 329° NNO | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 21 | 3° N | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 42 | 1° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 18 | 37 | 358° N | 08h-20h | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 17 | 37 | 8° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 30 | 352° N | 08h-20h | couvert | 0.6 | 3°C |
| Nord du Pont de Chavanay | 14 | 30 | 352° N | 08h-20h | couvert | 0.6 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 353° N | 09h-18h | soleil-couvert | 0.5 | 3°C |
| Saint-Cyr-sur-le-Rhône | 13 | 29 | 351° N | 08h-20h | couvert | 0.6 | 3°C |
| Saint-Romain-des-Iles | 11 | 19 | 5° N | 08h-15h | couvert | 0.6 | 2°C |
| Nord du Pont d'Arciat | 11 | 19 | 5° N | 08h-15h | couvert | 0.6 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 25 | 358° N | 10h-17h | couvert | 0.0 | 3°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 1°C |
| Plage d'Excenevex | 11 | 17 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 1°C |
| Plage du Vengeron | 11 | 17 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 1°C |
| Plage d'Hermance | 11 | 17 | 37° NE | 08h-13h | soleil-couvert | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 19 | 16° NNE | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 6 | 18 | 36° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 20 | 356° N | aucun | soleil-couvert | 0.0 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 21 | 353° N | aucun | soleil-couvert | 0.0 | -5°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 36 | 6° N | 08h-20h | soleil | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 14 | 31 | 359° N | 08h-20h | soleil | 0.0 | 2°C |
| Cruas - Nuclear Spot | 16 | 35 | 9° N | 08h-20h | soleil | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 347° NNO | 08h-15h | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 11 | 24 | 347° NNO | 08h-15h | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 347° NNO | 08h-12h | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 345° NNO | 08h-14h | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 8 | 14 | 351° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 8 | 14 | 351° N | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 350° N | aucun | soleil | 0.0 | 1°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 25° NNE | 09h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 14 | 20 | 23° NNE | 10h-20h | soleil-couvert | 0.0 | 1°C |
| Plage du Vengeron | 14 | 20 | 25° NNE | 09h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 14 | 20 | 25° NNE | 09h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 16 | 358° N | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 4 | 14 | 36° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 17 | 6° N | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 357° N | aucun | soleil-couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 8° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 15 | 32 | 4° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 16 | 36 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 345° NNO | 12h-20h | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 10 | 24 | 345° NNO | 12h-20h | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 348° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 339° NNO | 12h-20h | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 9 | 16 | 349° N | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 9 | 16 | 349° N | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 352° N | aucun | soleil-couvert | 0.0 | 2°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 31 | 24° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Plage d'Excenevex | 14 | 27 | 29° NNE | 08h-13h | soleil-couvert | 0.0 | 0°C |
| Plage du Vengeron | 18 | 31 | 24° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Plage d'Hermance | 18 | 31 | 24° NNE | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 335° NNO | aucun | soleil | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 5 | 17 | 32° NNE | aucun | soleil | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 340° NNO | aucun | soleil | 0.6 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 335° NNO | aucun | soleil | 0.6 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 27 | 5° N | aucun | soleil-couvert | 0.0 | 0°C |
| La Roche-de-Glun - Base Nautique | 9 | 24 | 358° N | aucun | soleil | 0.0 | 0°C |
| Cruas - Nuclear Spot | 12 | 34 | 20° NNE | 08h-11h | soleil-couvert | 0.4 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 22 | 352° N | aucun | soleil | 0.0 | 0°C |
| Nord du Pont de Chavanay | 7 | 22 | 352° N | aucun | soleil | 0.0 | 0°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 20 | 334° NNO | aucun | soleil | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 7 | 22 | 342° NNO | aucun | soleil | 0.0 | 0°C |
| Saint-Romain-des-Iles | 11 | 23 | 6° N | aucun | soleil | 0.0 | -1°C |
| Nord du Pont d'Arciat | 11 | 23 | 6° N | aucun | soleil | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 19 | 349° N | aucun | soleil | 0.0 | 0°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 37° NE | aucun | soleil | 0.0 | 0°C |
| Plage d'Excenevex | 7 | 15 | 39° NE | aucun | soleil | 0.0 | 0°C |
| Plage du Vengeron | 7 | 12 | 37° NE | aucun | soleil | 0.0 | 0°C |
| Plage d'Hermance | 7 | 12 | 37° NE | aucun | soleil | 0.0 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 337° NNO | aucun | soleil | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 20° NNE | aucun | soleil | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 171° S | aucun | soleil | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 169° S | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 8° N | aucun | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 340° NNO | aucun | soleil | 0.0 | 2°C |
| Cruas - Nuclear Spot | 7 | 19 | 34° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 9° N | aucun | soleil | 0.0 | 1°C |
| Nord du Pont de Chavanay | 4 | 11 | 9° N | aucun | soleil | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 319° NO | aucun | soleil | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 18° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 2 | 6 | 117° ESE | aucun | soleil | 0.0 | -1°C |
| Nord du Pont d'Arciat | 2 | 6 | 117° ESE | aucun | soleil | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 358° N | aucun | soleil | 0.0 | 0°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 9 | 84° E | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 10 | 47° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 4 | 9 | 84° E | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 9 | 84° E | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 298° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 22° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 161° SSE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 156° SSE | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 12° NNE | aucun | couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 331° NNO | aucun | couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 7 | 16 | 29° NNE | aucun | couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 45° NE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 3 | 9 | 45° NE | aucun | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 48° NE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 39° NE | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 5 | 305° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 5 | 305° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 333° NNO | aucun | couvert | 0.0 | 3°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 109° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 2 | 6 | 53° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 2 | 5 | 109° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 2 | 5 | 109° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 298° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 216° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 121° ESE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 4 | 144° SE | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 360° N | aucun | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 344° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 8 | 19 | 29° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 35° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 4 | 10 | 35° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 25° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 26° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 3 | 7 | 15° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 7 | 15° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 339° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 223° SO | 10h-20h | pluie | 4.0 | 5°C |
| Plage d'Excenevex | 13 | 18 | 229° SO | 09h-20h | pluie | 3.3 | 5°C |
| Plage du Vengeron | 13 | 18 | 223° SO | 10h-20h | pluie | 4.0 | 5°C |
| Plage d'Hermance | 13 | 18 | 223° SO | 10h-20h | pluie | 4.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 167° SSE | aucun | pluie | 3.7 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 225° SO | aucun | pluie | 2.7 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 137° SE | aucun | pluie | 2.8 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 133° SE | aucun | pluie | 2.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 176° S | aucun | couvert | 0.1 | 4°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 195° SSO | aucun | couvert | 0.7 | 4°C |
| Cruas - Nuclear Spot | 3 | 10 | 190° S | aucun | couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 20 | 168° SSE | aucun | couvert | 0.7 | 4°C |
| Nord du Pont de Chavanay | 10 | 20 | 168° SSE | aucun | couvert | 0.7 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 26 | 173° S | 16h-20h | pluie | 2.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 20 | 168° SSE | aucun | pluie | 1.3 | 4°C |
| Saint-Romain-des-Iles | 10 | 19 | 184° S | aucun | pluie | 4.6 | 3°C |
| Nord du Pont d'Arciat | 10 | 19 | 184° S | aucun | pluie | 4.6 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 18 | 171° S | aucun | pluie | 2.7 | 4°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 19 | 30 | 192° SSO | 08h-20h | pluie | 16.2 | 9°C |
| Plage d'Excenevex | 24 | 34 | 218° SO | 08h-20h | pluie | 10.6 | 10°C |
| Plage du Vengeron | 19 | 30 | 192° SSO | 08h-20h | pluie | 16.2 | 9°C |
| Plage d'Hermance | 19 | 30 | 192° SSO | 08h-20h | pluie | 16.2 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 24 | 232° SO | aucun | pluie | 15.1 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 21 | 169° S | aucun | pluie | 9.9 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 17 | 122° ESE | aucun | pluie | 9.7 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 148° SSE | aucun | pluie | 11.2 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 188° S | aucun | couvert | 0.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 200° SSO | 08h-12h | couvert | 0.5 | 9°C |
| Cruas - Nuclear Spot | 4 | 12 | 220° SO | aucun | couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 21 | 163° SSE | aucun | couvert | 0.6 | 10°C |
| Nord du Pont de Chavanay | 10 | 21 | 163° SSE | aucun | couvert | 0.6 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 168° SSE | aucun | couvert | 0.6 | 12°C |
| Saint-Cyr-sur-le-Rhône | 10 | 19 | 167° SSE | aucun | couvert | 0.6 | 10°C |
| Saint-Romain-des-Iles | 17 | 33 | 275° O | 10h-20h | pluie | 2.0 | 11°C |
| Nord du Pont d'Arciat | 17 | 33 | 275° O | 10h-20h | pluie | 2.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 24 | 200° SSO | 08h-14h | pluie | 1.2 | 10°C |

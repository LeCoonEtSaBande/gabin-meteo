# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 09/12/2026 20:09 (Europe/Paris)
- Fichiers générés le : 2026-12-09T20:13:14+01:00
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

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 223° SO | aucun | pluie | 1.3 | 3°C |
| Plage d'Excenevex | 5 | 9 | 214° SO | aucun | pluie | 1.2 | 3°C |
| Plage du Vengeron | 4 | 0 | 231° SO | aucun | pluie | 1.2 | 3°C |
| Plage d'Hermance | 6 | 8 | 206° SSO | aucun | pluie | 1.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 6 | 355° N | aucun | couvert | 0.3 | 4°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 13° NNE | aucun | soleil-couvert | 0.2 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 33 | 352° N | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 332° NNO | 09h-17h | soleil-couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 24 | 11° N | 08h-17h | couvert | 0.3 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 330° NNO | aucun | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 18 | 35 | 18° NNE | 08h-17h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 16° NNE | aucun | couvert | 0.3 | 3°C |
| Nord du Pont de Chavanay | 7 | 12 | 42° NE | aucun | couvert | 0.5 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 3 | 111° ESE | aucun | couvert | 0.9 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 32° NNE | aucun | couvert | 0.9 | 3°C |
| Saint-Romain-des-Iles | 4 | 6 | 227° SO | aucun | couvert | 0.8 | 1°C |
| Nord du Pont d'Arciat | 6 | 8 | 209° SSO | aucun | pluie | 1.3 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 42° NE | aucun | pluie | 2.2 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 22 | 193° SSO | 08h-20h | pluie | 4.6 | 8°C |
| Plage d'Excenevex | 15 | 21 | 199° SSO | 13h-20h | pluie | 3.8 | 9°C |
| Plage du Vengeron | 14 | 19 | 197° SSO | 14h-20h | pluie | 3.9 | 8°C |
| Plage d'Hermance | 16 | 21 | 179° S | 12h-20h | pluie | 5.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 168° SSE | aucun | pluie | 5.5 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 9 | 200° SSO | aucun | pluie | 5.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 19 | 357° N | aucun | pluie | 2.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 317° NO | aucun | pluie | 1.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 14 | 359° N | aucun | soleil-couvert | 0.4 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 317° NO | aucun | soleil-couvert | 0.5 | 10°C |
| Cruas - Nuclear Spot | 11 | 21 | 12° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 3 | 138° SE | aucun | couvert | 0.8 | 8°C |
| Nord du Pont de Chavanay | 2 | 2 | 288° ONO | aucun | pluie | 1.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 170° S | aucun | pluie | 1.5 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 227° SO | aucun | pluie | 1.6 | 8°C |
| Saint-Romain-des-Iles | 7 | 11 | 178° S | aucun | pluie | 2.7 | 10°C |
| Nord du Pont d'Arciat | 7 | 10 | 205° SSO | aucun | pluie | 3.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 4 | 351° N | aucun | pluie | 5.5 | 4°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 211° SSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 8 | 11 | 221° SO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 7 | 9 | 33° NNE | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 7 | 10 | 192° SSO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 301° ONO | aucun | couvert | 0.4 | 8°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 333° NNO | aucun | couvert | 0.2 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 33 | 8° N | 08h-20h | pluie | 1.2 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 1° N | 08h-20h | couvert | 0.8 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 26 | 5° N | 10h-20h | soleil-couvert | 0.1 | 10°C |
| La Roche-de-Glun - Base Nautique | 11 | 19 | 8° N | aucun | soleil-couvert | 0.2 | 10°C |
| Cruas - Nuclear Spot | 14 | 28 | 23° NNE | 12h-18h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 351° N | aucun | couvert | 0.4 | 9°C |
| Nord du Pont de Chavanay | 8 | 15 | 353° N | aucun | couvert | 0.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 337° NNO | aucun | couvert | 0.6 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 360° N | aucun | couvert | 0.9 | 9°C |
| Saint-Romain-des-Iles | 8 | 14 | 323° NO | aucun | couvert | 0.1 | 9°C |
| Nord du Pont d'Arciat | 10 | 15 | 322° NO | aucun | couvert | 0.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 15 | 344° NNO | aucun | couvert | 0.5 | 6°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 69° ENE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 12 | 14 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 3 | 3 | 189° S | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 4 | 6 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 285° ONO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 357° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 19 | 29° NNE | 12h-15h | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 344° NNO | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 357° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 20 | 1° N | 12h-16h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 14 | 29 | 5° N | 08h-20h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 33° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 17 | 33° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 34° NE | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 34° NE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 5 | 8 | 81° E | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 5 | 8 | 81° E | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 13 | 353° N | aucun | couvert | 0.0 | 4°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 14 | 238° OSO | 15h-18h | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 9 | 12 | 229° SO | aucun | couvert | 0.3 | 7°C |
| Plage du Vengeron | 6 | 7 | 184° S | aucun | pluie | 0.7 | 7°C |
| Plage d'Hermance | 8 | 12 | 243° OSO | aucun | couvert | 0.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 357° N | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 344° NNO | aucun | couvert | 0.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 17 | 38° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 10 | 325° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 16 | 345° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 13 | 325° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 9 | 19 | 8° N | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 4 | 171° S | aucun | soleil-couvert | 0.4 | 8°C |
| Nord du Pont de Chavanay | 2 | 4 | 171° S | aucun | soleil-couvert | 0.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 2 | 203° SSO | aucun | couvert | 0.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 2 | 2 | 203° SSO | aucun | couvert | 0.5 | 9°C |
| Saint-Romain-des-Iles | 8 | 12 | 180° S | aucun | pluie | 1.7 | 7°C |
| Nord du Pont d'Arciat | 8 | 12 | 180° S | aucun | pluie | 1.7 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 80° E | aucun | pluie | 1.6 | 5°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 204° SSO | 08h-13h | pluie | 7.1 | 10°C |
| Plage d'Excenevex | 14 | 18 | 199° SSO | 08h-13h | pluie | 6.5 | 10°C |
| Plage du Vengeron | 12 | 16 | 206° SSO | 08h-13h | pluie | 6.3 | 10°C |
| Plage d'Hermance | 10 | 16 | 185° S | aucun | pluie | 8.5 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 10 | 126° SE | aucun | pluie | 11.6 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 112° ESE | aucun | pluie | 13.7 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 24 | 19° NNE | 08h-13h | pluie | 11.5 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 355° N | aucun | pluie | 11.8 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 15° NNE | 13h-18h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 19° NNE | aucun | couvert | 0.3 | 9°C |
| Cruas - Nuclear Spot | 11 | 26 | 25° NNE | 14h-20h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 17° NNE | aucun | couvert | 0.9 | 8°C |
| Nord du Pont de Chavanay | 5 | 13 | 17° NNE | aucun | couvert | 0.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 44° NE | aucun | pluie | 1.5 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 10° N | aucun | pluie | 1.2 | 7°C |
| Saint-Romain-des-Iles | 2 | 4 | 186° S | aucun | pluie | 5.4 | 8°C |
| Nord du Pont d'Arciat | 2 | 4 | 186° S | aucun | pluie | 5.4 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 63° ENE | aucun | pluie | 3.5 | 7°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Plage d'Excenevex | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Plage du Vengeron | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Plage d'Hermance | 7 | 12 | 240° OSO | aucun | pluie | 3.6 | 12°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 135° SE | aucun | pluie | 4.5 | 11°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 101° E | aucun | pluie | 1.2 | 12°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 14 | 331° NNO | aucun | couvert | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 349° N | aucun | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 6° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 344° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 12 | 27 | 7° N | 08h-12h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 1° N | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 4 | 10 | 1° N | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 230° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 360° N | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 2 | 4 | 295° ONO | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 2 | 4 | 295° ONO | aucun | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 340° NNO | aucun | couvert | 0.0 | 9°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 240° OSO | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Excenevex | 7 | 9 | 231° SO | aucun | couvert | 0.0 | 10°C |
| Plage du Vengeron | 8 | 11 | 240° OSO | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 8 | 11 | 240° OSO | aucun | soleil-couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 192° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 261° O | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 189° S | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 208° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 24 | 190° S | aucun | couvert | 0.3 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 28 | 191° S | 09h-20h | couvert | 0.1 | 10°C |
| Cruas - Nuclear Spot | 5 | 11 | 218° SO | aucun | couvert | 0.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 175° S | 11h-20h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 13 | 29 | 175° S | 11h-20h | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 176° S | 12h-20h | couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 177° S | 11h-20h | couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 4 | 8 | 197° SSO | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 4 | 8 | 197° SSO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 24 | 187° S | 15h-20h | couvert | 0.0 | 11°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 221° SO | aucun | pluie | 3.6 | 6°C |
| Plage d'Excenevex | 9 | 13 | 244° OSO | aucun | pluie | 4.8 | 7°C |
| Plage du Vengeron | 8 | 13 | 221° SO | aucun | pluie | 3.6 | 6°C |
| Plage d'Hermance | 8 | 13 | 221° SO | aucun | pluie | 3.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 100° E | aucun | pluie | 12.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 130° SE | aucun | pluie | 9.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 9° N | aucun | pluie | 6.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 173° S | aucun | pluie | 6.6 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 15 | 21° NNE | aucun | pluie | 1.2 | 9°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 36° NE | aucun | pluie | 1.8 | 9°C |
| Cruas - Nuclear Spot | 7 | 17 | 11° N | aucun | soleil-couvert | 0.6 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 11 | 94° E | aucun | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 3 | 11 | 94° E | aucun | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 21 | 344° NNO | aucun | pluie | 1.2 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 102° ESE | aucun | pluie | 1.2 | 8°C |
| Saint-Romain-des-Iles | 9 | 22 | 294° ONO | aucun | pluie | 1.8 | 8°C |
| Nord du Pont d'Arciat | 9 | 22 | 294° ONO | aucun | pluie | 1.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 19 | 346° NNO | aucun | pluie | 1.2 | 8°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 9 | 53° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 10 | 26° NNE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 9 | 53° NE | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 9 | 53° NE | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 113° ESE | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 14° NNE | aucun | pluie | 1.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 20 | 163° SSE | aucun | pluie | 1.5 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 18 | 162° SSE | aucun | pluie | 2.4 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 13 | 232° SO | aucun | couvert | 0.7 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 222° SO | aucun | couvert | 0.7 | 10°C |
| Cruas - Nuclear Spot | 3 | 9 | 215° SO | aucun | pluie | 1.4 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 181° S | aucun | couvert | 0.1 | 9°C |
| Nord du Pont de Chavanay | 9 | 21 | 181° S | aucun | couvert | 0.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 166° SSE | 10h-13h | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 21 | 171° S | aucun | couvert | 0.1 | 9°C |
| Saint-Romain-des-Iles | 7 | 13 | 191° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 7 | 13 | 191° S | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 147° SSE | aucun | soleil-couvert | 0.0 | 9°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 223° SO | aucun | soleil-couvert | 0.1 | 7°C |
| Plage d'Excenevex | 10 | 15 | 226° SO | aucun | soleil-couvert | 0.1 | 7°C |
| Plage du Vengeron | 9 | 13 | 223° SO | aucun | soleil-couvert | 0.1 | 7°C |
| Plage d'Hermance | 9 | 13 | 223° SO | aucun | soleil-couvert | 0.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 140° SE | aucun | couvert | 0.1 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 184° S | aucun | couvert | 0.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 9° N | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 2° N | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 13° NNE | aucun | soleil-couvert | 0.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 7° N | aucun | soleil-couvert | 0.1 | 9°C |
| Cruas - Nuclear Spot | 10 | 22 | 12° NNE | aucun | soleil-couvert | 0.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 356° N | aucun | couvert | 0.3 | 8°C |
| Nord du Pont de Chavanay | 5 | 12 | 356° N | aucun | couvert | 0.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 340° NNO | aucun | pluie | 0.5 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 343° NNO | aucun | couvert | 0.3 | 8°C |
| Saint-Romain-des-Iles | 6 | 9 | 283° ONO | aucun | couvert | 0.3 | 6°C |
| Nord du Pont d'Arciat | 6 | 9 | 283° ONO | aucun | couvert | 0.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 311° NO | aucun | couvert | 0.2 | 8°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 202° SSO | 08h-20h | pluie | 7.0 | 6°C |
| Plage d'Excenevex | 19 | 26 | 214° SO | 08h-20h | pluie | 3.9 | 7°C |
| Plage du Vengeron | 14 | 20 | 202° SSO | 08h-20h | pluie | 7.0 | 6°C |
| Plage d'Hermance | 14 | 20 | 202° SSO | 08h-20h | pluie | 7.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 16 | 181° S | aucun | pluie | 10.4 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 14 | 186° S | aucun | pluie | 10.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 12 | 108° ESE | aucun | pluie | 14.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 111° ESE | aucun | pluie | 13.5 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 20 | 213° SSO | aucun | pluie | 2.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 12 | 28 | 214° SO | aucun | pluie | 3.6 | 9°C |
| Cruas - Nuclear Spot | 3 | 9 | 223° SO | aucun | pluie | 1.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 24 | 153° SSE | aucun | pluie | 5.5 | 8°C |
| Nord du Pont de Chavanay | 7 | 24 | 153° SSE | aucun | pluie | 5.5 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 27 | 165° SSE | aucun | pluie | 3.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 23 | 168° SSE | aucun | pluie | 6.1 | 8°C |
| Saint-Romain-des-Iles | 8 | 18 | 207° SSO | aucun | pluie | 2.5 | 7°C |
| Nord du Pont d'Arciat | 8 | 18 | 207° SSO | aucun | pluie | 2.5 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 22 | 212° SSO | aucun | pluie | 5.8 | 8°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 27 | 199° SSO | 08h-20h | pluie | 19.8 | 5°C |
| Plage d'Excenevex | 21 | 30 | 217° SO | 08h-20h | pluie | 15.2 | 6°C |
| Plage du Vengeron | 17 | 27 | 199° SSO | 08h-20h | pluie | 19.8 | 5°C |
| Plage d'Hermance | 17 | 27 | 199° SSO | 08h-20h | pluie | 19.8 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 20 | 191° S | aucun | pluie | 21.8 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 23 | 217° SO | aucun | pluie | 23.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 19 | 334° NNO | aucun | pluie | 14.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 16 | 130° SE | aucun | pluie | 14.2 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 184° S | aucun | pluie | 6.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 23 | 185° S | aucun | pluie | 7.6 | 8°C |
| Cruas - Nuclear Spot | 8 | 19 | 195° SSO | aucun | pluie | 6.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 176° S | aucun | pluie | 17.6 | 8°C |
| Nord du Pont de Chavanay | 8 | 20 | 176° S | aucun | pluie | 17.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 197° SSO | aucun | pluie | 12.5 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 178° S | aucun | pluie | 14.6 | 8°C |
| Saint-Romain-des-Iles | 7 | 18 | 229° SO | aucun | pluie | 12.7 | 6°C |
| Nord du Pont d'Arciat | 7 | 18 | 229° SO | aucun | pluie | 12.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 19 | 227° SO | aucun | pluie | 12.9 | 6°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 23 | 221° SO | 10h-20h | pluie | 15.9 | 8°C |
| Plage d'Excenevex | 23 | 32 | 232° SO | 09h-20h | pluie | 14.3 | 9°C |
| Plage du Vengeron | 15 | 23 | 221° SO | 10h-20h | pluie | 15.9 | 8°C |
| Plage d'Hermance | 15 | 23 | 221° SO | 10h-20h | pluie | 15.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 29 | 214° SO | aucun | pluie | 14.6 | 6°C |
| Lac du Bourget - Cap des Séselets | 11 | 36 | 214° SO | 12h-15h | pluie | 3.8 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 133° SE | aucun | pluie | 9.1 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 122° ESE | aucun | pluie | 9.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 185° S | 08h-14h | pluie | 2.7 | 12°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 191° S | 08h-15h | pluie | 2.6 | 11°C |
| Cruas - Nuclear Spot | 13 | 29 | 180° S | 10h-15h | pluie | 2.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 172° S | 08h-13h | pluie | 3.0 | 10°C |
| Nord du Pont de Chavanay | 14 | 31 | 172° S | 08h-13h | pluie | 3.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 36 | 174° S | 08h-11h | pluie | 2.4 | 10°C |
| Saint-Cyr-sur-le-Rhône | 14 | 32 | 170° S | 08h-12h | pluie | 2.5 | 10°C |
| Saint-Romain-des-Iles | 11 | 21 | 268° O | aucun | pluie | 12.0 | 7°C |
| Nord du Pont d'Arciat | 11 | 21 | 268° O | aucun | pluie | 12.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 23 | 143° SE | aucun | pluie | 6.6 | 9°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 204° SSO | 12h-20h | pluie | 3.0 | 4°C |
| Plage d'Excenevex | 15 | 21 | 208° SSO | 12h-20h | pluie | 2.0 | 5°C |
| Plage du Vengeron | 12 | 16 | 204° SSO | 12h-20h | pluie | 3.0 | 4°C |
| Plage d'Hermance | 12 | 16 | 204° SSO | 12h-20h | pluie | 3.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 113° ESE | aucun | pluie | 8.8 | 1°C |
| Lac du Bourget - Cap des Séselets | 5 | 16 | 185° S | aucun | pluie | 7.6 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 4° N | aucun | pluie | 4.7 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 184° S | aucun | pluie | 3.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 170° S | aucun | pluie | 1.8 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 182° S | aucun | pluie | 3.6 | 7°C |
| Cruas - Nuclear Spot | 3 | 10 | 156° SSE | aucun | soleil-couvert | 0.6 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 176° S | aucun | pluie | 3.0 | 7°C |
| Nord du Pont de Chavanay | 5 | 13 | 176° S | aucun | pluie | 3.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 173° S | aucun | pluie | 3.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 183° S | aucun | pluie | 1.8 | 7°C |
| Saint-Romain-des-Iles | 8 | 20 | 292° ONO | aucun | pluie | 4.8 | 7°C |
| Nord du Pont d'Arciat | 8 | 20 | 292° ONO | aucun | pluie | 4.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 174° S | aucun | pluie | 6.9 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 24 | 202° SSO | 08h-13h | pluie | 1.2 |  |
| Plage d'Excenevex | 18 | 26 | 202° SSO | 08h-13h | couvert | 0.6 |  |
| Plage du Vengeron | 15 | 24 | 202° SSO | 08h-13h | pluie | 1.2 |  |
| Plage d'Hermance | 15 | 24 | 202° SSO | 08h-13h | pluie | 1.2 |  |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 199° SSO | aucun | pluie | 1.2 |  |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 202° SSO | aucun | pluie | 1.8 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 14 | 146° SE | aucun | pluie | 1.2 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 143° SE | aucun | couvert | 0.6 |  |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 185° S | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 18 | 176° S | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 5 | 13 | 194° SSO | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 5 | 20 | 172° S | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 5 | 20 | 172° S | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 16 | 207° SSO | aucun | soleil-couvert | 0.6 |  |
| Saint-Cyr-sur-le-Rhône | 5 | 20 | 200° SSO | aucun | soleil-couvert | 0.6 |  |
| Saint-Romain-des-Iles | 5 | 10 | 217° SO | aucun | couvert | 0.6 |  |
| Nord du Pont d'Arciat | 5 | 10 | 217° SO | aucun | couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 12 | 77° ENE | aucun | pluie | 7.2 |  |

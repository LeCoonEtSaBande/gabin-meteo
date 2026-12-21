# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 22/12/2026 00:41 (Europe/Paris)
- Fichiers générés le : 2026-12-22T00:44:50+01:00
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

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 228° SO | 12h-15h | couvert | 0.7 | 6°C |
| Plage d'Excenevex | 7 | 10 | 240° OSO | aucun | pluie | 2.6 | 7°C |
| Plage du Vengeron | 8 | 11 | 225° SO | aucun | pluie | 2.8 | 6°C |
| Plage d'Hermance | 9 | 12 | 217° SO | aucun | pluie | 3.1 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 165° SSE | aucun | pluie | 3.8 | 6°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 213° SSO | aucun | pluie | 7.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 356° N | 15h-20h | pluie | 2.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 350° N | aucun | pluie | 6.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 24 | 8° N | 17h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 350° N | aucun | couvert | 0.3 | 9°C |
| Cruas - Nuclear Spot | 12 | 24 | 21° NNE | aucun | couvert | 0.1 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 20 | 336° NNO | aucun | couvert | 0.6 | 10°C |
| Nord du Pont de Chavanay | 9 | 17 | 330° NNO | aucun | pluie | 1.2 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 24 | 175° S | aucun | couvert | 0.2 | 10°C |
| Saint-Cyr-sur-le-Rhône | 8 | 24 | 217° SO | aucun | couvert | 0.8 | 10°C |
| Saint-Romain-des-Iles | 12 | 19 | 309° NO | 16h-19h | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 12 | 20 | 311° NO | 15h-20h | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 26 | 200° SSO | aucun | pluie | 2.5 | 8°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 191° S | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 206° SSO | aucun | couvert | 0.2 | 8°C |
| Plage du Vengeron | 4 | 5 | 193° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 177° S | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 309° NO | aucun | couvert | 0.1 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 331° NNO | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 27 | 1° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 27 | 359° N | 09h-19h | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 29 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 5° N | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 18 | 34 | 10° N | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 343° NNO | 12h-16h | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 10 | 18 | 342° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 335° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 2° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 7 | 12 | 333° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 9 | 14 | 335° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 13 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 211° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 81° E | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 207° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 4 | 6 | 219° SO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 54° NE | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 48° NE | aucun | soleil | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 36° NE | 12h-15h | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 346° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 30 | 9° N | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 22 | 15° NNE | 08h-20h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 22 | 43 | 4° N | 08h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 11° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 10 | 18 | 11° N | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 14 | 9° N | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 14 | 9° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 8 | 175° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 4 | 8 | 175° S | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 6° N | aucun | couvert | 0.0 | 7°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 216° SO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 3 | 170° S | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 2 | 3 | 308° NO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 118° ESE | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 2 | 108° ESE | aucun | soleil | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 339° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 14 | 352° N | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 356° N | 11h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 330° NNO | 13h-20h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 29 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 31° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 9 | 16 | 31° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 14° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 14° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 5 | 9 | 35° NE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 9 | 35° NE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 315° NO | aucun | couvert | 0.0 | 5°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 273° O | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 273° O | aucun | soleil | 0.0 | 7°C |
| Plage du Vengeron | 4 | 6 | 273° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 273° O | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 113° ESE | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 108° ESE | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 11 | 128° SE | aucun | soleil | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 8 | 223° SO | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 16 | 19° NNE | aucun | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 331° NNO | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 5 | 13 | 35° NE | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 9 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 9 | 102° ESE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 7 | 109° ESE | aucun | soleil | 0.0 | 6°C |
| Nord du Pont d'Arciat | 3 | 7 | 109° ESE | aucun | soleil | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 8 | 146° SE | aucun | soleil-couvert | 0.0 | 6°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 18 | 264° O | aucun | pluie | 4.8 | 5°C |
| Plage d'Excenevex | 10 | 18 | 264° O | aucun | pluie | 4.8 | 5°C |
| Plage du Vengeron | 10 | 18 | 264° O | aucun | pluie | 4.8 | 5°C |
| Plage d'Hermance | 10 | 18 | 264° O | aucun | pluie | 4.8 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 337° NNO | aucun | pluie | 12.4 | 0°C |
| Lac du Bourget - Cap des Séselets | 8 | 21 | 261° O | aucun | pluie | 16.6 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 33 | 341° NNO | 12h-20h | pluie | 7.9 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 41 | 352° N | 13h-20h | pluie | 5.6 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 30 | 2° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 1° N | 12h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 13 | 29 | 9° N | 09h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 339° NNO | aucun | couvert | 0.6 | 6°C |
| Nord du Pont de Chavanay | 8 | 17 | 339° NNO | aucun | couvert | 0.6 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 330° NNO | aucun | couvert | 0.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 330° NNO | aucun | couvert | 0.6 | 6°C |
| Saint-Romain-des-Iles | 11 | 18 | 315° NO | 08h-11h | couvert | 0.4 | 6°C |
| Nord du Pont d'Arciat | 11 | 18 | 315° NO | 08h-11h | couvert | 0.4 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 19 | 340° NNO | aucun | couvert | 0.3 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 8 | 10 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 8 | 10 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 8 | 10 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 317° NO | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 309° NO | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 12 | 337° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 10 | 7° N | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 5° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 360° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 9 | 24 | 19° NNE | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 21° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 5 | 13 | 21° NNE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 8° N | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 16° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 7 | 36° NE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 7 | 36° NE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 358° N | aucun | soleil-couvert | 0.0 | 4°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 203° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 3 | 7 | 31° NNE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 6 | 203° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 4 | 6 | 203° SSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 223° SO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 193° SSO | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 4° N | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 315° NO | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 359° N | aucun | couvert | 0.1 | 6°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 327° NNO | aucun | couvert | 0.1 | 6°C |
| Cruas - Nuclear Spot | 4 | 8 | 24° NNE | aucun | pluie | 0.5 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 5 | 335° NNO | aucun | couvert | 0.7 | 5°C |
| Nord du Pont de Chavanay | 2 | 5 | 335° NNO | aucun | couvert | 0.7 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 279° O | aucun | pluie | 1.3 | 3°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 335° NNO | aucun | couvert | 0.7 | 4°C |
| Saint-Romain-des-Iles | 2 | 6 | 144° SE | aucun | pluie | 2.2 | 2°C |
| Nord du Pont d'Arciat | 2 | 6 | 144° SE | aucun | pluie | 2.2 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 324° NO | aucun | couvert | 0.7 | 4°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 17 | 250° OSO | aucun | soleil-couvert | 0.7 | 6°C |
| Plage d'Excenevex | 7 | 17 | 241° OSO | aucun | soleil-couvert | 0.7 | 7°C |
| Plage du Vengeron | 9 | 17 | 250° OSO | aucun | soleil-couvert | 0.7 | 6°C |
| Plage d'Hermance | 9 | 17 | 250° OSO | aucun | soleil-couvert | 0.7 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 155° SSE | aucun | pluie | 1.4 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 244° OSO | aucun | pluie | 3.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 21 | 183° S | aucun | pluie | 7.3 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 193° SSO | aucun | pluie | 8.5 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 187° S | 14h-20h | soleil-couvert | 0.2 | 8°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 188° S | 12h-20h | soleil-couvert | 0.7 | 8°C |
| Cruas - Nuclear Spot | 8 | 19 | 190° S | aucun | soleil-couvert | 0.8 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 176° S | 12h-20h | soleil-couvert | 0.4 | 8°C |
| Nord du Pont de Chavanay | 12 | 27 | 176° S | 12h-20h | soleil-couvert | 0.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 30 | 171° S | 13h-20h | soleil-couvert | 0.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 176° S | 12h-20h | soleil-couvert | 0.2 | 8°C |
| Saint-Romain-des-Iles | 11 | 21 | 174° S | 17h-20h | couvert | 0.2 | 7°C |
| Nord du Pont d'Arciat | 11 | 21 | 174° S | 17h-20h | couvert | 0.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 29 | 189° S | 15h-20h | soleil-couvert | 0.3 | 8°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 11 | 249° OSO | aucun | pluie | 10.2 | 2°C |
| Plage d'Excenevex | 5 | 11 | 252° OSO | aucun | pluie | 13.8 | 3°C |
| Plage du Vengeron | 6 | 11 | 249° OSO | aucun | pluie | 10.2 | 2°C |
| Plage d'Hermance | 6 | 11 | 249° OSO | aucun | pluie | 10.2 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 123° ESE | aucun | pluie | 16.8 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 122° ESE | aucun | pluie | 9.6 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 22 | 172° S | aucun | pluie | 6.1 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 20 | 174° S | aucun | pluie | 6.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 169° S | aucun | pluie | 1.8 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 176° S | aucun | pluie | 1.2 | 6°C |
| Cruas - Nuclear Spot | 6 | 19 | 183° S | aucun | pluie | 1.8 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 159° SSE | aucun | pluie | 5.4 | 6°C |
| Nord du Pont de Chavanay | 8 | 17 | 159° SSE | aucun | pluie | 5.4 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 171° S | aucun | pluie | 2.4 | 6°C |
| Saint-Cyr-sur-le-Rhône | 8 | 17 | 158° SSE | aucun | pluie | 3.0 | 6°C |
| Saint-Romain-des-Iles | 6 | 11 | 168° SSE | aucun | pluie | 1.2 | 6°C |
| Nord du Pont d'Arciat | 6 | 11 | 168° SSE | aucun | pluie | 1.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 182° S | aucun | pluie | 1.2 | 6°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 211° SSO | aucun | soleil-couvert | 0.8 | 2°C |
| Plage d'Excenevex | 11 | 16 | 226° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 8 | 12 | 211° SSO | aucun | soleil-couvert | 0.8 | 2°C |
| Plage d'Hermance | 8 | 12 | 211° SSO | aucun | soleil-couvert | 0.8 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 284° ONO | aucun | soleil-couvert | 0.8 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 210° SSO | aucun | pluie | 1.5 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 15 | 353° N | aucun | soleil-couvert | 0.7 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 351° N | aucun | soleil-couvert | 0.7 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 9° N | aucun | soleil-couvert | 0.7 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 5° N | aucun | soleil | 0.8 | 4°C |
| Cruas - Nuclear Spot | 6 | 15 | 27° NNE | aucun | pluie | 3.7 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 24° NNE | aucun | pluie | 1.2 | 4°C |
| Nord du Pont de Chavanay | 4 | 11 | 24° NNE | aucun | pluie | 1.2 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 333° NNO | aucun | pluie | 1.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 358° N | aucun | pluie | 1.0 | 4°C |
| Saint-Romain-des-Iles | 7 | 13 | 275° O | aucun | pluie | 1.4 | 3°C |
| Nord du Pont d'Arciat | 7 | 13 | 275° O | aucun | pluie | 1.4 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 12 | 303° ONO | aucun | soleil-couvert | 0.8 | 4°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 10 | 21° NNE | aucun | pluie | 1.2 | 2°C |
| Plage d'Excenevex | 6 | 11 | 9° N | aucun | couvert | 0.0 | 2°C |
| Plage du Vengeron | 4 | 10 | 21° NNE | aucun | pluie | 1.2 | 2°C |
| Plage d'Hermance | 4 | 10 | 21° NNE | aucun | pluie | 1.2 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 348° NNO | aucun | couvert | 0.6 | -2°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 4° N | aucun | soleil-couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 24 | 338° NNO | aucun | pluie | 1.8 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 26 | 338° NNO | aucun | pluie | 1.2 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 6° N | 09h-20h | soleil-couvert | 0.5 | 2°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 3° N | 08h-20h | soleil-couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 12 | 27 | 16° NNE | 12h-20h | soleil-couvert | 0.2 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 20 | 354° N | aucun | pluie | 1.2 | 2°C |
| Nord du Pont de Chavanay | 10 | 20 | 354° N | aucun | pluie | 1.2 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 19 | 348° NNO | aucun | pluie | 1.8 | 1°C |
| Saint-Cyr-sur-le-Rhône | 9 | 21 | 347° NNO | aucun | pluie | 1.8 | 2°C |
| Saint-Romain-des-Iles | 8 | 14 | 326° NO | aucun | couvert | 0.6 | 2°C |
| Nord du Pont d'Arciat | 8 | 14 | 326° NO | aucun | couvert | 0.6 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 19 | 350° N | aucun | couvert | 0.6 | 2°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 14 | 43° NE | aucun | soleil | 0.0 | 1°C |
| Plage d'Excenevex | 8 | 13 | 20° NNE | aucun | soleil | 0.0 | 0°C |
| Plage du Vengeron | 8 | 14 | 43° NE | aucun | soleil | 0.0 | 1°C |
| Plage d'Hermance | 8 | 14 | 43° NE | aucun | soleil | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 5 | 82° E | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 33° NNE | aucun | soleil-couvert | 0.0 | -2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 212° SSO | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 11 | 178° S | aucun | soleil-couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 7° N | aucun | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 7 | 17 | 2° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 10 | 24 | 15° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 32° NNE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont de Chavanay | 4 | 10 | 32° NNE | aucun | couvert | 0.0 | 0°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 51° NE | aucun | couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 32° NNE | aucun | couvert | 0.0 | 0°C |
| Saint-Romain-des-Iles | 3 | 7 | 205° SSO | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 3 | 7 | 205° SSO | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 111° ESE | aucun | couvert | 0.0 | 1°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 10 | 31° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 6 | 10 | 34° NE | aucun | soleil | 0.0 | 1°C |
| Plage du Vengeron | 5 | 10 | 31° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 5 | 10 | 31° NNE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 315° NO | aucun | soleil | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 27° NNE | aucun | soleil | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 9 | 360° N | aucun | soleil | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 7 | 152° SSE | aucun | soleil | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 17 | 7° N | aucun | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 13 | 347° NNO | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 7 | 18 | 11° N | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 18° NNE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 10 | 18° NNE | aucun | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 315° NO | aucun | soleil | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 4° N | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 7 | 49° NE | aucun | soleil | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 7 | 49° NE | aucun | soleil | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 352° N | aucun | soleil | 0.0 | 2°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 3 | 7 | 28° NNE | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 2 | 5 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 2 | 5 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 303° ONO | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 189° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 249° OSO | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 356° N | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 341° NNO | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 11 | 26 | 18° NNE | 10h-13h | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 4 | 11 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 49° NE | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 27° NNE | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 3 | 7 | 153° SSE | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 3 | 7 | 153° SSE | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 15° NNE | aucun | couvert | 0.0 |  |

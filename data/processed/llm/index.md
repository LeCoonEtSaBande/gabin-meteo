# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 07/12/2026 00:28 (Europe/Paris)
- Fichiers générés le : 2026-12-07T00:29:15+01:00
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

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 56° NE | 08h-13h | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 13 | 18 | 31° NNE | 08h-13h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 12 | 49° NE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 11 | 14 | 46° NE | 08h-11h | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 6 | 335° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 11 | 39° NE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 21° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 357° N | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 15° NNE | 08h-20h | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 353° N | aucun | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 11 | 22 | 24° NNE | 08h-13h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 10 | 34° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 6 | 11 | 36° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 10° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 36° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 3 | 5 | 45° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 4 | 7 | 43° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 355° N | aucun | soleil-couvert | 0.0 | 2°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 257° OSO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 5 | 214° SO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 2 | 3 | 239° OSO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 2 | 2 | 180° S | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 348° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 353° N | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 35° NE | 14h-17h | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 327° NNO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 6° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 336° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 16 | 32 | 18° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 11 | 6° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 8 | 15 | 24° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 337° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 29° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 4 | 360° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 4 | 6 | 78° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 357° N | aucun | soleil-couvert | 0.0 | 4°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 232° SO | 17h-20h | couvert | 0.4 | 4°C |
| Plage d'Excenevex | 6 | 7 | 268° O | aucun | pluie | 1.2 | 4°C |
| Plage du Vengeron | 5 | 6 | 187° S | aucun | pluie | 1.2 | 4°C |
| Plage d'Hermance | 9 | 14 | 235° SO | aucun | pluie | 1.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 270° O | aucun | pluie | 1.4 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 6 | 11° N | aucun | pluie | 1.6 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 24 | 29° NNE | 08h-18h | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 337° NNO | aucun | pluie | 0.8 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 24 | 9° N | 08h-20h | couvert | 0.2 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 360° N | aucun | couvert | 0.3 | 5°C |
| Cruas - Nuclear Spot | 21 | 40 | 4° N | 08h-20h | couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 14 | 43° NE | aucun | pluie | 1.2 | 4°C |
| Nord du Pont de Chavanay | 9 | 14 | 43° NE | aucun | pluie | 1.2 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 36° NE | aucun | pluie | 1.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 36° NE | aucun | pluie | 1.2 | 2°C |
| Saint-Romain-des-Iles | 7 | 10 | 180° S | aucun | pluie | 2.2 | 2°C |
| Nord du Pont d'Arciat | 7 | 10 | 180° S | aucun | pluie | 2.2 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 129° SE | aucun | pluie | 2.7 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 214° SO | 13h-20h | pluie | 2.7 | 8°C |
| Plage d'Excenevex | 13 | 17 | 204° SSO | aucun | pluie | 2.2 | 8°C |
| Plage du Vengeron | 6 | 8 | 180° S | aucun | pluie | 3.0 | 9°C |
| Plage d'Hermance | 11 | 16 | 182° S | aucun | pluie | 2.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 90° E | aucun | pluie | 3.2 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 110° ESE | aucun | pluie | 3.8 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 21 | 9° N | 08h-13h | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 352° N | 09h-15h | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 17 | 10° N | 08h-11h | couvert | 0.2 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 14 | 6° N | aucun | couvert | 0.5 | 6°C |
| Cruas - Nuclear Spot | 13 | 24 | 14° NNE | 08h-20h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 11 | 37° NE | aucun | couvert | 0.8 | 5°C |
| Nord du Pont de Chavanay | 7 | 11 | 37° NE | aucun | couvert | 0.8 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 2 | 186° S | aucun | couvert | 0.7 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 2 | 186° S | aucun | couvert | 0.7 | 4°C |
| Saint-Romain-des-Iles | 6 | 9 | 189° S | aucun | pluie | 2.1 | 4°C |
| Nord du Pont d'Arciat | 6 | 9 | 189° S | aucun | pluie | 2.1 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 100° E | aucun | pluie | 1.3 | 3°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 15 | 22° NNE | aucun | couvert | 0.2 | 9°C |
| Plage d'Excenevex | 9 | 15 | 22° NNE | aucun | couvert | 0.1 | 9°C |
| Plage du Vengeron | 9 | 15 | 22° NNE | aucun | couvert | 0.3 | 10°C |
| Plage d'Hermance | 9 | 15 | 22° NNE | aucun | couvert | 0.2 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 317° NO | aucun | pluie | 2.1 | 9°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 339° NNO | aucun | pluie | 1.2 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 9° N | 08h-20h | orage | 11.4 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 23 | 2° N | 08h-19h | pluie | 4.2 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 30 | 6° N | 12h-20h | soleil | 0.7 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 7° N | 13h-20h | soleil | 0.5 | 10°C |
| Cruas - Nuclear Spot | 10 | 26 | 7° N | aucun | pluie | 1.2 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 23 | 357° N | aucun | pluie | 3.0 | 10°C |
| Nord du Pont de Chavanay | 9 | 23 | 357° N | aucun | pluie | 3.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 19 | 331° NNO | aucun | pluie | 3.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 9 | 23 | 347° NNO | aucun | pluie | 2.7 | 9°C |
| Saint-Romain-des-Iles | 10 | 19 | 309° NO | aucun | pluie | 1.2 | 9°C |
| Nord du Pont d'Arciat | 10 | 19 | 309° NO | aucun | pluie | 1.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 338° NNO | aucun | pluie | 3.0 | 9°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 45° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 6 | 10 | 45° NE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 6 | 10 | 45° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 6 | 10 | 45° NE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 327° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 338° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 18 | 324° NO | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 18 | 360° N | aucun | soleil | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 34 | 3° N | 08h-20h | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 32 | 360° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 17 | 37 | 10° N | 08h-20h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 26 | 351° N | 11h-16h | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 26 | 351° N | 11h-16h | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 351° N | aucun | soleil | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 349° N | 11h-14h | soleil | 0.0 | 5°C |
| Saint-Romain-des-Iles | 8 | 15 | 356° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 8 | 15 | 356° N | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 352° N | aucun | soleil | 0.0 | 5°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 17° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 6 | 9 | 17° NNE | aucun | soleil | 0.0 | 2°C |
| Plage du Vengeron | 6 | 9 | 17° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 6 | 9 | 17° NNE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 326° NO | aucun | soleil | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 328° NNO | aucun | soleil | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 343° NNO | aucun | soleil | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 49° NE | aucun | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 12° NNE | 08h-17h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 12° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 11 | 26 | 17° NNE | 08h-19h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 9° N | aucun | soleil | 0.0 | 5°C |
| Nord du Pont de Chavanay | 7 | 16 | 9° N | aucun | soleil | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 12 | 15° NNE | aucun | soleil | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 2° N | aucun | soleil | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 19° NNE | aucun | soleil | 0.0 | 5°C |
| Nord du Pont d'Arciat | 2 | 6 | 19° NNE | aucun | soleil | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 352° N | aucun | soleil-couvert | 0.0 | 4°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 198° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 8 | 225° SO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 8 | 198° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 8 | 198° SSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 190° S | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 201° SSO | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 359° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 15 | 345° NNO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 8° N | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 357° N | aucun | couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 12 | 27 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 355° N | aucun | couvert | 0.6 | 7°C |
| Nord du Pont de Chavanay | 4 | 11 | 355° N | aucun | couvert | 0.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 80° E | aucun | couvert | 0.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 342° NNO | aucun | couvert | 0.6 | 7°C |
| Saint-Romain-des-Iles | 3 | 6 | 289° ONO | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 3 | 6 | 289° ONO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 331° NNO | aucun | pluie | 1.8 | 5°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 9 | 63° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 8 | 10 | 49° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 8 | 9 | 63° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 8 | 9 | 63° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 303° ONO | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 204° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 18 | 27° NNE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 19 | 28° NNE | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 35 | 1° N | 08h-19h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 15 | 32 | 354° N | 08h-18h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 37 | 5° N | 08h-18h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 350° N | 08h-13h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 10 | 23 | 350° N | 08h-13h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 20 | 345° NNO | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 343° NNO | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 6 | 12 | 345° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 6 | 12 | 345° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 19 | 342° NNO | aucun | soleil-couvert | 0.0 | 9°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 9 | 57° ENE | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 4 | 9 | 47° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 9 | 57° ENE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 9 | 57° ENE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 270° O | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 20° NNE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 355° N | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 207° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 6° N | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 360° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 9 | 23 | 9° N | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 354° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 6 | 13 | 354° N | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 350° N | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 348° NNO | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 10 | 359° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 4 | 10 | 359° N | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 29° NNE | aucun | couvert | 0.0 | 7°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 243° OSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 2 | 7 | 237° OSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 8 | 243° OSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 8 | 243° OSO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 119° ESE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 19° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 171° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 173° S | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 182° S | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 190° S | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 4 | 10 | 211° SSO | aucun | couvert | 0.7 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 171° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 10 | 22 | 171° S | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 178° S | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 175° S | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 5 | 12 | 191° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 12 | 191° S | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 21 | 171° S | aucun | couvert | 0.0 | 10°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 7 | 15° NNE | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 47° NE | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 3 | 7 | 15° NNE | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 3 | 7 | 15° NNE | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 108° ESE | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 8 | 19° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 24 | 164° SSE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 19 | 152° SSE | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 27 | 200° SSO | 12h-20h | couvert | 0.6 | 12°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 198° SSO | 11h-20h | couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 10 | 27 | 190° S | aucun | pluie | 1.2 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 35 | 182° S | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 15 | 35 | 182° S | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 36 | 178° S | 13h-20h | soleil-couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 18 | 39 | 176° S | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 11 | 24 | 172° S | 14h-20h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont d'Arciat | 11 | 24 | 172° S | 14h-20h | soleil-couvert | 0.0 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 25 | 193° SSO | aucun | soleil-couvert | 0.0 | 12°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 16° NNE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 8 | 25° NNE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 9 | 16° NNE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 6 | 9 | 16° NNE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 57° ENE | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 23° NNE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 19 | 182° S | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 18 | 193° SSO | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 18 | 221° SO | aucun | pluie | 7.8 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 18 | 187° S | aucun | pluie | 4.8 | 10°C |
| Cruas - Nuclear Spot | 6 | 19 | 197° SSO | aucun | pluie | 10.2 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 30 | 176° S | aucun | pluie | 1.8 | 10°C |
| Nord du Pont de Chavanay | 10 | 30 | 176° S | aucun | pluie | 1.8 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 26 | 178° S | aucun | pluie | 1.2 | 10°C |
| Saint-Cyr-sur-le-Rhône | 10 | 32 | 171° S | aucun | pluie | 1.8 | 10°C |
| Saint-Romain-des-Iles | 9 | 20 | 176° S | aucun | couvert | 0.6 | 10°C |
| Nord du Pont d'Arciat | 9 | 20 | 176° S | aucun | couvert | 0.6 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 125° SE | aucun | pluie | 1.2 | 8°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 318° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 6 | 40° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 4 | 318° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 2 | 4 | 318° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 5 | 90° E | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 22° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 131° SE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 148° SSE | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 7 | 184° S | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 199° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 3 | 7 | 8° N | aucun | soleil | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 200° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 4 | 10 | 200° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 200° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 193° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 8 | 139° SE | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 3 | 8 | 139° SE | aucun | soleil-couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 148° SSE | aucun | soleil-couvert | 0.0 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 204° SSO | aucun | couvert | 0.0 |  |
| Plage d'Excenevex | 3 | 5 | 54° NE | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 2 | 4 | 204° SSO | aucun | couvert | 0.0 |  |
| Plage d'Hermance | 2 | 4 | 204° SSO | aucun | couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 203° SSO | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 352° N | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 19 | 175° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 18 | 171° S | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 198° SSO | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 194° SSO | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 5 | 14 | 215° SO | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 10 | 26 | 169° S | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 10 | 26 | 169° S | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 20 | 171° S | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 10 | 26 | 165° SSE | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 8 | 15 | 172° S | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 8 | 15 | 172° S | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 19 | 159° SSE | aucun | couvert | 0.0 |  |

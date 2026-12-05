# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 06/12/2026 00:20 (Europe/Paris)
- Fichiers générés le : 2026-12-06T00:20:59+01:00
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
| Plage de la pointe - Messery | 11 | 14 | 44° NE | 17h-20h | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 12 | 13 | 31° NNE | 17h-20h | couvert | 0.0 | 5°C |
| Plage du Vengeron | 9 | 11 | 51° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 10 | 13 | 50° NE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 6 | 340° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 33° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 6 | 9° N | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 10 | 340° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 4° N | 08h-20h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 347° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 14 | 27 | 22° NNE | 08h-20h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 31° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 17 | 33° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 16° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 24° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 6 | 10 | 38° NE | aucun | couvert | 0.1 | 2°C |
| Nord du Pont d'Arciat | 7 | 10 | 34° NE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 9 | 10° N | aucun | couvert | 0.0 | 3°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 54° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 14 | 17 | 30° NNE | 08h-12h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 11 | 47° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 9 | 14 | 50° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 357° N | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 2° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 36° NE | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 223° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 14° NNE | 08h-20h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 352° N | aucun | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 12 | 24 | 29° NNE | 08h-16h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 35° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 6 | 10 | 34° NE | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 18° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 32° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 5 | 8 | 45° NE | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 6 | 9 | 41° NE | aucun | soleil | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 18° NNE | aucun | soleil-couvert | 0.0 | 4°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 4 | 234° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 5 | 233° SO | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 3 | 5 | 239° OSO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 3 | 4 | 207° SSO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 353° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 349° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 32° NNE | 13h-17h | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 320° NO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 24 | 347° NNO | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 354° N | 09h-20h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 17 | 34 | 8° N | 09h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 32° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 15 | 32° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 23° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 10 | 23° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 2 | 72° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 2 | 72° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 3 | 270° O | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 223° SO | 11h-20h | pluie | 1.1 | 5°C |
| Plage d'Excenevex | 10 | 13 | 239° OSO | aucun | couvert | 0.5 | 6°C |
| Plage du Vengeron | 7 | 9 | 161° SSE | aucun | couvert | 0.8 | 5°C |
| Plage d'Hermance | 11 | 18 | 202° SSO | aucun | couvert | 0.9 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 357° N | aucun | pluie | 1.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 107° ESE | aucun | couvert | 0.8 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 21 | 24° NNE | 09h-15h | soleil-couvert | 0.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 342° NNO | aucun | pluie | 1.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 344° NNO | 08h-20h | couvert | 0.2 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 330° NNO | 14h-18h | couvert | 0.2 | 4°C |
| Cruas - Nuclear Spot | 17 | 33 | 4° N | 08h-16h | couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 36° NE | aucun | pluie | 1.7 | 3°C |
| Nord du Pont de Chavanay | 9 | 15 | 36° NE | aucun | pluie | 1.7 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 79° E | aucun | pluie | 2.8 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 5 | 79° E | aucun | pluie | 2.8 | 2°C |
| Saint-Romain-des-Iles | 8 | 11 | 154° SSE | aucun | pluie | 3.1 | 2°C |
| Nord du Pont d'Arciat | 8 | 11 | 154° SSE | aucun | pluie | 3.1 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 111° ESE | aucun | pluie | 6.7 | 1°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 20 | 26 | 201° SSO | 08h-20h | pluie | 11.0 | 8°C |
| Plage d'Excenevex | 18 | 25 | 202° SSO | 11h-20h | pluie | 7.1 | 8°C |
| Plage du Vengeron | 17 | 23 | 209° SSO | 17h-20h | pluie | 5.2 | 8°C |
| Plage d'Hermance | 15 | 22 | 177° S | 13h-19h | pluie | 10.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 124° SE | aucun | pluie | 8.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 148° SSE | aucun | pluie | 7.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 34° NE | 09h-14h | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 350° N | aucun | pluie | 2.7 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 357° N | aucun | pluie | 0.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 344° NNO | aucun | couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 10 | 21 | 8° N | aucun | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 168° SSE | aucun | pluie | 1.6 | 8°C |
| Nord du Pont de Chavanay | 3 | 6 | 168° SSE | aucun | pluie | 1.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 154° SSE | aucun | pluie | 3.4 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 163° SSE | aucun | pluie | 3.3 | 7°C |
| Saint-Romain-des-Iles | 11 | 18 | 265° O | aucun | pluie | 4.3 | 8°C |
| Nord du Pont d'Arciat | 11 | 18 | 265° O | aucun | pluie | 4.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 217° SO | aucun | pluie | 3.7 | 7°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 53° NE | 15h-20h | soleil-couvert | 0.4 | 6°C |
| Plage d'Excenevex | 16 | 21 | 53° NE | 15h-20h | soleil-couvert | 0.4 | 6°C |
| Plage du Vengeron | 16 | 21 | 53° NE | 15h-20h | soleil-couvert | 0.4 | 6°C |
| Plage d'Hermance | 16 | 21 | 53° NE | 15h-20h | soleil-couvert | 0.4 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 15 | 357° N | aucun | pluie | 9.9 | 5°C |
| Lac du Bourget - Cap des Séselets | 11 | 23 | 2° N | aucun | pluie | 11.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 29 | 333° NNO | 14h-20h | pluie | 3.6 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 32 | 348° NNO | 14h-20h | pluie | 1.8 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 40 | 4° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 17 | 36 | 2° N | 08h-20h | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 20 | 45 | 7° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 32 | 350° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 14 | 32 | 350° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 26 | 350° N | 11h-16h | soleil-couvert | 0.3 | 5°C |
| Saint-Cyr-sur-le-Rhône | 13 | 30 | 348° NNO | 08h-19h | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 11 | 20 | 309° NO | 08h-14h | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 11 | 20 | 309° NO | 08h-14h | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 23 | 2° N | aucun | soleil-couvert | 0.6 | 5°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 43° NE | 09h-20h | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 12 | 18 | 43° NE | 09h-20h | soleil | 0.0 | 2°C |
| Plage du Vengeron | 12 | 18 | 43° NE | 09h-20h | soleil | 0.0 | 2°C |
| Plage d'Hermance | 12 | 18 | 43° NE | 09h-20h | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 332° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 339° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 24 | 332° NNO | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 26 | 354° N | aucun | soleil | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 34 | 10° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 16 | 30 | 4° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 17 | 37 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 26 | 354° N | 09h-17h | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 12 | 26 | 354° N | 09h-17h | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 23 | 352° N | 10h-15h | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 12 | 25 | 352° N | 10h-16h | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 8 | 16 | 355° N | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 8 | 16 | 355° N | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 353° N | aucun | soleil-couvert | 0.0 | 5°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 41° NE | 11h-20h | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 12 | 18 | 26° NNE | 10h-20h | soleil | 0.0 | 3°C |
| Plage du Vengeron | 12 | 16 | 41° NE | 11h-20h | soleil | 0.0 | 4°C |
| Plage d'Hermance | 12 | 16 | 41° NE | 11h-20h | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 16 | 358° N | aucun | soleil | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 51° NE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 11° N | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 3° N | aucun | soleil-couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 9° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 9° N | 09h-20h | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 15 | 33 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 351° N | 11h-16h | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 11 | 24 | 351° N | 11h-16h | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 346° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 348° NNO | 12h-16h | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 9 | 17 | 354° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 9 | 17 | 354° N | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 350° N | aucun | soleil | 0.0 | 5°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 35° NE | 09h-16h | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 10 | 15 | 24° NNE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 11 | 17 | 35° NE | 09h-16h | soleil | 0.0 | 5°C |
| Plage d'Hermance | 11 | 17 | 35° NE | 09h-16h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 319° NO | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 28° NNE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 161° SSE | aucun | soleil | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 163° SSE | aucun | soleil | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 8° N | aucun | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 7 | 18 | 358° N | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 9 | 24 | 26° NNE | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 38° NE | aucun | soleil | 0.0 | 4°C |
| Nord du Pont de Chavanay | 5 | 13 | 38° NE | aucun | soleil | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 4° N | aucun | soleil | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 18° NNE | aucun | soleil | 0.0 | 4°C |
| Saint-Romain-des-Iles | 4 | 10 | 340° NNO | aucun | soleil | 0.0 | 3°C |
| Nord du Pont d'Arciat | 4 | 10 | 340° NNO | aucun | soleil | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 10° N | aucun | soleil | 0.0 | 2°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 64° ENE | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 6 | 46° NE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 3 | 6 | 64° ENE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 3 | 6 | 64° ENE | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 300° ONO | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 21° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 94° E | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 93° E | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 1 | 3 | 13° NNE | aucun | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 1 | 5 | 103° ESE | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 2 | 7 | 6° N | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 6 | 146° SE | aucun | soleil | 0.0 | 4°C |
| Nord du Pont de Chavanay | 1 | 6 | 146° SE | aucun | soleil | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 108° ESE | aucun | soleil | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 1 | 6 | 138° SE | aucun | soleil | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 6 | 141° SE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 6 | 141° SE | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 164° SSE | aucun | soleil | 0.0 | 4°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 262° O | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 1 | 3 | 265° O | aucun | soleil | 0.0 | 7°C |
| Plage du Vengeron | 2 | 4 | 262° O | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 2 | 4 | 262° O | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 259° O | aucun | soleil | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 18° NNE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 132° SE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 153° SSE | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 13 | 183° S | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 188° S | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 2 | 7 | 215° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 165° SSE | aucun | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 10 | 165° SSE | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 170° S | aucun | soleil | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 167° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 4 | 9 | 170° S | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 9 | 170° S | aucun | soleil | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 115° ESE | aucun | soleil | 0.0 | 6°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 1 | 4 | 339° NNO | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 2 | 4 | 60° ENE | aucun | soleil | 0.0 | 7°C |
| Plage du Vengeron | 1 | 4 | 339° NNO | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 1 | 4 | 339° NNO | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 290° ONO | aucun | soleil | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 207° SSO | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 153° SSE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 10° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 6 | 339° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 3 | 9 | 352° N | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 348° NNO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 2 | 7 | 348° NNO | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 32° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 331° NNO | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 153° SSE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 6 | 153° SSE | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 360° N | aucun | soleil-couvert | 0.0 | 5°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 278° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 1 | 4 | 75° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 3 | 278° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 2 | 3 | 278° O | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 266° O | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 233° SO | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 67° ENE | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 69° ENE | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 10 | 16° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 337° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 4 | 10 | 13° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 4° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 2 | 7 | 4° N | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 93° E | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 4° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 5 | 124° SE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 5 | 124° SE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 357° N | aucun | soleil-couvert | 0.0 | 2°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 38° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 5 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 5 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 288° ONO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 220° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 358° N | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 14 | 351° N | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 17° NNE | 15h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 18 | 14° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 14 | 31 | 20° NNE | 15h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 1° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 5 | 13 | 1° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 332° NNO | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 346° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 6 | 319° NO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 6 | 319° NO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 339° NNO | aucun | couvert | 0.0 | 5°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 42° NE | 08h-13h | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 11 | 17 | 37° NE | 08h-13h | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 13 | 18 | 42° NE | 08h-13h | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 13 | 18 | 42° NE | 08h-13h | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 335° NNO | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 33° NNE | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 10 | 189° S | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 233° SO | aucun | couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 40 | 15° NNE | 08h-13h | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 13 | 32 | 9° N | 08h-13h | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 16 | 39 | 22° NNE | 08h-13h | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 346° NNO | 08h-11h | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 11 | 24 | 346° NNO | 08h-11h | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 332° NNO | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 337° NNO | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 10 | 19 | 356° N | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 10 | 19 | 356° N | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 340° NNO | aucun | couvert | 0.0 |  |

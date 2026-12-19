# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 19/12/2026 11:54 (Europe/Paris)
- Fichiers générés le : 2026-12-19T11:57:07+01:00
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

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 211° SSO | 08h-11h | pluie | 4.3 | 10°C |
| Plage d'Excenevex | 10 | 16 | 241° OSO | aucun | orage | 19.9 | 9°C |
| Plage du Vengeron | 12 | 17 | 234° SO | aucun | orage | 16.1 | 10°C |
| Plage d'Hermance | 11 | 14 | 230° SO | aucun | orage | 18.1 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 15 | 163° SSE | aucun | orage | 10.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 16 | 22 | 220° SO | 08h-15h | pluie | 2.1 | 12°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 41 | 183° S | 08h-20h | pluie | 1.9 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 25 | 201° SSO | 10h-13h | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 24 | 208° SSO | 08h-15h | couvert | 0.3 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 32 | 178° S | 08h-14h | couvert | 0.1 | 12°C |
| Cruas - Nuclear Spot | 6 | 13 | 201° SSO | aucun | orage | 9.5 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 27 | 174° S | 08h-16h | couvert | 0.5 | 11°C |
| Nord du Pont de Chavanay | 14 | 27 | 177° S | 08h-15h | couvert | 0.4 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 43 | 173° S | 08h-17h | pluie | 3.5 | 11°C |
| Saint-Cyr-sur-le-Rhône | 16 | 35 | 194° SSO | 08h-16h | pluie | 1.0 | 11°C |
| Saint-Romain-des-Iles | 18 | 30 | 181° S | 08h-14h | pluie | 3.2 | 10°C |
| Nord du Pont d'Arciat | 20 | 31 | 181° S | 08h-15h | orage | 9.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 25 | 42 | 193° SSO | 08h-16h | pluie | 2.9 | 11°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 200° SSO | aucun | pluie | 4.2 | 8°C |
| Plage d'Excenevex | 11 | 16 | 199° SSO | aucun | pluie | 3.5 | 8°C |
| Plage du Vengeron | 12 | 18 | 200° SSO | aucun | pluie | 5.1 | 9°C |
| Plage d'Hermance | 11 | 15 | 189° S | aucun | pluie | 4.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 12 | 142° SE | aucun | pluie | 3.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 221° SO | aucun | pluie | 7.7 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 25 | 173° S | 08h-14h | pluie | 5.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 128° SE | aucun | orage | 6.1 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 18 | 199° SSO | aucun | orage | 4.2 | 11°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 166° SSE | aucun | pluie | 3.0 | 11°C |
| Cruas - Nuclear Spot | 8 | 14 | 187° S | aucun | orage | 8.6 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 151° SSE | aucun | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 10 | 17 | 157° SSE | aucun | couvert | 0.1 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 162° SSE | aucun | pluie | 1.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 9 | 22 | 185° S | aucun | couvert | 0.9 | 10°C |
| Saint-Romain-des-Iles | 11 | 18 | 180° S | aucun | pluie | 1.4 | 10°C |
| Nord du Pont d'Arciat | 11 | 17 | 191° S | aucun | pluie | 1.1 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 26 | 184° S | 08h-15h | couvert | 0.3 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 209° SSO | aucun | couvert | 0.5 | 8°C |
| Plage d'Excenevex | 8 | 11 | 211° SSO | aucun | couvert | 0.6 | 8°C |
| Plage du Vengeron | 6 | 8 | 160° SSE | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 8 | 12 | 181° S | aucun | couvert | 0.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 68° ENE | aucun | pluie | 2.8 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 138° SE | aucun | pluie | 2.9 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 18 | 26° NNE | aucun | pluie | 10.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 16 | 355° N | aucun | pluie | 4.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 13 | 342° NNO | aucun | couvert | 0.4 | 8°C |
| La Roche-de-Glun - Base Nautique | 6 | 10 | 338° NNO | aucun | couvert | 0.4 | 8°C |
| Cruas - Nuclear Spot | 9 | 18 | 8° N | aucun | soleil-couvert | 0.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 7 | 51° NE | aucun | pluie | 1.5 | 8°C |
| Nord du Pont de Chavanay | 4 | 7 | 51° NE | aucun | pluie | 1.5 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 4 | 82° E | aucun | pluie | 0.9 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 4 | 82° E | aucun | pluie | 0.9 | 7°C |
| Saint-Romain-des-Iles | 7 | 15 | 303° ONO | aucun | soleil-couvert | 0.8 | 8°C |
| Nord du Pont d'Arciat | 7 | 15 | 303° ONO | aucun | soleil-couvert | 0.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 190° S | aucun | soleil-couvert | 0.2 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 233° SO | aucun | pluie | 3.5 | 7°C |
| Plage d'Excenevex | 9 | 12 | 248° OSO | aucun | pluie | 2.2 | 7°C |
| Plage du Vengeron | 10 | 14 | 224° SO | aucun | pluie | 3.2 | 7°C |
| Plage d'Hermance | 10 | 14 | 226° SO | aucun | pluie | 3.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 311° NO | aucun | pluie | 12.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 180° S | aucun | pluie | 11.9 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 25 | 360° N | 12h-20h | pluie | 14.4 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 6° N | 13h-20h | pluie | 5.3 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 32 | 5° N | 12h-20h | pluie | 0.9 | 7°C |
| La Roche-de-Glun - Base Nautique | 17 | 28 | 358° N | 13h-20h | couvert | 0.3 | 7°C |
| Cruas - Nuclear Spot | 17 | 34 | 13° NNE | 13h-20h | couvert | 0.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 25 | 342° NNO | 11h-20h | couvert | 0.9 | 7°C |
| Nord du Pont de Chavanay | 14 | 25 | 342° NNO | 11h-20h | couvert | 0.9 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 339° NNO | 12h-17h | couvert | 0.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 22 | 339° NNO | 12h-17h | couvert | 0.7 | 6°C |
| Saint-Romain-des-Iles | 15 | 25 | 320° NO | 09h-20h | couvert | 0.3 | 7°C |
| Nord du Pont d'Arciat | 15 | 25 | 320° NO | 09h-20h | couvert | 0.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 21 | 330° NNO | 12h-18h | couvert | 0.4 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 66° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 12 | 13 | 30° NNE | 15h-19h | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 8 | 11 | 48° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 10 | 15 | 59° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 297° ONO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 9 | 11 | 334° NNO | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 20 | 13° NNE | 08h-20h | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 359° N | 14h-17h | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 29 | 10° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 30 | 3° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 18 | 37 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 352° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 10 | 24 | 352° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 354° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 350° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 7 | 16 | 337° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 7 | 16 | 337° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 20 | 350° N | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 38° NE | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 11 | 17 | 38° NE | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 11 | 17 | 38° NE | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 11 | 17 | 38° NE | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 342° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 337° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 344° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 7 | 13° NNE | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 12° NNE | 08h-18h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 19 | 9° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 14 | 33 | 17° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 24° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 7 | 16 | 24° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 43° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 2 | 3 | 245° OSO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 2 | 3 | 245° OSO | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 76° ENE | aucun | couvert | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 9 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 9 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 9 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 98° E | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 42° NE | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 119° ESE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 216° SO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 32 | 2° N | 10h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 348° NNO | 13h-20h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 14 | 38 | 11° N | 08h-20h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 18° NNE | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 6 | 15 | 18° NNE | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 360° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 4° N | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 3 | 8 | 322° NO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 3 | 8 | 322° NO | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 340° NNO | aucun | couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 217° SO | aucun | soleil-couvert | 0.2 | 10°C |
| Plage d'Excenevex | 12 | 16 | 224° SO | 16h-20h | soleil-couvert | 0.3 | 11°C |
| Plage du Vengeron | 9 | 11 | 217° SO | aucun | soleil-couvert | 0.2 | 10°C |
| Plage d'Hermance | 9 | 11 | 217° SO | aucun | soleil-couvert | 0.2 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 101° E | aucun | soleil | 0.2 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 7 | 96° E | aucun | soleil | 0.1 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 8 | 115° ESE | aucun | soleil | 0.1 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 4 | 195° SSO | aucun | soleil | 0.1 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 21 | 8° N | aucun | soleil | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 342° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 26 | 24° NNE | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 22° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 9 | 22° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 78° ENE | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 35° NE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 9 | 282° ONO | aucun | couvert | 0.7 | 8°C |
| Nord du Pont d'Arciat | 4 | 9 | 282° ONO | aucun | couvert | 0.7 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 307° NO | aucun | couvert | 0.1 | 6°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 208° SSO | aucun | pluie | 3.6 | 6°C |
| Plage d'Excenevex | 5 | 9 | 226° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 9 | 208° SSO | aucun | pluie | 3.6 | 6°C |
| Plage d'Hermance | 5 | 9 | 208° SSO | aucun | pluie | 3.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 25° NNE | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 41° NE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 37 | 348° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 38 | 347° NNO | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 37 | 3° N | 08h-19h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 32 | 360° N | 08h-18h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 16 | 38 | 6° N | 08h-17h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 0° N | 09h-14h | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 11 | 24 | 0° N | 09h-14h | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 353° N | aucun | couvert | 0.1 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 357° N | 10h-14h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 7 | 15 | 306° NO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 7 | 15 | 306° NO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 353° N | aucun | couvert | 0.0 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 226° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 8 | 206° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 9 | 226° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 6 | 9 | 226° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 258° OSO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 30° NNE | aucun | couvert | 0.1 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 13 | 16° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 360° N | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 8° N | 08h-17h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 11° N | 08h-15h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 33 | 18° NNE | 08h-18h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 359° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 8 | 18 | 359° N | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 16 | 347° NNO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 17 | 348° NNO | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 14 | 308° NO | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 6 | 14 | 308° NO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 340° NNO | aucun | couvert | 0.0 | 8°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 217° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 207° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 6 | 217° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 6 | 217° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 309° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 30° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 15 | 3° N | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 354° N | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 35 | 9° N | 08h-19h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 9° N | 09h-17h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 14 | 35 | 9° N | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 5° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 8 | 19 | 5° N | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 8° N | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 2° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 5 | 9 | 311° NO | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 5 | 9 | 311° NO | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 11 | 340° NNO | aucun | couvert | 0.0 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 210° SSO | 09h-20h | pluie | 4.0 | 4°C |
| Plage d'Excenevex | 14 | 19 | 223° SO | 09h-20h | pluie | 3.4 | 5°C |
| Plage du Vengeron | 12 | 16 | 210° SSO | 09h-20h | pluie | 4.0 | 4°C |
| Plage d'Hermance | 12 | 16 | 210° SSO | 09h-20h | pluie | 4.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 11 | 192° SSO | aucun | pluie | 9.6 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 173° S | aucun | pluie | 7.6 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 15 | 359° N | aucun | pluie | 10.2 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 18 | 354° N | aucun | pluie | 9.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 191° S | aucun | pluie | 4.2 | 6°C |
| La Roche-de-Glun - Base Nautique | 5 | 9 | 187° S | aucun | pluie | 5.3 | 6°C |
| Cruas - Nuclear Spot | 4 | 9 | 196° SSO | aucun | pluie | 2.4 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 145° SE | aucun | pluie | 3.0 | 5°C |
| Nord du Pont de Chavanay | 3 | 8 | 145° SE | aucun | pluie | 3.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 155° SSE | aucun | pluie | 2.4 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 144° SE | aucun | pluie | 3.0 | 5°C |
| Saint-Romain-des-Iles | 10 | 19 | 298° ONO | aucun | pluie | 2.4 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 298° ONO | aucun | pluie | 2.4 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 13 | 304° NO | aucun | pluie | 3.6 | 5°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 45° NE | aucun | soleil-couvert | 0.1 | 2°C |
| Plage d'Excenevex | 11 | 18 | 21° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 10 | 14 | 45° NE | aucun | soleil-couvert | 0.1 | 2°C |
| Plage d'Hermance | 10 | 14 | 45° NE | aucun | soleil-couvert | 0.1 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 21 | 9° N | aucun | soleil-couvert | 0.6 | -1°C |
| Lac du Bourget - Cap des Séselets | 8 | 20 | 26° NNE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 33 | 345° NNO | aucun | pluie | 2.5 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 34 | 343° NNO | aucun | pluie | 1.3 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 41 | 357° N | 08h-20h | soleil-couvert | 0.6 | 3°C |
| La Roche-de-Glun - Base Nautique | 18 | 37 | 353° N | 08h-20h | soleil-couvert | 0.6 | 3°C |
| Cruas - Nuclear Spot | 16 | 38 | 7° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 352° N | 09h-20h | pluie | 1.1 | 2°C |
| Nord du Pont de Chavanay | 13 | 29 | 352° N | 09h-20h | pluie | 1.1 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 24 | 348° NNO | 10h-18h | couvert | 0.9 | 2°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 350° N | 09h-20h | pluie | 1.1 | 2°C |
| Saint-Romain-des-Iles | 11 | 20 | 341° NNO | 11h-19h | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 11 | 20 | 341° NNO | 11h-19h | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 351° N | 11h-15h | couvert | 0.5 | 2°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 224° SO | aucun | pluie | 1.2 | 3°C |
| Plage d'Excenevex | 4 | 11 | 43° NE | aucun | pluie | 2.4 | 3°C |
| Plage du Vengeron | 6 | 9 | 224° SO | aucun | pluie | 1.2 | 3°C |
| Plage d'Hermance | 6 | 9 | 224° SO | aucun | pluie | 1.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 93° E | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 27° NNE | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 20 | 348° NNO | aucun | couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 21 | 347° NNO | aucun | couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 0° N | 08h-16h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 1° N | 08h-15h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 14 | 31 | 358° N | 08h-16h | couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 353° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 16 | 353° N | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 14 | 312° NO | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 353° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 5 | 12 | 288° ONO | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 5 | 12 | 288° ONO | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 322° NO | aucun | couvert | 0.0 | 2°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 198° SSO | 08h-20h | pluie | 9.1 | 7°C |
| Plage d'Excenevex | 18 | 23 | 207° SSO | 08h-20h | pluie | 7.8 | 8°C |
| Plage du Vengeron | 13 | 17 | 198° SSO | 08h-20h | pluie | 9.1 | 7°C |
| Plage d'Hermance | 13 | 17 | 198° SSO | 08h-20h | pluie | 9.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 12 | 127° SE | aucun | pluie | 10.3 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 184° S | aucun | pluie | 10.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 148° SSE | aucun | pluie | 13.3 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 135° SE | aucun | pluie | 12.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 1 | 4 | 280° O | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 2 | 6 | 168° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 2 | 7 | 315° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 177° S | aucun | pluie | 1.2 | 7°C |
| Nord du Pont de Chavanay | 4 | 8 | 177° S | aucun | pluie | 1.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 18 | 175° S | aucun | pluie | 3.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 177° S | aucun | pluie | 2.4 | 6°C |
| Saint-Romain-des-Iles | 5 | 12 | 190° S | aucun | pluie | 9.6 | 7°C |
| Nord du Pont d'Arciat | 5 | 12 | 190° S | aucun | pluie | 9.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 148° SSE | aucun | pluie | 3.6 | 5°C |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 18/12/2026 22:14 (Europe/Paris)
- Fichiers générés le : 2026-12-18T22:17:50+01:00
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

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 0 | 223° SO | aucun | couvert | 0.5 | 7°C |
| Plage d'Excenevex | 9 | 12 | 235° SO | aucun | couvert | 0.4 | 8°C |
| Plage du Vengeron | 8 | 12 | 212° SSO | aucun | pluie | 1.1 | 7°C |
| Plage d'Hermance | 11 | 0 | 221° SO | aucun | couvert | 0.7 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 13 | 354° N | aucun | soleil-couvert | 0.2 | 10°C |
| Lac du Bourget - Cap des Séselets | 10 | 0 | 157° SSE | aucun | soleil-couvert | 0.1 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 27 | 55 | 175° S | 08h-20h | couvert | 0.3 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 0 | 183° S | aucun | couvert | 0.1 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 195° SSO | 12h-17h | orage | 11.5 | 11°C |
| La Roche-de-Glun - Base Nautique | 13 | 24 | 181° S | aucun | pluie | 7.4 | 11°C |
| Cruas - Nuclear Spot | 12 | 24 | 192° SSO | aucun | orage | 15.6 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 20 | 178° S | 09h-15h | couvert | 0.8 | 12°C |
| Nord du Pont de Chavanay | 12 | 21 | 185° S | 08h-15h | couvert | 0.7 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 27 | 176° S | aucun | pluie | 1.2 | 11°C |
| Saint-Cyr-sur-le-Rhône | 14 | 27 | 196° SSO | 11h-15h | pluie | 1.1 | 11°C |
| Saint-Romain-des-Iles | 14 | 21 | 199° SSO | 13h-16h | pluie | 1.8 | 11°C |
| Nord du Pont d'Arciat | 13 | 21 | 194° SSO | 13h-17h | pluie | 2.2 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 19 | 32 | 185° S | 13h-20h | pluie | 1.3 | 11°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 227° SO | 08h-13h | pluie | 5.2 | 9°C |
| Plage d'Excenevex | 11 | 16 | 250° OSO | aucun | orage | 20.4 | 9°C |
| Plage du Vengeron | 12 | 16 | 236° SO | aucun | orage | 19.7 | 9°C |
| Plage d'Hermance | 11 | 15 | 223° SO | 09h-12h | pluie | 2.9 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 14 | 144° SE | aucun | orage | 10.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 15 | 21 | 217° SO | 08h-13h | pluie | 2.3 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 22 | 42 | 175° S | 08h-20h | pluie | 1.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 20 | 201° SSO | aucun | couvert | 0.3 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 200° SSO | 08h-14h | soleil-couvert | 0.1 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 37 | 265° O | 10h-16h | couvert | 0.1 | 12°C |
| Cruas - Nuclear Spot | 10 | 19 | 200° SSO | aucun | orage | 7.3 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 181° S | 08h-20h | orage | 6.5 | 12°C |
| Nord du Pont de Chavanay | 15 | 27 | 179° S | 08h-20h | orage | 6.1 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 42 | 172° S | 08h-17h | pluie | 0.8 | 12°C |
| Saint-Cyr-sur-le-Rhône | 16 | 36 | 201° SSO | 08h-17h | couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 16 | 26 | 187° S | 08h-15h | orage | 4.8 | 11°C |
| Nord du Pont d'Arciat | 19 | 29 | 182° S | 08h-15h | orage | 6.5 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 23 | 38 | 189° S | 08h-18h | orage | 6.6 | 12°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 19 | 24 | 209° SSO | 13h-20h | pluie | 1.6 | 10°C |
| Plage d'Excenevex | 17 | 28 | 203° SSO | 12h-20h | pluie | 6.1 | 9°C |
| Plage du Vengeron | 20 | 28 | 205° SSO | 12h-18h | orage | 6.9 | 10°C |
| Plage d'Hermance | 17 | 25 | 207° SSO | 13h-20h | pluie | 2.8 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 16 | 124° SE | aucun | pluie | 4.2 | 10°C |
| Lac du Bourget - Cap des Séselets | 16 | 21 | 181° S | 11h-16h | pluie | 1.8 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 36 | 169° S | 08h-17h | orage | 6.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 20 | 144° SE | aucun | pluie | 6.1 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 23 | 215° SO | 09h-15h | pluie | 0.9 | 11°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 182° S | aucun | orage | 4.5 | 11°C |
| Cruas - Nuclear Spot | 9 | 18 | 178° S | aucun | pluie | 3.6 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 22 | 162° SSE | 10h-16h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 13 | 22 | 170° S | 11h-14h | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 31 | 162° SSE | 08h-15h | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 14 | 31 | 187° S | 10h-14h | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 16 | 25 | 179° S | 08h-14h | couvert | 0.0 | 11°C |
| Nord du Pont d'Arciat | 18 | 27 | 180° S | 08h-14h | couvert | 0.1 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 29 | 185° S | 08h-17h | couvert | 0.4 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 221° SO | 10h-19h | couvert | 0.6 | 8°C |
| Plage d'Excenevex | 10 | 13 | 225° SO | aucun | pluie | 0.7 | 8°C |
| Plage du Vengeron | 12 | 16 | 202° SSO | 15h-18h | couvert | 0.0 | 8°C |
| Plage d'Hermance | 10 | 15 | 226° SO | aucun | couvert | 0.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 58° ENE | aucun | pluie | 2.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 140° SE | aucun | pluie | 2.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 18° NNE | 11h-14h | couvert | 0.1 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 358° N | aucun | soleil-couvert | 0.6 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 19 | 24° NNE | 10h-16h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 21° NNE | aucun | soleil-couvert | 0.1 | 9°C |
| Cruas - Nuclear Spot | 11 | 22 | 5° N | 10h-15h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 346° NNO | aucun | pluie | 1.1 | 8°C |
| Nord du Pont de Chavanay | 8 | 16 | 346° NNO | aucun | pluie | 1.1 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 9° N | aucun | pluie | 1.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 9° N | aucun | pluie | 1.2 | 7°C |
| Saint-Romain-des-Iles | 7 | 11 | 173° S | aucun | pluie | 0.9 | 8°C |
| Nord du Pont d'Arciat | 7 | 11 | 173° S | aucun | pluie | 0.9 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 12 | 309° NO | aucun | pluie | 1.6 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 220° SO | 08h-11h | pluie | 2.6 | 5°C |
| Plage d'Excenevex | 12 | 16 | 222° SO | aucun | pluie | 4.3 | 6°C |
| Plage du Vengeron | 6 | 8 | 145° SE | aucun | pluie | 2.6 | 5°C |
| Plage d'Hermance | 8 | 13 | 191° S | aucun | pluie | 3.7 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 11 | 319° NO | aucun | pluie | 14.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 344° NNO | aucun | pluie | 8.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 29 | 360° N | 11h-20h | orage | 25.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 26 | 3° N | 12h-20h | pluie | 6.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 26 | 14° NNE | 13h-20h | couvert | 0.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 14 | 23 | 8° N | 14h-20h | couvert | 0.1 | 8°C |
| Cruas - Nuclear Spot | 15 | 30 | 16° NNE | 14h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 24 | 340° NNO | 12h-20h | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 14 | 24 | 340° NNO | 12h-20h | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 342° NNO | aucun | pluie | 3.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 10 | 20 | 342° NNO | aucun | pluie | 3.0 | 6°C |
| Saint-Romain-des-Iles | 16 | 29 | 321° NO | 08h-20h | pluie | 1.2 | 7°C |
| Nord du Pont d'Arciat | 16 | 29 | 321° NO | 08h-20h | pluie | 1.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 17 | 335° NNO | aucun | pluie | 3.6 | 7°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 35° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 9 | 14 | 35° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 9 | 14 | 35° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 9 | 14 | 35° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 326° NO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 275° O | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 11 | 330° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 4° N | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 33 | 6° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 1° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 14 | 32 | 16° NNE | 08h-20h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 350° N | aucun | soleil | 0.0 | 7°C |
| Nord du Pont de Chavanay | 10 | 22 | 350° N | aucun | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 350° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 21 | 346° NNO | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 5 | 12 | 334° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 12 | 334° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 346° NNO | aucun | soleil | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 43° NE | 11h-20h | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 12 | 19 | 43° NE | 11h-20h | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 12 | 19 | 43° NE | 11h-20h | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 12 | 19 | 43° NE | 11h-20h | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 322° NO | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 343° NNO | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 18 | 327° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 18 | 354° N | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 4° N | 11h-15h | soleil | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 356° N | aucun | soleil | 0.0 | 9°C |
| Cruas - Nuclear Spot | 11 | 27 | 13° NNE | 08h-16h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 33° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 11 | 33° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 69° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 6 | 176° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 3 | 6 | 176° S | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 5 | 117° ESE | aucun | soleil-couvert | 0.0 | 6°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 40° NE | 10h-17h | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 12 | 18 | 40° NE | 10h-17h | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 12 | 18 | 40° NE | 10h-17h | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 12 | 18 | 40° NE | 10h-17h | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 313° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 360° N | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 324° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 8 | 16° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 31 | 6° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 1° N | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 16 | 37 | 8° N | 08h-20h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 347° NNO | 11h-16h | soleil-couvert | 0.3 | 9°C |
| Nord du Pont de Chavanay | 11 | 25 | 347° NNO | 11h-16h | soleil-couvert | 0.3 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 342° NNO | 12h-15h | soleil-couvert | 0.2 | 8°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 344° NNO | 11h-16h | soleil-couvert | 0.3 | 8°C |
| Saint-Romain-des-Iles | 8 | 16 | 342° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 8 | 16 | 342° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 348° NNO | aucun | soleil-couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 13 | 37° NE | aucun | soleil-couvert | 0.1 | 4°C |
| Plage d'Excenevex | 8 | 13 | 27° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 7 | 13 | 37° NE | aucun | soleil-couvert | 0.1 | 4°C |
| Plage d'Hermance | 7 | 13 | 37° NE | aucun | soleil-couvert | 0.1 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 278° O | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 302° ONO | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 18 | 48° NE | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 342° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 29 | 12° NNE | 08h-13h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 25 | 8° N | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 12 | 32 | 14° NNE | 08h-12h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 22 | 352° N | aucun | soleil-couvert | 0.1 | 7°C |
| Nord du Pont de Chavanay | 7 | 22 | 352° N | aucun | soleil-couvert | 0.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 17 | 324° NO | aucun | couvert | 0.1 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 21 | 338° NNO | aucun | soleil-couvert | 0.1 | 7°C |
| Saint-Romain-des-Iles | 4 | 9 | 333° NNO | aucun | couvert | 0.2 | 8°C |
| Nord du Pont d'Arciat | 4 | 9 | 333° NNO | aucun | couvert | 0.2 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 15 | 339° NNO | aucun | soleil-couvert | 0.1 | 6°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 46° NE | aucun | pluie | 1.2 | 7°C |
| Plage d'Excenevex | 9 | 11 | 30° NNE | aucun | pluie | 1.2 | 8°C |
| Plage du Vengeron | 7 | 9 | 46° NE | aucun | pluie | 1.2 | 7°C |
| Plage d'Hermance | 7 | 9 | 46° NE | aucun | pluie | 1.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 16° NNE | aucun | pluie | 1.2 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 96° E | aucun | couvert | 0.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 356° N | aucun | couvert | 0.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 349° N | aucun | couvert | 0.6 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 35 | 359° N | 10h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 16 | 34 | 350° N | 10h-20h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 17 | 39 | 9° N | 10h-20h | couvert | 0.4 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 28 | 342° NNO | 12h-19h | couvert | 0.2 | 7°C |
| Nord du Pont de Chavanay | 11 | 28 | 342° NNO | 12h-19h | couvert | 0.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 25 | 344° NNO | 12h-17h | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 11 | 26 | 339° NNO | 12h-18h | couvert | 0.2 | 7°C |
| Saint-Romain-des-Iles | 10 | 20 | 355° N | 08h-15h | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 10 | 20 | 355° N | 08h-15h | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 25 | 346° NNO | 12h-16h | couvert | 0.0 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 200° SSO | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 10 | 208° SSO | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 7 | 10 | 200° SSO | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 7 | 10 | 200° SSO | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 185° S | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 212° SSO | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 10° N | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 355° N | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 11° N | 12h-17h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 13 | 30 | 19° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 16° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 7 | 16 | 16° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 11 | 340° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 8° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 5 | 180° S | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 2 | 5 | 180° S | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 11 | 352° N | aucun | soleil-couvert | 0.0 | 6°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 231° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 12 | 221° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 10 | 231° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 6 | 10 | 231° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 112° ESE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 2° N | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 13 | 358° N | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 350° N | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 359° N | 08h-11h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 346° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 11 | 29 | 4° N | 08h-12h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 9 | 353° N | aucun | couvert | 0.6 | 9°C |
| Nord du Pont de Chavanay | 2 | 9 | 353° N | aucun | couvert | 0.6 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 196° SSO | aucun | couvert | 0.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 332° NNO | aucun | couvert | 0.6 | 9°C |
| Saint-Romain-des-Iles | 5 | 9 | 193° SSO | aucun | pluie | 1.4 | 7°C |
| Nord du Pont d'Arciat | 5 | 9 | 193° SSO | aucun | pluie | 1.4 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 204° SSO | aucun | pluie | 1.2 | 6°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 20 | 203° SSO | 09h-19h | pluie | 11.3 | 8°C |
| Plage d'Excenevex | 18 | 26 | 214° SO | 09h-20h | pluie | 8.7 | 8°C |
| Plage du Vengeron | 13 | 20 | 203° SSO | 09h-19h | pluie | 11.3 | 8°C |
| Plage d'Hermance | 13 | 20 | 203° SSO | 09h-19h | pluie | 11.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 17 | 138° SE | aucun | pluie | 15.7 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 189° S | aucun | pluie | 13.8 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 146° SE | aucun | pluie | 11.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 144° SE | aucun | pluie | 12.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 186° S | aucun | pluie | 3.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 12 | 193° SSO | aucun | pluie | 9.0 | 8°C |
| Cruas - Nuclear Spot | 3 | 15 | 189° S | aucun | pluie | 3.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 152° SSE | aucun | pluie | 4.1 | 8°C |
| Nord du Pont de Chavanay | 5 | 12 | 152° SSE | aucun | pluie | 4.1 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 13 | 173° S | aucun | pluie | 3.6 | 9°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 154° SSE | aucun | pluie | 3.1 | 8°C |
| Saint-Romain-des-Iles | 9 | 18 | 284° ONO | aucun | pluie | 4.2 | 9°C |
| Nord du Pont d'Arciat | 9 | 18 | 284° ONO | aucun | pluie | 4.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 191° S | aucun | pluie | 4.2 | 8°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 28 | 208° SSO | 08h-20h | pluie | 11.6 | 8°C |
| Plage d'Excenevex | 20 | 32 | 213° SSO | 08h-20h | pluie | 8.6 | 9°C |
| Plage du Vengeron | 16 | 28 | 208° SSO | 08h-20h | pluie | 11.6 | 8°C |
| Plage d'Hermance | 16 | 28 | 208° SSO | 08h-20h | pluie | 11.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 30 | 152° SSE | 08h-16h | pluie | 5.1 | 6°C |
| Lac du Bourget - Cap des Séselets | 8 | 30 | 194° SSO | aucun | pluie | 12.4 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 157° SSE | aucun | pluie | 11.4 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 21 | 151° SSE | aucun | pluie | 5.7 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 31 | 188° S | 09h-15h | pluie | 1.9 | 10°C |
| La Roche-de-Glun - Base Nautique | 14 | 33 | 199° SSO | 08h-16h | pluie | 3.3 | 10°C |
| Cruas - Nuclear Spot | 12 | 31 | 190° S | 08h-15h | pluie | 2.2 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 36 | 195° SSO | 08h-17h | pluie | 4.4 | 8°C |
| Nord du Pont de Chavanay | 17 | 36 | 195° SSO | 08h-17h | pluie | 4.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 40 | 184° S | 08h-18h | pluie | 4.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 18 | 38 | 193° SSO | 08h-17h | pluie | 3.6 | 8°C |
| Saint-Romain-des-Iles | 18 | 34 | 181° S | 08h-16h | pluie | 3.6 | 8°C |
| Nord du Pont d'Arciat | 18 | 34 | 181° S | 08h-16h | pluie | 3.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 44 | 202° SSO | 08h-18h | pluie | 4.6 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 19 | 216° SO | 16h-20h | soleil-couvert | 0.6 | 4°C |
| Plage d'Excenevex | 13 | 25 | 220° SO | 08h-20h | soleil-couvert | 0.1 | 5°C |
| Plage du Vengeron | 11 | 19 | 216° SO | 16h-20h | soleil-couvert | 0.6 | 4°C |
| Plage d'Hermance | 11 | 19 | 216° SO | 16h-20h | soleil-couvert | 0.6 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 192° SSO | aucun | pluie | 1.3 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 267° O | aucun | pluie | 1.5 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 22 | 187° S | aucun | pluie | 1.3 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 20 | 184° S | aucun | pluie | 1.3 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 191° S | 10h-17h | soleil-couvert | 0.8 | 5°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 188° S | 08h-18h | soleil-couvert | 0.6 | 5°C |
| Cruas - Nuclear Spot | 10 | 21 | 186° S | aucun | soleil-couvert | 0.7 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 24 | 176° S | aucun | soleil-couvert | 0.7 | 4°C |
| Nord du Pont de Chavanay | 8 | 24 | 176° S | aucun | soleil-couvert | 0.7 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 178° S | 09h-20h | pluie | 1.2 | 3°C |
| Saint-Cyr-sur-le-Rhône | 9 | 23 | 174° S | aucun | pluie | 1.3 | 3°C |
| Saint-Romain-des-Iles | 11 | 20 | 185° S | 12h-16h | pluie | 1.0 | 3°C |
| Nord du Pont d'Arciat | 11 | 20 | 185° S | 12h-16h | pluie | 1.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 26 | 188° S | 08h-20h | soleil-couvert | 0.9 | 3°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 21 | 204° SSO | 08h-13h | couvert | 0.6 |  |
| Plage d'Excenevex | 17 | 24 | 216° SO | 08h-13h | couvert | 0.0 |  |
| Plage du Vengeron | 14 | 21 | 204° SSO | 08h-13h | couvert | 0.6 |  |
| Plage d'Hermance | 14 | 21 | 204° SSO | 08h-13h | couvert | 0.6 |  |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 133° SE | aucun | pluie | 1.2 |  |
| Lac du Bourget - Cap des Séselets | 3 | 13 | 210° SSO | aucun | pluie | 2.4 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 12 | 144° SE | aucun | pluie | 2.4 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 10 | 135° SE | aucun | pluie | 2.4 |  |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 188° S | aucun | pluie | 4.2 |  |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 183° S | aucun | pluie | 1.8 |  |
| Cruas - Nuclear Spot | 3 | 8 | 174° S | aucun | couvert | 0.6 |  |
| Centrale de Saint-Alban-du-Rhône | 5 | 18 | 166° SSE | aucun | pluie | 1.2 |  |
| Nord du Pont de Chavanay | 5 | 18 | 166° SSE | aucun | pluie | 1.2 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 135° SE | aucun | pluie | 4.8 |  |
| Saint-Cyr-sur-le-Rhône | 4 | 19 | 172° S | aucun | pluie | 1.2 |  |
| Saint-Romain-des-Iles | 8 | 17 | 263° O | aucun | couvert | 0.6 |  |
| Nord du Pont d'Arciat | 8 | 17 | 263° O | aucun | couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 23 | 214° SO | aucun | couvert | 0.6 |  |

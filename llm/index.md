# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 28/12/2026 15:38 (Europe/Paris)
- Fichiers générés le : 2026-12-28T15:42:16+01:00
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

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 237° OSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 10 | 15 | 230° SO | aucun | couvert | 0.0 | 10°C |
| Plage du Vengeron | 8 | 12 | 212° SSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 9 | 12 | 221° SO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 11 | 6° N | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 34° NE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 35 | 354° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 17 | 30 | 354° N | 12h-20h | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 25 | 17° NNE | 12h-20h | soleil | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 13° NNE | aucun | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 14 | 29 | 14° NNE | 10h-20h | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 350° N | aucun | couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 7 | 16 | 349° N | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 342° NNO | aucun | couvert | 0.2 | 11°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 3° N | aucun | couvert | 0.3 | 11°C |
| Saint-Romain-des-Iles | 6 | 11 | 274° O | aucun | couvert | 0.6 | 10°C |
| Nord du Pont d'Arciat | 7 | 11 | 314° NO | aucun | couvert | 0.8 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 5 | 38° NE | aucun | couvert | 0.4 | 9°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 203° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 8 | 236° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 203° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 6 | 8 | 171° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 3° N | aucun | couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 45° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 360° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 14 | 339° NNO | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 23 | 15° NNE | 09h-17h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 19° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 17 | 32 | 11° N | 08h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 346° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 6 | 12 | 339° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 341° NNO | aucun | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 9° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 6 | 10 | 318° NO | aucun | soleil-couvert | 0.1 | 10°C |
| Nord du Pont d'Arciat | 6 | 10 | 325° NO | aucun | soleil-couvert | 0.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 338° NNO | aucun | soleil-couvert | 0.4 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 22 | 210° SSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 16 | 22 | 213° SSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 14 | 19 | 197° SSO | 16h-20h | couvert | 0.0 | 10°C |
| Plage d'Hermance | 15 | 23 | 193° SSO | 17h-20h | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 4° N | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 56° NE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 34 | 176° S | 10h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 149° SSE | 14h-18h | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 26 | 199° SSO | 11h-20h | pluie | 1.2 | 9°C |
| La Roche-de-Glun - Base Nautique | 17 | 29 | 195° SSO | 13h-20h | couvert | 0.7 | 9°C |
| Cruas - Nuclear Spot | 9 | 16 | 198° SSO | aucun | pluie | 0.6 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 27 | 174° S | 14h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 15 | 27 | 174° S | 14h-20h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 33 | 191° S | 13h-20h | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 17 | 33 | 191° S | 13h-20h | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 10 | 175° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 6 | 10 | 175° S | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 20 | 34 | 196° SSO | 15h-20h | couvert | 0.0 | 9°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 25 | 42 | 220° SO | 08h-20h | pluie | 1.5 | 8°C |
| Plage d'Excenevex | 23 | 38 | 223° SO | 08h-17h | couvert | 0.7 | 8°C |
| Plage du Vengeron | 23 | 30 | 212° SSO | 08h-20h | pluie | 1.7 | 8°C |
| Plage d'Hermance | 22 | 33 | 235° SO | 08h-20h | pluie | 1.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 14 | 22 | 231° SO | 10h-13h | pluie | 1.8 | 7°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 179° S | aucun | pluie | 1.5 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 17 | 161° SSE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 13 | 311° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 16 | 173° S | aucun | soleil-couvert | 0.1 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 190° S | aucun | soleil-couvert | 0.6 | 11°C |
| Cruas - Nuclear Spot | 6 | 11 | 168° SSE | aucun | soleil-couvert | 0.4 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 173° S | aucun | soleil-couvert | 0.1 | 11°C |
| Nord du Pont de Chavanay | 10 | 16 | 173° S | aucun | soleil-couvert | 0.1 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 18 | 173° S | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 18 | 173° S | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 13 | 26 | 258° OSO | 11h-15h | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 13 | 26 | 258° OSO | 11h-15h | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 18 | 267° O | aucun | soleil-couvert | 0.0 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 37 | 56 | 211° SSO | 08h-20h | orage | 7.4 | 7°C |
| Plage d'Excenevex | 26 | 38 | 212° SSO | 08h-20h | pluie | 5.3 | 8°C |
| Plage du Vengeron | 30 | 45 | 203° SSO | 08h-20h | pluie | 6.1 | 7°C |
| Plage d'Hermance | 28 | 48 | 209° SSO | 08h-20h | pluie | 4.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 17 | 26 | 170° S | 10h-20h | orage | 12.9 | 7°C |
| Lac du Bourget - Cap des Séselets | 20 | 29 | 161° SSE | 11h-20h | orage | 15.1 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 29 | 57 | 165° SSE | 10h-20h | orage | 8.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 19 | 33 | 140° SE | 12h-20h | orage | 17.5 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 26 | 38 | 182° S | 08h-20h | pluie | 3.8 | 8°C |
| La Roche-de-Glun - Base Nautique | 24 | 40 | 183° S | 08h-20h | pluie | 3.4 | 8°C |
| Cruas - Nuclear Spot | 17 | 30 | 173° S | 10h-20h | pluie | 4.2 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 24 | 43 | 175° S | 08h-20h | pluie | 4.1 | 7°C |
| Nord du Pont de Chavanay | 24 | 43 | 175° S | 08h-20h | pluie | 4.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 24 | 48 | 185° S | 08h-20h | pluie | 3.4 | 6°C |
| Saint-Cyr-sur-le-Rhône | 24 | 48 | 185° S | 08h-20h | pluie | 3.3 | 7°C |
| Saint-Romain-des-Iles | 30 | 45 | 174° S | 08h-20h | pluie | 4.1 | 6°C |
| Nord du Pont d'Arciat | 30 | 45 | 174° S | 08h-20h | pluie | 4.1 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 32 | 51 | 186° S | 08h-20h | pluie | 3.6 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Plage d'Excenevex | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Plage du Vengeron | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Plage d'Hermance | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 20 | 145° SE | aucun | orage | 34.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 10 | 24 | 174° S | aucun | orage | 42.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 24 | 148° SSE | aucun | orage | 29.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 19 | 155° SSE | aucun | orage | 34.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 24° NNE | aucun | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 165° SSE | aucun | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 2 | 6 | 312° NO | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 12 | 141° SE | aucun | soleil-couvert | 0.7 | 6°C |
| Nord du Pont de Chavanay | 4 | 12 | 141° SE | aucun | soleil-couvert | 0.7 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 146° SE | aucun | soleil-couvert | 0.5 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 154° SSE | aucun | pluie | 1.5 | 5°C |
| Saint-Romain-des-Iles | 4 | 10 | 213° SSO | aucun | pluie | 5.5 | 6°C |
| Nord du Pont d'Arciat | 4 | 10 | 213° SSO | aucun | pluie | 5.5 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 205° SSO | aucun | soleil-couvert | 0.2 | 6°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Plage d'Excenevex | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Plage du Vengeron | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Plage d'Hermance | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 163° SSE | aucun | orage | 20.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 6 | 14 | 147° SSE | aucun | orage | 19.7 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 22 | 326° NO | aucun | pluie | 9.4 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 19 | 347° NNO | aucun | pluie | 6.8 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 9° N | 08h-15h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 7° N | aucun | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 13 | 29 | 10° N | 08h-16h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 356° N | aucun | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 6 | 15 | 356° N | aucun | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 333° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 345° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 11 | 315° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 3 | 11 | 315° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 32° NNE | aucun | soleil-couvert | 0.0 | 2°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 9 | 34° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 4 | 9 | 36° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 4 | 9 | 34° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 4 | 9 | 34° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 79° E | aucun | soleil | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 13° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 171° S | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 186° S | aucun | soleil-couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 2° N | aucun | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 352° N | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 10 | 21 | 19° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 23° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 5 | 12 | 23° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 22° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 6 | 74° ENE | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 6 | 74° ENE | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 357° N | aucun | soleil | 0.0 | 1°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 242° OSO | 12h-18h | pluie | 4.5 | 5°C |
| Plage d'Excenevex | 10 | 13 | 244° OSO | aucun | pluie | 5.7 | 5°C |
| Plage du Vengeron | 12 | 16 | 242° OSO | 12h-18h | pluie | 4.5 | 5°C |
| Plage d'Hermance | 12 | 16 | 242° OSO | 12h-18h | pluie | 4.5 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 141° SE | aucun | pluie | 8.6 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 323° NO | aucun | pluie | 7.1 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 175° S | aucun | pluie | 9.4 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 180° S | aucun | pluie | 8.7 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 16 | 192° SSO | aucun | pluie | 4.2 | 2°C |
| La Roche-de-Glun - Base Nautique | 10 | 24 | 195° SSO | aucun | pluie | 4.2 | 2°C |
| Cruas - Nuclear Spot | 4 | 9 | 208° SSO | aucun | pluie | 2.4 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 164° SSE | aucun | pluie | 4.2 | 2°C |
| Nord du Pont de Chavanay | 8 | 20 | 164° SSE | aucun | pluie | 4.2 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 20 | 169° S | 13h-20h | pluie | 2.3 | 1°C |
| Saint-Cyr-sur-le-Rhône | 8 | 19 | 164° SSE | aucun | pluie | 4.2 | 1°C |
| Saint-Romain-des-Iles | 9 | 16 | 179° S | aucun | pluie | 8.0 | 1°C |
| Nord du Pont d'Arciat | 9 | 16 | 179° S | aucun | pluie | 8.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 170° S | aucun | pluie | 6.7 | 2°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 12 | 214° SO | aucun | pluie | 1.2 | 8°C |
| Plage d'Excenevex | 11 | 13 | 220° SO | 11h-19h | couvert | 0.0 | 8°C |
| Plage du Vengeron | 10 | 12 | 214° SO | aucun | pluie | 1.2 | 8°C |
| Plage d'Hermance | 10 | 12 | 214° SO | aucun | pluie | 1.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 126° SE | aucun | pluie | 0.8 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 184° S | aucun | pluie | 0.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 357° N | aucun | pluie | 1.1 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 336° NNO | aucun | couvert | 0.4 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 22 | 10° N | 10h-14h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 7° N | aucun | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 12 | 27 | 15° NNE | 08h-15h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 30° NNE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 10 | 30° NNE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 169° S | aucun | couvert | 0.1 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 189° S | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 9 | 16 | 184° S | aucun | couvert | 0.4 | 9°C |
| Nord du Pont d'Arciat | 9 | 16 | 184° S | aucun | couvert | 0.4 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 142° SE | aucun | couvert | 0.3 | 9°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 20 | 207° SSO | 08h-20h | pluie | 24.9 | 9°C |
| Plage d'Excenevex | 22 | 29 | 213° SSO | 08h-20h | pluie | 21.1 | 10°C |
| Plage du Vengeron | 16 | 20 | 207° SSO | 08h-20h | pluie | 24.9 | 9°C |
| Plage d'Hermance | 16 | 20 | 207° SSO | 08h-20h | pluie | 24.9 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 140° SE | aucun | pluie | 24.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 192° SSO | aucun | pluie | 21.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 128° SE | aucun | pluie | 18.5 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 11 | 167° SSE | aucun | pluie | 14.5 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 11 | 170° S | aucun | couvert | 0.2 | 13°C |
| La Roche-de-Glun - Base Nautique | 8 | 14 | 182° S | aucun | couvert | 0.1 | 13°C |
| Cruas - Nuclear Spot | 2 | 7 | 219° SO | aucun | couvert | 0.6 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 10 | 159° SSE | aucun | pluie | 1.1 | 11°C |
| Nord du Pont de Chavanay | 5 | 10 | 159° SSE | aucun | pluie | 1.1 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 169° S | aucun | pluie | 2.9 | 11°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 191° S | aucun | pluie | 1.1 | 11°C |
| Saint-Romain-des-Iles | 6 | 11 | 197° SSO | aucun | pluie | 8.7 | 11°C |
| Nord du Pont d'Arciat | 6 | 11 | 197° SSO | aucun | pluie | 8.7 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 16 | 203° SSO | aucun | pluie | 9.8 | 10°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 218° SO | aucun | soleil-couvert | 0.6 | 7°C |
| Plage d'Excenevex | 9 | 15 | 206° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 10 | 218° SO | aucun | soleil-couvert | 0.6 | 7°C |
| Plage d'Hermance | 7 | 10 | 218° SO | aucun | soleil-couvert | 0.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 19 | 51° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 19 | 346° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 20 | 341° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 13° NNE | 08h-16h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 26 | 16° NNE | 08h-15h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 14 | 30 | 13° NNE | 08h-16h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 12° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 8 | 18 | 12° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 19° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 15° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 5 | 11 | 332° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 5 | 11 | 332° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 11 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 225° SO | 11h-14h | pluie | 0.8 | 9°C |
| Plage d'Excenevex | 12 | 17 | 233° SO | 08h-15h | couvert | 0.6 | 9°C |
| Plage du Vengeron | 10 | 14 | 225° SO | 11h-14h | pluie | 0.8 | 9°C |
| Plage d'Hermance | 10 | 14 | 225° SO | 11h-14h | pluie | 0.8 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 124° SE | aucun | pluie | 3.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 311° NO | aucun | pluie | 2.5 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 354° N | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 171° S | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 7 | 3° N | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 324° NO | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 3 | 7 | 331° NNO | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 127° SE | aucun | soleil-couvert | 0.1 | 12°C |
| Nord du Pont de Chavanay | 3 | 7 | 127° SE | aucun | soleil-couvert | 0.1 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 164° SSE | aucun | soleil-couvert | 0.7 | 11°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 147° SSE | aucun | soleil-couvert | 0.1 | 11°C |
| Saint-Romain-des-Iles | 5 | 11 | 173° S | aucun | pluie | 5.5 | 10°C |
| Nord du Pont d'Arciat | 5 | 11 | 173° S | aucun | pluie | 5.5 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 162° SSE | aucun | soleil-couvert | 0.7 | 10°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 63° ENE | aucun | soleil-couvert | 0.4 | 8°C |
| Plage d'Excenevex | 4 | 6 | 36° NE | aucun | soleil-couvert | 0.1 | 8°C |
| Plage du Vengeron | 3 | 6 | 63° ENE | aucun | soleil-couvert | 0.4 | 8°C |
| Plage d'Hermance | 3 | 6 | 63° ENE | aucun | soleil-couvert | 0.4 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 303° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 20° NNE | aucun | couvert | 0.1 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 146° SE | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 159° SSE | aucun | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 12° NNE | aucun | soleil-couvert | 0.0 | 13°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 355° N | aucun | soleil-couvert | 0.0 | 13°C |
| Cruas - Nuclear Spot | 8 | 20 | 13° NNE | aucun | soleil-couvert | 0.0 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 33° NNE | aucun | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 3 | 8 | 33° NNE | aucun | soleil-couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 68° ENE | aucun | soleil-couvert | 0.2 | 11°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 29° NNE | aucun | soleil-couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 3 | 5 | 192° SSO | aucun | couvert | 0.7 | 10°C |
| Nord du Pont d'Arciat | 3 | 5 | 192° SSO | aucun | couvert | 0.7 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 114° ESE | aucun | couvert | 0.1 | 10°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 218° SO | aucun | pluie | 14.9 | 9°C |
| Plage d'Excenevex | 9 | 11 | 227° SO | aucun | pluie | 8.2 | 9°C |
| Plage du Vengeron | 9 | 11 | 218° SO | aucun | pluie | 14.9 | 9°C |
| Plage d'Hermance | 9 | 11 | 218° SO | aucun | pluie | 14.9 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 134° SE | aucun | pluie | 7.8 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 208° SSO | aucun | pluie | 6.8 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 11 | 27° NNE | aucun | pluie | 1.5 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 7 | 180° S | aucun | pluie | 0.8 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 350° N | aucun | pluie | 0.6 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 320° NO | aucun | soleil-couvert | 0.4 | 11°C |
| Cruas - Nuclear Spot | 5 | 11 | 342° NNO | aucun | soleil | 0.1 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 8 | 100° E | aucun | pluie | 0.5 | 12°C |
| Nord du Pont de Chavanay | 2 | 8 | 100° E | aucun | pluie | 0.5 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 185° S | aucun | pluie | 1.5 | 12°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 126° SE | aucun | pluie | 0.6 | 12°C |
| Saint-Romain-des-Iles | 5 | 9 | 247° OSO | aucun | pluie | 8.1 | 12°C |
| Nord du Pont d'Arciat | 5 | 9 | 247° OSO | aucun | pluie | 8.1 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 153° SSE | aucun | pluie | 4.3 | 10°C |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 17/12/2026 00:28 (Europe/Paris)
- Fichiers générés le : 2026-12-17T00:31:15+01:00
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

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 104° ESE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 9 | 114° ESE | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 8 | 10 | 75° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 189° S | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 142° SE | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 41 | 185° S | 08h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 205° SSO | 09h-12h | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 24 | 208° SSO | 10h-17h | couvert | 0.4 | 12°C |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 188° S | 14h-17h | couvert | 0.1 | 14°C |
| Cruas - Nuclear Spot | 9 | 19 | 209° SSO | aucun | pluie | 2.8 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 24 | 183° S | 10h-20h | soleil-couvert | 0.0 | 13°C |
| Nord du Pont de Chavanay | 15 | 27 | 188° S | 10h-20h | soleil-couvert | 0.0 | 14°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 28 | 181° S | 12h-18h | soleil-couvert | 0.0 | 13°C |
| Saint-Cyr-sur-le-Rhône | 16 | 35 | 190° S | 11h-20h | couvert | 0.0 | 13°C |
| Saint-Romain-des-Iles | 10 | 17 | 195° SSO | aucun | soleil-couvert | 0.0 | 13°C |
| Nord du Pont d'Arciat | 8 | 12 | 202° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 17 | 178° S | aucun | soleil-couvert | 0.0 | 10°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 10 | 196° SSO | aucun | pluie | 1.1 | 7°C |
| Plage d'Excenevex | 6 | 9 | 268° O | aucun | pluie | 2.5 | 7°C |
| Plage du Vengeron | 12 | 15 | 225° SO | aucun | pluie | 1.8 | 8°C |
| Plage d'Hermance | 7 | 10 | 211° SSO | aucun | pluie | 1.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 355° N | aucun | pluie | 1.2 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 5 | 59° ENE | aucun | couvert | 0.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 42 | 172° S | 08h-20h | couvert | 0.6 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 175° S | aucun | couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 21 | 199° SSO | 11h-15h | couvert | 0.5 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 195° SSO | aucun | pluie | 1.8 | 12°C |
| Cruas - Nuclear Spot | 8 | 15 | 197° SSO | aucun | pluie | 5.8 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 22 | 171° S | 08h-15h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 14 | 24 | 176° S | 09h-14h | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 32 | 174° S | 09h-14h | couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 193° SSO | 10h-14h | couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 15 | 24 | 187° S | 09h-16h | couvert | 0.6 | 11°C |
| Nord du Pont d'Arciat | 16 | 23 | 180° S | 09h-15h | couvert | 0.5 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 25 | 188° S | 11h-16h | couvert | 0.5 | 10°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 21 | 233° SO | 08h-14h | pluie | 2.7 | 8°C |
| Plage d'Excenevex | 12 | 16 | 248° OSO | 08h-13h | pluie | 2.1 | 8°C |
| Plage du Vengeron | 11 | 14 | 224° SO | aucun | pluie | 8.3 | 8°C |
| Plage d'Hermance | 12 | 19 | 224° SO | 09h-12h | couvert | 0.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 12 | 153° SSE | aucun | pluie | 3.4 | 10°C |
| Lac du Bourget - Cap des Séselets | 13 | 16 | 210° SSO | 12h-15h | pluie | 5.3 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 25 | 48 | 157° SSE | 08h-20h | pluie | 4.1 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 16 | 142° SE | aucun | pluie | 1.3 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 26 | 209° SSO | 08h-20h | orage | 17.6 | 9°C |
| La Roche-de-Glun - Base Nautique | 17 | 28 | 185° S | 08h-17h | pluie | 6.2 | 10°C |
| Cruas - Nuclear Spot | 6 | 9 | 98° E | aucun | orage | 15.6 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 28 | 177° S | 08h-18h | pluie | 2.7 | 10°C |
| Nord du Pont de Chavanay | 16 | 28 | 177° S | 08h-18h | pluie | 2.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 36 | 190° S | 08h-20h | pluie | 4.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 18 | 36 | 190° S | 08h-20h | pluie | 4.5 | 9°C |
| Saint-Romain-des-Iles | 22 | 33 | 181° S | 08h-18h | pluie | 3.8 | 10°C |
| Nord du Pont d'Arciat | 22 | 33 | 181° S | 08h-18h | pluie | 3.8 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 33 | 191° S | 08h-20h | pluie | 4.0 | 9°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 9 | 65° ENE | aucun | orage | 7.8 | 7°C |
| Plage d'Excenevex | 5 | 6 | 61° ENE | aucun | orage | 7.1 | 7°C |
| Plage du Vengeron | 6 | 8 | 19° NNE | aucun | pluie | 7.4 | 8°C |
| Plage d'Hermance | 6 | 8 | 68° ENE | aucun | orage | 7.9 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 14 | 160° SSE | aucun | pluie | 5.4 | 10°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 140° SE | aucun | orage | 14.7 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 35 | 172° S | 08h-20h | orage | 10.2 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 160° SSE | aucun | orage | 11.5 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 19 | 189° S | 09h-15h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 13 | 22 | 183° S | 09h-18h | soleil-couvert | 0.1 | 11°C |
| Cruas - Nuclear Spot | 7 | 13 | 200° SSO | aucun | couvert | 0.1 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 21 | 164° SSE | 13h-17h | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 12 | 21 | 164° SSE | 13h-17h | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 179° S | 09h-19h | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 24 | 179° S | 09h-19h | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 12 | 18 | 173° S | 10h-17h | soleil-couvert | 0.6 | 11°C |
| Nord du Pont d'Arciat | 12 | 18 | 173° S | 10h-17h | soleil-couvert | 0.6 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 22 | 193° SSO | 10h-20h | couvert | 0.5 | 11°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 213° SSO | 12h-17h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 11 | 14 | 220° SO | aucun | couvert | 0.1 | 8°C |
| Plage du Vengeron | 10 | 13 | 227° SO | aucun | couvert | 0.5 | 8°C |
| Plage d'Hermance | 10 | 15 | 206° SSO | aucun | couvert | 0.5 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 128° SE | aucun | couvert | 0.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 112° ESE | aucun | couvert | 0.6 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 17 | 23° NNE | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 356° N | aucun | soleil-couvert | 0.2 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 16° NNE | aucun | pluie | 1.4 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 12 | 23° NNE | aucun | pluie | 2.3 | 8°C |
| Cruas - Nuclear Spot | 4 | 12 | 33° NNE | aucun | pluie | 0.9 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 10 | 191° S | aucun | pluie | 4.8 | 7°C |
| Nord du Pont de Chavanay | 5 | 10 | 191° S | aucun | pluie | 4.8 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 174° S | aucun | pluie | 3.4 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 183° S | aucun | pluie | 4.4 | 7°C |
| Saint-Romain-des-Iles | 6 | 10 | 179° S | aucun | pluie | 1.6 | 7°C |
| Nord du Pont d'Arciat | 6 | 10 | 179° S | aucun | pluie | 1.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 158° SSE | aucun | pluie | 1.8 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 257° OSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 5 | 9 | 257° OSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 9 | 257° OSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 9 | 257° OSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 273° O | aucun | pluie | 2.4 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 267° O | aucun | pluie | 3.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 17 | 328° NNO | aucun | pluie | 5.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 18 | 358° N | aucun | pluie | 2.4 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 40 | 360° N | 09h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 17 | 34 | 354° N | 09h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 16 | 41 | 4° N | 10h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 349° N | 10h-20h | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 12 | 27 | 349° N | 10h-20h | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 338° NNO | 11h-16h | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 344° NNO | 10h-19h | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 11 | 20 | 322° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 11 | 20 | 322° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 21 | 338° NNO | aucun | couvert | 0.0 | 5°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 7 | 11 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 7 | 11 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 7 | 11 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 344° NNO | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 3° N | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 18 | 333° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 19 | 3° N | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 35 | 4° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 16 | 32 | 3° N | 08h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 18 | 40 | 10° N | 08h-20h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 28 | 351° N | 10h-20h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 13 | 28 | 351° N | 10h-20h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 25 | 352° N | 11h-20h | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 347° NNO | 11h-20h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 12 | 20 | 357° N | 13h-20h | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 12 | 20 | 357° N | 13h-20h | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 25 | 347° NNO | 13h-20h | couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 19 | 37° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 11 | 20 | 28° NNE | 08h-11h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 10 | 19 | 37° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 10 | 19 | 37° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 337° NNO | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 35° NE | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 11° N | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 350° N | aucun | couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 33 | 4° N | 08h-20h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 357° N | 08h-17h | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 15 | 33 | 13° NNE | 08h-20h | couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 347° NNO | 08h-13h | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 10 | 23 | 347° NNO | 08h-13h | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 343° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 340° NNO | 08h-13h | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 9 | 16 | 347° NNO | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 9 | 16 | 347° NNO | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 19 | 347° NNO | aucun | couvert | 0.0 | 4°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 228° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 5 | 6 | 206° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 8 | 228° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 6 | 8 | 228° SO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 105° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 8° N | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 183° S | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 185° S | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 359° N | aucun | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 339° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 7 | 22 | 21° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 39° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 3 | 10 | 39° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 69° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 36° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 7 | 142° SE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 7 | 142° SE | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 124° SE | aucun | soleil-couvert | 0.0 | 5°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 205° SSO | 08h-15h | pluie | 7.4 | 7°C |
| Plage d'Excenevex | 18 | 23 | 218° SO | 08h-16h | pluie | 5.7 | 7°C |
| Plage du Vengeron | 12 | 16 | 205° SSO | 08h-15h | pluie | 7.4 | 7°C |
| Plage d'Hermance | 12 | 16 | 205° SSO | 08h-15h | pluie | 7.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 12 | 142° SE | aucun | pluie | 8.4 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 190° S | aucun | pluie | 7.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 353° N | aucun | pluie | 6.6 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 20 | 353° N | aucun | pluie | 6.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 18° NNE | aucun | soleil-couvert | 0.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 23 | 20° NNE | aucun | soleil-couvert | 0.6 | 7°C |
| Cruas - Nuclear Spot | 7 | 21 | 2° N | aucun | soleil-couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 20 | 3° N | aucun | pluie | 1.8 | 7°C |
| Nord du Pont de Chavanay | 5 | 20 | 3° N | aucun | pluie | 1.8 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 19 | 333° NNO | aucun | pluie | 1.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 17 | 340° NNO | aucun | pluie | 1.8 | 7°C |
| Saint-Romain-des-Iles | 11 | 20 | 316° NO | aucun | pluie | 4.2 | 6°C |
| Nord du Pont d'Arciat | 11 | 20 | 316° NO | aucun | pluie | 4.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 314° NO | aucun | pluie | 2.4 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 226° SO | 08h-15h | pluie | 8.4 | 4°C |
| Plage d'Excenevex | 16 | 20 | 229° SO | 08h-15h | pluie | 6.8 | 5°C |
| Plage du Vengeron | 16 | 21 | 226° SO | 08h-15h | pluie | 8.4 | 4°C |
| Plage d'Hermance | 16 | 21 | 226° SO | 08h-15h | pluie | 8.4 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 16 | 144° SE | aucun | pluie | 16.8 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 13 | 187° S | aucun | pluie | 14.4 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 23 | 357° N | aucun | pluie | 14.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 130° SE | aucun | pluie | 14.4 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 2° N | 17h-20h | pluie | 1.3 | 5°C |
| La Roche-de-Glun - Base Nautique | 18 | 35 | 3° N | 17h-20h | pluie | 1.3 | 4°C |
| Cruas - Nuclear Spot | 7 | 18 | 341° NNO | aucun | couvert | 0.9 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 161° SSE | aucun | pluie | 6.1 | 4°C |
| Nord du Pont de Chavanay | 8 | 15 | 161° SSE | aucun | pluie | 6.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 20 | 170° S | 10h-14h | pluie | 1.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 15 | 167° SSE | aucun | pluie | 6.0 | 3°C |
| Saint-Romain-des-Iles | 8 | 14 | 186° S | aucun | pluie | 11.4 | 4°C |
| Nord du Pont d'Arciat | 8 | 14 | 186° S | aucun | pluie | 11.4 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 16 | 193° SSO | aucun | pluie | 7.8 | 4°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 235° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 8 | 12 | 222° SO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 12 | 235° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 9 | 12 | 235° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 92° E | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 55° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 21 | 6° N | aucun | soleil-couvert | 0.0 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 21 | 359° N | aucun | soleil-couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 32 | 7° N | 08h-16h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 5° N | 08h-16h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 16 | 35 | 8° N | 08h-17h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 355° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 9 | 21 | 355° N | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 350° N | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 350° N | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 5 | 10 | 303° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 5 | 10 | 303° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 328° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 223° SO | 08h-20h | pluie | 19.1 | 8°C |
| Plage d'Excenevex | 19 | 25 | 221° SO | 08h-20h | pluie | 16.5 | 9°C |
| Plage du Vengeron | 15 | 19 | 223° SO | 08h-20h | pluie | 19.1 | 8°C |
| Plage d'Hermance | 15 | 19 | 223° SO | 08h-20h | pluie | 19.1 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 15 | 133° SE | aucun | pluie | 14.8 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 13 | 201° SSO | aucun | pluie | 13.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 11 | 122° ESE | aucun | pluie | 2.1 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 160° SSE | aucun | pluie | 2.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 21 | 190° S | aucun | couvert | 0.2 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 195° SSO | 14h-20h | couvert | 0.2 | 9°C |
| Cruas - Nuclear Spot | 4 | 13 | 218° SO | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 22 | 173° S | 14h-19h | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 11 | 22 | 173° S | 14h-19h | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 25 | 168° SSE | 08h-20h | pluie | 2.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 11 | 22 | 173° S | 13h-19h | couvert | 0.6 | 9°C |
| Saint-Romain-des-Iles | 11 | 19 | 176° S | 10h-14h | pluie | 3.2 | 10°C |
| Nord du Pont d'Arciat | 11 | 19 | 176° S | 10h-14h | pluie | 3.2 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 28 | 192° SSO | 10h-20h | pluie | 2.9 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 218° SO | 09h-20h | soleil | 0.6 | 8°C |
| Plage d'Excenevex | 14 | 17 | 233° SO | 08h-20h | soleil | 0.0 | 8°C |
| Plage du Vengeron | 12 | 15 | 218° SO | 09h-20h | soleil | 0.6 | 8°C |
| Plage d'Hermance | 12 | 15 | 218° SO | 09h-20h | soleil | 0.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 17 | 141° SE | aucun | soleil | 0.6 | 5°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 210° SSO | aucun | pluie | 1.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 146° SE | aucun | pluie | 3.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 153° SSE | aucun | pluie | 1.8 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 186° S | aucun | soleil-couvert | 0.7 | 11°C |
| La Roche-de-Glun - Base Nautique | 9 | 21 | 191° S | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 6 | 16 | 199° SSO | aucun | pluie | 0.9 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 26 | 185° S | aucun | pluie | 1.2 | 11°C |
| Nord du Pont de Chavanay | 11 | 26 | 185° S | aucun | pluie | 1.2 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 29 | 179° S | 16h-20h | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 182° S | 17h-20h | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 15 | 26 | 184° S | 14h-20h | soleil | 0.4 | 10°C |
| Nord du Pont d'Arciat | 15 | 26 | 184° S | 14h-20h | soleil | 0.4 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 30 | 186° S | 16h-20h | soleil | 0.0 | 10°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 237° OSO | 08h-13h | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 15 | 19 | 249° OSO | 08h-13h | soleil | 0.0 |  |
| Plage du Vengeron | 16 | 21 | 237° OSO | 08h-13h | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 16 | 21 | 237° OSO | 08h-13h | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 10 | 26 | 177° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 7 | 23 | 207° SSO | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 32 | 170° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 32 | 168° SSE | aucun | couvert | 0.6 |  |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 40 | 196° SSO | 08h-13h | soleil-couvert | 0.6 |  |
| La Roche-de-Glun - Base Nautique | 14 | 34 | 196° SSO | 08h-13h | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 11 | 27 | 181° S | aucun | soleil-couvert | 0.6 |  |
| Centrale de Saint-Alban-du-Rhône | 17 | 41 | 185° S | 08h-13h | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 17 | 41 | 185° S | 08h-13h | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 42 | 180° S | 08h-13h | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 18 | 42 | 184° S | 08h-13h | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 16 | 37 | 200° SSO | 08h-13h | couvert | 0.6 |  |
| Nord du Pont d'Arciat | 16 | 37 | 200° SSO | 08h-13h | couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 37 | 185° S | 08h-13h | soleil-couvert | 0.0 |  |

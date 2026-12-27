# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 27/12/2026 12:55 (Europe/Paris)
- Fichiers générés le : 2026-12-27T12:58:32+01:00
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

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 204° SSO | aucun | couvert | 0.2 | 8°C |
| Plage d'Excenevex | 9 | 13 | 191° S | aucun | pluie | 1.0 | 8°C |
| Plage du Vengeron | 8 | 12 | 181° S | aucun | couvert | 0.2 | 9°C |
| Plage d'Hermance | 9 | 12 | 204° SSO | aucun | couvert | 0.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 0 | 333° NNO | aucun | pluie | 0.8 | 8°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 20° NNE | aucun | couvert | 0.7 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 41 | 355° N | 09h-20h | couvert | 0.2 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 22 | 39 | 3° N | 10h-20h | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 28 | 6° N | 08h-17h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 346° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 27 | 29° NNE | 11h-17h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 8° N | aucun | soleil-couvert | 0.3 | 9°C |
| Nord du Pont de Chavanay | 9 | 17 | 324° NO | aucun | couvert | 0.3 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 342° NNO | aucun | soleil-couvert | 0.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 17 | 18° NNE | aucun | couvert | 0.4 | 9°C |
| Saint-Romain-des-Iles | 7 | 12 | 338° NNO | aucun | pluie | 2.6 | 9°C |
| Nord du Pont d'Arciat | 9 | 14 | 307° NO | aucun | pluie | 2.9 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 2° N | aucun | couvert | 0.1 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 220° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 10 | 228° SO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 4 | 5 | 204° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 7 | 9 | 214° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 357° N | aucun | couvert | 0.3 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 334° NNO | aucun | couvert | 0.1 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 31 | 355° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 17 | 30 | 346° NNO | 10h-20h | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 6° N | 08h-18h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 5° N | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 14 | 29 | 18° NNE | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 347° NNO | aucun | couvert | 0.1 | 11°C |
| Nord du Pont de Chavanay | 8 | 15 | 338° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 333° NNO | aucun | couvert | 0.6 | 11°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 356° N | aucun | pluie | 1.0 | 11°C |
| Saint-Romain-des-Iles | 6 | 10 | 315° NO | aucun | couvert | 0.1 | 10°C |
| Nord du Pont d'Arciat | 8 | 12 | 313° NO | aucun | couvert | 0.1 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 52° NE | aucun | couvert | 0.8 | 8°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 203° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 246° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 8 | 210° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 8 | 216° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 38° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 50° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 33° NNE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 10 | 338° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 23 | 10° N | 08h-18h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 11 | 18 | 18° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 32 | 13° NNE | 08h-20h | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 4° N | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 8 | 15 | 4° N | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 9° N | aucun | soleil-couvert | 0.1 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 9° N | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 3 | 3 | 155° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 3 | 7 | 155° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 66° ENE | aucun | soleil-couvert | 0.0 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 212° SSO | 12h-20h | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 13 | 17 | 231° SO | 15h-20h | couvert | 0.0 | 10°C |
| Plage du Vengeron | 15 | 21 | 208° SSO | 17h-20h | couvert | 0.0 | 10°C |
| Plage d'Hermance | 12 | 18 | 193° SSO | 14h-20h | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 11° N | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 70° ENE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 29 | 168° SSE | 10h-20h | couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 149° SSE | aucun | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 29 | 200° SSO | 08h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 18 | 32 | 196° SSO | 09h-20h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 8 | 15 | 192° SSO | aucun | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 31 | 174° S | 10h-20h | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 18 | 31 | 174° S | 10h-20h | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 35 | 194° SSO | 08h-20h | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 18 | 35 | 194° SSO | 08h-20h | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 14 | 22 | 186° S | 16h-20h | couvert | 0.1 | 8°C |
| Nord du Pont d'Arciat | 14 | 22 | 186° S | 16h-20h | couvert | 0.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 23 | 38 | 191° S | 11h-20h | couvert | 0.0 | 9°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 23 | 33 | 216° SO | 08h-16h | pluie | 2.6 | 6°C |
| Plage d'Excenevex | 22 | 27 | 223° SO | 08h-16h | pluie | 1.9 | 6°C |
| Plage du Vengeron | 19 | 26 | 208° SSO | 08h-18h | pluie | 2.7 | 5°C |
| Plage d'Hermance | 19 | 30 | 214° SO | 08h-16h | pluie | 2.7 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 20 | 18° NNE | aucun | orage | 7.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 11 | 13 | 167° SSE | aucun | soleil-couvert | 0.2 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 153° SSE | 09h-13h | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 14 | 129° SE | aucun | soleil | 0.2 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 14 | 185° S | aucun | soleil-couvert | 0.3 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 199° SSO | aucun | soleil-couvert | 0.9 | 10°C |
| Cruas - Nuclear Spot | 9 | 21 | 229° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 14 | 147° SSE | aucun | soleil-couvert | 0.1 | 10°C |
| Nord du Pont de Chavanay | 9 | 14 | 147° SSE | aucun | soleil-couvert | 0.1 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 24 | 250° OSO | aucun | soleil-couvert | 0.2 | 9°C |
| Saint-Cyr-sur-le-Rhône | 8 | 14 | 187° S | aucun | soleil-couvert | 0.5 | 9°C |
| Saint-Romain-des-Iles | 12 | 24 | 250° OSO | aucun | soleil-couvert | 0.6 | 7°C |
| Nord du Pont d'Arciat | 12 | 24 | 250° OSO | aucun | soleil-couvert | 0.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 15 | 195° SSO | aucun | soleil-couvert | 0.5 | 8°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 27 | 216° SO | 08h-20h | pluie | 10.4 | 5°C |
| Plage d'Excenevex | 17 | 27 | 216° SO | 08h-20h | pluie | 10.4 | 5°C |
| Plage du Vengeron | 17 | 27 | 216° SO | 08h-20h | pluie | 10.4 | 5°C |
| Plage d'Hermance | 17 | 27 | 216° SO | 08h-20h | pluie | 10.4 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 16 | 147° SSE | aucun | pluie | 9.7 | 2°C |
| Lac du Bourget - Cap des Séselets | 7 | 24 | 185° S | aucun | pluie | 13.4 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 22 | 155° SSE | aucun | pluie | 9.9 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 17 | 168° SSE | aucun | pluie | 10.6 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 170° S | 10h-19h | pluie | 5.4 | 6°C |
| La Roche-de-Glun - Base Nautique | 16 | 34 | 176° S | 08h-20h | pluie | 3.9 | 6°C |
| Cruas - Nuclear Spot | 12 | 28 | 173° S | 12h-17h | pluie | 2.6 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 31 | 173° S | 09h-19h | pluie | 3.6 | 5°C |
| Nord du Pont de Chavanay | 13 | 31 | 173° S | 09h-19h | pluie | 3.6 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 32 | 174° S | 08h-19h | pluie | 3.3 | 5°C |
| Saint-Cyr-sur-le-Rhône | 14 | 33 | 175° S | 09h-19h | pluie | 3.0 | 5°C |
| Saint-Romain-des-Iles | 12 | 21 | 171° S | 11h-14h | pluie | 2.1 | 4°C |
| Nord du Pont d'Arciat | 12 | 21 | 171° S | 11h-14h | pluie | 2.1 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 29 | 183° S | 08h-20h | pluie | 4.7 | 5°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 20 | 32 | 214° SO | 08h-20h | orage | 35.1 | 9°C |
| Plage d'Excenevex | 20 | 32 | 214° SO | 08h-20h | orage | 35.1 | 9°C |
| Plage du Vengeron | 20 | 32 | 214° SO | 08h-20h | orage | 35.1 | 9°C |
| Plage d'Hermance | 20 | 32 | 214° SO | 08h-20h | orage | 35.1 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 24 | 165° SSE | 08h-18h | orage | 28.9 | 7°C |
| Lac du Bourget - Cap des Séselets | 11 | 26 | 173° S | 09h-17h | orage | 22.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 22 | 146° SE | aucun | pluie | 26.9 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 16 | 153° SSE | aucun | orage | 34.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 26° NNE | aucun | soleil-couvert | 0.6 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 44° NE | aucun | soleil-couvert | 0.6 | 4°C |
| Cruas - Nuclear Spot | 7 | 17 | 16° NNE | aucun | soleil-couvert | 0.6 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 12 | 14° NNE | aucun | pluie | 3.0 | 4°C |
| Nord du Pont de Chavanay | 3 | 12 | 14° NNE | aucun | pluie | 3.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 9 | 40° NE | aucun | pluie | 2.4 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 355° N | aucun | pluie | 3.0 | 3°C |
| Saint-Romain-des-Iles | 4 | 9 | 320° NO | aucun | pluie | 1.2 | 3°C |
| Nord du Pont d'Arciat | 4 | 9 | 320° NO | aucun | pluie | 1.2 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 12 | 333° NNO | aucun | pluie | 3.6 | 2°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 33° NNE | 13h-20h | pluie | 2.1 | 1°C |
| Plage d'Excenevex | 17 | 24 | 32° NNE | 13h-20h | pluie | 2.1 | 2°C |
| Plage du Vengeron | 16 | 22 | 33° NNE | 13h-20h | pluie | 2.1 | 1°C |
| Plage d'Hermance | 16 | 22 | 33° NNE | 13h-20h | pluie | 2.1 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 25 | 11° N | aucun | orage | 18.6 | -2°C |
| Lac du Bourget - Cap des Séselets | 7 | 18 | 242° OSO | aucun | orage | 20.7 | -1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 351° N | aucun | orage | 22.8 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 21 | 345° NNO | aucun | orage | 22.4 | -5°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 38 | 359° N | 08h-20h | pluie | 1.8 | 2°C |
| La Roche-de-Glun - Base Nautique | 16 | 32 | 353° N | 08h-20h | pluie | 1.2 | 2°C |
| Cruas - Nuclear Spot | 18 | 42 | 11° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 28 | 346° NNO | 11h-20h | soleil-couvert | 0.9 | 2°C |
| Nord du Pont de Chavanay | 13 | 28 | 346° NNO | 11h-20h | soleil-couvert | 0.9 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 348° NNO | 11h-20h | soleil-couvert | 0.3 | 2°C |
| Saint-Cyr-sur-le-Rhône | 13 | 27 | 345° NNO | 12h-20h | soleil-couvert | 0.8 | 2°C |
| Saint-Romain-des-Iles | 12 | 21 | 0° N | 10h-16h | couvert | 0.4 | 2°C |
| Nord du Pont d'Arciat | 12 | 21 | 0° N | 10h-16h | couvert | 0.4 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 26 | 355° N | 11h-20h | soleil-couvert | 0.0 | 2°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 23 | 30° NNE | 08h-20h | soleil-couvert | 0.0 | 1°C |
| Plage d'Excenevex | 19 | 26 | 29° NNE | 08h-20h | soleil-couvert | 0.1 | 2°C |
| Plage du Vengeron | 16 | 23 | 30° NNE | 08h-20h | soleil-couvert | 0.0 | 1°C |
| Plage d'Hermance | 16 | 23 | 30° NNE | 08h-20h | soleil-couvert | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 25 | 13° NNE | 12h-17h | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 8 | 24 | 14° NNE | aucun | soleil | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 348° NNO | aucun | pluie | 3.1 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 28 | 342° NNO | aucun | pluie | 1.9 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 22 | 47 | 1° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 19 | 38 | 356° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 18 | 44 | 10° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 34 | 345° NNO | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 14 | 34 | 345° NNO | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 29 | 344° NNO | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 14 | 31 | 341° NNO | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 12 | 21 | 359° N | 11h-20h | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 12 | 21 | 359° N | 11h-20h | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 27 | 345° NNO | 08h-20h | soleil-couvert | 0.0 | 2°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 26 | 28° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 21 | 30 | 30° NNE | 08h-20h | couvert | 0.0 | 2°C |
| Plage du Vengeron | 18 | 26 | 28° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 18 | 26 | 28° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 1° N | aucun | couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 8 | 20 | 25° NNE | aucun | couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 18 | 4° N | aucun | pluie | 1.3 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 357° N | aucun | pluie | 1.3 | -5°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 40 | 4° N | 08h-20h | couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 17 | 36 | 1° N | 08h-20h | couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 19 | 42 | 11° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 349° N | 08h-20h | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 14 | 31 | 349° N | 08h-20h | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 348° NNO | 08h-20h | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 346° NNO | 08h-20h | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 13 | 23 | 349° N | 08h-18h | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 13 | 23 | 349° N | 08h-18h | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 28 | 349° N | 08h-20h | soleil-couvert | 0.0 | 1°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 20 | 29° NNE | aucun | couvert | 0.0 | 2°C |
| Plage d'Excenevex | 12 | 20 | 23° NNE | aucun | couvert | 0.0 | 1°C |
| Plage du Vengeron | 11 | 20 | 29° NNE | aucun | couvert | 0.0 | 2°C |
| Plage d'Hermance | 11 | 20 | 29° NNE | aucun | couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 324° NO | aucun | couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 1 | 10 | 356° N | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 29° NNE | aucun | couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 360° N | aucun | couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 6° N | 08h-20h | couvert | 0.0 | 1°C |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 4° N | 08h-17h | couvert | 0.0 | 1°C |
| Cruas - Nuclear Spot | 16 | 38 | 12° NNE | 08h-20h | couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 355° N | aucun | couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 10 | 22 | 355° N | aucun | couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 346° NNO | aucun | couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 10 | 21 | 345° NNO | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 6 | 14 | 320° NO | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 6 | 14 | 320° NO | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 17 | 340° NNO | aucun | couvert | 0.0 | 0°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 202° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 7 | 204° SSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 8 | 202° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 8 | 202° SSO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 3 | 98° E | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 24° NNE | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 13 | 16° NNE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 12 | 34° NE | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 24 | 7° N | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 341° NNO | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 10 | 25 | 21° NNE | aucun | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 20° NNE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 3 | 9 | 20° NNE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 79° E | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 9° N | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 3 | 5 | 144° SE | aucun | couvert | 0.1 | 4°C |
| Nord du Pont d'Arciat | 3 | 5 | 144° SE | aucun | couvert | 0.1 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 135° SE | aucun | couvert | 0.1 | 3°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 238° OSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 8 | 10 | 226° SO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 8 | 10 | 238° OSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 8 | 10 | 238° OSO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 118° ESE | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 38° NE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 155° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 166° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 13° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 7 | 206° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 5 | 16 | 10° N | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 216° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 3 | 7 | 216° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 212° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 203° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 4 | 8 | 164° SSE | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 4 | 8 | 164° SSE | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 157° SSE | aucun | couvert | 0.0 | 9°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 209° SSO | 10h-20h | pluie | 4.9 | 7°C |
| Plage d'Excenevex | 15 | 19 | 219° SO | 08h-20h | pluie | 6.7 | 7°C |
| Plage du Vengeron | 11 | 14 | 209° SSO | 10h-20h | pluie | 4.9 | 7°C |
| Plage d'Hermance | 11 | 14 | 209° SSO | 10h-20h | pluie | 4.9 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 126° SE | aucun | pluie | 11.3 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 11 | 210° SSO | aucun | pluie | 8.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 16 | 319° NO | aucun | pluie | 5.9 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 17 | 304° NO | aucun | pluie | 3.9 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 8 | 200° SSO | aucun | soleil-couvert | 0.7 | 10°C |
| La Roche-de-Glun - Base Nautique | 2 | 8 | 176° S | aucun | couvert | 0.9 | 10°C |
| Cruas - Nuclear Spot | 4 | 13 | 324° NO | aucun | soleil-couvert | 0.6 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 5 | 144° SE | aucun | couvert | 0.7 | 10°C |
| Nord du Pont de Chavanay | 2 | 5 | 144° SE | aucun | couvert | 0.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 177° S | aucun | pluie | 1.3 | 10°C |
| Saint-Cyr-sur-le-Rhône | 2 | 15 | 268° O | aucun | couvert | 0.8 | 10°C |
| Saint-Romain-des-Iles | 5 | 17 | 260° O | aucun | pluie | 1.3 | 8°C |
| Nord du Pont d'Arciat | 5 | 17 | 260° O | aucun | pluie | 1.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 149° SSE | aucun | pluie | 4.8 | 6°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 191° S | 08h-17h | soleil-couvert | 0.6 | 5°C |
| Plage d'Excenevex | 18 | 24 | 206° SSO | 08h-20h | soleil-couvert | 0.6 | 5°C |
| Plage du Vengeron | 14 | 20 | 191° S | 08h-17h | soleil-couvert | 0.6 | 5°C |
| Plage d'Hermance | 14 | 20 | 191° S | 08h-17h | soleil-couvert | 0.6 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 101° E | aucun | pluie | 1.2 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 188° S | aucun | pluie | 1.2 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 15 | 4° N | aucun | pluie | 2.4 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 16 | 1° N | aucun | pluie | 2.4 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 49° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 7 | 16 | 22° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 344° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 7 | 16 | 344° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 326° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 17 | 334° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 13 | 26 | 294° ONO | 08h-13h | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 13 | 26 | 294° ONO | 08h-13h | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 313° NO | aucun | soleil-couvert | 0.0 | 6°C |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 24/12/2026 23:04 (Europe/Paris)
- Fichiers générés le : 2026-12-24T23:05:06+01:00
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

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 217° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 200° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 234° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 6 | 8 | 225° SO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 0 | 360° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 167° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 0 | 344° NNO | 08h-20h | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 340° NNO | 13h-16h | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 355° N | 11h-19h | soleil | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 341° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 12 | 24 | 24° NNE | 14h-19h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 24° NNE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 8 | 11 | 27° NNE | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 22° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 9 | 30° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 6 | 194° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 6 | 8 | 186° S | aucun | soleil | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 3 | 42° NE | aucun | soleil-couvert | 0.0 | 7°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 72° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 207° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 318° NO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 4 | 5 | 28° NNE | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 18° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 23° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 27 | 345° NNO | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 17 | 30 | 313° NO | 11h-20h | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 32 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 9° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 23 | 45 | 19° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 21 | 347° NNO | 14h-20h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 10 | 18 | 336° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 353° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 21° NNE | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 5 | 62° ENE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 8 | 11 | 344° NNO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 346° NNO | aucun | couvert | 0.0 | 7°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 203° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 225° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 220° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 223° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 360° N | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 176° S | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 9 | 184° S | aucun | soleil | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 8 | 194° SSO | aucun | soleil | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 12° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 11 | 341° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 13 | 27 | 25° NNE | 08h-11h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 7 | 161° SSE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 4 | 8 | 177° S | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 121° ESE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 210° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 7 | 11 | 169° S | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 8 | 12 | 169° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 143° SE | aucun | soleil-couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 24° NNE | 14h-20h | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 19 | 26 | 31° NNE | 13h-20h | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 17 | 24 | 32° NNE | 13h-20h | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 15 | 23 | 30° NNE | 14h-20h | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 14 | 23 | 351° N | 13h-19h | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 18 | 27 | 338° NNO | 13h-20h | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 39 | 357° N | 08h-20h | pluie | 9.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 18 | 34 | 1° N | 09h-20h | pluie | 1.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 27 | 15° NNE | 08h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 24 | 9° N | 12h-20h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 16 | 32 | 14° NNE | 11h-18h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 8° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 9 | 16 | 8° N | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 12° NNE | aucun | couvert | 0.4 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 12° NNE | aucun | couvert | 0.4 | 8°C |
| Saint-Romain-des-Iles | 7 | 10 | 155° SSE | aucun | pluie | 1.3 | 8°C |
| Nord du Pont d'Arciat | 7 | 10 | 155° SSE | aucun | pluie | 1.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 107° ESE | aucun | couvert | 0.9 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 235° SO | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 6 | 11 | 62° ENE | aucun | soleil | 0.0 | 5°C |
| Plage du Vengeron | 3 | 4 | 167° SSE | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 4 | 5 | 167° SSE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 33° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 355° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 9 | 47° NE | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 4 | 300° ONO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 12° NNE | 08h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 21 | 11° N | 10h-19h | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 17 | 33 | 7° N | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 10° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 9 | 16 | 10° N | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 18° NNE | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 18° NNE | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 6 | 164° SSE | aucun | couvert | 0.2 | 8°C |
| Nord du Pont d'Arciat | 4 | 6 | 164° SSE | aucun | couvert | 0.2 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 3 | 270° O | aucun | couvert | 0.1 | 7°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 241° OSO | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 7 | 241° OSO | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 4 | 7 | 241° OSO | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 4 | 7 | 241° OSO | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 62° ENE | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 120° ESE | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 9 | 40° NE | aucun | soleil | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 5 | 202° SSO | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 4° N | 10h-15h | soleil | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 1° N | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 11 | 24 | 11° N | 09h-14h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 23° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 6 | 14 | 23° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 46° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 20° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 2 | 3 | 173° S | aucun | soleil-couvert | 0.3 | 8°C |
| Nord du Pont d'Arciat | 2 | 3 | 173° S | aucun | soleil-couvert | 0.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 355° N | aucun | soleil-couvert | 0.0 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 236° SO | 08h-16h | pluie | 4.8 | 7°C |
| Plage d'Excenevex | 12 | 19 | 236° SO | 08h-16h | pluie | 4.8 | 7°C |
| Plage du Vengeron | 12 | 19 | 236° SO | 08h-16h | pluie | 4.8 | 7°C |
| Plage d'Hermance | 12 | 19 | 236° SO | 08h-16h | pluie | 4.8 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 11 | 154° SSE | aucun | pluie | 16.7 | 4°C |
| Lac du Bourget - Cap des Séselets | 6 | 13 | 276° O | aucun | pluie | 27.7 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 12 | 153° SSE | aucun | pluie | 13.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 12 | 203° SSO | aucun | pluie | 12.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 18 | 199° SSO | aucun | pluie | 8.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 201° SSO | aucun | pluie | 7.4 | 8°C |
| Cruas - Nuclear Spot | 6 | 18 | 210° SSO | aucun | pluie | 10.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 178° S | 08h-14h | pluie | 3.7 | 7°C |
| Nord du Pont de Chavanay | 11 | 25 | 178° S | 08h-14h | pluie | 3.7 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 26 | 180° S | 08h-17h | pluie | 7.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 176° S | 08h-16h | pluie | 6.0 | 7°C |
| Saint-Romain-des-Iles | 8 | 14 | 181° S | aucun | pluie | 14.7 | 7°C |
| Nord du Pont d'Arciat | 8 | 14 | 181° S | aucun | pluie | 14.7 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 26 | 190° S | 08h-16h | pluie | 5.7 | 7°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 23 | 224° SO | 11h-20h | pluie | 7.5 | 4°C |
| Plage d'Excenevex | 14 | 23 | 224° SO | 11h-20h | pluie | 7.5 | 4°C |
| Plage du Vengeron | 14 | 23 | 224° SO | 11h-20h | pluie | 7.5 | 4°C |
| Plage d'Hermance | 14 | 23 | 224° SO | 11h-20h | pluie | 7.5 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 15 | 260° O | aucun | pluie | 7.4 | 1°C |
| Lac du Bourget - Cap des Séselets | 6 | 14 | 272° O | aucun | pluie | 8.2 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 22 | 316° NO | aucun | pluie | 6.7 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 16 | 332° NNO | aucun | pluie | 3.4 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 359° N | aucun | pluie | 4.3 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 346° NNO | aucun | pluie | 3.6 | 5°C |
| Cruas - Nuclear Spot | 8 | 20 | 9° N | aucun | pluie | 5.4 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 1° N | aucun | pluie | 3.1 | 5°C |
| Nord du Pont de Chavanay | 4 | 9 | 1° N | aucun | pluie | 3.1 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 20° NNE | aucun | pluie | 1.8 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 359° N | aucun | pluie | 2.5 | 4°C |
| Saint-Romain-des-Iles | 1 | 4 | 180° S | aucun | pluie | 1.2 | 6°C |
| Nord du Pont d'Arciat | 1 | 4 | 180° S | aucun | pluie | 1.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 8 | 31° NNE | aucun | pluie | 1.9 | 5°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 16 | 219° SO | aucun | couvert | 0.6 | 4°C |
| Plage d'Excenevex | 11 | 16 | 222° SO | 08h-16h | soleil-couvert | 0.6 | 4°C |
| Plage du Vengeron | 10 | 16 | 219° SO | aucun | couvert | 0.6 | 4°C |
| Plage d'Hermance | 10 | 16 | 219° SO | aucun | couvert | 0.6 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 148° SSE | aucun | pluie | 3.7 | -1°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 209° SSO | aucun | pluie | 1.9 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 11° N | aucun | pluie | 1.3 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 360° N | aucun | pluie | 1.9 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 24° NNE | aucun | soleil-couvert | 0.7 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 10 | 31° NNE | aucun | soleil-couvert | 0.1 | 4°C |
| Cruas - Nuclear Spot | 6 | 17 | 23° NNE | aucun | soleil-couvert | 0.2 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 188° S | aucun | soleil-couvert | 0.7 | 4°C |
| Nord du Pont de Chavanay | 6 | 13 | 188° S | aucun | soleil-couvert | 0.7 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 17 | 171° S | aucun | pluie | 2.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 181° S | aucun | soleil-couvert | 0.8 | 4°C |
| Saint-Romain-des-Iles | 8 | 15 | 174° S | aucun | pluie | 0.5 | 4°C |
| Nord du Pont d'Arciat | 8 | 15 | 174° S | aucun | pluie | 0.5 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 164° SSE | aucun | pluie | 1.4 | 4°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 31 | 235° SO | 08h-20h | pluie | 21.8 | 6°C |
| Plage d'Excenevex | 20 | 30 | 231° SO | 08h-20h | pluie | 19.3 | 7°C |
| Plage du Vengeron | 17 | 31 | 235° SO | 08h-20h | pluie | 21.8 | 6°C |
| Plage d'Hermance | 17 | 31 | 235° SO | 08h-20h | pluie | 21.8 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 22 | 145° SE | aucun | pluie | 28.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 25 | 183° S | aucun | pluie | 17.7 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 23 | 151° SSE | aucun | pluie | 19.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 21 | 135° SE | aucun | pluie | 22.3 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 33 | 175° S | 08h-15h | pluie | 3.8 | 8°C |
| La Roche-de-Glun - Base Nautique | 17 | 36 | 186° S | 08h-16h | pluie | 6.0 | 8°C |
| Cruas - Nuclear Spot | 16 | 33 | 182° S | 08h-15h | pluie | 2.4 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 36 | 180° S | 08h-15h | pluie | 3.8 | 7°C |
| Nord du Pont de Chavanay | 16 | 36 | 180° S | 08h-15h | pluie | 3.8 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 41 | 169° S | 08h-16h | pluie | 5.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 17 | 38 | 179° S | 08h-16h | pluie | 3.0 | 6°C |
| Saint-Romain-des-Iles | 13 | 37 | 188° S | 08h-16h | pluie | 6.3 | 8°C |
| Nord du Pont d'Arciat | 13 | 37 | 188° S | 08h-16h | pluie | 6.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 21 | 42 | 191° S | 08h-17h | pluie | 7.0 | 7°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 18 | 197° SSO | 08h-14h | couvert | 0.7 | 2°C |
| Plage d'Excenevex | 14 | 24 | 208° SSO | 08h-16h | soleil-couvert | 0.6 | 2°C |
| Plage du Vengeron | 11 | 18 | 197° SSO | 08h-14h | couvert | 0.7 | 2°C |
| Plage d'Hermance | 11 | 18 | 197° SSO | 08h-14h | couvert | 0.7 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 11 | 208° SSO | aucun | pluie | 4.8 | -2°C |
| Lac du Bourget - Cap des Séselets | 4 | 15 | 177° S | aucun | pluie | 1.2 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 359° N | aucun | pluie | 2.4 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 26 | 358° N | aucun | pluie | 2.4 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 17° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 7° N | aucun | soleil-couvert | 0.1 | 4°C |
| Cruas - Nuclear Spot | 7 | 16 | 354° N | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 333° NNO | aucun | soleil-couvert | 0.4 | 4°C |
| Nord du Pont de Chavanay | 10 | 22 | 333° NNO | aucun | soleil-couvert | 0.4 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 326° NO | aucun | soleil-couvert | 0.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 328° NNO | aucun | pluie | 0.6 | 4°C |
| Saint-Romain-des-Iles | 12 | 23 | 303° ONO | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 12 | 23 | 303° ONO | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 315° NO | aucun | soleil-couvert | 0.3 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 7 | 308° NO | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 3 | 7 | 11° N | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 3 | 7 | 308° NO | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 3 | 7 | 308° NO | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 68° ENE | aucun | soleil | 0.0 | -5°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 17° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 2° N | aucun | soleil-couvert | 0.0 | -6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 348° NNO | aucun | soleil-couvert | 0.0 | -5°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 11° N | 08h-18h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 6° N | 08h-17h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 16 | 34 | 17° NNE | 08h-19h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 18 | 343° NNO | aucun | soleil | 0.0 | 1°C |
| Nord du Pont de Chavanay | 7 | 18 | 343° NNO | aucun | soleil | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 324° NO | aucun | soleil | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 331° NNO | aucun | soleil | 0.0 | 0°C |
| Saint-Romain-des-Iles | 4 | 8 | 309° NO | aucun | soleil | 0.0 | -1°C |
| Nord du Pont d'Arciat | 4 | 8 | 309° NO | aucun | soleil | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 338° NNO | aucun | soleil-couvert | 0.0 | 1°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 26 | 241° OSO | 10h-20h | pluie | 10.2 | 3°C |
| Plage d'Excenevex | 23 | 32 | 224° SO | 11h-20h | pluie | 10.6 | 4°C |
| Plage du Vengeron | 18 | 26 | 241° OSO | 10h-20h | pluie | 10.2 | 3°C |
| Plage d'Hermance | 18 | 26 | 241° OSO | 10h-20h | pluie | 10.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 16 | 171° S | aucun | pluie | 12.4 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 17 | 257° OSO | aucun | pluie | 10.8 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 25 | 165° SSE | aucun | pluie | 10.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 20 | 152° SSE | aucun | pluie | 11.1 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 195° SSO | 10h-16h | pluie | 4.7 | 1°C |
| La Roche-de-Glun - Base Nautique | 17 | 34 | 196° SSO | 09h-18h | pluie | 6.5 | 1°C |
| Cruas - Nuclear Spot | 5 | 13 | 216° SO | aucun | pluie | 7.2 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 37 | 180° S | 09h-17h | pluie | 6.9 | 2°C |
| Nord du Pont de Chavanay | 17 | 37 | 180° S | 09h-17h | pluie | 6.9 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 23 | 44 | 169° S | 09h-18h | pluie | 9.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 20 | 42 | 175° S | 09h-17h | pluie | 11.8 | 1°C |
| Saint-Romain-des-Iles | 18 | 34 | 176° S | 08h-16h | pluie | 12.0 | 2°C |
| Nord du Pont d'Arciat | 18 | 34 | 176° S | 08h-16h | pluie | 12.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 20 | 40 | 181° S | 09h-18h | pluie | 9.0 | 1°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 202° SSO | 08h-20h | pluie | 8.9 | 4°C |
| Plage d'Excenevex | 18 | 25 | 216° SO | 08h-20h | pluie | 6.3 | 4°C |
| Plage du Vengeron | 14 | 20 | 202° SSO | 08h-20h | pluie | 8.9 | 4°C |
| Plage d'Hermance | 14 | 20 | 202° SSO | 08h-20h | pluie | 8.9 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 177° S | aucun | pluie | 6.8 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 18 | 197° SSO | aucun | pluie | 9.9 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 25 | 16° NNE | aucun | pluie | 11.3 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 24 | 345° NNO | aucun | pluie | 8.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 16 | 190° S | aucun | pluie | 1.2 | 3°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 183° S | aucun | soleil-couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 3 | 10 | 327° NNO | aucun | soleil-couvert | 0.6 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 148° SSE | aucun | pluie | 3.0 | 3°C |
| Nord du Pont de Chavanay | 4 | 9 | 148° SSE | aucun | pluie | 3.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 178° S | aucun | pluie | 3.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 170° S | aucun | pluie | 3.0 | 2°C |
| Saint-Romain-des-Iles | 12 | 21 | 291° ONO | 16h-20h | pluie | 2.0 | 4°C |
| Nord du Pont d'Arciat | 12 | 21 | 291° ONO | 16h-20h | pluie | 2.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 185° S | aucun | pluie | 3.6 | 2°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 200° SSO | 08h-11h | soleil-couvert | 0.4 | 5°C |
| Plage d'Excenevex | 14 | 20 | 204° SSO | 08h-13h | couvert | 0.6 | 5°C |
| Plage du Vengeron | 11 | 17 | 200° SSO | 08h-11h | soleil-couvert | 0.4 | 5°C |
| Plage d'Hermance | 11 | 17 | 200° SSO | 08h-11h | soleil-couvert | 0.4 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 128° SE | aucun | couvert | 0.6 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 191° S | aucun | pluie | 1.2 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 331° NNO | aucun | pluie | 1.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 331° NNO | aucun | pluie | 1.6 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 5 | 195° SSO | aucun | pluie | 1.3 | 3°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 208° SSO | aucun | pluie | 0.6 | 2°C |
| Cruas - Nuclear Spot | 2 | 6 | 257° OSO | aucun | pluie | 1.6 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 5 | 182° S | aucun | pluie | 0.5 | 3°C |
| Nord du Pont de Chavanay | 2 | 5 | 182° S | aucun | pluie | 0.5 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 183° S | aucun | pluie | 1.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 5 | 180° S | aucun | pluie | 1.1 | 2°C |
| Saint-Romain-des-Iles | 5 | 10 | 164° SSE | aucun | couvert | 0.1 | 4°C |
| Nord du Pont d'Arciat | 5 | 10 | 164° SSE | aucun | couvert | 0.1 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 180° S | aucun | couvert | 0.3 | 3°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 112° ESE | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 4 | 8 | 100° E | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 5 | 9 | 112° ESE | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 5 | 9 | 112° ESE | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 47° NE | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 29° NNE | aucun | soleil | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 15 | 3° N | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 356° N | aucun | soleil | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 7° N | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 3° N | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 10 | 24 | 17° NNE | 08h-13h | soleil | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 5 | 11 | 356° N | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 5 | 11 | 356° N | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 347° NNO | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 357° N | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 5 | 10 | 356° N | aucun | soleil | 0.0 |  |
| Nord du Pont d'Arciat | 5 | 10 | 356° N | aucun | soleil | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 343° NNO | aucun | soleil | 0.0 |  |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 31/12/2026 14:18 (Europe/Paris)
- Fichiers générés le : 2026-12-31T14:21:44+01:00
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

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 22 | 32 | 215° SO | 08h-20h | pluie | 3.8 | 7°C |
| Plage d'Excenevex | 16 | 24 | 218° SO | 08h-16h | pluie | 6.0 | 7°C |
| Plage du Vengeron | 17 | 21 | 210° SSO | 08h-16h | pluie | 3.6 | 7°C |
| Plage d'Hermance | 18 | 25 | 211° SSO | 08h-20h | pluie | 5.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 0 | 201° SSO | aucun | orage | 9.7 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 13 | 185° S | aucun | pluie | 2.3 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 174° S | aucun | couvert | 0.3 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 34° NE | aucun | soleil-couvert | 0.2 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 12 | 217° SO | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 189° S | aucun | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 7 | 15 | 246° OSO | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 18 | 140° SE | aucun | couvert | 0.3 | 11°C |
| Nord du Pont de Chavanay | 10 | 18 | 159° SSE | aucun | pluie | 0.8 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 28 | 260° O | aucun | soleil-couvert | 0.3 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 219° SO | aucun | soleil-couvert | 0.2 | 10°C |
| Saint-Romain-des-Iles | 12 | 18 | 198° SSO | aucun | couvert | 0.2 | 9°C |
| Nord du Pont d'Arciat | 11 | 19 | 244° OSO | aucun | pluie | 0.9 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 19 | 203° SSO | aucun | pluie | 1.2 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 35 | 52 | 213° SSO | 08h-20h | orage | 15.5 | 7°C |
| Plage d'Excenevex | 28 | 43 | 211° SSO | 08h-20h | pluie | 9.4 | 6°C |
| Plage du Vengeron | 24 | 38 | 211° SSO | 08h-20h | pluie | 10.8 | 7°C |
| Plage d'Hermance | 31 | 48 | 211° SSO | 08h-20h | pluie | 13.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 22 | 31 | 167° SSE | 08h-20h | orage | 27.3 | 8°C |
| Lac du Bourget - Cap des Séselets | 21 | 30 | 172° S | 08h-20h | pluie | 6.2 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 24 | 46 | 161° SSE | 09h-20h | orage | 16.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 21 | 37 | 132° SE | 10h-20h | orage | 12.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 22 | 35 | 193° SSO | 08h-20h | pluie | 1.6 | 8°C |
| La Roche-de-Glun - Base Nautique | 14 | 33 | 178° S | 08h-20h | pluie | 1.5 | 8°C |
| Cruas - Nuclear Spot | 15 | 28 | 189° S | 13h-19h | couvert | 0.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 25 | 41 | 171° S | 08h-19h | pluie | 1.7 | 7°C |
| Nord du Pont de Chavanay | 20 | 38 | 171° S | 09h-19h | pluie | 1.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 44 | 172° S | 08h-19h | pluie | 1.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 21 | 48 | 184° S | 09h-19h | couvert | 0.3 | 7°C |
| Saint-Romain-des-Iles | 23 | 37 | 188° S | 08h-20h | pluie | 5.0 | 7°C |
| Nord du Pont d'Arciat | 27 | 41 | 184° S | 08h-20h | pluie | 8.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 29 | 49 | 193° SSO | 08h-19h | pluie | 2.3 | 7°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 211° SSO | aucun | pluie | 4.4 | 6°C |
| Plage d'Excenevex | 13 | 16 | 94° E | aucun | pluie | 5.9 | 6°C |
| Plage du Vengeron | 6 | 8 | 228° SO | aucun | pluie | 5.1 | 6°C |
| Plage d'Hermance | 6 | 9 | 104° ESE | aucun | pluie | 5.5 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 323° NO | aucun | pluie | 14.4 | 6°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 39° NE | aucun | pluie | 14.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 29 | 156° SSE | aucun | orage | 20.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 10° N | aucun | pluie | 10.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 11° N | aucun | pluie | 4.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 15 | 4° N | aucun | pluie | 4.2 | 6°C |
| Cruas - Nuclear Spot | 13 | 24 | 22° NNE | 13h-18h | soleil-couvert | 0.5 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 358° N | aucun | pluie | 6.5 | 5°C |
| Nord du Pont de Chavanay | 10 | 16 | 21° NNE | aucun | pluie | 6.8 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 352° N | aucun | pluie | 7.2 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 352° N | aucun | pluie | 7.6 | 5°C |
| Saint-Romain-des-Iles | 7 | 12 | 317° NO | aucun | pluie | 3.6 | 6°C |
| Nord du Pont d'Arciat | 7 | 12 | 317° NO | aucun | pluie | 3.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 355° N | aucun | pluie | 8.5 | 5°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 16° NNE | aucun | soleil-couvert | 0.1 | 4°C |
| Plage d'Excenevex | 6 | 8 | 10° N | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 10 | 14 | 1° N | aucun | soleil-couvert | 0.1 | 4°C |
| Plage d'Hermance | 9 | 13 | 1° N | aucun | soleil-couvert | 0.1 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 12 | 334° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 15 | 20 | 337° NNO | 11h-18h | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 35 | 353° N | 08h-20h | pluie | 7.2 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 27 | 359° N | 08h-17h | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 16 | 345° NNO | 13h-16h | soleil-couvert | 0.2 | 5°C |
| La Roche-de-Glun - Base Nautique | 8 | 13 | 4° N | aucun | soleil-couvert | 0.9 | 5°C |
| Cruas - Nuclear Spot | 9 | 18 | 11° N | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 14° NNE | aucun | pluie | 1.1 | 5°C |
| Nord du Pont de Chavanay | 6 | 10 | 14° NNE | aucun | pluie | 1.1 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 23° NNE | aucun | soleil | 0.3 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 23° NNE | aucun | soleil | 0.3 | 4°C |
| Saint-Romain-des-Iles | 4 | 8 | 54° NE | aucun | soleil-couvert | 0.3 | 5°C |
| Nord du Pont d'Arciat | 4 | 8 | 54° NE | aucun | soleil-couvert | 0.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 7 | 82° E | aucun | soleil-couvert | 0.1 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 39° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 12 | 14 | 29° NNE | 16h-20h | soleil | 0.0 | 3°C |
| Plage du Vengeron | 6 | 8 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 6 | 9 | 51° NE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 12 | 334° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 7 | 10 | 297° ONO | aucun | soleil-couvert | 0.1 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 26 | 1° N | 11h-20h | couvert | 0.8 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 359° N | 11h-18h | soleil-couvert | 0.5 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 33 | 1° N | 08h-20h | couvert | 0.3 | 2°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 357° N | 13h-20h | couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 16 | 34 | 359° N | 08h-20h | couvert | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 329° NNO | 15h-20h | couvert | 0.2 | 1°C |
| Nord du Pont de Chavanay | 11 | 24 | 329° NNO | 15h-20h | couvert | 0.2 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 321° NO | 15h-20h | couvert | 0.4 | 1°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 334° NNO | 14h-20h | couvert | 0.3 | 0°C |
| Saint-Romain-des-Iles | 11 | 20 | 337° NNO | 14h-19h | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 11 | 20 | 337° NNO | 14h-19h | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 342° NNO | aucun | pluie | 1.7 | 1°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 249° OSO | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 6 | 9 | 249° OSO | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 6 | 9 | 249° OSO | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 6 | 9 | 249° OSO | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 127° SE | aucun | couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 77° ENE | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 13 | 340° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 355° N | aucun | soleil-couvert | 0.3 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 21 | 13° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 8 | 19 | 358° N | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 11 | 26 | 19° NNE | 10h-14h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 21° NNE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 11 | 21° NNE | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 196° SSO | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 13° NNE | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 8 | 13 | 187° S | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 8 | 13 | 187° S | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 136° SE | aucun | couvert | 0.0 | 2°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 236° SO | aucun | pluie | 2.7 | 8°C |
| Plage d'Excenevex | 7 | 10 | 236° SO | aucun | pluie | 2.7 | 8°C |
| Plage du Vengeron | 7 | 10 | 236° SO | aucun | pluie | 2.7 | 8°C |
| Plage d'Hermance | 7 | 10 | 236° SO | aucun | pluie | 2.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 127° SE | aucun | pluie | 2.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 107° ESE | aucun | pluie | 1.7 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 16 | 337° NNO | aucun | soleil-couvert | 0.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 19 | 343° NNO | aucun | soleil-couvert | 0.8 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 24 | 14° NNE | 13h-16h | couvert | 0.2 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 15° NNE | aucun | pluie | 2.4 | 8°C |
| Cruas - Nuclear Spot | 8 | 20 | 8° N | aucun | couvert | 0.6 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 16 | 1° N | aucun | pluie | 2.4 | 8°C |
| Nord du Pont de Chavanay | 5 | 16 | 1° N | aucun | pluie | 2.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 330° NNO | aucun | pluie | 3.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 338° NNO | aucun | pluie | 1.2 | 7°C |
| Saint-Romain-des-Iles | 10 | 22 | 312° NO | aucun | pluie | 1.9 | 7°C |
| Nord du Pont d'Arciat | 10 | 22 | 312° NO | aucun | pluie | 1.9 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 340° NNO | aucun | pluie | 3.1 | 6°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 227° SO | aucun | pluie | 17.9 | 6°C |
| Plage d'Excenevex | 8 | 10 | 229° SO | aucun | pluie | 15.3 | 7°C |
| Plage du Vengeron | 9 | 12 | 227° SO | aucun | pluie | 17.9 | 6°C |
| Plage d'Hermance | 9 | 12 | 227° SO | aucun | pluie | 17.9 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 129° SE | aucun | pluie | 20.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 100° E | aucun | pluie | 23.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 18 | 12° NNE | aucun | pluie | 17.4 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 139° SE | aucun | pluie | 15.5 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 35° NE | aucun | pluie | 3.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 2 | 7 | 50° NE | aucun | pluie | 3.7 | 8°C |
| Cruas - Nuclear Spot | 3 | 13 | 360° N | aucun | pluie | 1.2 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 164° SSE | aucun | pluie | 6.3 | 8°C |
| Nord du Pont de Chavanay | 2 | 6 | 164° SSE | aucun | pluie | 6.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 169° S | aucun | pluie | 6.4 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 160° SSE | aucun | pluie | 6.3 | 8°C |
| Saint-Romain-des-Iles | 14 | 27 | 298° ONO | 17h-20h | pluie | 1.0 | 10°C |
| Nord du Pont d'Arciat | 14 | 27 | 298° ONO | 17h-20h | pluie | 1.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 102° ESE | aucun | pluie | 14.0 | 6°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 8 | 227° SO | aucun | pluie | 1.3 | 8°C |
| Plage d'Excenevex | 7 | 9 | 215° SO | aucun | pluie | 1.3 | 8°C |
| Plage du Vengeron | 7 | 8 | 227° SO | aucun | pluie | 1.3 | 8°C |
| Plage d'Hermance | 7 | 8 | 227° SO | aucun | pluie | 1.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 119° ESE | aucun | couvert | 0.6 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 39° NE | aucun | pluie | 1.8 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 17 | 6° N | aucun | pluie | 1.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 16 | 342° NNO | aucun | couvert | 0.6 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 22 | 357° N | 17h-20h | couvert | 0.3 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 19 | 351° N | aucun | pluie | 1.2 | 10°C |
| Cruas - Nuclear Spot | 13 | 29 | 3° N | 13h-20h | couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 6° N | aucun | pluie | 1.2 | 10°C |
| Nord du Pont de Chavanay | 4 | 9 | 6° N | aucun | pluie | 1.2 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 135° SE | aucun | pluie | 1.8 | 9°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 355° N | aucun | pluie | 1.2 | 9°C |
| Saint-Romain-des-Iles | 4 | 7 | 278° O | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 4 | 7 | 278° O | aucun | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 11 | 342° NNO | aucun | pluie | 3.6 | 8°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 220° SO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 9 | 216° SO | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 8 | 10 | 220° SO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 8 | 10 | 220° SO | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 107° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 43° NE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 209° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 198° SSO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 9° N | aucun | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 359° N | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 9 | 23 | 10° N | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 41° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 4 | 10 | 41° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 23° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 34° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 3 | 8 | 216° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 3 | 8 | 216° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 133° SE | aucun | soleil-couvert | 0.0 | 9°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 233° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 209° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 8 | 233° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 6 | 8 | 233° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 178° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 13° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 186° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 197° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 185° S | aucun | couvert | 0.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 188° S | 11h-17h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 6 | 13 | 207° SSO | aucun | pluie | 1.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 190° S | 17h-20h | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 11 | 24 | 190° S | 17h-20h | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 177° S | 16h-20h | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 12 | 25 | 183° S | 16h-20h | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 9 | 153° SSE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 9 | 153° SSE | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 23 | 193° SSO | aucun | couvert | 0.0 | 8°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 245° OSO | aucun | pluie | 3.4 | 6°C |
| Plage d'Excenevex | 3 | 4 | 125° SE | aucun | pluie | 1.5 | 6°C |
| Plage du Vengeron | 5 | 9 | 245° OSO | aucun | pluie | 3.4 | 6°C |
| Plage d'Hermance | 5 | 9 | 245° OSO | aucun | pluie | 3.4 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 116° ESE | aucun | pluie | 4.6 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 3° N | aucun | pluie | 2.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 15 | 188° S | aucun | pluie | 5.4 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 187° S | aucun | pluie | 6.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 13 | 193° SSO | aucun | pluie | 3.7 | 9°C |
| La Roche-de-Glun - Base Nautique | 6 | 16 | 201° SSO | aucun | pluie | 4.4 | 10°C |
| Cruas - Nuclear Spot | 3 | 10 | 341° NNO | aucun | pluie | 8.5 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 21 | 169° S | aucun | pluie | 4.2 | 9°C |
| Nord du Pont de Chavanay | 5 | 21 | 169° S | aucun | pluie | 4.2 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 18 | 177° S | aucun | pluie | 5.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 4 | 22 | 159° SSE | aucun | pluie | 4.9 | 8°C |
| Saint-Romain-des-Iles | 3 | 7 | 155° SSE | aucun | pluie | 1.8 | 8°C |
| Nord du Pont d'Arciat | 3 | 7 | 155° SSE | aucun | pluie | 1.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 108° ESE | aucun | pluie | 2.6 | 8°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 39° NE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 16 | 22 | 36° NE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 14 | 19 | 39° NE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 14 | 19 | 39° NE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 26 | 13° NNE | 11h-17h | soleil-couvert | 0.3 | -1°C |
| Lac du Bourget - Cap des Séselets | 11 | 26 | 19° NNE | 12h-15h | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 33 | 352° N | aucun | pluie | 1.2 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 34 | 347° NNO | aucun | couvert | 0.6 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 24 | 50 | 1° N | 08h-20h | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 20 | 44 | 355° N | 08h-20h | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 22 | 48 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 38 | 343° NNO | 08h-20h | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 16 | 38 | 343° NNO | 08h-20h | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 32 | 347° NNO | 08h-20h | soleil | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 15 | 35 | 342° NNO | 08h-20h | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 14 | 26 | 348° NNO | 08h-17h | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 14 | 26 | 348° NNO | 08h-17h | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 31 | 350° N | 08h-20h | soleil | 0.0 | 2°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 67° ENE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 7 | 12 | 48° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 8 | 12 | 67° ENE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 8 | 12 | 67° ENE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 345° NNO | aucun | soleil | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 38° NE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 13 | 35° NE | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 13 | 27° NNE | aucun | soleil-couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 9° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 28 | 5° N | 08h-19h | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 16 | 37 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 352° N | aucun | soleil | 0.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 22 | 352° N | aucun | soleil | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 342° NNO | aucun | soleil | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 21 | 347° NNO | aucun | soleil | 0.0 | 4°C |
| Saint-Romain-des-Iles | 7 | 12 | 344° NNO | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 7 | 12 | 344° NNO | aucun | soleil | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 19 | 348° NNO | aucun | soleil | 0.0 | 4°C |

### jeu. 14/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 8 | 2° N | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 2 | 6 | 33° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 3 | 8 | 2° N | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 8 | 2° N | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 3 | 310° NO | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 14° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 161° SSE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 194° SSO | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 181° S | aucun | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 5 | 10 | 185° S | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 4 | 15 | 17° NNE | aucun | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 182° S | aucun | soleil | 0.0 | 5°C |
| Nord du Pont de Chavanay | 3 | 9 | 182° S | aucun | soleil | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 193° SSO | aucun | soleil | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 180° S | aucun | soleil | 0.0 | 5°C |
| Saint-Romain-des-Iles | 4 | 9 | 157° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 9 | 157° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 129° SE | aucun | soleil-couvert | 0.0 | 4°C |

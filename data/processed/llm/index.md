# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 31/12/2026 00:40 (Europe/Paris)
- Fichiers générés le : 2026-12-31T00:43:26+01:00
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
| Plage de la pointe - Messery | 25 | 35 | 211° SSO | 08h-20h | pluie | 1.9 | 8°C |
| Plage d'Excenevex | 15 | 22 | 213° SSO | 08h-17h | pluie | 2.1 | 8°C |
| Plage du Vengeron | 17 | 22 | 209° SSO | 08h-20h | pluie | 1.8 | 8°C |
| Plage d'Hermance | 22 | 29 | 223° SO | 08h-20h | pluie | 2.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 16 | 20 | 228° SO | aucun | orage | 8.7 | 7°C |
| Lac du Bourget - Cap des Séselets | 10 | 17 | 195° SSO | aucun | pluie | 4.2 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 12 | 197° SSO | aucun | couvert | 0.5 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 44° NE | aucun | soleil-couvert | 0.6 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 12 | 192° SSO | aucun | soleil-couvert | 0.2 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 185° S | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 7 | 12 | 172° S | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 175° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 16 | 266° O | aucun | soleil-couvert | 0.4 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 24 | 269° O | aucun | pluie | 1.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 8 | 21 | 276° O | aucun | couvert | 0.4 | 10°C |
| Saint-Romain-des-Iles | 14 | 26 | 264° O | aucun | pluie | 0.7 | 9°C |
| Nord du Pont d'Arciat | 12 | 29 | 258° OSO | aucun | pluie | 0.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 29 | 269° O | aucun | pluie | 1.1 | 8°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 34 | 53 | 213° SSO | 08h-20h | orage | 22.7 | 7°C |
| Plage d'Excenevex | 27 | 40 | 213° SSO | 08h-20h | orage | 14.5 | 7°C |
| Plage du Vengeron | 29 | 43 | 207° SSO | 09h-20h | pluie | 14.5 | 7°C |
| Plage d'Hermance | 29 | 47 | 211° SSO | 08h-20h | pluie | 13.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 16 | 24 | 164° SSE | 10h-20h | orage | 23.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 21 | 30 | 160° SSE | 09h-20h | orage | 7.6 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 25 | 49 | 155° SSE | 09h-20h | orage | 20.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 20 | 36 | 131° SE | 11h-20h | orage | 19.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 23 | 37 | 190° S | 08h-20h | pluie | 2.7 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 34 | 182° S | 09h-19h | pluie | 1.5 | 7°C |
| Cruas - Nuclear Spot | 16 | 31 | 191° S | 12h-19h | pluie | 0.9 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 28 | 43 | 171° S | 08h-20h | pluie | 1.7 | 7°C |
| Nord du Pont de Chavanay | 22 | 41 | 172° S | 10h-19h | pluie | 1.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 21 | 48 | 173° S | 08h-18h | couvert | 0.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 22 | 50 | 188° S | 09h-20h | couvert | 0.2 | 7°C |
| Saint-Romain-des-Iles | 25 | 39 | 182° S | 08h-20h | pluie | 2.6 | 7°C |
| Nord du Pont d'Arciat | 28 | 43 | 184° S | 08h-20h | pluie | 4.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 29 | 48 | 194° SSO | 08h-20h | couvert | 0.3 | 7°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 228° SO | 10h-14h | couvert | 0.9 | 6°C |
| Plage d'Excenevex | 10 | 13 | 232° SO | aucun | pluie | 4.1 | 6°C |
| Plage du Vengeron | 10 | 12 | 216° SO | aucun | pluie | 4.9 | 6°C |
| Plage d'Hermance | 9 | 14 | 180° S | aucun | pluie | 4.5 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 12 | 310° NO | aucun | pluie | 9.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 13 | 6° N | aucun | pluie | 7.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 32 | 356° N | 17h-20h | pluie | 3.5 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 22 | 7° N | aucun | pluie | 9.5 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 20 | 18° NNE | aucun | pluie | 6.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 22 | 194° SSO | aucun | pluie | 6.0 | 8°C |
| Cruas - Nuclear Spot | 12 | 22 | 16° NNE | 15h-19h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 31° NNE | aucun | pluie | 2.5 | 7°C |
| Nord du Pont de Chavanay | 9 | 16 | 31° NNE | aucun | pluie | 2.5 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 10° N | aucun | pluie | 4.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 10° N | aucun | pluie | 4.7 | 6°C |
| Saint-Romain-des-Iles | 8 | 16 | 313° NO | aucun | pluie | 1.2 | 6°C |
| Nord du Pont d'Arciat | 8 | 16 | 313° NO | aucun | pluie | 1.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 358° N | aucun | pluie | 6.3 | 5°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 13 | 328° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 6 | 7 | 180° S | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 11 | 350° N | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 13 | 340° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 13 | 311° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 8 | 11 | 348° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 29 | 359° N | 08h-20h | pluie | 2.2 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 359° N | 08h-17h | pluie | 0.9 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 21 | 15° NNE | 13h-19h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 15° NNE | 14h-17h | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 12 | 22 | 19° NNE | 14h-20h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 1° N | aucun | soleil | 0.3 | 5°C |
| Nord du Pont de Chavanay | 8 | 15 | 1° N | aucun | soleil | 0.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 358° N | aucun | soleil | 0.7 | 4°C |
| Saint-Cyr-sur-le-Rhône | 7 | 14 | 358° N | aucun | soleil | 0.7 | 4°C |
| Saint-Romain-des-Iles | 10 | 16 | 315° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 10 | 16 | 315° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 10° N | aucun | soleil-couvert | 0.8 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 44° NE | aucun | soleil | 0.0 | 3°C |
| Plage d'Excenevex | 11 | 12 | 33° NNE | 15h-19h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 8 | 11 | 43° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 8 | 12 | 54° NE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 47° NE | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 8° N | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 17 | 28° NNE | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 348° NNO | 12h-15h | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 31 | 5° N | 10h-19h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 3° N | 10h-17h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 14 | 32 | 6° N | 10h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 20 | 348° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 9 | 20 | 348° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 335° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 9 | 18 | 344° NNO | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 8 | 14 | 329° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 8 | 14 | 329° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 341° NNO | aucun | couvert | 0.0 | 2°C |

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
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 182° S | aucun | pluie | 6.3 | 2°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 184° S | aucun | pluie | 4.2 | 2°C |
| Cruas - Nuclear Spot | 2 | 9 | 237° OSO | aucun | couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 9 | 151° SSE | aucun | pluie | 2.0 | 2°C |
| Nord du Pont de Chavanay | 5 | 9 | 151° SSE | aucun | pluie | 2.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 171° S | aucun | pluie | 2.8 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 153° SSE | aucun | pluie | 6.8 | 1°C |
| Saint-Romain-des-Iles | 15 | 26 | 288° ONO | 17h-20h | pluie | 1.6 | 5°C |
| Nord du Pont d'Arciat | 15 | 26 | 288° ONO | 17h-20h | pluie | 1.6 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 164° SSE | aucun | pluie | 6.2 | 2°C |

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
| Portes-lès-Valence - Parking des Surfeurs | 7 | 14 | 27° NNE | aucun | couvert | 0.8 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 49° NE | aucun | couvert | 0.9 | 7°C |
| Cruas - Nuclear Spot | 7 | 17 | 25° NNE | aucun | couvert | 0.6 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 14 | 310° NO | aucun | pluie | 2.3 | 7°C |
| Nord du Pont de Chavanay | 5 | 14 | 310° NO | aucun | pluie | 2.3 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 301° ONO | aucun | pluie | 2.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 304° NO | aucun | pluie | 2.3 | 6°C |
| Saint-Romain-des-Iles | 11 | 22 | 294° ONO | 08h-11h | couvert | 0.4 | 7°C |
| Nord du Pont d'Arciat | 11 | 22 | 294° ONO | 08h-11h | couvert | 0.4 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 295° ONO | aucun | pluie | 3.1 | 7°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 206° SSO | 08h-13h | pluie | 3.0 | 8°C |
| Plage d'Excenevex | 15 | 19 | 218° SO | 08h-14h | pluie | 2.1 | 8°C |
| Plage du Vengeron | 11 | 15 | 206° SSO | 08h-13h | pluie | 3.0 | 8°C |
| Plage d'Hermance | 11 | 15 | 206° SSO | 08h-13h | pluie | 3.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 16 | 131° SE | aucun | pluie | 7.8 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 177° S | aucun | pluie | 7.9 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 20 | 339° NNO | aucun | pluie | 16.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 22 | 332° NNO | aucun | pluie | 15.6 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 11° N | aucun | pluie | 1.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 16° NNE | aucun | pluie | 1.8 | 8°C |
| Cruas - Nuclear Spot | 10 | 22 | 8° N | aucun | pluie | 1.2 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 10° N | aucun | pluie | 3.0 | 8°C |
| Nord du Pont de Chavanay | 7 | 17 | 10° N | aucun | pluie | 3.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 323° NO | aucun | pluie | 3.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 18 | 9° N | aucun | pluie | 3.0 | 8°C |
| Saint-Romain-des-Iles | 8 | 16 | 357° N | aucun | pluie | 3.0 | 9°C |
| Nord du Pont d'Arciat | 8 | 16 | 357° N | aucun | pluie | 3.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 13 | 338° NNO | aucun | pluie | 4.8 | 10°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 177° S | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 8 | 149° SSE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 4 | 7 | 177° S | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 7 | 177° S | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 6 | 83° E | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 55° NE | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 18 | 26° NNE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 16 | 14° NNE | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 360° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 348° NNO | aucun | soleil-couvert | 0.6 | 6°C |
| Cruas - Nuclear Spot | 10 | 24 | 11° N | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 17° NNE | aucun | pluie | 1.3 | 5°C |
| Nord du Pont de Chavanay | 4 | 8 | 17° NNE | aucun | pluie | 1.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 83° E | aucun | couvert | 0.7 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 27° NNE | aucun | pluie | 1.3 | 4°C |
| Saint-Romain-des-Iles | 3 | 6 | 175° S | aucun | couvert | 0.7 | 5°C |
| Nord du Pont d'Arciat | 3 | 6 | 175° S | aucun | couvert | 0.7 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 328° NNO | aucun | couvert | 0.0 | 4°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 246° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 3 | 199° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 246° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 246° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 5 | 75° ENE | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 25° NNE | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 167° SSE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 10 | 155° SSE | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 4° N | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 325° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 6 | 16 | 14° NNE | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 211° SSO | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 3 | 6 | 211° SSO | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 79° E | aucun | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 203° SSO | aucun | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 2 | 5 | 186° S | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 2 | 5 | 186° S | aucun | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 120° ESE | aucun | soleil-couvert | 0.0 | 10°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 244° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 2 | 2 | 193° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 4 | 244° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 2 | 4 | 244° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 104° ESE | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 21° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 169° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 201° SSO | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 17 | 184° S | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 183° S | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 4 | 10 | 214° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 163° SSE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 9 | 21 | 163° SSE | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 172° S | aucun | soleil | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 164° SSE | aucun | soleil | 0.0 | 9°C |
| Saint-Romain-des-Iles | 5 | 12 | 174° S | aucun | soleil | 0.0 | 8°C |
| Nord du Pont d'Arciat | 5 | 12 | 174° S | aucun | soleil | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 157° SSE | aucun | soleil | 0.0 | 10°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 26° NNE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 7 | 9 | 25° NNE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 8 | 10 | 26° NNE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 8 | 10 | 26° NNE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 62° ENE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 26° NNE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 157° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 167° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 3° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 19 | 357° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 10 | 24 | 7° N | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 350° N | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 15 | 350° N | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 328° NNO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 338° NNO | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 6 | 10 | 343° NNO | aucun | couvert | 0.6 | 8°C |
| Nord du Pont d'Arciat | 6 | 10 | 343° NNO | aucun | couvert | 0.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 13 | 347° NNO | aucun | couvert | 0.0 | 8°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 10 | 17 | 21° NNE | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 12 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 12 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 3 | 73° ENE | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 5 | 12 | 26° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 8 | 163° SSE | aucun | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 186° S | aucun | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 19 | 3° N | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 5 | 16 | 351° N | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 8 | 21 | 23° NNE | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 13 | 29° NNE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 13 | 29° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 11 | 352° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 13 | 19° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 12 | 339° NNO | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 12 | 339° NNO | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 115° ESE | aucun | soleil-couvert | 0.0 | 6°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 248° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 2 | 2 | 195° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 7 | 248° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 7 | 248° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 107° ESE | aucun | soleil-couvert | 0.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 18° NNE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 176° S | aucun | couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 14 | 162° SSE | aucun | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 194° SSO | aucun | pluie | 1.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 196° SSO | aucun | couvert | 0.7 | 10°C |
| Cruas - Nuclear Spot | 9 | 19 | 192° SSO | aucun | pluie | 3.8 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 26 | 180° S | 08h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 12 | 26 | 180° S | 08h-20h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 25 | 176° S | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 174° S | 08h-20h | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 10 | 19 | 168° SSE | 13h-16h | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 10 | 19 | 168° SSE | 13h-16h | soleil-couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 21 | 193° SSO | aucun | soleil-couvert | 0.0 | 11°C |

### jeu. 14/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 21 | 210° SSO | 10h-13h | pluie | 6.8 |  |
| Plage d'Excenevex | 16 | 24 | 230° SO | 10h-13h | pluie | 4.8 |  |
| Plage du Vengeron | 11 | 21 | 210° SSO | 10h-13h | pluie | 6.8 |  |
| Plage d'Hermance | 11 | 21 | 210° SSO | 10h-13h | pluie | 6.8 |  |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 135° SE | aucun | pluie | 6.6 |  |
| Lac du Bourget - Cap des Séselets | 3 | 18 | 231° SO | aucun | pluie | 6.6 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 18 | 165° SSE | aucun | pluie | 4.2 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 15 | 169° S | aucun | pluie | 6.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 18 | 192° SSO | aucun | pluie | 1.8 |  |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 207° SSO | aucun | couvert | 0.6 |  |
| Cruas - Nuclear Spot | 5 | 18 | 210° SSO | aucun | couvert | 0.6 |  |
| Centrale de Saint-Alban-du-Rhône | 8 | 25 | 181° S | aucun | pluie | 4.2 |  |
| Nord du Pont de Chavanay | 8 | 25 | 181° S | aucun | pluie | 4.2 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 27 | 175° S | aucun | pluie | 3.6 |  |
| Saint-Cyr-sur-le-Rhône | 9 | 27 | 179° S | aucun | pluie | 3.6 |  |
| Saint-Romain-des-Iles | 11 | 19 | 305° NO | aucun | pluie | 9.0 |  |
| Nord du Pont d'Arciat | 11 | 19 | 305° NO | aucun | pluie | 9.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 24 | 200° SSO | aucun | pluie | 4.2 |  |

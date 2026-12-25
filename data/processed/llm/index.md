# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 25/12/2026 13:25 (Europe/Paris)
- Fichiers générés le : 2026-12-25T13:28:48+01:00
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

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 218° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 7 | 227° SO | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 3 | 5 | 211° SSO | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 5 | 0 | 193° SSO | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 6° N | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 159° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 27 | 355° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 29 | 312° NO | 12h-20h | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 31 | 11° N | 09h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 12° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 23 | 45 | 19° NNE | 08h-20h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 344° NNO | 17h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 10 | 18 | 337° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 313° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 18° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 4 | 5 | 164° SSE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 8 | 12 | 340° NNO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 11 | 347° NNO | aucun | couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 225° SO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 5 | 159° SSE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 5 | 201° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 5 | 221° SO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 2 | 34° NE | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 87° E | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 169° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 5 | 213° SSO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 16 | 8° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 329° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 13 | 30 | 24° NNE | 08h-12h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 6 | 174° S | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 4 | 7 | 186° S | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 139° SE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 216° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 8 | 12 | 171° S | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 9 | 14 | 179° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 133° SE | aucun | soleil-couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 36° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 13 | 21 | 21° NNE | 16h-20h | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 12 | 16 | 37° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 9 | 13 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 16 | 338° NNO | aucun | pluie | 1.5 | 8°C |
| Lac du Bourget - Cap des Séselets | 14 | 19 | 336° NNO | 13h-17h | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 35 | 10° N | 08h-20h | pluie | 2.7 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 20 | 36 | 9° N | 09h-20h | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 27 | 13° NNE | 08h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 14 | 23 | 13° NNE | 10h-17h | couvert | 0.1 | 9°C |
| Cruas - Nuclear Spot | 14 | 28 | 17° NNE | 10h-18h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 13 | 27° NNE | aucun | pluie | 1.5 | 8°C |
| Nord du Pont de Chavanay | 8 | 13 | 27° NNE | aucun | pluie | 1.5 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 66° ENE | aucun | pluie | 1.9 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 66° ENE | aucun | pluie | 1.9 | 7°C |
| Saint-Romain-des-Iles | 7 | 13 | 317° NO | aucun | pluie | 5.0 | 7°C |
| Nord du Pont d'Arciat | 6 | 10 | 166° SSE | aucun | pluie | 5.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 82° E | aucun | pluie | 3.4 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 204° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 6 | 223° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 208° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 6 | 183° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 45° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 9 | 353° N | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 21 | 35° NE | 08h-20h | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 335° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 26 | 360° N | 08h-20h | couvert | 0.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 14 | 22 | 358° N | 14h-19h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 16 | 35 | 11° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 13 | 31° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 8 | 13 | 31° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 17° NNE | aucun | couvert | 0.1 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 9 | 17° NNE | aucun | couvert | 0.1 | 6°C |
| Saint-Romain-des-Iles | 7 | 10 | 180° S | aucun | couvert | 0.6 | 7°C |
| Nord du Pont d'Arciat | 7 | 10 | 180° S | aucun | couvert | 0.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 132° SE | aucun | couvert | 0.5 | 6°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 195° SSO | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 4 | 45° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 3 | 69° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 180° S | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 72° ENE | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 2 | 58° ENE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 12 | 37° NE | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 8 | 335° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 24 | 6° N | 08h-14h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 11 | 19 | 3° N | 11h-14h | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 17 | 32 | 7° N | 08h-15h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 12 | 6° N | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 7 | 12 | 6° N | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 344° NNO | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 16° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 4 | 12 | 310° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 4 | 12 | 310° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 287° ONO | aucun | couvert | 0.0 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 23 | 245° OSO | 08h-17h | pluie | 8.8 | 8°C |
| Plage d'Excenevex | 15 | 23 | 245° OSO | 08h-17h | pluie | 8.8 | 8°C |
| Plage du Vengeron | 15 | 23 | 245° OSO | 08h-17h | pluie | 8.8 | 8°C |
| Plage d'Hermance | 15 | 23 | 245° OSO | 08h-17h | pluie | 8.8 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 15 | 152° SSE | aucun | orage | 16.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 6 | 20 | 279° O | aucun | orage | 15.3 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 17 | 159° SSE | aucun | pluie | 8.4 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 178° S | aucun | pluie | 8.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 183° S | aucun | pluie | 1.3 | 7°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 183° S | 10h-20h | pluie | 1.3 | 7°C |
| Cruas - Nuclear Spot | 4 | 10 | 218° SO | aucun | pluie | 1.5 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 170° S | 13h-17h | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 10 | 24 | 170° S | 13h-17h | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 174° S | 12h-20h | pluie | 1.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 174° S | 13h-18h | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 9 | 16 | 177° S | aucun | pluie | 4.7 | 8°C |
| Nord du Pont d'Arciat | 9 | 16 | 177° S | aucun | pluie | 4.7 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 28 | 188° S | 12h-20h | pluie | 2.9 | 8°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 21 | 230° SO | 08h-14h | pluie | 5.3 | 5°C |
| Plage d'Excenevex | 12 | 21 | 230° SO | 08h-14h | pluie | 5.3 | 5°C |
| Plage du Vengeron | 12 | 21 | 230° SO | 08h-14h | pluie | 5.3 | 5°C |
| Plage d'Hermance | 12 | 21 | 230° SO | 08h-14h | pluie | 5.3 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 11 | 180° S | aucun | pluie | 6.1 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 15 | 223° SO | aucun | pluie | 6.8 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 19 | 314° NO | aucun | pluie | 6.6 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 7° N | aucun | pluie | 2.7 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 16 | 175° S | aucun | pluie | 1.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 17 | 189° S | aucun | soleil-couvert | 0.8 | 8°C |
| Cruas - Nuclear Spot | 5 | 14 | 207° SSO | aucun | pluie | 1.2 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 14 | 172° S | aucun | soleil-couvert | 0.1 | 8°C |
| Nord du Pont de Chavanay | 7 | 14 | 172° S | aucun | soleil-couvert | 0.1 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 257° OSO | aucun | pluie | 2.8 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 271° O | aucun | pluie | 0.7 | 8°C |
| Saint-Romain-des-Iles | 12 | 22 | 256° OSO | 12h-17h | soleil-couvert | 0.4 | 6°C |
| Nord du Pont d'Arciat | 12 | 22 | 256° OSO | 12h-17h | soleil-couvert | 0.4 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 19 | 197° SSO | aucun | pluie | 0.9 | 7°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 33 | 226° SO | 08h-20h | orage | 18.5 | 6°C |
| Plage d'Excenevex | 18 | 33 | 226° SO | 08h-20h | orage | 17.7 | 6°C |
| Plage du Vengeron | 18 | 33 | 226° SO | 08h-20h | orage | 18.5 | 6°C |
| Plage d'Hermance | 18 | 33 | 226° SO | 08h-20h | orage | 18.5 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 16 | 144° SE | aucun | pluie | 18.2 | 2°C |
| Lac du Bourget - Cap des Séselets | 9 | 22 | 257° OSO | aucun | pluie | 18.5 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 18 | 141° SE | aucun | pluie | 17.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 16 | 201° SSO | aucun | pluie | 16.8 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 174° S | 10h-20h | pluie | 3.7 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 187° S | 10h-20h | pluie | 4.3 | 8°C |
| Cruas - Nuclear Spot | 10 | 22 | 190° S | 12h-15h | couvert | 0.8 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 167° SSE | aucun | pluie | 9.4 | 7°C |
| Nord du Pont de Chavanay | 10 | 22 | 167° SSE | aucun | pluie | 9.4 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 27 | 170° S | 12h-20h | pluie | 6.5 | 7°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 166° SSE | 13h-16h | pluie | 2.8 | 6°C |
| Saint-Romain-des-Iles | 7 | 12 | 177° S | aucun | pluie | 9.1 | 6°C |
| Nord du Pont d'Arciat | 7 | 12 | 177° S | aucun | pluie | 9.1 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 27 | 188° S | 13h-20h | pluie | 4.0 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 25 | 218° SO | 08h-20h | pluie | 7.2 | 8°C |
| Plage d'Excenevex | 22 | 33 | 216° SO | 08h-20h | pluie | 6.6 | 8°C |
| Plage du Vengeron | 17 | 25 | 218° SO | 08h-20h | pluie | 7.2 | 8°C |
| Plage d'Hermance | 17 | 25 | 218° SO | 08h-20h | pluie | 7.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 21 | 181° S | aucun | pluie | 12.7 | 5°C |
| Lac du Bourget - Cap des Séselets | 6 | 24 | 204° SSO | aucun | pluie | 12.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 137° SE | aucun | pluie | 9.7 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 17 | 123° ESE | aucun | pluie | 9.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 178° S | 08h-13h | couvert | 0.6 | 12°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 191° S | 08h-14h | pluie | 1.3 | 11°C |
| Cruas - Nuclear Spot | 10 | 23 | 182° S | aucun | pluie | 2.4 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 32 | 178° S | 08h-13h | couvert | 0.6 | 10°C |
| Nord du Pont de Chavanay | 12 | 32 | 178° S | 08h-13h | couvert | 0.6 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 33 | 173° S | aucun | pluie | 2.4 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 31 | 176° S | 08h-13h | couvert | 0.6 | 10°C |
| Saint-Romain-des-Iles | 10 | 21 | 198° SSO | aucun | soleil-couvert | 0.6 | 9°C |
| Nord du Pont d'Arciat | 10 | 21 | 198° SSO | aucun | soleil-couvert | 0.6 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 35 | 195° SSO | aucun | pluie | 1.8 | 8°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 218° SO | aucun | soleil | 0.0 | 7°C |
| Plage d'Excenevex | 9 | 12 | 229° SO | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 8 | 10 | 218° SO | aucun | soleil | 0.0 | 7°C |
| Plage d'Hermance | 8 | 10 | 218° SO | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 107° ESE | aucun | soleil | 0.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 266° O | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 336° NNO | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 334° NNO | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 8° N | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 16° NNE | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 8 | 20 | 13° NNE | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 40° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 8 | 40° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 6 | 63° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 34° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 7 | 235° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 3 | 7 | 235° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 346° NNO | aucun | soleil | 0.0 | 6°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 46° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 7 | 11 | 21° NNE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 8 | 11 | 46° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 8 | 11 | 46° NE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 339° NNO | aucun | soleil | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 27° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 0 | 8 | 248° OSO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 228° SO | aucun | soleil-couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 29 | 13° NNE | 10h-17h | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 11° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 13 | 32 | 16° NNE | 09h-19h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 4° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 8 | 19 | 4° N | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 355° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 358° N | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 5 | 11 | 2° N | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 11 | 2° N | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 342° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 220° SO | aucun | soleil-couvert | 0.4 | 5°C |
| Plage d'Excenevex | 10 | 14 | 228° SO | aucun | soleil-couvert | 0.2 | 4°C |
| Plage du Vengeron | 9 | 12 | 220° SO | aucun | soleil-couvert | 0.4 | 5°C |
| Plage d'Hermance | 9 | 12 | 220° SO | aucun | soleil-couvert | 0.4 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 153° SSE | aucun | soleil-couvert | 0.3 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 2° N | aucun | soleil-couvert | 0.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 17 | 189° S | aucun | soleil-couvert | 0.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 196° SSO | aucun | soleil-couvert | 0.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 166° SSE | aucun | soleil-couvert | 0.4 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 21 | 172° S | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 5 | 13 | 192° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 157° SSE | aucun | soleil-couvert | 0.2 | 6°C |
| Nord du Pont de Chavanay | 7 | 16 | 157° SSE | aucun | soleil-couvert | 0.2 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 17 | 180° S | aucun | soleil-couvert | 0.1 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 157° SSE | aucun | soleil-couvert | 0.1 | 6°C |
| Saint-Romain-des-Iles | 5 | 10 | 174° S | aucun | pluie | 0.5 | 3°C |
| Nord du Pont d'Arciat | 5 | 10 | 174° S | aucun | pluie | 0.5 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 18 | 199° SSO | aucun | soleil-couvert | 0.1 | 5°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 18 | 191° S | aucun | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 12 | 24 | 206° SSO | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 10 | 18 | 191° S | aucun | soleil | 0.0 | 5°C |
| Plage d'Hermance | 10 | 18 | 191° S | aucun | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 86° E | aucun | soleil | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 31° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 8 | 27° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 104° ESE | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 358° N | aucun | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 344° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 7 | 15 | 355° N | aucun | couvert | 0.6 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 324° NO | aucun | soleil-couvert | 0.6 | 4°C |
| Nord du Pont de Chavanay | 3 | 8 | 324° NO | aucun | soleil-couvert | 0.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 305° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 325° NO | aucun | soleil-couvert | 0.6 | 3°C |
| Saint-Romain-des-Iles | 2 | 6 | 333° NNO | aucun | soleil-couvert | 0.6 | 3°C |
| Nord du Pont d'Arciat | 2 | 6 | 333° NNO | aucun | soleil-couvert | 0.6 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 351° N | aucun | soleil-couvert | 0.0 | 4°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 243° OSO | aucun | pluie | 16.3 | 6°C |
| Plage d'Excenevex | 5 | 8 | 229° SO | aucun | pluie | 12.9 | 6°C |
| Plage du Vengeron | 9 | 12 | 243° OSO | aucun | pluie | 16.3 | 6°C |
| Plage d'Hermance | 9 | 12 | 243° OSO | aucun | pluie | 16.3 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 155° SSE | aucun | pluie | 20.9 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 13° NNE | aucun | pluie | 18.2 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 178° S | aucun | pluie | 11.4 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 173° S | aucun | pluie | 9.6 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 180° S | aucun | pluie | 1.2 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 194° SSO | 10h-16h | pluie | 1.6 | 5°C |
| Cruas - Nuclear Spot | 4 | 12 | 209° SSO | aucun | pluie | 2.4 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 22 | 159° SSE | 11h-15h | pluie | 2.3 | 5°C |
| Nord du Pont de Chavanay | 11 | 22 | 159° SSE | 11h-15h | pluie | 2.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 25 | 168° SSE | 10h-17h | pluie | 3.2 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 20 | 159° SSE | aucun | pluie | 4.3 | 4°C |
| Saint-Romain-des-Iles | 8 | 14 | 181° S | aucun | pluie | 8.6 | 4°C |
| Nord du Pont d'Arciat | 8 | 14 | 181° S | aucun | pluie | 8.6 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 15 | 167° SSE | aucun | pluie | 10.9 | 5°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 228° SO | 08h-19h | pluie | 16.8 | 9°C |
| Plage d'Excenevex | 17 | 22 | 225° SO | 08h-20h | pluie | 12.7 | 10°C |
| Plage du Vengeron | 14 | 18 | 228° SO | 08h-19h | pluie | 16.8 | 9°C |
| Plage d'Hermance | 14 | 18 | 228° SO | 08h-19h | pluie | 16.8 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 16 | 126° SE | aucun | pluie | 16.5 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 13 | 200° SSO | aucun | pluie | 15.9 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 131° SE | aucun | pluie | 9.5 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 138° SE | aucun | pluie | 8.9 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 181° S | aucun | pluie | 1.8 | 11°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 193° SSO | 08h-14h | couvert | 0.1 | 10°C |
| Cruas - Nuclear Spot | 4 | 10 | 205° SSO | aucun | couvert | 0.6 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 22 | 166° SSE | aucun | pluie | 4.1 | 11°C |
| Nord du Pont de Chavanay | 9 | 22 | 166° SSE | aucun | pluie | 4.1 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 25 | 168° SSE | 08h-15h | pluie | 1.4 | 11°C |
| Saint-Cyr-sur-le-Rhône | 10 | 21 | 167° SSE | aucun | pluie | 3.2 | 11°C |
| Saint-Romain-des-Iles | 6 | 15 | 185° S | aucun | pluie | 7.2 | 11°C |
| Nord du Pont d'Arciat | 6 | 15 | 185° S | aucun | pluie | 7.2 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 26 | 191° S | 08h-15h | pluie | 1.8 | 10°C |

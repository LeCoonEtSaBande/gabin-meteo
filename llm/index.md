# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 25/12/2026 22:59 (Europe/Paris)
- Fichiers générés le : 2026-12-25T23:03:41+01:00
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
| Plage d'Excenevex | 4 | 7 | 227° SO | aucun | soleil | 0.0 | 9°C |
| Plage du Vengeron | 3 | 5 | 211° SSO | aucun | soleil | 0.0 | 9°C |
| Plage d'Hermance | 5 | 0 | 193° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 6° N | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 159° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 0 | 339° NNO | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 25 | 317° NO | 12h-20h | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 29 | 8° N | 09h-20h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 11° N | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 22 | 43 | 18° NNE | 08h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 18 | 37° NE | 12h-16h | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 10 | 13 | 47° NE | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 308° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 11° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 4 | 6 | 10° N | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 8 | 10 | 350° N | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 337° NNO | aucun | couvert | 0.0 | 7°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 281° O | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 9 | 12 | 41° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 173° S | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 4 | 149° SSE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 187° S | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 180° S | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 9 | 187° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 2 | 127° SE | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 17 | 10° N | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 332° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 31 | 22° NNE | 08h-11h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 187° S | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 3 | 5 | 263° O | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 285° ONO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 228° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 8 | 12 | 177° S | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 9 | 13 | 175° S | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 129° SE | aucun | soleil-couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 216° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 8 | 13 | 207° SSO | aucun | couvert | 0.1 | 8°C |
| Plage du Vengeron | 6 | 9 | 216° SO | aucun | couvert | 0.3 | 9°C |
| Plage d'Hermance | 6 | 9 | 210° SSO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 13 | 6° N | aucun | pluie | 0.7 | 8°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 2° N | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 36 | 1° N | 08h-20h | pluie | 2.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 17 | 30 | 7° N | 10h-20h | couvert | 0.3 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 29 | 3° N | 08h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 14 | 21 | 360° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 29 | 22° NNE | 10h-18h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 15° NNE | aucun | pluie | 1.2 | 9°C |
| Nord du Pont de Chavanay | 8 | 14 | 15° NNE | aucun | pluie | 1.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 343° NNO | aucun | pluie | 2.3 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 8° N | aucun | pluie | 1.9 | 9°C |
| Saint-Romain-des-Iles | 10 | 15 | 325° NO | aucun | pluie | 3.7 | 8°C |
| Nord du Pont d'Arciat | 8 | 13 | 311° NO | aucun | pluie | 3.5 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 7 | 75° ENE | aucun | pluie | 2.2 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 195° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 8 | 214° SO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 5 | 157° SSE | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 7 | 228° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 37° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 346° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 23 | 43° NE | 11h-20h | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 354° N | 12h-17h | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 24 | 353° N | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 20 | 355° N | 12h-18h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 16 | 32 | 8° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 12 | 29° NNE | aucun | soleil-couvert | 0.2 | 7°C |
| Nord du Pont de Chavanay | 7 | 12 | 29° NNE | aucun | soleil-couvert | 0.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 23° NNE | aucun | couvert | 0.3 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 23° NNE | aucun | couvert | 0.3 | 6°C |
| Saint-Romain-des-Iles | 6 | 8 | 188° S | aucun | couvert | 0.5 | 6°C |
| Nord du Pont d'Arciat | 6 | 8 | 188° S | aucun | couvert | 0.5 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 5 | 112° ESE | aucun | pluie | 1.2 | 5°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 214° SO | aucun | soleil | 0.0 | 9°C |
| Plage d'Excenevex | 5 | 6 | 69° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 4 | 6 | 183° S | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 7 | 10 | 207° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 93° E | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 331° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 17 | 27° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 342° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 360° N | 08h-17h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 18 | 4° N | 11h-14h | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 29 | 9° N | 08h-18h | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 11 | 7° N | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 11 | 7° N | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 5 | 188° S | aucun | soleil-couvert | 0.1 | 8°C |
| Nord du Pont d'Arciat | 3 | 5 | 188° S | aucun | soleil-couvert | 0.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 351° N | aucun | couvert | 0.0 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 20 | 27 | 204° SSO | 08h-20h | pluie | 4.0 | 9°C |
| Plage d'Excenevex | 18 | 24 | 216° SO | 11h-20h | pluie | 5.5 | 10°C |
| Plage du Vengeron | 17 | 23 | 209° SSO | 10h-20h | pluie | 7.0 | 9°C |
| Plage d'Hermance | 15 | 23 | 206° SSO | 11h-20h | pluie | 4.7 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 13 | 151° SSE | aucun | pluie | 3.7 | 9°C |
| Lac du Bourget - Cap des Séselets | 8 | 11 | 141° SE | aucun | orage | 10.9 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 173° S | 08h-19h | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 151° SSE | 13h-16h | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 26 | 186° S | 13h-17h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 190° S | 09h-20h | soleil-couvert | 0.3 | 10°C |
| Cruas - Nuclear Spot | 7 | 16 | 183° S | aucun | couvert | 0.1 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 26 | 165° SSE | 11h-17h | pluie | 0.8 | 10°C |
| Nord du Pont de Chavanay | 12 | 26 | 165° SSE | 11h-17h | pluie | 0.8 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 171° S | 12h-19h | pluie | 1.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 162° SSE | 11h-18h | pluie | 1.8 | 9°C |
| Saint-Romain-des-Iles | 10 | 18 | 182° S | aucun | pluie | 3.5 | 9°C |
| Nord du Pont d'Arciat | 10 | 18 | 182° S | aucun | pluie | 3.5 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 25 | 180° S | 13h-20h | pluie | 2.8 | 9°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 228° SO | 08h-18h | pluie | 7.7 | 6°C |
| Plage d'Excenevex | 14 | 20 | 228° SO | 08h-18h | pluie | 7.7 | 6°C |
| Plage du Vengeron | 14 | 20 | 228° SO | 08h-18h | pluie | 7.7 | 6°C |
| Plage d'Hermance | 14 | 20 | 228° SO | 08h-18h | pluie | 7.7 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 16 | 199° SSO | aucun | pluie | 5.1 | 3°C |
| Lac du Bourget - Cap des Séselets | 5 | 15 | 182° S | aucun | pluie | 9.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 10 | 328° NNO | aucun | pluie | 3.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 10° N | aucun | pluie | 1.5 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 183° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 188° S | aucun | soleil-couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 8 | 19 | 240° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 19 | 160° SSE | aucun | soleil-couvert | 0.6 | 7°C |
| Nord du Pont de Chavanay | 7 | 19 | 160° SSE | aucun | soleil-couvert | 0.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 179° S | aucun | soleil-couvert | 0.3 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 21 | 161° SSE | aucun | soleil-couvert | 0.9 | 7°C |
| Saint-Romain-des-Iles | 14 | 24 | 265° O | 11h-16h | soleil-couvert | 0.6 | 6°C |
| Nord du Pont d'Arciat | 14 | 24 | 265° O | 11h-16h | soleil-couvert | 0.6 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 261° O | aucun | pluie | 1.5 | 7°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 15 | 236° SO | aucun | pluie | 4.5 | 4°C |
| Plage d'Excenevex | 9 | 15 | 236° SO | aucun | pluie | 4.5 | 4°C |
| Plage du Vengeron | 9 | 15 | 236° SO | aucun | pluie | 4.5 | 4°C |
| Plage d'Hermance | 9 | 15 | 236° SO | aucun | pluie | 4.5 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 234° SO | aucun | pluie | 2.4 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 267° O | aucun | pluie | 2.7 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 16 | 328° NNO | aucun | pluie | 2.7 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 16 | 360° N | aucun | soleil-couvert | 0.6 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 17 | 345° NNO | aucun | soleil-couvert | 0.6 | 6°C |
| La Roche-de-Glun - Base Nautique | 4 | 13 | 318° NO | aucun | soleil-couvert | 0.6 | 5°C |
| Cruas - Nuclear Spot | 6 | 15 | 344° NNO | aucun | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 12 | 79° E | aucun | pluie | 3.1 | 4°C |
| Nord du Pont de Chavanay | 2 | 12 | 79° E | aucun | pluie | 3.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 12 | 71° ENE | aucun | pluie | 4.3 | 3°C |
| Saint-Cyr-sur-le-Rhône | 3 | 10 | 51° NE | aucun | pluie | 8.5 | 3°C |
| Saint-Romain-des-Iles | 6 | 14 | 288° ONO | aucun | pluie | 1.2 | 4°C |
| Nord du Pont d'Arciat | 6 | 14 | 288° ONO | aucun | pluie | 1.2 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 10 | 268° O | aucun | pluie | 4.3 | 3°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 244° OSO | aucun | pluie | 0.5 | 4°C |
| Plage d'Excenevex | 8 | 12 | 236° SO | aucun | couvert | 0.3 | 4°C |
| Plage du Vengeron | 11 | 15 | 244° OSO | aucun | pluie | 0.5 | 4°C |
| Plage d'Hermance | 11 | 15 | 244° OSO | aucun | pluie | 0.5 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 139° SE | aucun | pluie | 0.5 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 360° N | aucun | pluie | 0.9 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 15 | 168° SSE | aucun | soleil-couvert | 0.4 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 151° SSE | aucun | soleil-couvert | 0.4 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 190° S | aucun | pluie | 1.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 198° SSO | 17h-20h | pluie | 1.1 | 5°C |
| Cruas - Nuclear Spot | 5 | 13 | 209° SSO | aucun | pluie | 1.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 23 | 177° S | aucun | pluie | 1.6 | 5°C |
| Nord du Pont de Chavanay | 11 | 23 | 177° S | aucun | pluie | 1.6 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 26 | 170° S | 17h-20h | pluie | 2.8 | 4°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 173° S | aucun | pluie | 1.8 | 4°C |
| Saint-Romain-des-Iles | 11 | 19 | 176° S | aucun | pluie | 8.2 | 4°C |
| Nord du Pont d'Arciat | 11 | 19 | 176° S | aucun | pluie | 8.2 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 27 | 183° S | 17h-20h | pluie | 2.2 | 3°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 22 | 222° SO | 08h-20h | pluie | 7.3 | 6°C |
| Plage d'Excenevex | 20 | 26 | 228° SO | 08h-20h | pluie | 6.7 | 7°C |
| Plage du Vengeron | 15 | 22 | 222° SO | 08h-20h | pluie | 7.3 | 6°C |
| Plage d'Hermance | 15 | 22 | 222° SO | 08h-20h | pluie | 7.3 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 155° SSE | aucun | pluie | 9.6 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 18 | 206° SSO | aucun | pluie | 6.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 18 | 154° SSE | aucun | pluie | 10.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 16 | 144° SE | aucun | pluie | 7.5 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 191° S | aucun | pluie | 2.4 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 24 | 201° SSO | 08h-14h | pluie | 2.5 | 7°C |
| Cruas - Nuclear Spot | 6 | 15 | 204° SSO | aucun | pluie | 2.4 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 27 | 172° S | aucun | pluie | 3.2 | 8°C |
| Nord du Pont de Chavanay | 10 | 27 | 172° S | aucun | pluie | 3.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 34 | 168° SSE | aucun | pluie | 1.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 10 | 30 | 170° S | aucun | pluie | 3.3 | 7°C |
| Saint-Romain-des-Iles | 8 | 20 | 262° O | aucun | pluie | 7.9 | 7°C |
| Nord du Pont d'Arciat | 8 | 20 | 262° O | aucun | pluie | 7.9 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 32 | 195° SSO | 08h-14h | pluie | 1.3 | 8°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 228° SO | 10h-15h | pluie | 3.6 | 6°C |
| Plage d'Excenevex | 12 | 15 | 235° SO | 11h-15h | pluie | 2.6 | 7°C |
| Plage du Vengeron | 12 | 16 | 228° SO | 10h-15h | pluie | 3.6 | 6°C |
| Plage d'Hermance | 12 | 16 | 228° SO | 10h-15h | pluie | 3.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 124° SE | aucun | pluie | 7.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 270° O | aucun | pluie | 6.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 11 | 143° SE | aucun | pluie | 18.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 124° SE | aucun | pluie | 17.8 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 18 | 174° S | aucun | pluie | 8.4 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 194° SSO | 11h-14h | pluie | 3.4 | 6°C |
| Cruas - Nuclear Spot | 4 | 12 | 216° SO | aucun | pluie | 4.8 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 169° S | aucun | pluie | 14.4 | 6°C |
| Nord du Pont de Chavanay | 8 | 19 | 169° S | aucun | pluie | 14.4 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 17 | 176° S | aucun | pluie | 4.8 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 19 | 172° S | aucun | pluie | 10.2 | 6°C |
| Saint-Romain-des-Iles | 4 | 7 | 291° ONO | aucun | pluie | 10.2 | 6°C |
| Nord du Pont d'Arciat | 4 | 7 | 291° ONO | aucun | pluie | 10.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 165° SSE | aucun | pluie | 5.2 | 6°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 219° SO | 08h-20h | pluie | 17.5 | 7°C |
| Plage d'Excenevex | 21 | 28 | 219° SO | 08h-20h | pluie | 16.1 | 7°C |
| Plage du Vengeron | 16 | 22 | 219° SO | 08h-20h | pluie | 17.5 | 7°C |
| Plage d'Hermance | 16 | 22 | 219° SO | 08h-20h | pluie | 17.5 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 17 | 134° SE | aucun | pluie | 14.8 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 12 | 208° SSO | aucun | pluie | 14.7 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 147° SSE | aucun | pluie | 13.1 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 136° SE | aucun | pluie | 16.5 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 180° S | aucun | pluie | 9.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 23 | 191° S | 11h-15h | pluie | 3.3 | 9°C |
| Cruas - Nuclear Spot | 4 | 12 | 201° SSO | aucun | pluie | 7.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 167° SSE | 11h-14h | pluie | 3.2 | 8°C |
| Nord du Pont de Chavanay | 11 | 24 | 167° SSE | 11h-14h | pluie | 3.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 23 | 177° S | 08h-14h | pluie | 4.8 | 7°C |
| Saint-Cyr-sur-le-Rhône | 11 | 21 | 173° S | 11h-14h | pluie | 3.2 | 7°C |
| Saint-Romain-des-Iles | 7 | 13 | 193° SSO | aucun | pluie | 12.9 | 8°C |
| Nord du Pont d'Arciat | 7 | 13 | 193° SSO | aucun | pluie | 12.9 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 22 | 189° S | 10h-14h | pluie | 3.4 | 6°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 23 | 196° SSO | 08h-20h | pluie | 4.6 | 3°C |
| Plage d'Excenevex | 18 | 27 | 205° SSO | 08h-20h | pluie | 2.9 | 3°C |
| Plage du Vengeron | 15 | 23 | 196° SSO | 08h-20h | pluie | 4.6 | 3°C |
| Plage d'Hermance | 15 | 23 | 196° SSO | 08h-20h | pluie | 4.6 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 188° S | aucun | pluie | 13.4 | 0°C |
| Lac du Bourget - Cap des Séselets | 6 | 18 | 191° S | aucun | pluie | 11.5 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 19 | 333° NNO | aucun | pluie | 13.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 21 | 117° ESE | aucun | pluie | 9.2 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 174° S | aucun | soleil-couvert | 0.3 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 167° SSE | aucun | soleil-couvert | 0.8 | 5°C |
| Cruas - Nuclear Spot | 5 | 14 | 218° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 152° SSE | aucun | pluie | 2.0 | 4°C |
| Nord du Pont de Chavanay | 6 | 14 | 152° SSE | aucun | pluie | 2.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 20 | 294° ONO | aucun | pluie | 3.3 | 4°C |
| Saint-Cyr-sur-le-Rhône | 7 | 19 | 302° ONO | aucun | pluie | 1.5 | 4°C |
| Saint-Romain-des-Iles | 16 | 30 | 295° ONO | 16h-20h | pluie | 1.7 | 4°C |
| Nord du Pont d'Arciat | 16 | 30 | 295° ONO | 16h-20h | pluie | 1.7 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 21 | 277° O | aucun | pluie | 3.8 | 3°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 20 | 212° SSO | 08h-20h | pluie | 7.1 | 4°C |
| Plage d'Excenevex | 16 | 24 | 210° SSO | 08h-20h | pluie | 4.4 | 5°C |
| Plage du Vengeron | 13 | 20 | 212° SSO | 08h-20h | pluie | 7.1 | 4°C |
| Plage d'Hermance | 13 | 20 | 212° SSO | 08h-20h | pluie | 7.1 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 15 | 134° SE | aucun | pluie | 7.1 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 185° S | aucun | pluie | 7.6 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 141° SE | aucun | pluie | 8.8 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 15 | 332° NNO | aucun | pluie | 8.2 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 14 | 167° SSE | aucun | couvert | 0.8 | 6°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 192° SSO | aucun | couvert | 0.8 | 5°C |
| Cruas - Nuclear Spot | 3 | 9 | 66° ENE | aucun | couvert | 0.7 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 19 | 164° SSE | aucun | pluie | 2.3 | 5°C |
| Nord du Pont de Chavanay | 9 | 19 | 164° SSE | aucun | pluie | 2.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 21 | 164° SSE | aucun | pluie | 2.4 | 5°C |
| Saint-Cyr-sur-le-Rhône | 9 | 18 | 165° SSE | aucun | pluie | 2.4 | 4°C |
| Saint-Romain-des-Iles | 9 | 21 | 284° ONO | aucun | pluie | 6.4 | 5°C |
| Nord du Pont d'Arciat | 9 | 21 | 284° ONO | aucun | pluie | 6.4 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 183° S | aucun | pluie | 2.7 | 5°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 25 | 207° SSO | 08h-20h | pluie | 15.0 | 7°C |
| Plage d'Excenevex | 21 | 31 | 210° SSO | 08h-20h | pluie | 13.7 | 8°C |
| Plage du Vengeron | 16 | 25 | 207° SSO | 08h-20h | pluie | 15.0 | 7°C |
| Plage d'Hermance | 16 | 25 | 207° SSO | 08h-20h | pluie | 15.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 20 | 127° SE | aucun | pluie | 14.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 11 | 183° S | aucun | pluie | 11.4 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 139° SE | aucun | pluie | 4.5 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 140° SE | aucun | pluie | 4.5 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 176° S | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 22 | 202° SSO | aucun | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 4 | 9 | 200° SSO | aucun | couvert | 0.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 172° S | aucun | couvert | 0.1 | 9°C |
| Nord du Pont de Chavanay | 10 | 24 | 172° S | aucun | couvert | 0.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 170° S | 08h-20h | couvert | 0.6 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 164° SSE | 10h-17h | couvert | 0.4 | 8°C |
| Saint-Romain-des-Iles | 11 | 20 | 181° S | 11h-15h | pluie | 1.0 | 9°C |
| Nord du Pont d'Arciat | 11 | 20 | 181° S | 11h-15h | pluie | 1.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 25 | 193° SSO | 08h-16h | couvert | 0.3 | 9°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 214° SO | 08h-11h | couvert | 0.4 |  |
| Plage d'Excenevex | 16 | 23 | 218° SO | 08h-12h | couvert | 0.0 |  |
| Plage du Vengeron | 12 | 17 | 214° SO | 08h-11h | couvert | 0.4 |  |
| Plage d'Hermance | 12 | 17 | 214° SO | 08h-11h | couvert | 0.4 |  |
| Lac d'Annecy - Plage de Sévrier | 4 | 14 | 120° ESE | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 231° SO | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 7° N | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 151° SSE | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 8 | 112° ESE | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 97° E | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 3 | 8 | 165° SSE | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 3 | 19 | 188° S | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 3 | 19 | 188° S | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 21 | 163° SSE | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 3 | 18 | 178° S | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 6 | 13 | 186° S | aucun | couvert | 0.6 |  |
| Nord du Pont d'Arciat | 6 | 13 | 186° S | aucun | couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 18 | 189° S | aucun | couvert | 0.0 |  |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 31/12/2026 23:43 (Europe/Paris)
- Fichiers générés le : 2026-12-31T23:46:44+01:00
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
| Plage de la pointe - Messery | 22 | 32 | 215° SO | 08h-20h | pluie | 3.9 | 7°C |
| Plage d'Excenevex | 16 | 22 | 217° SO | 08h-16h | pluie | 6.0 | 7°C |
| Plage du Vengeron | 17 | 21 | 210° SSO | 08h-16h | pluie | 3.6 | 7°C |
| Plage d'Hermance | 18 | 25 | 211° SSO | 08h-20h | pluie | 5.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 0 | 201° SSO | aucun | orage | 6.6 | 7°C |
| Lac du Bourget - Cap des Séselets | 9 | 13 | 185° S | aucun | pluie | 1.9 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 174° S | aucun | couvert | 0.3 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 46° NE | aucun | soleil-couvert | 0.2 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 13 | 187° S | aucun | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 189° S | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 6 | 12 | 239° OSO | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 18 | 140° SE | aucun | couvert | 0.3 | 11°C |
| Nord du Pont de Chavanay | 10 | 18 | 159° SSE | aucun | pluie | 0.8 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 19 | 289° ONO | aucun | soleil-couvert | 0.3 | 10°C |
| Saint-Cyr-sur-le-Rhône | 6 | 17 | 196° SSO | aucun | couvert | 0.2 | 11°C |
| Saint-Romain-des-Iles | 12 | 18 | 198° SSO | aucun | couvert | 0.2 | 10°C |
| Nord du Pont d'Arciat | 10 | 31 | 242° OSO | aucun | pluie | 0.6 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 19 | 203° SSO | aucun | pluie | 1.2 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 34 | 53 | 217° SO | 08h-20h | orage | 12.0 | 7°C |
| Plage d'Excenevex | 28 | 43 | 212° SSO | 08h-20h | pluie | 8.2 | 7°C |
| Plage du Vengeron | 26 | 37 | 209° SSO | 08h-20h | pluie | 9.7 | 7°C |
| Plage d'Hermance | 32 | 48 | 214° SO | 08h-20h | orage | 10.3 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 24 | 33 | 170° S | 08h-20h | orage | 19.4 | 8°C |
| Lac du Bourget - Cap des Séselets | 23 | 32 | 156° SSE | 08h-20h | pluie | 8.1 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 25 | 49 | 164° SSE | 08h-20h | orage | 17.1 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 21 | 38 | 135° SE | 09h-20h | orage | 13.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 23 | 38 | 190° S | 09h-20h | pluie | 1.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 34 | 182° S | 09h-20h | pluie | 1.6 | 8°C |
| Cruas - Nuclear Spot | 15 | 28 | 187° S | 13h-20h | couvert | 0.8 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 26 | 41 | 170° S | 08h-20h | pluie | 2.8 | 7°C |
| Nord du Pont de Chavanay | 20 | 38 | 171° S | 09h-19h | pluie | 1.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 21 | 46 | 176° S | 08h-19h | couvert | 0.5 | 7°C |
| Saint-Cyr-sur-le-Rhône | 21 | 48 | 186° S | 09h-20h | pluie | 2.4 | 7°C |
| Saint-Romain-des-Iles | 24 | 37 | 184° S | 08h-20h | pluie | 3.8 | 7°C |
| Nord du Pont d'Arciat | 27 | 41 | 185° S | 08h-20h | pluie | 7.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 29 | 48 | 189° S | 08h-19h | pluie | 2.6 | 7°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 209° SSO | aucun | couvert | 0.6 | 5°C |
| Plage d'Excenevex | 10 | 12 | 235° SO | aucun | couvert | 0.1 | 5°C |
| Plage du Vengeron | 7 | 8 | 224° SO | aucun | pluie | 1.5 | 5°C |
| Plage d'Hermance | 7 | 10 | 196° SSO | aucun | pluie | 1.8 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 19 | 4° N | aucun | pluie | 10.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 6 | 12 | 30° NNE | aucun | pluie | 1.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 23 | 343° NNO | aucun | orage | 9.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 358° N | aucun | pluie | 6.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 16 | 22° NNE | aucun | pluie | 3.7 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 10 | 337° NNO | aucun | pluie | 3.2 | 9°C |
| Cruas - Nuclear Spot | 9 | 19 | 1° N | aucun | pluie | 1.8 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 22 | 360° N | aucun | pluie | 2.0 | 8°C |
| Nord du Pont de Chavanay | 7 | 21 | 2° N | aucun | pluie | 2.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 14 | 351° N | aucun | pluie | 2.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 351° N | aucun | pluie | 3.5 | 8°C |
| Saint-Romain-des-Iles | 7 | 11 | 308° NO | aucun | pluie | 2.7 | 7°C |
| Nord du Pont d'Arciat | 7 | 11 | 308° NO | aucun | pluie | 1.6 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 24 | 346° NNO | aucun | pluie | 3.0 | 7°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 213° SSO | aucun | soleil-couvert | 0.1 | 4°C |
| Plage d'Excenevex | 5 | 6 | 316° NO | aucun | couvert | 0.2 | 4°C |
| Plage du Vengeron | 5 | 7 | 159° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 5 | 8 | 187° S | aucun | soleil-couvert | 0.1 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 10 | 299° ONO | aucun | pluie | 1.3 | 3°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 351° N | aucun | pluie | 1.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 25 | 356° N | 08h-20h | pluie | 9.1 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 3° N | 08h-15h | pluie | 1.4 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 20° NNE | 13h-17h | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 8° N | aucun | pluie | 1.0 | 5°C |
| Cruas - Nuclear Spot | 10 | 20 | 23° NNE | 14h-18h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 18 | 330° NNO | aucun | soleil | 0.5 | 5°C |
| Nord du Pont de Chavanay | 9 | 18 | 330° NNO | aucun | soleil | 0.5 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 17° NNE | aucun | soleil-couvert | 0.3 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 17° NNE | aucun | soleil-couvert | 0.3 | 4°C |
| Saint-Romain-des-Iles | 7 | 12 | 320° NO | aucun | soleil-couvert | 0.5 | 5°C |
| Nord du Pont d'Arciat | 7 | 12 | 320° NO | aucun | soleil-couvert | 0.5 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 25° NNE | aucun | pluie | 1.4 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 38° NE | 10h-20h | soleil | 0.0 | 3°C |
| Plage d'Excenevex | 16 | 22 | 26° NNE | 09h-20h | soleil | 0.0 | 3°C |
| Plage du Vengeron | 16 | 21 | 33° NNE | 12h-20h | soleil | 0.0 | 4°C |
| Plage d'Hermance | 14 | 21 | 34° NE | 11h-20h | soleil | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 20 | 330° NNO | 13h-17h | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 13 | 18 | 353° N | 12h-20h | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 25 | 359° N | 09h-20h | couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 27 | 351° N | 10h-20h | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 31 | 13° NNE | 08h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 17 | 27 | 13° NNE | 11h-20h | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 18 | 35 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 21 | 348° NNO | 12h-20h | soleil | 0.0 | 4°C |
| Nord du Pont de Chavanay | 12 | 21 | 348° NNO | 12h-20h | soleil | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 19 | 4° N | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 10 | 19 | 4° N | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 10 | 16 | 21° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 10 | 16 | 21° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 19 | 357° N | 15h-20h | soleil | 0.0 | 3°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 44° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 15 | 18 | 34° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 6 | 10 | 60° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 8 | 12 | 67° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 129° SE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 9 | 13 | 352° N | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 41° NE | 11h-15h | soleil | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 15 | 338° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 24 | 12° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 6° N | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 11 | 27 | 14° NNE | 08h-14h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 34° NE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 5 | 13 | 34° NE | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 11 | 302° ONO | aucun | couvert | 0.3 | 1°C |
| Saint-Cyr-sur-le-Rhône | 3 | 15 | 338° NNO | aucun | couvert | 0.3 | 1°C |
| Saint-Romain-des-Iles | 5 | 9 | 182° S | aucun | pluie | 1.0 | 1°C |
| Nord du Pont d'Arciat | 5 | 9 | 182° S | aucun | pluie | 1.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 138° SE | aucun | couvert | 0.7 | 1°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 259° O | aucun | pluie | 1.7 | 8°C |
| Plage d'Excenevex | 6 | 10 | 259° O | aucun | pluie | 1.7 | 8°C |
| Plage du Vengeron | 6 | 10 | 259° O | aucun | pluie | 1.7 | 8°C |
| Plage d'Hermance | 6 | 10 | 259° O | aucun | pluie | 1.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 121° ESE | aucun | pluie | 1.7 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 86° E | aucun | pluie | 0.5 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 15 | 329° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 16 | 347° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 5 | 171° S | aucun | pluie | 2.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 204° SSO | aucun | pluie | 2.1 | 8°C |
| Cruas - Nuclear Spot | 3 | 7 | 328° NNO | aucun | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 190° S | aucun | pluie | 1.5 | 8°C |
| Nord du Pont de Chavanay | 3 | 6 | 190° S | aucun | pluie | 1.5 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 170° S | aucun | pluie | 2.4 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 171° S | aucun | pluie | 1.8 | 7°C |
| Saint-Romain-des-Iles | 5 | 10 | 172° S | aucun | pluie | 4.2 | 8°C |
| Nord du Pont d'Arciat | 5 | 10 | 172° S | aucun | pluie | 4.2 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 11 | 169° S | aucun | pluie | 1.6 | 6°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 225° SO | 14h-19h | pluie | 9.3 | 11°C |
| Plage d'Excenevex | 11 | 17 | 225° SO | 14h-19h | pluie | 9.3 | 11°C |
| Plage du Vengeron | 11 | 17 | 225° SO | 14h-19h | pluie | 9.3 | 11°C |
| Plage d'Hermance | 11 | 17 | 225° SO | 14h-19h | pluie | 9.3 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 162° SSE | aucun | pluie | 19.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 120° ESE | aucun | pluie | 16.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 22 | 342° NNO | aucun | pluie | 13.3 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 23 | 352° N | aucun | pluie | 6.6 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 19 | 188° S | aucun | pluie | 4.4 | 10°C |
| La Roche-de-Glun - Base Nautique | 11 | 25 | 197° SSO | 10h-14h | pluie | 0.6 | 9°C |
| Cruas - Nuclear Spot | 6 | 13 | 200° SSO | aucun | pluie | 2.5 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 25 | 164° SSE | 08h-14h | pluie | 1.1 | 10°C |
| Nord du Pont de Chavanay | 12 | 25 | 164° SSE | 08h-14h | pluie | 1.1 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 26 | 175° S | 08h-15h | pluie | 2.4 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 24 | 171° S | 08h-14h | pluie | 0.9 | 10°C |
| Saint-Romain-des-Iles | 9 | 16 | 185° S | aucun | pluie | 8.0 | 9°C |
| Nord du Pont d'Arciat | 9 | 16 | 185° S | aucun | pluie | 8.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 28 | 186° S | 08h-16h | pluie | 15.6 | 9°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 200° SSO | 09h-20h | pluie | 2.7 | 4°C |
| Plage d'Excenevex | 17 | 23 | 213° SSO | 08h-20h | soleil-couvert | 0.7 | 4°C |
| Plage du Vengeron | 13 | 19 | 200° SSO | 09h-20h | pluie | 2.7 | 4°C |
| Plage d'Hermance | 13 | 19 | 200° SSO | 09h-20h | pluie | 2.7 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 168° SSE | aucun | pluie | 5.6 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 14 | 202° SSO | aucun | pluie | 5.5 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 29 | 348° NNO | aucun | pluie | 4.7 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 31 | 348° NNO | aucun | pluie | 3.9 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 21° NNE | aucun | soleil | 0.6 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 19° NNE | aucun | soleil | 0.2 | 6°C |
| Cruas - Nuclear Spot | 7 | 15 | 7° N | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 20 | 334° NNO | aucun | soleil-couvert | 0.3 | 5°C |
| Nord du Pont de Chavanay | 7 | 20 | 334° NNO | aucun | soleil-couvert | 0.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 19 | 313° NO | aucun | pluie | 1.5 | 5°C |
| Saint-Cyr-sur-le-Rhône | 7 | 20 | 322° NO | aucun | soleil-couvert | 0.3 | 5°C |
| Saint-Romain-des-Iles | 10 | 22 | 302° ONO | aucun | pluie | 1.9 | 4°C |
| Nord du Pont d'Arciat | 10 | 22 | 302° ONO | aucun | pluie | 1.9 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 17 | 307° NO | aucun | pluie | 2.1 | 4°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 202° SSO | aucun | pluie | 4.2 | 3°C |
| Plage d'Excenevex | 8 | 12 | 183° S | aucun | pluie | 3.6 | 3°C |
| Plage du Vengeron | 7 | 11 | 202° SSO | aucun | pluie | 4.2 | 3°C |
| Plage d'Hermance | 7 | 11 | 202° SSO | aucun | pluie | 4.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 14 | 309° NO | aucun | pluie | 1.8 | -2°C |
| Lac du Bourget - Cap des Séselets | 5 | 15 | 351° N | aucun | pluie | 1.2 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 19 | 334° NNO | aucun | pluie | 8.4 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 25 | 333° NNO | aucun | pluie | 7.2 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 10° N | 11h-19h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 12 | 30 | 8° N | 12h-18h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 14 | 32 | 13° NNE | 11h-17h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 29 | 345° NNO | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 10 | 29 | 345° NNO | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 27 | 314° NO | 08h-14h | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 11 | 29 | 336° NNO | 08h-14h | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 16 | 29 | 317° NO | 08h-13h | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 16 | 29 | 317° NO | 08h-13h | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 22 | 315° NO | 08h-11h | couvert | 0.4 | 2°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 236° SO | aucun | pluie | 0.5 | 2°C |
| Plage d'Excenevex | 6 | 10 | 230° SO | aucun | couvert | 0.4 | 1°C |
| Plage du Vengeron | 9 | 12 | 236° SO | aucun | pluie | 0.5 | 2°C |
| Plage d'Hermance | 9 | 12 | 236° SO | aucun | pluie | 0.5 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 144° SE | aucun | pluie | 0.5 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 30° NNE | aucun | couvert | 0.2 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 168° SSE | aucun | couvert | 0.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 165° SSE | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 12° NNE | aucun | couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 4° N | aucun | couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 7 | 19 | 13° NNE | aucun | couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 172° S | aucun | couvert | 0.1 | 1°C |
| Nord du Pont de Chavanay | 4 | 9 | 172° S | aucun | couvert | 0.1 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 173° S | aucun | couvert | 0.1 | 0°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 166° SSE | aucun | couvert | 0.1 | 0°C |
| Saint-Romain-des-Iles | 7 | 13 | 186° S | aucun | pluie | 1.2 | 1°C |
| Nord du Pont d'Arciat | 7 | 13 | 186° S | aucun | pluie | 1.2 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 161° SSE | aucun | couvert | 0.3 | 0°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 219° SO | 08h-15h | pluie | 6.4 | 5°C |
| Plage d'Excenevex | 12 | 15 | 236° SO | 08h-14h | pluie | 5.9 | 6°C |
| Plage du Vengeron | 12 | 17 | 219° SO | 08h-15h | pluie | 6.4 | 5°C |
| Plage d'Hermance | 12 | 17 | 219° SO | 08h-15h | pluie | 6.4 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 161° SSE | aucun | pluie | 12.3 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 239° OSO | aucun | pluie | 7.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 165° SSE | aucun | pluie | 7.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 153° SSE | aucun | pluie | 4.4 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 16 | 192° SSO | aucun | pluie | 3.8 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 201° SSO | aucun | pluie | 4.9 | 3°C |
| Cruas - Nuclear Spot | 3 | 10 | 236° SO | aucun | pluie | 6.2 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 18 | 155° SSE | aucun | pluie | 2.9 | 4°C |
| Nord du Pont de Chavanay | 6 | 18 | 155° SSE | aucun | pluie | 2.9 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 165° SSE | aucun | pluie | 1.9 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 151° SSE | aucun | pluie | 2.5 | 4°C |
| Saint-Romain-des-Iles | 6 | 12 | 179° S | aucun | pluie | 3.8 | 5°C |
| Nord du Pont d'Arciat | 6 | 12 | 179° S | aucun | pluie | 3.8 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 16 | 168° SSE | aucun | pluie | 1.1 | 4°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 54° NE | 10h-13h | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 11 | 15 | 29° NNE | 08h-15h | couvert | 0.0 | 3°C |
| Plage du Vengeron | 10 | 14 | 54° NE | 10h-13h | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 10 | 14 | 54° NE | 10h-13h | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 333° NNO | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 63° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 348° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 15 | 344° NNO | aucun | couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 9° N | 08h-20h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 0° N | 08h-20h | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 14 | 31 | 18° NNE | 08h-20h | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 20 | 351° N | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 9 | 20 | 351° N | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 346° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 347° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 9 | 17 | 346° NNO | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 9 | 17 | 346° NNO | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 345° NNO | aucun | couvert | 0.0 | 3°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 218° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 5 | 8 | 226° SO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 6 | 10 | 218° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 6 | 10 | 218° SO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 259° O | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 25° NNE | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 10 | 328° NNO | aucun | soleil-couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 6° N | 08h-19h | soleil | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 2° N | aucun | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 12 | 30 | 13° NNE | 08h-20h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 27° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 6 | 14 | 27° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 16° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 3 | 6 | 171° S | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 3 | 6 | 171° S | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 2° N | aucun | soleil-couvert | 0.0 | 4°C |

### jeu. 14/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 244° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 4 | 171° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 6 | 244° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 6 | 244° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 120° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 351° N | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 185° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 191° S | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 18 | 181° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 191° S | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 4 | 10 | 185° S | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 190° S | aucun | soleil | 0.0 | 7°C |
| Nord du Pont de Chavanay | 6 | 15 | 190° S | aucun | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 182° S | aucun | soleil | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 181° S | aucun | soleil | 0.0 | 7°C |
| Saint-Romain-des-Iles | 5 | 11 | 169° S | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 11 | 169° S | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 134° SE | aucun | soleil-couvert | 0.0 | 6°C |

### ven. 15/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 212° SSO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 8 | 13 | 224° SO | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 7 | 10 | 212° SSO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 7 | 10 | 212° SSO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 119° ESE | aucun | soleil | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 4° N | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 10 | 150° SSE | aucun | soleil | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 9 | 163° SSE | aucun | soleil | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 10 | 182° S | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 2 | 15 | 189° S | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 1 | 4 | 297° ONO | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 83° E | aucun | soleil | 0.0 |  |
| Nord du Pont de Chavanay | 2 | 7 | 83° E | aucun | soleil | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 83° E | aucun | soleil | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 90° E | aucun | soleil | 0.0 |  |
| Saint-Romain-des-Iles | 1 | 3 | 208° SSO | aucun | soleil-couvert | 0.6 |  |
| Nord du Pont d'Arciat | 1 | 3 | 208° SSO | aucun | soleil-couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 7 | 66° ENE | aucun | soleil-couvert | 0.0 |  |

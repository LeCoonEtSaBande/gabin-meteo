# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 01/01/2027 23:49 (Europe/Paris)
- Fichiers générés le : 2027-01-01T23:52:01+01:00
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

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 34 | 52 | 212° SSO | 08h-20h | orage | 10.0 | 7°C |
| Plage d'Excenevex | 25 | 38 | 211° SSO | 09h-20h | pluie | 6.9 | 6°C |
| Plage du Vengeron | 25 | 36 | 208° SSO | 08h-20h | pluie | 7.3 | 7°C |
| Plage d'Hermance | 29 | 43 | 213° SSO | 08h-20h | pluie | 8.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 25 | 0 | 161° SSE | 09h-20h | orage | 10.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 24 | 0 | 149° SSE | 08h-20h | pluie | 2.5 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 24 | 50 | 164° SSE | 09h-20h | pluie | 12.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 22 | 41 | 133° SE | 10h-20h | pluie | 6.1 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 22 | 34 | 189° S | 08h-20h | couvert | 0.1 | 7°C |
| La Roche-de-Glun - Base Nautique | 16 | 34 | 183° S | 09h-20h | couvert | 0.9 | 7°C |
| Cruas - Nuclear Spot | 14 | 28 | 187° S | 13h-19h | pluie | 2.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 26 | 42 | 174° S | 08h-20h | couvert | 0.4 | 7°C |
| Nord du Pont de Chavanay | 21 | 38 | 173° S | 09h-20h | couvert | 0.3 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 21 | 46 | 168° SSE | 08h-20h | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 22 | 49 | 190° S | 08h-20h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 24 | 36 | 178° S | 08h-20h | pluie | 1.4 | 8°C |
| Nord du Pont d'Arciat | 27 | 41 | 178° S | 08h-20h | pluie | 3.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 28 | 49 | 190° S | 08h-20h | pluie | 0.7 | 7°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 12 | 224° SO | aucun | pluie | 1.0 | 5°C |
| Plage d'Excenevex | 10 | 14 | 238° OSO | aucun | pluie | 1.4 | 5°C |
| Plage du Vengeron | 10 | 10 | 281° O | aucun | pluie | 2.8 | 6°C |
| Plage d'Hermance | 9 | 19 | 240° OSO | aucun | pluie | 1.7 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 12 | 348° NNO | aucun | pluie | 11.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 12 | 16 | 355° N | aucun | pluie | 6.8 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 352° N | 16h-20h | pluie | 5.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 21 | 5° N | 16h-19h | pluie | 1.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 18 | 8° N | aucun | pluie | 2.4 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 334° NNO | aucun | pluie | 0.6 | 9°C |
| Cruas - Nuclear Spot | 8 | 17 | 351° N | aucun | pluie | 1.2 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 23 | 336° NNO | aucun | pluie | 2.9 | 9°C |
| Nord du Pont de Chavanay | 11 | 22 | 329° NNO | aucun | pluie | 2.6 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 327° NNO | aucun | pluie | 2.5 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 19 | 337° NNO | aucun | pluie | 3.3 | 7°C |
| Saint-Romain-des-Iles | 9 | 18 | 12° NNE | aucun | pluie | 3.0 | 5°C |
| Nord du Pont d'Arciat | 9 | 14 | 326° NO | aucun | pluie | 3.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 18 | 350° N | aucun | pluie | 2.0 | 7°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 8 | 319° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 5 | 7 | 189° S | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 4 | 6 | 198° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 5 | 9 | 204° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 311° NO | aucun | couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 358° N | aucun | soleil-couvert | 0.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 24 | 2° N | 08h-18h | pluie | 2.8 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 4° N | 08h-15h | pluie | 1.3 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 12° NNE | 11h-16h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 5° N | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 13 | 26 | 21° NNE | 10h-20h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 19 | 340° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 10 | 19 | 331° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 322° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 356° N | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 7 | 12 | 337° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 12 | 333° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 329° NNO | aucun | soleil-couvert | 0.2 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 203° SSO | 12h-16h | couvert | 0.6 | 2°C |
| Plage d'Excenevex | 8 | 10 | 232° SO | aucun | couvert | 0.2 | 2°C |
| Plage du Vengeron | 8 | 10 | 159° SSE | aucun | couvert | 0.9 | 1°C |
| Plage d'Hermance | 9 | 13 | 185° S | aucun | couvert | 0.6 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 319° NO | aucun | couvert | 0.8 | 0°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 353° N | aucun | couvert | 0.4 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 22 | 354° N | 13h-20h | pluie | 1.2 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 356° N | 14h-20h | soleil-couvert | 0.9 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 28 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 15 | 24 | 11° N | 13h-20h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 16 | 31 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 19 | 345° NNO | aucun | pluie | 1.1 | 4°C |
| Nord du Pont de Chavanay | 12 | 19 | 345° NNO | aucun | pluie | 1.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 14 | 348° NNO | aucun | pluie | 1.3 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 14 | 348° NNO | aucun | pluie | 1.3 | 2°C |
| Saint-Romain-des-Iles | 9 | 14 | 341° NNO | aucun | couvert | 0.7 | 3°C |
| Nord du Pont d'Arciat | 9 | 14 | 341° NNO | aucun | couvert | 0.7 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 15 | 341° NNO | aucun | couvert | 0.4 | 3°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 85° E | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 8 | 10 | 53° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 2 | 3 | 247° OSO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 4 | 6 | 85° E | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 151° SSE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 11 | 347° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 35° NE | aucun | soleil | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 13 | 343° NNO | aucun | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 22° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 13 | 22 | 25° NNE | 11h-18h | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 17 | 33 | 8° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 22 | 356° N | 08h-19h | soleil | 0.0 | 4°C |
| Nord du Pont de Chavanay | 12 | 22 | 356° N | 08h-19h | soleil | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 19° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 8 | 15 | 19° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 7 | 12 | 5° N | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 7 | 12 | 5° N | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 13 | 2° N | aucun | soleil-couvert | 0.0 | 2°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 229° SO | 08h-14h | couvert | 0.1 | 8°C |
| Plage d'Excenevex | 11 | 13 | 201° SSO | aucun | pluie | 2.6 | 10°C |
| Plage du Vengeron | 6 | 8 | 155° SSE | aucun | pluie | 3.8 | 9°C |
| Plage d'Hermance | 11 | 16 | 180° S | aucun | pluie | 4.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 110° ESE | aucun | pluie | 2.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 7 | 8 | 178° S | aucun | pluie | 1.7 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 15 | 42° NE | aucun | couvert | 0.6 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 329° NNO | aucun | soleil-couvert | 0.4 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 40° NE | aucun | couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 2 | 6 | 74° ENE | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 3 | 8 | 342° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 135° SE | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 2 | 6 | 135° SE | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 162° SSE | aucun | couvert | 0.7 | 9°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 152° SSE | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 5 | 10 | 168° SSE | aucun | couvert | 0.9 | 8°C |
| Nord du Pont d'Arciat | 5 | 10 | 168° SSE | aucun | couvert | 0.9 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 133° SE | aucun | couvert | 0.6 | 8°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Plage d'Excenevex | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Plage du Vengeron | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Plage d'Hermance | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 144° SE | aucun | pluie | 23.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 171° S | aucun | orage | 24.9 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 11 | 122° ESE | aucun | orage | 23.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 7 | 171° S | aucun | pluie | 17.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 16 | 180° S | aucun | pluie | 4.2 | 11°C |
| La Roche-de-Glun - Base Nautique | 11 | 21 | 186° S | 11h-14h | pluie | 1.8 | 10°C |
| Cruas - Nuclear Spot | 4 | 11 | 175° S | aucun | pluie | 1.9 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 155° SSE | aucun | pluie | 7.9 | 11°C |
| Nord du Pont de Chavanay | 8 | 18 | 155° SSE | aucun | pluie | 7.9 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 19 | 172° S | aucun | pluie | 4.8 | 11°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 164° SSE | aucun | pluie | 6.4 | 11°C |
| Saint-Romain-des-Iles | 10 | 18 | 253° OSO | aucun | pluie | 3.7 | 12°C |
| Nord du Pont d'Arciat | 10 | 18 | 253° OSO | aucun | pluie | 3.7 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 18 | 194° SSO | aucun | pluie | 5.7 | 11°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 221° SO | 14h-19h | couvert | 0.6 | 6°C |
| Plage d'Excenevex | 14 | 19 | 214° SO | 14h-20h | couvert | 0.7 | 6°C |
| Plage du Vengeron | 12 | 19 | 221° SO | 14h-19h | couvert | 0.6 | 6°C |
| Plage d'Hermance | 12 | 19 | 221° SO | 14h-19h | couvert | 0.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 112° ESE | aucun | pluie | 3.8 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 16 | 224° SO | aucun | pluie | 1.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 24 | 334° NNO | aucun | soleil-couvert | 0.8 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 21 | 350° N | aucun | soleil-couvert | 0.8 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 23° NNE | aucun | soleil-couvert | 0.7 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 16° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 8 | 22 | 8° N | aucun | soleil-couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 338° NNO | aucun | couvert | 0.7 | 7°C |
| Nord du Pont de Chavanay | 6 | 14 | 338° NNO | aucun | couvert | 0.7 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 15 | 311° NO | aucun | soleil-couvert | 0.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 17 | 323° NO | aucun | pluie | 1.5 | 6°C |
| Saint-Romain-des-Iles | 10 | 19 | 288° ONO | aucun | couvert | 0.7 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 288° ONO | aucun | couvert | 0.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 296° ONO | aucun | pluie | 1.8 | 6°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 207° SSO | aucun | pluie | 1.0 | 4°C |
| Plage d'Excenevex | 8 | 12 | 51° NE | aucun | pluie | 4.9 | 4°C |
| Plage du Vengeron | 3 | 6 | 207° SSO | aucun | pluie | 1.0 | 4°C |
| Plage d'Hermance | 3 | 6 | 207° SSO | aucun | pluie | 1.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 152° SSE | aucun | pluie | 2.4 | -1°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 347° NNO | aucun | pluie | 1.8 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 24 | 331° NNO | aucun | couvert | 0.6 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 28 | 331° NNO | aucun | soleil-couvert | 0.6 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 7° N | 11h-20h | soleil | 0.3 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 28 | 3° N | 11h-17h | soleil | 0.3 | 5°C |
| Cruas - Nuclear Spot | 11 | 26 | 6° N | 12h-17h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 351° N | aucun | soleil | 0.6 | 4°C |
| Nord du Pont de Chavanay | 10 | 22 | 351° N | aucun | soleil | 0.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 348° NNO | 12h-15h | soleil | 0.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 348° NNO | 12h-15h | soleil | 0.4 | 4°C |
| Saint-Romain-des-Iles | 10 | 18 | 323° NO | aucun | soleil-couvert | 0.6 | 2°C |
| Nord du Pont d'Arciat | 10 | 18 | 323° NO | aucun | soleil-couvert | 0.6 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 19 | 348° NNO | aucun | pluie | 1.2 | 3°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 226° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 6 | 10 | 208° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 6 | 10 | 226° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 6 | 10 | 226° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 90° E | aucun | soleil | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 83° E | aucun | soleil | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 10° N | aucun | soleil | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 9° N | aucun | soleil | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 10° N | 10h-19h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 5° N | 11h-16h | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 14 | 30 | 13° NNE | 08h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 1° N | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 19 | 1° N | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 1° N | aucun | soleil | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 359° N | aucun | soleil | 0.0 | 3°C |
| Saint-Romain-des-Iles | 6 | 11 | 330° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 6 | 11 | 330° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 356° N | aucun | soleil-couvert | 0.0 | 3°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 230° SO | aucun | couvert | 0.1 | 5°C |
| Plage d'Excenevex | 3 | 7 | 206° SSO | aucun | couvert | 0.1 | 4°C |
| Plage du Vengeron | 5 | 7 | 230° SO | aucun | couvert | 0.1 | 5°C |
| Plage d'Hermance | 5 | 7 | 230° SO | aucun | couvert | 0.1 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 135° SE | aucun | couvert | 0.3 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 9° N | aucun | couvert | 0.2 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 175° S | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 178° S | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 176° S | aucun | couvert | 0.4 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 195° SSO | aucun | pluie | 0.6 | 5°C |
| Cruas - Nuclear Spot | 5 | 17 | 8° N | aucun | couvert | 0.1 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 197° SSO | aucun | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 4 | 9 | 197° SSO | aucun | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 174° S | aucun | soleil-couvert | 0.2 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 186° S | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 4 | 9 | 168° SSE | aucun | couvert | 0.1 | 2°C |
| Nord du Pont d'Arciat | 4 | 9 | 168° SSE | aucun | couvert | 0.1 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 192° SSO | aucun | couvert | 0.1 | 2°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 212° SSO | 08h-19h | pluie | 8.4 | 4°C |
| Plage d'Excenevex | 15 | 21 | 224° SO | 08h-19h | pluie | 4.8 | 5°C |
| Plage du Vengeron | 12 | 17 | 212° SSO | 08h-19h | pluie | 8.4 | 4°C |
| Plage d'Hermance | 12 | 17 | 212° SSO | 08h-19h | pluie | 8.4 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 158° SSE | aucun | pluie | 14.2 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 8 | 214° SO | aucun | pluie | 10.7 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 122° ESE | aucun | pluie | 18.9 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 121° ESE | aucun | pluie | 14.7 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 12 | 183° S | aucun | pluie | 3.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 5 | 18 | 209° SSO | aucun | pluie | 1.2 | 6°C |
| Cruas - Nuclear Spot | 2 | 6 | 331° NNO | aucun | soleil-couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 15 | 161° SSE | aucun | pluie | 2.1 | 6°C |
| Nord du Pont de Chavanay | 4 | 15 | 161° SSE | aucun | pluie | 2.1 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 168° SSE | aucun | pluie | 3.8 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 14 | 166° SSE | aucun | pluie | 2.1 | 5°C |
| Saint-Romain-des-Iles | 5 | 9 | 269° O | aucun | pluie | 3.8 | 7°C |
| Nord du Pont d'Arciat | 5 | 9 | 269° O | aucun | pluie | 3.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 16 | 201° SSO | aucun | pluie | 5.0 | 5°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 211° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 7 | 221° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 8 | 211° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 8 | 211° SSO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 104° ESE | aucun | couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 156° SSE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 176° S | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 11 | 185° S | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 348° NNO | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 208° SSO | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 6 | 13 | 5° N | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 194° SSO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 9 | 194° SSO | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 180° S | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 185° S | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 10 | 180° S | aucun | pluie | 1.8 | 6°C |
| Nord du Pont d'Arciat | 4 | 10 | 180° S | aucun | pluie | 1.8 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 148° SSE | aucun | couvert | 0.0 | 7°C |

### jeu. 14/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 216° SO | 16h-20h | pluie | 1.3 | 5°C |
| Plage d'Excenevex | 16 | 22 | 219° SO | 16h-20h | couvert | 0.8 | 5°C |
| Plage du Vengeron | 12 | 19 | 216° SO | 16h-20h | pluie | 1.3 | 5°C |
| Plage d'Hermance | 12 | 19 | 216° SO | 16h-20h | pluie | 1.3 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 130° SE | aucun | pluie | 9.4 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 16 | 202° SSO | aucun | pluie | 12.7 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 172° S | aucun | pluie | 4.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 168° SSE | aucun | pluie | 5.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 184° S | aucun | pluie | 6.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 26 | 195° SSO | aucun | pluie | 4.9 | 8°C |
| Cruas - Nuclear Spot | 9 | 21 | 174° S | aucun | pluie | 5.4 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 27 | 171° S | 08h-14h | pluie | 2.6 | 8°C |
| Nord du Pont de Chavanay | 11 | 27 | 171° S | 08h-14h | pluie | 2.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 28 | 169° S | 10h-16h | pluie | 1.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 172° S | 09h-15h | pluie | 1.7 | 8°C |
| Saint-Romain-des-Iles | 12 | 23 | 178° S | 08h-14h | pluie | 3.2 | 10°C |
| Nord du Pont d'Arciat | 12 | 23 | 178° S | 08h-14h | pluie | 3.2 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 27 | 184° S | 08h-15h | pluie | 6.2 | 9°C |

### ven. 15/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 215° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 13 | 220° SO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 11 | 215° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 7 | 11 | 215° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 131° SE | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 259° O | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 180° S | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 183° S | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 18 | 190° S | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 194° SSO | aucun | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 6 | 13 | 206° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 21 | 184° S | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 10 | 21 | 184° S | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 21 | 173° S | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 21 | 179° S | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 5 | 10 | 175° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 5 | 10 | 175° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 175° S | aucun | couvert | 0.0 | 9°C |

### sam. 16/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 245° OSO | 08h-13h | pluie | 1.2 |  |
| Plage d'Excenevex | 12 | 18 | 247° OSO | 08h-13h | couvert | 0.6 |  |
| Plage du Vengeron | 14 | 20 | 245° OSO | 08h-13h | pluie | 1.2 |  |
| Plage d'Hermance | 14 | 20 | 245° OSO | 08h-13h | pluie | 1.2 |  |
| Lac d'Annecy - Plage de Sévrier | 5 | 15 | 130° SE | aucun | pluie | 1.2 |  |
| Lac du Bourget - Cap des Séselets | 2 | 12 | 214° SO | aucun | pluie | 1.2 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 25 | 176° S | aucun | pluie | 1.2 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 172° S | aucun | pluie | 1.2 |  |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 180° S | 08h-13h | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 190° S | 08h-13h | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 7 | 21 | 182° S | aucun | couvert | 0.6 |  |
| Centrale de Saint-Alban-du-Rhône | 13 | 33 | 191° S | 08h-13h | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 13 | 33 | 191° S | 08h-13h | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 44 | 176° S | 08h-13h | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 16 | 36 | 186° S | 08h-13h | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 15 | 29 | 181° S | 08h-13h | pluie | 1.8 |  |
| Nord du Pont d'Arciat | 15 | 29 | 181° S | 08h-13h | pluie | 1.8 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 40 | 189° S | 08h-13h | couvert | 0.0 |  |

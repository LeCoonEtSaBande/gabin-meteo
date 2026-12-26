# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 26/12/2026 21:59 (Europe/Paris)
- Fichiers générés le : 2026-12-26T22:02:45+01:00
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

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 0 | 237° OSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 6 | 8 | 48° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 276° O | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 7 | 0 | 226° SO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 200° SSO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 171° S | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 189° S | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 149° SSE | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 5° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 334° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 13 | 32 | 25° NNE | 09h-12h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 4 | 228° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 6 | 249° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 148° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 219° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 7 | 12 | 180° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 9 | 13 | 180° S | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 145° SE | aucun | couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 215° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 8 | 14 | 248° OSO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 7 | 9 | 218° SO | aucun | couvert | 0.2 | 9°C |
| Plage d'Hermance | 9 | 11 | 210° SSO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 11 | 17° NNE | aucun | pluie | 2.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 12° NNE | aucun | pluie | 1.2 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 37 | 356° N | 08h-20h | pluie | 0.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 20 | 35 | 4° N | 09h-20h | couvert | 0.3 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 29 | 8° N | 08h-17h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 353° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 28 | 25° NNE | 10h-17h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 338° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 8 | 14 | 357° N | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 331° NNO | aucun | couvert | 0.2 | 10°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 354° N | aucun | soleil-couvert | 0.2 | 10°C |
| Saint-Romain-des-Iles | 7 | 13 | 307° NO | aucun | couvert | 0.8 | 8°C |
| Nord du Pont d'Arciat | 10 | 16 | 305° NO | aucun | pluie | 1.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 354° N | aucun | pluie | 1.2 | 8°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 217° SO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 11 | 15 | 238° OSO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 6 | 8 | 149° SSE | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 6 | 9 | 230° SO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 73° ENE | aucun | couvert | 0.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 343° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 23 | 14° NNE | 12h-20h | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 343° NNO | 12h-17h | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 22 | 5° N | 08h-17h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 12 | 18 | 360° N | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 14 | 28 | 23° NNE | 11h-20h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 11 | 8° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 7 | 11 | 8° N | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 342° NNO | aucun | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 7 | 324° NO | aucun | couvert | 0.2 | 10°C |
| Saint-Romain-des-Iles | 6 | 10 | 315° NO | aucun | couvert | 0.9 | 10°C |
| Nord du Pont d'Arciat | 6 | 9 | 306° NO | aucun | couvert | 0.7 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 47° NE | aucun | couvert | 0.6 | 7°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 202° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 8 | 236° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 4 | 6 | 207° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 6 | 9 | 218° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 312° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 357° N | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 19 | 30° NNE | 10h-16h | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 15 | 351° N | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 24 | 355° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 18 | 354° N | 08h-16h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 30 | 6° N | 08h-20h | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 24° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 14 | 24° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 31° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 31° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 4 | 168° SSE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 3 | 4 | 168° SSE | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 11° N | aucun | couvert | 0.0 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 213° SSO | 09h-20h | couvert | 0.5 | 9°C |
| Plage d'Excenevex | 15 | 21 | 220° SO | 13h-20h | couvert | 0.4 | 10°C |
| Plage du Vengeron | 15 | 19 | 213° SSO | 12h-16h | couvert | 0.0 | 10°C |
| Plage d'Hermance | 14 | 21 | 210° SSO | 12h-17h | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 8° N | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 80° E | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 28 | 168° SSE | 11h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 151° SSE | aucun | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 26 | 202° SSO | 08h-20h | pluie | 1.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 17 | 30 | 196° SSO | 08h-20h | pluie | 1.2 | 9°C |
| Cruas - Nuclear Spot | 5 | 9 | 213° SSO | aucun | pluie | 2.7 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 32 | 182° S | 08h-20h | couvert | 0.1 | 9°C |
| Nord du Pont de Chavanay | 18 | 32 | 182° S | 08h-20h | couvert | 0.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 38 | 196° SSO | 08h-20h | couvert | 0.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 20 | 38 | 196° SSO | 08h-20h | couvert | 0.8 | 8°C |
| Saint-Romain-des-Iles | 18 | 28 | 176° S | 14h-20h | pluie | 0.9 | 10°C |
| Nord du Pont d'Arciat | 18 | 28 | 176° S | 14h-20h | pluie | 0.9 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 22 | 38 | 201° SSO | 09h-20h | couvert | 0.2 | 9°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 25 | 33 | 211° SSO | 08h-15h | pluie | 1.8 | 6°C |
| Plage d'Excenevex | 20 | 28 | 216° SO | 08h-15h | pluie | 1.7 | 6°C |
| Plage du Vengeron | 18 | 26 | 209° SSO | 08h-15h | pluie | 1.8 | 6°C |
| Plage d'Hermance | 20 | 31 | 213° SSO | 08h-15h | pluie | 2.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 20 | 247° OSO | aucun | pluie | 7.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 193° SSO | aucun | pluie | 2.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 23 | 155° SSE | aucun | pluie | 2.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 289° ONO | aucun | orage | 4.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 16 | 174° S | aucun | pluie | 3.6 | 9°C |
| La Roche-de-Glun - Base Nautique | 7 | 17 | 168° SSE | aucun | pluie | 7.2 | 9°C |
| Cruas - Nuclear Spot | 5 | 17 | 213° SSO | aucun | soleil-couvert | 0.9 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 176° S | aucun | pluie | 2.7 | 8°C |
| Nord du Pont de Chavanay | 6 | 14 | 176° S | aucun | pluie | 2.7 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 183° S | aucun | soleil | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 180° S | aucun | pluie | 2.7 | 8°C |
| Saint-Romain-des-Iles | 8 | 17 | 261° O | aucun | soleil-couvert | 0.6 | 8°C |
| Nord du Pont d'Arciat | 8 | 17 | 261° O | aucun | soleil-couvert | 0.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 218° SO | aucun | pluie | 3.2 | 8°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 20 | 32 | 225° SO | 08h-20h | pluie | 11.0 | 6°C |
| Plage d'Excenevex | 20 | 32 | 225° SO | 08h-20h | pluie | 11.0 | 6°C |
| Plage du Vengeron | 20 | 32 | 225° SO | 08h-20h | pluie | 11.0 | 6°C |
| Plage d'Hermance | 20 | 32 | 225° SO | 08h-20h | pluie | 11.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 16 | 154° SSE | aucun | pluie | 11.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 19 | 152° SSE | aucun | orage | 19.1 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 17 | 157° SSE | aucun | pluie | 11.8 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 173° S | aucun | pluie | 13.7 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 176° S | 10h-20h | pluie | 3.1 | 6°C |
| La Roche-de-Glun - Base Nautique | 15 | 34 | 183° S | 08h-20h | pluie | 4.1 | 6°C |
| Cruas - Nuclear Spot | 14 | 30 | 172° S | 11h-19h | pluie | 2.7 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 180° S | 10h-18h | pluie | 5.3 | 4°C |
| Nord du Pont de Chavanay | 14 | 31 | 180° S | 10h-18h | pluie | 5.3 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 33 | 172° S | 09h-19h | pluie | 3.6 | 5°C |
| Saint-Cyr-sur-le-Rhône | 15 | 31 | 176° S | 10h-18h | pluie | 5.8 | 4°C |
| Saint-Romain-des-Iles | 12 | 21 | 163° SSE | 11h-14h | pluie | 1.6 | 5°C |
| Nord du Pont d'Arciat | 12 | 21 | 163° SSE | 11h-14h | pluie | 1.6 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 28 | 189° S | 10h-20h | pluie | 4.4 | 5°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 29 | 213° SSO | 08h-20h | pluie | 19.6 | 10°C |
| Plage d'Excenevex | 18 | 29 | 213° SSO | 08h-20h | pluie | 19.6 | 10°C |
| Plage du Vengeron | 18 | 29 | 213° SSO | 08h-20h | pluie | 19.6 | 10°C |
| Plage d'Hermance | 18 | 29 | 213° SSO | 08h-20h | pluie | 19.6 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 20 | 156° SSE | aucun | pluie | 22.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 8 | 19 | 164° SSE | aucun | orage | 35.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 15 | 144° SE | aucun | pluie | 14.3 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 10 | 148° SSE | aucun | pluie | 16.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 32° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 27° NNE | aucun | soleil-couvert | 0.6 | 5°C |
| Cruas - Nuclear Spot | 8 | 18 | 15° NNE | aucun | soleil-couvert | 0.6 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 342° NNO | aucun | soleil-couvert | 0.6 | 5°C |
| Nord du Pont de Chavanay | 7 | 16 | 342° NNO | aucun | soleil-couvert | 0.6 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 338° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 335° NNO | aucun | soleil-couvert | 0.6 | 4°C |
| Saint-Romain-des-Iles | 6 | 14 | 301° ONO | aucun | couvert | 0.6 | 3°C |
| Nord du Pont d'Arciat | 6 | 14 | 301° ONO | aucun | couvert | 0.6 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 348° NNO | aucun | pluie | 1.2 | 3°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 54° NE | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 7 | 12 | 29° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Plage du Vengeron | 7 | 12 | 54° NE | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 7 | 12 | 54° NE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 306° NO | aucun | soleil | 0.0 | -4°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 19° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 47° NE | aucun | soleil | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 10 | 90° E | aucun | soleil-couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 9° N | 09h-16h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 4° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 13 | 29 | 11° N | 08h-16h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 360° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 8 | 18 | 360° N | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 350° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 356° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 5 | 11 | 360° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 5 | 11 | 360° N | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 344° NNO | aucun | soleil-couvert | 0.0 | 1°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 203° SSO | aucun | pluie | 12.3 | 1°C |
| Plage d'Excenevex | 14 | 17 | 217° SO | aucun | pluie | 9.8 | 1°C |
| Plage du Vengeron | 11 | 14 | 203° SSO | aucun | pluie | 12.3 | 1°C |
| Plage d'Hermance | 11 | 14 | 203° SSO | aucun | pluie | 12.3 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 164° SSE | aucun | pluie | 10.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 14° NNE | aucun | pluie | 10.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 161° SSE | aucun | pluie | 17.9 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 171° S | aucun | pluie | 17.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 188° S | aucun | pluie | 19.8 | 2°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 200° SSO | 08h-14h | pluie | 6.0 | 2°C |
| Cruas - Nuclear Spot | 3 | 9 | 234° SO | aucun | pluie | 6.6 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 28 | 162° SSE | 09h-14h | pluie | 6.1 | 1°C |
| Nord du Pont de Chavanay | 12 | 28 | 162° SSE | 09h-14h | pluie | 6.1 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 31 | 169° S | 08h-15h | pluie | 8.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 12 | 29 | 167° SSE | 08h-14h | pluie | 7.3 | 1°C |
| Saint-Romain-des-Iles | 7 | 15 | 179° S | aucun | pluie | 9.6 | 2°C |
| Nord du Pont d'Arciat | 7 | 15 | 179° S | aucun | pluie | 9.6 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 186° S | aucun | pluie | 7.8 | 2°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 202° SSO | aucun | pluie | 3.1 | 4°C |
| Plage d'Excenevex | 7 | 10 | 226° SO | aucun | pluie | 1.3 | 5°C |
| Plage du Vengeron | 8 | 12 | 202° SSO | aucun | pluie | 3.1 | 4°C |
| Plage d'Hermance | 8 | 12 | 202° SSO | aucun | pluie | 3.1 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 126° SE | aucun | soleil-couvert | 0.6 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 169° S | aucun | pluie | 2.4 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 351° N | aucun | couvert | 0.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 22 | 348° NNO | aucun | couvert | 0.6 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 7° N | 15h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 23 | 3° N | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 10 | 22 | 10° N | 17h-20h | couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 8° N | aucun | pluie | 1.2 | 3°C |
| Nord du Pont de Chavanay | 6 | 10 | 8° N | aucun | pluie | 1.2 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 359° N | aucun | couvert | 0.6 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 2° N | aucun | soleil-couvert | 0.6 | 3°C |
| Saint-Romain-des-Iles | 3 | 7 | 337° NNO | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 3 | 7 | 337° NNO | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 360° N | aucun | soleil-couvert | 0.0 | 4°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 229° SO | aucun | pluie | 4.4 | 5°C |
| Plage d'Excenevex | 6 | 9 | 219° SO | aucun | pluie | 5.5 | 5°C |
| Plage du Vengeron | 9 | 13 | 229° SO | aucun | pluie | 4.4 | 5°C |
| Plage d'Hermance | 9 | 13 | 229° SO | aucun | pluie | 4.4 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 131° SE | aucun | pluie | 6.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 9° N | aucun | pluie | 5.2 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 151° SSE | aucun | pluie | 6.9 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 151° SSE | aucun | pluie | 6.3 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 13 | 6° N | aucun | couvert | 0.9 | 5°C |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 325° NO | aucun | pluie | 2.1 | 4°C |
| Cruas - Nuclear Spot | 5 | 19 | 27° NNE | aucun | couvert | 0.1 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 126° SE | aucun | pluie | 4.2 | 3°C |
| Nord du Pont de Chavanay | 3 | 7 | 126° SE | aucun | pluie | 4.2 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 170° S | aucun | pluie | 4.8 | 1°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 136° SE | aucun | pluie | 4.9 | 2°C |
| Saint-Romain-des-Iles | 7 | 12 | 179° S | aucun | pluie | 4.4 | 2°C |
| Nord du Pont d'Arciat | 7 | 12 | 179° S | aucun | pluie | 4.4 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 146° SE | aucun | pluie | 5.0 | 2°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 225° SO | aucun | pluie | 7.9 | 8°C |
| Plage d'Excenevex | 12 | 14 | 217° SO | 10h-16h | pluie | 3.9 | 9°C |
| Plage du Vengeron | 9 | 11 | 225° SO | aucun | pluie | 7.9 | 8°C |
| Plage d'Hermance | 9 | 11 | 225° SO | aucun | pluie | 7.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 119° ESE | aucun | pluie | 5.4 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 51° NE | aucun | pluie | 6.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 13 | 27° NNE | aucun | pluie | 3.6 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 11 | 171° S | aucun | pluie | 3.6 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 39° NE | aucun | couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 21° NNE | aucun | couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 4 | 9 | 322° NO | aucun | couvert | 0.0 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 6 | 322° NO | aucun | couvert | 0.6 | 10°C |
| Nord du Pont de Chavanay | 1 | 6 | 322° NO | aucun | couvert | 0.6 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 169° S | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 190° S | aucun | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 7 | 199° SSO | aucun | couvert | 0.6 | 9°C |
| Nord du Pont d'Arciat | 3 | 7 | 199° SSO | aucun | couvert | 0.6 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 138° SE | aucun | couvert | 0.0 | 8°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 242° OSO | aucun | couvert | 0.0 | 10°C |
| Plage d'Excenevex | 5 | 13 | 198° SSO | aucun | couvert | 0.0 | 10°C |
| Plage du Vengeron | 5 | 8 | 242° OSO | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 5 | 8 | 242° OSO | aucun | couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 98° E | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 93° E | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 170° S | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 174° S | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 15 | 10° N | aucun | couvert | 0.0 | 13°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 338° NNO | aucun | couvert | 0.0 | 13°C |
| Cruas - Nuclear Spot | 8 | 19 | 14° NNE | aucun | couvert | 0.0 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 360° N | aucun | couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 2 | 7 | 360° N | aucun | couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 222° SO | aucun | couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 360° N | aucun | couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 3 | 6 | 178° S | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 3 | 6 | 178° S | aucun | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 158° SSE | aucun | couvert | 0.0 | 9°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 9 | 218° SO | aucun | soleil | 0.0 | 11°C |
| Plage d'Excenevex | 8 | 9 | 222° SO | aucun | soleil | 0.0 | 12°C |
| Plage du Vengeron | 8 | 9 | 218° SO | aucun | soleil | 0.0 | 11°C |
| Plage d'Hermance | 8 | 9 | 218° SO | aucun | soleil | 0.0 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 108° ESE | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 29° NNE | aucun | soleil | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 167° SSE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 166° SSE | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 8 | 16° NNE | aucun | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 3 | 7 | 330° NNO | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 3 | 7 | 358° N | aucun | soleil | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 28° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 2 | 7 | 28° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 177° S | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 30° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 7 | 126° SE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 3 | 7 | 126° SE | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 309° NO | aucun | soleil-couvert | 0.0 | 8°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 8 | 216° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 4 | 4 | 212° SSO | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 7 | 8 | 216° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 7 | 8 | 216° SO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 112° ESE | aucun | soleil | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 304° NO | aucun | soleil | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 149° SSE | aucun | soleil | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 149° SSE | aucun | soleil | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 9 | 8° N | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 2 | 8 | 335° NNO | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 4 | 10 | 3° N | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 1 | 5 | 339° NNO | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 1 | 5 | 339° NNO | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 114° ESE | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 1 | 6 | 48° NE | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 3 | 7 | 117° ESE | aucun | soleil | 0.0 |  |
| Nord du Pont d'Arciat | 3 | 7 | 117° ESE | aucun | soleil | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 7 | 176° S | aucun | soleil-couvert | 0.0 |  |

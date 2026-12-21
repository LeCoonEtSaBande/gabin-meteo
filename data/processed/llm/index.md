# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 21/12/2026 14:19 (Europe/Paris)
- Fichiers générés le : 2026-12-21T14:22:52+01:00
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

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 207° SSO | 10h-18h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 9 | 13 | 212° SSO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 11 | 16 | 206° SSO | aucun | couvert | 0.2 | 8°C |
| Plage d'Hermance | 10 | 13 | 209° SSO | aucun | couvert | 0.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 169° S | aucun | pluie | 2.8 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 0 | 148° SSE | aucun | pluie | 2.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 1° N | aucun | pluie | 6.2 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 17 | 354° N | aucun | pluie | 1.7 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 11 | 22° NNE | aucun | soleil-couvert | 0.1 | 10°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 146° SE | aucun | soleil-couvert | 0.7 | 10°C |
| Cruas - Nuclear Spot | 6 | 13 | 12° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 14 | 329° NNO | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 8 | 16 | 322° NO | aucun | couvert | 0.1 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 277° O | aucun | soleil-couvert | 0.7 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 352° N | aucun | pluie | 1.1 | 10°C |
| Saint-Romain-des-Iles | 8 | 13 | 318° NO | aucun | couvert | 0.4 | 9°C |
| Nord du Pont d'Arciat | 9 | 16 | 302° ONO | aucun | pluie | 1.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 7 | 275° O | aucun | pluie | 6.2 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 226° SO | 09h-14h | pluie | 1.9 | 6°C |
| Plage d'Excenevex | 8 | 12 | 214° SO | aucun | pluie | 2.4 | 7°C |
| Plage du Vengeron | 10 | 13 | 226° SO | aucun | pluie | 2.3 | 6°C |
| Plage d'Hermance | 11 | 14 | 218° SO | aucun | pluie | 2.5 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 343° NNO | aucun | pluie | 5.5 | 6°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 196° SSO | aucun | pluie | 9.5 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 24 | 357° N | 12h-20h | pluie | 5.7 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 353° N | 13h-19h | pluie | 1.8 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 8° N | 15h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 345° NNO | aucun | pluie | 5.0 | 9°C |
| Cruas - Nuclear Spot | 13 | 27 | 22° NNE | 15h-20h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 19 | 339° NNO | 16h-20h | couvert | 0.1 | 8°C |
| Nord du Pont de Chavanay | 10 | 18 | 334° NNO | aucun | pluie | 3.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 327° NNO | aucun | pluie | 2.2 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 352° N | aucun | pluie | 4.6 | 8°C |
| Saint-Romain-des-Iles | 11 | 19 | 308° NO | 12h-15h | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 13 | 21 | 304° NO | 11h-17h | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 16 | 319° NO | aucun | pluie | 4.8 | 7°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 214° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 5 | 249° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 220° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 164° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 303° ONO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 332° NNO | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 25 | 8° N | 08h-20h | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 1° N | 10h-20h | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 31 | 14° NNE | 14h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 16 | 26 | 13° NNE | 14h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 18 | 37 | 11° N | 14h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 12° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 10 | 18 | 12° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 16 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 16 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 6 | 12 | 358° N | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 8 | 12 | 318° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 9° N | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 212° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 4 | 239° OSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 4 | 225° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 5 | 197° SSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 76° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 80° E | aucun | soleil | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 15 | 40° NE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 13 | 348° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 22 | 33 | 6° N | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 23 | 3° N | 08h-20h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 22 | 44 | 4° N | 08h-18h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 360° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 10 | 18 | 360° N | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 5° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 5° N | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 7 | 169° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 4 | 7 | 169° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 36° NE | aucun | couvert | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 294° ONO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 163° SSE | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 1 | 2 | 153° SSE | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 117° ESE | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 71° ENE | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 13° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 349° N | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 35 | 7° N | 12h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 14 | 27 | 3° N | 13h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 36 | 11° N | 13h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 5° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 7 | 16 | 5° N | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 16° NNE | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 354° N | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 3 | 6 | 329° NNO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 3 | 6 | 329° NNO | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 345° NNO | aucun | couvert | 0.0 | 9°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 41° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 4 | 6 | 41° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 4 | 6 | 41° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 4 | 6 | 41° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 118° ESE | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 62° ENE | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 10 | 329° NNO | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 39° NE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 12° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 353° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 12 | 29 | 24° NNE | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 63° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 3 | 9 | 63° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 80° E | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 62° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 7 | 116° ESE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 3 | 7 | 116° ESE | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 118° ESE | aucun | couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Excenevex | 7 | 10 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage du Vengeron | 7 | 10 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 7 | 10 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 319° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 48° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 10 | 337° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 11 | 7° N | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 40 | 7° N | 08h-20h | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 17 | 35 | 360° N | 08h-20h | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 19 | 42 | 11° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 28 | 345° NNO | 08h-17h | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 13 | 28 | 345° NNO | 08h-17h | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 341° NNO | 08h-12h | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 342° NNO | 08h-16h | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 8 | 18 | 324° NO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 8 | 18 | 324° NO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 21 | 335° NNO | aucun | couvert | 0.0 | 5°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 45° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 6 | 9 | 45° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 6 | 9 | 45° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 6 | 9 | 45° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 315° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 318° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 17 | 335° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 18 | 357° N | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 352° N | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 331° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 13 | 27 | 11° N | 08h-17h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 360° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 6 | 360° N | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 3 | 90° E | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 355° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 3 | 7 | 168° SSE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 3 | 7 | 168° SSE | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 156° SSE | aucun | couvert | 0.0 | 5°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 224° SO | 10h-20h | pluie | 1.1 | 9°C |
| Plage d'Excenevex | 15 | 19 | 216° SO | 10h-20h | soleil-couvert | 0.9 | 9°C |
| Plage du Vengeron | 11 | 14 | 224° SO | 10h-20h | pluie | 1.1 | 9°C |
| Plage d'Hermance | 11 | 14 | 224° SO | 10h-20h | pluie | 1.1 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 136° SE | aucun | pluie | 1.2 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 235° SO | aucun | pluie | 1.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 344° NNO | aucun | soleil-couvert | 0.2 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 341° NNO | aucun | soleil-couvert | 0.2 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 14° NNE | aucun | soleil-couvert | 0.1 | 11°C |
| La Roche-de-Glun - Base Nautique | 2 | 9 | 347° NNO | aucun | soleil-couvert | 0.1 | 10°C |
| Cruas - Nuclear Spot | 6 | 18 | 4° N | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 11 | 171° S | aucun | pluie | 0.5 | 11°C |
| Nord du Pont de Chavanay | 5 | 11 | 171° S | aucun | pluie | 0.5 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 166° SSE | aucun | couvert | 0.1 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 168° SSE | aucun | soleil-couvert | 0.3 | 10°C |
| Saint-Romain-des-Iles | 7 | 14 | 178° S | aucun | couvert | 0.3 | 9°C |
| Nord du Pont d'Arciat | 7 | 14 | 178° S | aucun | couvert | 0.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 171° S | aucun | soleil-couvert | 0.4 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 201° SSO | 08h-20h | pluie | 5.0 | 5°C |
| Plage d'Excenevex | 19 | 25 | 215° SO | 08h-20h | pluie | 2.3 | 6°C |
| Plage du Vengeron | 16 | 22 | 201° SSO | 08h-20h | pluie | 5.0 | 5°C |
| Plage d'Hermance | 16 | 22 | 201° SSO | 08h-20h | pluie | 5.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 17 | 211° SSO | aucun | pluie | 5.2 | 3°C |
| Lac du Bourget - Cap des Séselets | 5 | 15 | 204° SSO | aucun | pluie | 10.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 166° SSE | aucun | pluie | 4.7 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 162° SSE | aucun | pluie | 5.4 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 18 | 172° S | aucun | pluie | 1.9 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 189° S | 16h-20h | soleil-couvert | 0.5 | 9°C |
| Cruas - Nuclear Spot | 7 | 17 | 185° S | aucun | pluie | 2.5 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 19 | 184° S | aucun | pluie | 1.3 | 9°C |
| Nord du Pont de Chavanay | 7 | 19 | 184° S | aucun | pluie | 1.3 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 18 | 191° S | aucun | pluie | 4.5 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 18 | 187° S | aucun | pluie | 2.1 | 9°C |
| Saint-Romain-des-Iles | 9 | 20 | 218° SO | aucun | pluie | 5.3 | 6°C |
| Nord du Pont d'Arciat | 9 | 20 | 218° SO | aucun | pluie | 5.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 192° SSO | aucun | pluie | 3.5 | 8°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 21 | 197° SSO | 08h-20h | pluie | 1.9 | 2°C |
| Plage d'Excenevex | 16 | 24 | 211° SSO | 08h-20h | soleil-couvert | 0.6 | 4°C |
| Plage du Vengeron | 14 | 21 | 197° SSO | 08h-20h | pluie | 1.9 | 2°C |
| Plage d'Hermance | 14 | 21 | 197° SSO | 08h-20h | pluie | 1.9 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 177° S | aucun | pluie | 3.2 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 179° S | aucun | pluie | 3.3 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 11 | 7° N | aucun | pluie | 3.6 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 12° NNE | aucun | pluie | 3.2 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 14 | 24° NNE | aucun | pluie | 1.2 | 5°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 55° NE | aucun | soleil-couvert | 0.6 | 4°C |
| Cruas - Nuclear Spot | 4 | 10 | 315° NO | aucun | soleil | 0.6 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 13 | 121° ESE | aucun | pluie | 4.2 | 2°C |
| Nord du Pont de Chavanay | 3 | 13 | 121° ESE | aucun | pluie | 4.2 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 186° S | aucun | pluie | 15.7 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 145° SE | aucun | pluie | 3.6 | 2°C |
| Saint-Romain-des-Iles | 5 | 10 | 211° SSO | aucun | pluie | 2.5 | 3°C |
| Nord du Pont d'Arciat | 5 | 10 | 211° SSO | aucun | pluie | 2.5 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 206° SSO | aucun | pluie | 2.7 | 3°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 15 | 210° SSO | aucun | pluie | 2.5 | 2°C |
| Plage d'Excenevex | 11 | 18 | 226° SO | 08h-12h | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 9 | 15 | 210° SSO | aucun | pluie | 2.5 | 2°C |
| Plage d'Hermance | 9 | 15 | 210° SSO | aucun | pluie | 2.5 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 277° O | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 1 | 10 | 221° SO | aucun | pluie | 1.9 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 350° N | aucun | soleil-couvert | 0.6 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 15 | 345° NNO | aucun | pluie | 1.8 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 4° N | aucun | soleil | 0.1 | 3°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 356° N | aucun | soleil-couvert | 0.1 | 3°C |
| Cruas - Nuclear Spot | 10 | 23 | 7° N | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 9 | 332° NNO | aucun | soleil-couvert | 0.7 | 1°C |
| Nord du Pont de Chavanay | 2 | 9 | 332° NNO | aucun | soleil-couvert | 0.7 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 227° SO | aucun | soleil-couvert | 0.1 | 1°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 311° NO | aucun | soleil-couvert | 0.7 | 1°C |
| Saint-Romain-des-Iles | 5 | 10 | 293° ONO | aucun | couvert | 0.2 | 3°C |
| Nord du Pont d'Arciat | 5 | 10 | 293° ONO | aucun | couvert | 0.2 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 342° NNO | aucun | soleil-couvert | 0.1 | 2°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 212° SSO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 7 | 11 | 220° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 7 | 11 | 212° SSO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 7 | 11 | 212° SSO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 276° O | aucun | couvert | 0.0 | -3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 261° O | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 4° N | aucun | soleil-couvert | 0.0 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 352° N | aucun | soleil-couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 16° NNE | 09h-17h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 17° NNE | 10h-14h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 14 | 31 | 18° NNE | 08h-17h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 353° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 5 | 12 | 353° N | aucun | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 14 | 316° NO | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 345° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 7 | 12 | 307° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 7 | 12 | 307° NO | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 13 | 328° NNO | aucun | couvert | 0.6 | 2°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 10 | 217° SO | aucun | pluie | 0.5 | 3°C |
| Plage d'Excenevex | 4 | 9 | 346° NNO | aucun | pluie | 0.5 | 2°C |
| Plage du Vengeron | 5 | 10 | 217° SO | aucun | pluie | 0.5 | 3°C |
| Plage d'Hermance | 5 | 10 | 217° SO | aucun | pluie | 0.5 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 11 | 109° ESE | aucun | pluie | 0.7 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 358° N | aucun | pluie | 0.6 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 27 | 179° S | aucun | pluie | 1.7 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 22 | 180° S | aucun | pluie | 1.8 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 192° SSO | 12h-20h | pluie | 2.8 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 28 | 196° SSO | 11h-20h | pluie | 2.1 | 4°C |
| Cruas - Nuclear Spot | 8 | 23 | 187° S | aucun | pluie | 4.9 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 32 | 192° SSO | 11h-20h | pluie | 2.5 | 3°C |
| Nord du Pont de Chavanay | 15 | 32 | 192° SSO | 11h-20h | pluie | 2.5 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 22 | 40 | 171° S | 09h-20h | pluie | 1.1 | 3°C |
| Saint-Cyr-sur-le-Rhône | 18 | 37 | 180° S | 10h-20h | pluie | 1.9 | 3°C |
| Saint-Romain-des-Iles | 14 | 26 | 171° S | 10h-20h | pluie | 1.2 | 5°C |
| Nord du Pont d'Arciat | 14 | 26 | 171° S | 10h-20h | pluie | 1.2 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 35 | 181° S | 10h-20h | pluie | 0.5 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 200° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 8 | 11 | 229° SO | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 8 | 11 | 200° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 8 | 11 | 200° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 101° E | aucun | soleil | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 204° SSO | aucun | soleil-couvert | 0.1 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 9° N | aucun | soleil-couvert | 0.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 7° N | aucun | soleil-couvert | 0.1 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 8 | 360° N | aucun | soleil-couvert | 0.1 | 5°C |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 354° N | aucun | pluie | 0.5 | 5°C |
| Cruas - Nuclear Spot | 5 | 12 | 12° NNE | aucun | soleil-couvert | 0.2 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 9 | 219° SO | aucun | pluie | 1.1 | 4°C |
| Nord du Pont de Chavanay | 2 | 9 | 219° SO | aucun | pluie | 1.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 198° SSO | aucun | soleil-couvert | 0.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 206° SSO | aucun | soleil-couvert | 0.4 | 3°C |
| Saint-Romain-des-Iles | 6 | 13 | 178° S | aucun | couvert | 0.3 | 4°C |
| Nord du Pont d'Arciat | 6 | 13 | 178° S | aucun | couvert | 0.3 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 10 | 47° NE | aucun | pluie | 0.8 | 3°C |

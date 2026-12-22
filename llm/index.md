# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 22/12/2026 23:13 (Europe/Paris)
- Fichiers générés le : 2026-12-22T23:17:12+01:00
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

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 228° SO | aucun | pluie | 1.7 | 7°C |
| Plage d'Excenevex | 5 | 8 | 226° SO | aucun | pluie | 1.2 | 7°C |
| Plage du Vengeron | 8 | 10 | 210° SSO | aucun | pluie | 1.6 | 7°C |
| Plage d'Hermance | 9 | 12 | 215° SO | aucun | pluie | 1.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 15 | 254° OSO | aucun | couvert | 0.3 | 7°C |
| Lac du Bourget - Cap des Séselets | 13 | 16 | 225° SO | aucun | pluie | 3.2 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 210° SSO | 13h-16h | couvert | 0.3 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 16 | 211° SSO | aucun | pluie | 2.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 15 | 14° NNE | aucun | pluie | 3.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 184° S | aucun | pluie | 2.3 | 8°C |
| Cruas - Nuclear Spot | 11 | 21 | 19° NNE | aucun | couvert | 0.9 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 337° NNO | aucun | pluie | 4.7 | 8°C |
| Nord du Pont de Chavanay | 10 | 20 | 320° NO | aucun | pluie | 7.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 21 | 172° S | aucun | pluie | 6.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 22 | 208° SSO | aucun | pluie | 11.2 | 8°C |
| Saint-Romain-des-Iles | 11 | 20 | 305° NO | aucun | pluie | 3.0 | 8°C |
| Nord du Pont d'Arciat | 12 | 20 | 312° NO | 13h-17h | couvert | 0.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 20 | 185° S | aucun | pluie | 6.7 | 7°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 334° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 242° OSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 6 | 324° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 6 | 6 | 4° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 9 | 288° ONO | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 10 | 12 | 27° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 40 | 354° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 17 | 30 | 350° N | 10h-20h | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 29 | 12° NNE | 08h-20h | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 4° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 17 | 34 | 7° N | 08h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 356° N | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 9 | 15 | 357° N | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 348° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 14° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 12 | 327° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 8 | 13 | 330° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 11 | 19° NNE | aucun | soleil-couvert | 0.0 | 7°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 202° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 3 | 4 | 193° SSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 5 | 208° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 5 | 198° SSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 2 | 90° E | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 61° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 39° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 13 | 351° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 1° N | 08h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 15 | 322° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 18 | 34 | 25° NNE | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 35° NE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 10 | 41° NE | aucun | soleil | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 4° N | aucun | soleil | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 28° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 3 | 176° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 4 | 5 | 190° S | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 229° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 5 | 115° ESE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 222° SO | aucun | soleil | 0.0 | 9°C |
| Plage d'Hermance | 4 | 5 | 207° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 25° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 335° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 341° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 27 | 7° N | 08h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 19 | 5° N | 13h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 20 | 38 | 12° NNE | 08h-20h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 13 | 39° NE | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 9 | 13 | 39° NE | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 26° NNE | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 9 | 26° NNE | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 9 | 26° NNE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 6 | 9 | 26° NNE | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 354° N | aucun | couvert | 0.0 | 9°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 210° SSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 6 | 256° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 202° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 5 | 221° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 357° N | aucun | soleil | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 16° NNE | aucun | soleil | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 12 | 51° NE | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 210° SSO | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 28 | 353° N | 08h-17h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 14 | 22 | 331° NNO | 08h-12h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 11 | 23 | 24° NNE | 08h-11h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 8 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 23° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 9 | 23° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 4 | 7 | 198° SSO | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 7 | 198° SSO | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 121° ESE | aucun | couvert | 0.0 | 4°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 40° NE | 09h-18h | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 19 | 26 | 28° NNE | 08h-19h | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 15 | 22 | 37° NE | 10h-19h | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 13 | 19 | 44° NE | 09h-17h | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 14 | 21 | 341° NNO | 11h-17h | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 13 | 17 | 345° NNO | 10h-17h | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 22 | 43 | 360° N | 08h-19h | couvert | 0.2 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 21 | 39 | 356° N | 08h-19h | couvert | 0.1 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 21 | 44 | 357° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 19 | 39 | 353° N | 08h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 19 | 42 | 6° N | 08h-20h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 355° N | 08h-18h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 14 | 31 | 355° N | 08h-18h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 353° N | 08h-16h | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 352° N | 08h-18h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 10 | 19 | 337° NNO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 337° NNO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 26 | 352° N | 08h-14h | couvert | 0.0 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 22° NNE | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 10 | 22° NNE | aucun | soleil | 0.0 | 8°C |
| Plage du Vengeron | 7 | 10 | 22° NNE | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 7 | 10 | 22° NNE | aucun | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 274° O | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 282° ONO | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 14 | 324° NO | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 13 | 360° N | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 12° NNE | 08h-17h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 8° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 13 | 29 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 21° NNE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 5 | 12 | 21° NNE | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 357° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 8° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 11 | 314° NO | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 4 | 11 | 314° NO | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 335° NNO | aucun | couvert | 0.0 | 7°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 292° ONO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 5 | 292° ONO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 5 | 292° ONO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 5 | 292° ONO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 324° NO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 158° SSE | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 127° SE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 200° SSO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 16 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 329° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 9 | 22 | 19° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 47° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 2 | 7 | 47° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 8 | 180° S | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 27° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 1 | 4 | 176° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 1 | 4 | 176° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 7 | 130° SE | aucun | couvert | 0.0 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 17 | 216° SO | aucun | pluie | 2.6 | 8°C |
| Plage d'Excenevex | 14 | 20 | 216° SO | 14h-20h | pluie | 1.9 | 8°C |
| Plage du Vengeron | 10 | 17 | 216° SO | aucun | pluie | 2.6 | 8°C |
| Plage d'Hermance | 10 | 17 | 216° SO | aucun | pluie | 2.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 12 | 129° SE | aucun | pluie | 2.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 183° S | aucun | pluie | 1.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 355° N | aucun | soleil-couvert | 0.3 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 15 | 349° N | aucun | soleil-couvert | 0.2 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 11 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 187° S | aucun | pluie | 0.5 | 8°C |
| Cruas - Nuclear Spot | 5 | 14 | 20° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 183° S | aucun | couvert | 0.1 | 8°C |
| Nord du Pont de Chavanay | 4 | 10 | 183° S | aucun | couvert | 0.1 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 166° SSE | aucun | couvert | 0.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 183° S | aucun | couvert | 0.1 | 7°C |
| Saint-Romain-des-Iles | 6 | 10 | 176° S | aucun | pluie | 1.8 | 7°C |
| Nord du Pont d'Arciat | 6 | 10 | 176° S | aucun | pluie | 1.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 183° S | aucun | pluie | 0.7 | 7°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 20 | 191° S | 11h-20h | pluie | 4.9 | 5°C |
| Plage d'Excenevex | 15 | 21 | 203° SSO | 09h-20h | pluie | 3.7 | 5°C |
| Plage du Vengeron | 13 | 20 | 191° S | 11h-20h | pluie | 4.9 | 5°C |
| Plage d'Hermance | 13 | 20 | 191° S | 11h-20h | pluie | 4.9 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 15 | 255° OSO | aucun | pluie | 9.3 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 16 | 219° SO | aucun | pluie | 8.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 29 | 351° N | aucun | pluie | 14.2 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 32 | 344° NNO | aucun | pluie | 13.5 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 27 | 357° N | 12h-16h | pluie | 1.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 352° N | 12h-15h | soleil-couvert | 0.4 | 6°C |
| Cruas - Nuclear Spot | 12 | 31 | 350° N | 12h-15h | soleil | 0.4 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 28 | 329° NNO | 12h-15h | pluie | 1.4 | 6°C |
| Nord du Pont de Chavanay | 12 | 28 | 329° NNO | 12h-15h | pluie | 1.4 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 27 | 316° NO | 12h-16h | pluie | 1.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 323° NO | 11h-16h | pluie | 2.4 | 6°C |
| Saint-Romain-des-Iles | 12 | 25 | 296° ONO | 09h-20h | pluie | 1.2 | 5°C |
| Nord du Pont d'Arciat | 12 | 25 | 296° ONO | 09h-20h | pluie | 1.2 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 310° NO | 12h-15h | pluie | 1.6 | 6°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 202° SSO | 10h-14h | pluie | 3.2 | 5°C |
| Plage d'Excenevex | 14 | 22 | 219° SO | 10h-15h | pluie | 2.6 | 5°C |
| Plage du Vengeron | 12 | 19 | 202° SSO | 10h-14h | pluie | 3.2 | 5°C |
| Plage d'Hermance | 12 | 19 | 202° SSO | 10h-14h | pluie | 3.2 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 155° SSE | aucun | pluie | 9.7 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 15 | 219° SO | aucun | pluie | 18.1 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 324° NO | aucun | pluie | 22.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 19 | 323° NO | aucun | pluie | 23.7 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 357° N | aucun | pluie | 4.5 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 358° N | aucun | pluie | 7.5 | 3°C |
| Cruas - Nuclear Spot | 7 | 15 | 27° NNE | aucun | pluie | 4.4 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 136° SE | aucun | pluie | 10.8 | 3°C |
| Nord du Pont de Chavanay | 3 | 6 | 136° SE | aucun | pluie | 10.8 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 8 | 160° SSE | aucun | pluie | 11.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 159° SSE | aucun | pluie | 11.3 | 3°C |
| Saint-Romain-des-Iles | 7 | 18 | 293° ONO | aucun | pluie | 5.4 | 4°C |
| Nord du Pont d'Arciat | 7 | 18 | 293° ONO | aucun | pluie | 5.4 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 226° SO | aucun | pluie | 10.3 | 4°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 22 | 199° SSO | 16h-20h | pluie | 2.6 | 3°C |
| Plage d'Excenevex | 19 | 28 | 209° SSO | 16h-20h | pluie | 2.5 | 3°C |
| Plage du Vengeron | 15 | 22 | 199° SSO | 16h-20h | pluie | 2.6 | 3°C |
| Plage d'Hermance | 15 | 22 | 199° SSO | 16h-20h | pluie | 2.6 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 159° SSE | aucun | pluie | 11.4 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 187° S | aucun | pluie | 8.2 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 170° S | aucun | pluie | 14.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 168° SSE | aucun | pluie | 12.5 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 184° S | aucun | pluie | 1.8 | 4°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 197° SSO | 11h-15h | pluie | 1.5 | 4°C |
| Cruas - Nuclear Spot | 4 | 12 | 190° S | aucun | pluie | 2.4 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 166° SSE | 11h-14h | pluie | 3.1 | 4°C |
| Nord du Pont de Chavanay | 11 | 24 | 166° SSE | 11h-14h | pluie | 3.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 25 | 173° S | 12h-15h | pluie | 2.4 | 3°C |
| Saint-Cyr-sur-le-Rhône | 10 | 21 | 167° SSE | aucun | pluie | 6.6 | 3°C |
| Saint-Romain-des-Iles | 8 | 19 | 179° S | aucun | pluie | 9.4 | 4°C |
| Nord du Pont d'Arciat | 8 | 19 | 179° S | aucun | pluie | 9.4 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 181° S | aucun | pluie | 9.3 | 3°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 26 | 187° S | 08h-20h | pluie | 18.5 | 5°C |
| Plage d'Excenevex | 20 | 33 | 197° SSO | 08h-20h | pluie | 15.8 | 6°C |
| Plage du Vengeron | 15 | 26 | 187° S | 08h-20h | pluie | 18.5 | 5°C |
| Plage d'Hermance | 15 | 26 | 187° S | 08h-20h | pluie | 18.5 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 22 | 146° SE | aucun | pluie | 19.5 | 3°C |
| Lac du Bourget - Cap des Séselets | 4 | 21 | 204° SSO | aucun | pluie | 14.8 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 26 | 133° SE | aucun | pluie | 29.3 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 24 | 136° SE | aucun | pluie | 25.2 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 23 | 190° S | aucun | pluie | 7.2 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 29 | 198° SSO | aucun | pluie | 8.5 | 7°C |
| Cruas - Nuclear Spot | 2 | 7 | 240° OSO | aucun | pluie | 5.5 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 29 | 164° SSE | aucun | pluie | 10.3 | 7°C |
| Nord du Pont de Chavanay | 8 | 29 | 164° SSE | aucun | pluie | 10.3 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 29 | 166° SSE | aucun | pluie | 6.6 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 29 | 170° S | aucun | pluie | 9.1 | 7°C |
| Saint-Romain-des-Iles | 14 | 35 | 284° ONO | 17h-20h | couvert | 0.4 | 9°C |
| Nord du Pont d'Arciat | 14 | 35 | 284° ONO | 17h-20h | couvert | 0.4 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 27 | 199° SSO | aucun | pluie | 9.2 | 8°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 16 | 193° SSO | aucun | pluie | 11.0 | 4°C |
| Plage d'Excenevex | 12 | 21 | 193° SSO | aucun | pluie | 4.3 | 3°C |
| Plage du Vengeron | 11 | 16 | 193° SSO | aucun | pluie | 11.0 | 4°C |
| Plage d'Hermance | 11 | 16 | 193° SSO | aucun | pluie | 11.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 15 | 117° ESE | aucun | pluie | 6.4 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 180° S | aucun | pluie | 12.7 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 22 | 342° NNO | aucun | pluie | 24.2 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 27 | 336° NNO | aucun | pluie | 23.5 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 30 | 353° N | 17h-20h | pluie | 2.2 | 5°C |
| La Roche-de-Glun - Base Nautique | 18 | 34 | 346° NNO | 17h-20h | pluie | 2.5 | 5°C |
| Cruas - Nuclear Spot | 11 | 29 | 5° N | aucun | pluie | 5.6 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 30 | 337° NNO | aucun | pluie | 16.9 | 4°C |
| Nord du Pont de Chavanay | 13 | 30 | 337° NNO | aucun | pluie | 16.9 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 28 | 332° NNO | 17h-20h | pluie | 3.2 | 4°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 333° NNO | 17h-20h | pluie | 4.3 | 3°C |
| Saint-Romain-des-Iles | 14 | 25 | 327° NNO | 15h-20h | pluie | 3.1 | 5°C |
| Nord du Pont d'Arciat | 14 | 25 | 327° NNO | 15h-20h | pluie | 3.1 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 28 | 332° NNO | 17h-20h | pluie | 2.2 | 5°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 22 | 29° NNE | 08h-16h | soleil-couvert | 0.0 | 1°C |
| Plage d'Excenevex | 16 | 23 | 23° NNE | 08h-16h | soleil | 0.0 | 1°C |
| Plage du Vengeron | 14 | 22 | 29° NNE | 08h-16h | soleil-couvert | 0.0 | 1°C |
| Plage d'Hermance | 14 | 22 | 29° NNE | 08h-16h | soleil-couvert | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 18 | 18° NNE | aucun | soleil-couvert | 0.0 | -4°C |
| Lac du Bourget - Cap des Séselets | 7 | 20 | 32° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 25 | 347° NNO | aucun | couvert | 0.6 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 26 | 347° NNO | aucun | couvert | 0.6 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 40 | 1° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 17 | 36 | 357° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 18 | 40 | 0° N | 08h-20h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 31 | 345° NNO | 08h-15h | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 13 | 31 | 345° NNO | 08h-15h | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 26 | 347° NNO | 08h-14h | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 12 | 29 | 343° NNO | 08h-15h | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 9 | 20 | 5° N | aucun | soleil | 0.0 | 0°C |
| Nord du Pont d'Arciat | 9 | 20 | 5° N | aucun | soleil | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 25 | 344° NNO | 10h-13h | soleil | 0.0 | 1°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 9 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 3 | 8 | 215° SO | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 4 | 9 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 4 | 9 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 1 | 3 | 286° ONO | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 349° N | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 11 | 16° NNE | aucun | soleil | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 10 | 157° SSE | aucun | soleil | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 359° N | aucun | soleil | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 351° N | aucun | soleil | 0.0 |  |
| Cruas - Nuclear Spot | 10 | 24 | 16° NNE | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 28° NNE | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 5 | 12 | 28° NNE | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 36° NE | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 23° NNE | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 2 | 7 | 133° SE | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 2 | 7 | 133° SE | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 5 | 90° E | aucun | soleil-couvert | 0.0 |  |

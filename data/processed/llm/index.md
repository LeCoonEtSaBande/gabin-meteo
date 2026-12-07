# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 07/12/2026 18:19 (Europe/Paris)
- Fichiers générés le : 2026-12-07T18:22:38+01:00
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

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 0 | 52° NE | 09h-15h | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 14 | 19 | 22° NNE | 08h-14h | couvert | 0.0 | 3°C |
| Plage du Vengeron | 12 | 15 | 44° NE | 10h-13h | couvert | 0.0 | 3°C |
| Plage d'Hermance | 12 | 16 | 44° NE | 08h-14h | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 9 | 330° NNO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 8 | 9 | 32° NNE | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 8° N | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 10 | 343° NNO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 13° NNE | 08h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 343° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 12 | 25 | 29° NNE | 09h-17h | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 12 | 16° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 8 | 14 | 24° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 13° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 5 | 7 | 57° ENE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 6 | 9 | 40° NE | aucun | couvert | 0.3 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 343° NNO | aucun | couvert | 0.0 | 2°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 295° ONO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 3 | 5 | 145° SE | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 4 | 4 | 286° ONO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 5 | 146° SE | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 335° NNO | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 24° NNE | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 353° N | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 13 | 317° NO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 24 | 6° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 357° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 16 | 32 | 15° NNE | 10h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 9° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 8 | 14 | 27° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 354° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 28° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 4 | 345° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 3 | 5° N | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 344° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 230° SO | aucun | couvert | 0.5 | 4°C |
| Plage d'Excenevex | 4 | 6 | 240° OSO | aucun | couvert | 0.7 | 4°C |
| Plage du Vengeron | 5 | 7 | 197° SSO | aucun | couvert | 0.9 | 4°C |
| Plage d'Hermance | 7 | 12 | 220° SO | aucun | couvert | 0.6 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 328° NNO | aucun | couvert | 0.9 | 3°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 7° N | aucun | couvert | 0.5 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 29° NNE | 08h-19h | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 339° NNO | aucun | soleil-couvert | 0.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 30 | 16° NNE | 08h-20h | couvert | 0.2 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 14 | 344° NNO | aucun | couvert | 0.2 | 6°C |
| Cruas - Nuclear Spot | 19 | 39 | 18° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 11 | 34° NE | aucun | pluie | 1.7 | 5°C |
| Nord du Pont de Chavanay | 7 | 12 | 43° NE | aucun | pluie | 1.7 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 37° NE | aucun | pluie | 2.1 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 25° NNE | aucun | pluie | 2.1 | 3°C |
| Saint-Romain-des-Iles | 5 | 8 | 188° S | aucun | pluie | 1.9 | 2°C |
| Nord du Pont d'Arciat | 5 | 8 | 193° SSO | aucun | pluie | 2.2 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 145° SE | aucun | pluie | 3.2 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 206° SSO | 13h-20h | pluie | 2.0 | 8°C |
| Plage d'Excenevex | 15 | 20 | 210° SSO | aucun | pluie | 2.1 | 9°C |
| Plage du Vengeron | 15 | 21 | 201° SSO | aucun | pluie | 2.1 | 9°C |
| Plage d'Hermance | 11 | 17 | 192° SSO | aucun | pluie | 2.1 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 93° E | aucun | pluie | 4.9 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 120° ESE | aucun | pluie | 6.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 18 | 23° NNE | aucun | pluie | 2.3 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 348° NNO | aucun | pluie | 1.9 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 18 | 350° N | 08h-11h | couvert | 0.3 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 14 | 340° NNO | aucun | couvert | 0.9 | 6°C |
| Cruas - Nuclear Spot | 11 | 21 | 356° N | 08h-11h | couvert | 0.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 4 | 156° SSE | aucun | pluie | 1.3 | 5°C |
| Nord du Pont de Chavanay | 4 | 4 | 156° SSE | aucun | pluie | 1.3 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 6 | 202° SSO | aucun | pluie | 2.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 6 | 202° SSO | aucun | pluie | 2.4 | 4°C |
| Saint-Romain-des-Iles | 11 | 17 | 179° S | aucun | pluie | 3.7 | 5°C |
| Nord du Pont d'Arciat | 11 | 17 | 179° S | aucun | pluie | 3.7 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 77° ENE | aucun | pluie | 3.8 | 3°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 213° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 5 | 6 | 85° E | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 5 | 7 | 7° N | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 4 | 6 | 61° ENE | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 12 | 305° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 328° NNO | aucun | couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 33 | 5° N | 08h-20h | couvert | 0.3 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 29 | 1° N | 08h-20h | pluie | 0.6 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 26 | 1° N | 11h-20h | soleil-couvert | 0.6 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 22 | 360° N | 15h-20h | soleil-couvert | 0.7 | 8°C |
| Cruas - Nuclear Spot | 14 | 29 | 7° N | 12h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 19 | 4° N | 15h-18h | pluie | 0.7 | 8°C |
| Nord du Pont de Chavanay | 11 | 19 | 4° N | 15h-18h | pluie | 0.7 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 9° N | aucun | pluie | 3.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 8 | 15 | 9° N | aucun | pluie | 3.7 | 6°C |
| Saint-Romain-des-Iles | 12 | 22 | 318° NO | 08h-14h | couvert | 0.7 | 7°C |
| Nord du Pont d'Arciat | 12 | 22 | 318° NO | 08h-14h | couvert | 0.7 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 17 | 11° N | aucun | pluie | 3.4 | 6°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 223° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 243° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 6 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 304° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 353° N | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 27° NNE | 08h-13h | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 347° NNO | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 360° N | 11h-17h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 360° N | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 12 | 27 | 15° NNE | 08h-15h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 17° NNE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 6 | 13 | 17° NNE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 318° NO | aucun | couvert | 0.3 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 15° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 4 | 311° NO | aucun | pluie | 1.8 | 6°C |
| Nord du Pont d'Arciat | 2 | 4 | 311° NO | aucun | pluie | 1.8 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 12 | 340° NNO | aucun | couvert | 0.3 | 6°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 347° NNO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 5 | 347° NNO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 347° NNO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 5 | 347° NNO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 113° ESE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 70° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 3 | 108° ESE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 185° S | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 10° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 358° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 10 | 22 | 19° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 48° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 4 | 10 | 48° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 63° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 42° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 3 | 7 | 201° SSO | aucun | soleil-couvert | 0.1 | 4°C |
| Nord du Pont d'Arciat | 3 | 7 | 201° SSO | aucun | soleil-couvert | 0.1 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 8 | 4° N | aucun | soleil-couvert | 0.0 | 3°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 16 | 203° SSO | aucun | pluie | 3.0 | 7°C |
| Plage d'Excenevex | 10 | 17 | 206° SSO | aucun | pluie | 3.0 | 6°C |
| Plage du Vengeron | 8 | 16 | 203° SSO | aucun | pluie | 3.0 | 7°C |
| Plage d'Hermance | 8 | 16 | 203° SSO | aucun | pluie | 3.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 135° SE | aucun | pluie | 1.2 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 117° ESE | aucun | pluie | 2.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 352° N | aucun | pluie | 1.2 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 29 | 349° N | aucun | soleil-couvert | 0.9 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 25 | 7° N | aucun | soleil-couvert | 0.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 22° NNE | aucun | soleil-couvert | 0.6 | 6°C |
| Cruas - Nuclear Spot | 9 | 20 | 359° N | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 346° NNO | aucun | pluie | 1.2 | 6°C |
| Nord du Pont de Chavanay | 5 | 12 | 346° NNO | aucun | pluie | 1.2 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 18 | 322° NO | aucun | soleil-couvert | 0.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 328° NNO | aucun | pluie | 3.0 | 6°C |
| Saint-Romain-des-Iles | 12 | 21 | 308° NO | 10h-15h | couvert | 0.4 | 6°C |
| Nord du Pont d'Arciat | 12 | 21 | 308° NO | 10h-15h | couvert | 0.4 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 314° NO | aucun | pluie | 1.2 | 7°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 5 | 8 | 29° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 293° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 8 | 12° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 20 | 11° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 20 | 360° N | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 360° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 15 | 33 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 20 | 351° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 20 | 351° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 15 | 340° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 342° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 9 | 342° NNO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 9 | 342° NNO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 335° NNO | aucun | couvert | 0.0 | 5°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 238° OSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 5 | 199° SSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 8 | 238° OSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 8 | 238° OSO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 129° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 3° N | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 165° SSE | aucun | couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 173° S | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 15 | 360° N | aucun | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 200° SSO | aucun | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 6 | 20 | 23° NNE | aucun | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 7 | 102° ESE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 1 | 7 | 102° ESE | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 144° SE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 123° ESE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 3 | 7 | 158° SSE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 3 | 7 | 158° SSE | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 162° SSE | aucun | couvert | 0.0 | 2°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 233° SO | aucun | pluie | 3.0 | 7°C |
| Plage d'Excenevex | 7 | 13 | 223° SO | aucun | pluie | 2.4 | 7°C |
| Plage du Vengeron | 8 | 11 | 233° SO | aucun | pluie | 3.0 | 7°C |
| Plage d'Hermance | 8 | 11 | 233° SO | aucun | pluie | 3.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 118° ESE | aucun | pluie | 2.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 3 | 11° N | aucun | pluie | 1.9 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 356° N | aucun | couvert | 0.1 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 349° N | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 18 | 357° N | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 17 | 352° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 9 | 21 | 6° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 354° N | aucun | couvert | 0.6 | 6°C |
| Nord du Pont de Chavanay | 5 | 12 | 354° N | aucun | couvert | 0.6 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 347° NNO | aucun | pluie | 1.2 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 346° NNO | aucun | couvert | 0.6 | 6°C |
| Saint-Romain-des-Iles | 4 | 6 | 207° SSO | aucun | pluie | 3.6 | 6°C |
| Nord du Pont d'Arciat | 4 | 6 | 207° SSO | aucun | pluie | 3.6 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 331° NNO | aucun | pluie | 1.8 | 4°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 211° SSO | aucun | couvert | 0.2 | 7°C |
| Plage d'Excenevex | 9 | 12 | 219° SO | aucun | couvert | 0.7 | 7°C |
| Plage du Vengeron | 8 | 12 | 211° SSO | aucun | couvert | 0.2 | 7°C |
| Plage d'Hermance | 8 | 12 | 211° SSO | aucun | couvert | 0.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 127° SE | aucun | couvert | 0.1 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 193° SSO | aucun | couvert | 0.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 18 | 352° N | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 20 | 346° NNO | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 7° N | 08h-13h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 14° NNE | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 11 | 25 | 10° N | 08h-13h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 47° NE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 2 | 7 | 47° NE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 4 | 222° SO | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 321° NO | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 7 | 175° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 3 | 7 | 175° S | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 123° ESE | aucun | couvert | 0.0 | 6°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 220° SO | 12h-20h | pluie | 4.5 | 8°C |
| Plage d'Excenevex | 14 | 21 | 213° SSO | 08h-20h | pluie | 3.9 | 9°C |
| Plage du Vengeron | 12 | 17 | 220° SO | 12h-20h | pluie | 4.5 | 8°C |
| Plage d'Hermance | 12 | 17 | 220° SO | 12h-20h | pluie | 4.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 129° SE | aucun | pluie | 4.2 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 160° SSE | aucun | pluie | 5.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 13 | 29° NNE | aucun | pluie | 4.2 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 12 | 349° N | aucun | pluie | 3.5 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 25° NNE | aucun | pluie | 0.5 | 10°C |
| La Roche-de-Glun - Base Nautique | 2 | 7 | 60° ENE | aucun | soleil-couvert | 0.2 | 10°C |
| Cruas - Nuclear Spot | 6 | 13 | 11° N | aucun | soleil-couvert | 0.2 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 197° SSO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 3 | 8 | 197° SSO | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 171° S | aucun | couvert | 0.7 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 190° S | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 8 | 13 | 193° SSO | aucun | pluie | 1.7 | 9°C |
| Nord du Pont d'Arciat | 8 | 13 | 193° SSO | aucun | pluie | 1.7 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 158° SSE | aucun | pluie | 1.7 | 7°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 20 | 209° SSO | aucun | pluie | 2.4 | 7°C |
| Plage d'Excenevex | 15 | 27 | 216° SO | 08h-20h | pluie | 2.0 | 7°C |
| Plage du Vengeron | 10 | 20 | 209° SSO | aucun | pluie | 2.4 | 7°C |
| Plage d'Hermance | 10 | 20 | 209° SSO | aucun | pluie | 2.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 18 | 203° SSO | aucun | pluie | 7.9 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 218° SO | aucun | pluie | 5.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 24 | 1° N | aucun | pluie | 8.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 24 | 357° N | aucun | pluie | 5.9 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 21 | 15° NNE | aucun | pluie | 7.9 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 9° N | aucun | pluie | 4.3 | 8°C |
| Cruas - Nuclear Spot | 8 | 22 | 356° N | aucun | pluie | 4.8 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 356° N | aucun | pluie | 5.5 | 8°C |
| Nord du Pont de Chavanay | 8 | 16 | 356° N | aucun | pluie | 5.5 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 325° NO | aucun | pluie | 3.1 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 21 | 330° NNO | aucun | pluie | 4.3 | 8°C |
| Saint-Romain-des-Iles | 11 | 22 | 312° NO | aucun | pluie | 2.2 | 7°C |
| Nord du Pont d'Arciat | 11 | 22 | 312° NO | aucun | pluie | 2.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 20 | 315° NO | aucun | pluie | 2.2 | 7°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 11 | 169° S | aucun | pluie | 2.3 | 4°C |
| Plage d'Excenevex | 3 | 10 | 190° S | aucun | couvert | 0.8 | 4°C |
| Plage du Vengeron | 5 | 11 | 169° S | aucun | pluie | 2.3 | 4°C |
| Plage d'Hermance | 5 | 11 | 169° S | aucun | pluie | 2.3 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 336° NNO | aucun | pluie | 1.3 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 351° N | aucun | soleil-couvert | 0.6 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 27 | 353° N | aucun | pluie | 4.1 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 27 | 353° N | aucun | pluie | 3.4 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 359° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 15 | 32 | 354° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 16 | 37 | 1° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 340° NNO | 08h-19h | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 12 | 27 | 340° NNO | 08h-19h | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 332° NNO | 09h-17h | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 335° NNO | 08h-18h | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 13 | 23 | 318° NO | 08h-18h | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 13 | 23 | 318° NO | 08h-18h | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 337° NNO | 08h-17h | couvert | 0.0 | 4°C |

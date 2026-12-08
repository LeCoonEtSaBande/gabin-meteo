# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 08/12/2026 06:43 (Europe/Paris)
- Fichiers générés le : 2026-12-08T06:48:17+01:00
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

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 322° NO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 3 | 5 | 210° SSO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 2 | 6 | 72° ENE | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 5 | 118° ESE | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 354° N | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 9 | 13 | 16° NNE | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 19 | 351° N | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 319° NO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 24 | 6° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 350° N | aucun | soleil | 0.0 | 5°C |
| Cruas - Nuclear Spot | 16 | 32 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 19° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 11 | 19 | 27° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 341° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 27° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 3 | 285° ONO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 5 | 40° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 358° N | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 224° SO | aucun | couvert | 0.2 | 3°C |
| Plage d'Excenevex | 5 | 8 | 225° SO | aucun | couvert | 0.2 | 3°C |
| Plage du Vengeron | 3 | 4 | 223° SO | aucun | couvert | 0.3 | 3°C |
| Plage d'Hermance | 6 | 8 | 216° SO | aucun | couvert | 0.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 352° N | aucun | couvert | 0.5 | 3°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 350° N | aucun | couvert | 0.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 27 | 356° N | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 22 | 314° NO | 08h-16h | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 25 | 6° N | 08h-16h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 339° NNO | aucun | couvert | 0.1 | 5°C |
| Cruas - Nuclear Spot | 19 | 38 | 16° NNE | 08h-18h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 13 | 21° NNE | aucun | couvert | 0.3 | 4°C |
| Nord du Pont de Chavanay | 7 | 12 | 42° NE | aucun | couvert | 0.3 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 132° SE | aucun | pluie | 1.5 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 18° NNE | aucun | pluie | 1.5 | 3°C |
| Saint-Romain-des-Iles | 3 | 5 | 211° SSO | aucun | couvert | 0.6 | 2°C |
| Nord du Pont d'Arciat | 6 | 8 | 194° SSO | aucun | pluie | 1.1 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 41° NE | aucun | pluie | 2.4 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 209° SSO | 08h-20h | pluie | 5.1 | 8°C |
| Plage d'Excenevex | 15 | 22 | 210° SSO | 12h-20h | pluie | 3.7 | 9°C |
| Plage du Vengeron | 14 | 18 | 205° SSO | 15h-19h | pluie | 1.6 | 9°C |
| Plage d'Hermance | 14 | 20 | 178° S | 16h-20h | pluie | 4.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 83° E | aucun | pluie | 6.8 | 8°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 153° SSE | aucun | pluie | 6.2 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 34° NE | aucun | pluie | 2.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 349° N | aucun | pluie | 1.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 19 | 349° N | 08h-11h | couvert | 0.5 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 13 | 345° NNO | aucun | couvert | 0.7 | 7°C |
| Cruas - Nuclear Spot | 12 | 25 | 5° N | 08h-16h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 6 | 159° SSE | aucun | pluie | 1.6 | 6°C |
| Nord du Pont de Chavanay | 4 | 6 | 159° SSE | aucun | pluie | 1.6 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 5 | 198° SSO | aucun | pluie | 2.8 | 5°C |
| Saint-Cyr-sur-le-Rhône | 4 | 5 | 198° SSO | aucun | pluie | 2.8 | 5°C |
| Saint-Romain-des-Iles | 10 | 16 | 177° S | aucun | pluie | 5.7 | 6°C |
| Nord du Pont d'Arciat | 10 | 16 | 177° S | aucun | pluie | 5.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 38° NE | aucun | pluie | 3.5 | 3°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 193° SSO | aucun | couvert | 0.2 | 9°C |
| Plage d'Excenevex | 8 | 11 | 225° SO | aucun | couvert | 0.5 | 9°C |
| Plage du Vengeron | 7 | 9 | 177° S | aucun | pluie | 0.5 | 9°C |
| Plage d'Hermance | 8 | 11 | 183° S | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 36° NE | aucun | couvert | 0.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 22° NNE | aucun | couvert | 0.1 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 26 | 9° N | 08h-20h | couvert | 0.5 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 359° N | 13h-16h | soleil-couvert | 0.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 24 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 22 | 9° N | 10h-18h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 14 | 27 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 13° NNE | aucun | soleil-couvert | 0.1 | 7°C |
| Nord du Pont de Chavanay | 8 | 14 | 13° NNE | aucun | soleil-couvert | 0.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 34° NE | aucun | couvert | 0.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 34° NE | aucun | couvert | 0.6 | 6°C |
| Saint-Romain-des-Iles | 10 | 17 | 309° NO | aucun | pluie | 1.4 | 8°C |
| Nord du Pont d'Arciat | 10 | 17 | 309° NO | aucun | pluie | 1.4 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 3 | 99° E | aucun | pluie | 1.1 | 5°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 44° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 10 | 12 | 35° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 7 | 9 | 60° ENE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 7 | 10 | 43° NE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 285° ONO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 351° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 17° NNE | 08h-14h | couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 355° N | 11h-16h | soleil-couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 360° N | 08h-18h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 354° N | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 13 | 30 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 7° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 8 | 19 | 7° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 337° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 348° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 5 | 10 | 3° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 5 | 10 | 3° N | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 360° N | aucun | soleil | 0.0 | 5°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 15 | 226° SO | aucun | pluie | 10.8 | 10°C |
| Plage d'Excenevex | 9 | 15 | 226° SO | aucun | pluie | 10.8 | 10°C |
| Plage du Vengeron | 9 | 15 | 226° SO | aucun | pluie | 10.8 | 10°C |
| Plage d'Hermance | 9 | 15 | 226° SO | aucun | pluie | 10.8 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 12 | 144° SE | aucun | pluie | 12.6 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 10 | 119° ESE | aucun | pluie | 12.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 11 | 325° NO | aucun | pluie | 4.7 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 360° N | aucun | pluie | 2.8 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 23 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 326° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 8 | 24 | 6° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 98° E | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 6 | 98° E | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 195° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 193° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 6 | 10 | 176° S | aucun | couvert | 0.3 | 6°C |
| Nord du Pont d'Arciat | 6 | 10 | 176° S | aucun | couvert | 0.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 126° SE | aucun | couvert | 0.3 | 6°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 4 | 218° SO | aucun | pluie | 9.4 | 10°C |
| Plage d'Excenevex | 4 | 4 | 218° SO | aucun | pluie | 9.4 | 10°C |
| Plage du Vengeron | 4 | 4 | 218° SO | aucun | pluie | 9.4 | 10°C |
| Plage d'Hermance | 4 | 4 | 218° SO | aucun | pluie | 9.4 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 160° SSE | aucun | pluie | 6.5 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 79° E | aucun | pluie | 7.3 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 14 | 336° NNO | aucun | pluie | 5.8 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 5° N | aucun | pluie | 4.5 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 26 | 13° NNE | 12h-20h | soleil-couvert | 0.6 | 6°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 9° N | 12h-16h | couvert | 0.9 | 6°C |
| Cruas - Nuclear Spot | 11 | 25 | 2° N | 17h-20h | soleil | 0.3 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 20 | 346° NNO | aucun | pluie | 6.6 | 5°C |
| Nord du Pont de Chavanay | 7 | 20 | 346° NNO | aucun | pluie | 6.6 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 22 | 332° NNO | aucun | pluie | 3.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 23 | 335° NNO | aucun | pluie | 4.2 | 5°C |
| Saint-Romain-des-Iles | 9 | 17 | 324° NO | aucun | pluie | 2.4 | 7°C |
| Nord du Pont d'Arciat | 9 | 17 | 324° NO | aucun | pluie | 2.4 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 324° NO | aucun | pluie | 4.8 | 7°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 37° NE | 12h-17h | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 11 | 15 | 24° NNE | 12h-15h | soleil | 0.0 | 6°C |
| Plage du Vengeron | 11 | 15 | 37° NE | 12h-17h | soleil | 0.0 | 6°C |
| Plage d'Hermance | 11 | 15 | 37° NE | 12h-17h | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 330° NNO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 360° N | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 21 | 1° N | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 21 | 348° NNO | aucun | soleil-couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 12° NNE | 08h-18h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 2° N | 08h-16h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 16 | 36 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 25 | 349° N | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 10 | 25 | 349° N | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 346° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 24 | 346° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 8 | 15 | 355° N | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 15 | 355° N | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 335° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 168° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 7 | 32° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 5 | 168° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 2 | 5 | 168° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 213° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 11° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 15 | 168° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 169° S | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 20 | 190° S | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 22 | 192° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 7 | 19 | 189° S | aucun | couvert | 0.8 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 183° S | 14h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 12 | 27 | 183° S | 14h-20h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 28 | 184° S | 13h-20h | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 13 | 29 | 177° S | 13h-20h | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 5 | 12 | 188° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 12 | 188° S | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 20 | 177° S | aucun | soleil-couvert | 0.0 | 10°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 35° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 46° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 7 | 35° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 4 | 7 | 35° NE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 6 | 90° E | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 8 | 5° N | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 15 | 171° S | aucun | pluie | 2.7 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 14 | 171° S | aucun | pluie | 3.8 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 8 | 12° NNE | aucun | pluie | 2.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 5 | 15 | 213° SSO | aucun | pluie | 5.5 | 8°C |
| Cruas - Nuclear Spot | 3 | 7 | 2° N | aucun | pluie | 5.5 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 24 | 186° S | aucun | pluie | 6.0 | 10°C |
| Nord du Pont de Chavanay | 7 | 24 | 186° S | aucun | pluie | 6.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 24 | 173° S | aucun | pluie | 6.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 7 | 25 | 178° S | aucun | pluie | 4.4 | 9°C |
| Saint-Romain-des-Iles | 5 | 12 | 179° S | aucun | couvert | 0.7 | 9°C |
| Nord du Pont d'Arciat | 5 | 12 | 179° S | aucun | couvert | 0.7 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 12 | 132° SE | aucun | pluie | 4.0 | 8°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 252° OSO | aucun | couvert | 0.6 | 7°C |
| Plage d'Excenevex | 5 | 7 | 241° OSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 10 | 252° OSO | aucun | couvert | 0.6 | 7°C |
| Plage d'Hermance | 7 | 10 | 252° OSO | aucun | couvert | 0.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 121° ESE | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 4 | 197° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 185° S | aucun | couvert | 0.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 189° S | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 178° S | aucun | couvert | 0.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 17 | 186° S | aucun | soleil-couvert | 0.3 | 9°C |
| Cruas - Nuclear Spot | 5 | 11 | 193° SSO | aucun | pluie | 1.4 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 176° S | aucun | soleil-couvert | 0.9 | 8°C |
| Nord du Pont de Chavanay | 7 | 16 | 176° S | aucun | soleil-couvert | 0.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 176° S | aucun | couvert | 0.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 175° S | aucun | soleil-couvert | 0.9 | 8°C |
| Saint-Romain-des-Iles | 6 | 12 | 183° S | aucun | couvert | 0.4 | 8°C |
| Nord du Pont d'Arciat | 6 | 12 | 183° S | aucun | couvert | 0.4 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 172° S | aucun | soleil-couvert | 0.2 | 8°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 213° SSO | aucun | pluie | 2.1 | 7°C |
| Plage d'Excenevex | 11 | 14 | 221° SO | 11h-14h | pluie | 1.3 | 8°C |
| Plage du Vengeron | 10 | 14 | 213° SSO | aucun | pluie | 2.1 | 7°C |
| Plage d'Hermance | 10 | 14 | 213° SSO | aucun | pluie | 2.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 135° SE | aucun | pluie | 4.3 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 10 | 189° S | aucun | pluie | 5.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 182° S | aucun | pluie | 4.3 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 178° S | aucun | pluie | 3.6 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 19 | 178° S | aucun | pluie | 3.2 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 190° S | 08h-13h | pluie | 3.0 | 8°C |
| Cruas - Nuclear Spot | 5 | 12 | 194° SSO | aucun | pluie | 3.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 26 | 179° S | 08h-11h | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 11 | 26 | 179° S | 08h-11h | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 27 | 168° SSE | 08h-11h | pluie | 2.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 11 | 27 | 176° S | aucun | pluie | 4.5 | 8°C |
| Saint-Romain-des-Iles | 7 | 19 | 173° S | aucun | pluie | 6.2 | 8°C |
| Nord du Pont d'Arciat | 7 | 19 | 173° S | aucun | pluie | 6.2 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 29 | 191° S | aucun | pluie | 10.3 | 8°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 11 | 229° SO | aucun | pluie | 1.8 | 6°C |
| Plage d'Excenevex | 6 | 9 | 223° SO | aucun | pluie | 3.0 | 6°C |
| Plage du Vengeron | 7 | 11 | 229° SO | aucun | pluie | 1.8 | 6°C |
| Plage d'Hermance | 7 | 11 | 229° SO | aucun | pluie | 1.8 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 131° SE | aucun | pluie | 1.8 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 171° S | aucun | pluie | 1.2 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 15 | 14° NNE | aucun | couvert | 0.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 15 | 357° N | aucun | couvert | 0.6 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 10° N | 09h-15h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 8° N | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 11 | 26 | 18° NNE | 10h-15h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 358° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 7 | 16 | 358° N | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 18 | 331° NNO | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 18 | 333° NNO | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 7 | 17 | 317° NO | aucun | couvert | 0.1 | 6°C |
| Nord du Pont d'Arciat | 7 | 17 | 317° NO | aucun | couvert | 0.1 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 320° NO | aucun | couvert | 0.0 | 6°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 207° SSO | 08h-20h | pluie | 2.8 | 9°C |
| Plage d'Excenevex | 16 | 22 | 229° SO | 08h-20h | pluie | 1.3 | 9°C |
| Plage du Vengeron | 13 | 19 | 207° SSO | 08h-20h | pluie | 2.8 | 9°C |
| Plage d'Hermance | 13 | 19 | 207° SSO | 08h-20h | pluie | 2.8 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 14 | 123° ESE | aucun | pluie | 7.5 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 15 | 206° SSO | aucun | pluie | 3.5 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 327° NNO | aucun | pluie | 6.5 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 328° NNO | aucun | pluie | 4.5 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 8 | 175° S | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 58° ENE | aucun | couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 3 | 17 | 341° NNO | aucun | pluie | 1.8 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 175° S | aucun | pluie | 3.6 | 8°C |
| Nord du Pont de Chavanay | 4 | 10 | 175° S | aucun | pluie | 3.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 175° S | aucun | pluie | 1.8 | 9°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 177° S | aucun | pluie | 4.8 | 7°C |
| Saint-Romain-des-Iles | 9 | 16 | 275° O | aucun | pluie | 1.9 | 9°C |
| Nord du Pont d'Arciat | 9 | 16 | 275° O | aucun | pluie | 1.9 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 15 | 288° ONO | aucun | pluie | 1.8 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 203° SSO | aucun | couvert | 0.6 |  |
| Plage d'Excenevex | 8 | 11 | 192° SSO | aucun | couvert | 0.6 |  |
| Plage du Vengeron | 7 | 12 | 203° SSO | aucun | couvert | 0.6 |  |
| Plage d'Hermance | 7 | 12 | 203° SSO | aucun | couvert | 0.6 |  |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 107° ESE | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 25° NNE | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 360° N | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 20 | 350° N | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 351° N | 10h-13h | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 350° N | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 10 | 24 | 8° N | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 3° N | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 4 | 10 | 3° N | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 8 | 104° ESE | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 352° N | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 4 | 12 | 292° ONO | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont d'Arciat | 4 | 12 | 292° ONO | aucun | soleil-couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 10 | 94° E | aucun | soleil-couvert | 0.0 |  |

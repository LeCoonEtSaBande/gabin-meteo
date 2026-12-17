# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 17/12/2026 12:48 (Europe/Paris)
- Fichiers générés le : 2026-12-17T12:51:16+01:00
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

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 106° ESE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 6 | 8 | 108° ESE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 321° NO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 6 | 33° NNE | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 192° SSO | aucun | couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 137° SE | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 42 | 181° S | 08h-20h | couvert | 0.1 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 183° S | 12h-15h | couvert | 0.0 | 13°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 212° SSO | 09h-16h | couvert | 0.0 | 13°C |
| La Roche-de-Glun - Base Nautique | 12 | 30 | 181° S | 14h-17h | couvert | 0.0 | 14°C |
| Cruas - Nuclear Spot | 8 | 15 | 201° SSO | aucun | pluie | 1.3 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 184° S | 08h-20h | couvert | 0.3 | 14°C |
| Nord du Pont de Chavanay | 17 | 29 | 191° S | 08h-20h | soleil-couvert | 0.2 | 14°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 31 | 174° S | aucun | soleil-couvert | 0.0 | 14°C |
| Saint-Cyr-sur-le-Rhône | 15 | 33 | 193° SSO | 11h-19h | couvert | 0.0 | 14°C |
| Saint-Romain-des-Iles | 13 | 21 | 188° S | aucun | soleil-couvert | 0.0 | 13°C |
| Nord du Pont d'Arciat | 13 | 19 | 190° S | aucun | soleil-couvert | 0.0 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 18 | 179° S | aucun | soleil-couvert | 0.0 | 12°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 190° S | aucun | couvert | 0.3 | 7°C |
| Plage d'Excenevex | 7 | 10 | 196° SSO | aucun | couvert | 0.2 | 7°C |
| Plage du Vengeron | 11 | 15 | 221° SO | aucun | couvert | 0.5 | 6°C |
| Plage d'Hermance | 8 | 9 | 208° SSO | aucun | couvert | 0.3 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 11 | 357° N | aucun | couvert | 0.4 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 43° NE | aucun | couvert | 0.4 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 24 | 50 | 175° S | 08h-20h | couvert | 0.7 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 217° SO | aucun | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 21 | 202° SSO | 12h-15h | orage | 9.4 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 24 | 177° S | aucun | pluie | 8.4 | 12°C |
| Cruas - Nuclear Spot | 10 | 19 | 199° SSO | aucun | orage | 15.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 21 | 185° S | 08h-12h | pluie | 0.8 | 12°C |
| Nord du Pont de Chavanay | 11 | 22 | 191° S | 08h-11h | couvert | 0.3 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 33 | 169° S | 10h-13h | pluie | 1.1 | 12°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 194° SSO | 10h-14h | couvert | 0.9 | 12°C |
| Saint-Romain-des-Iles | 13 | 22 | 186° S | 11h-15h | pluie | 1.3 | 12°C |
| Nord du Pont d'Arciat | 14 | 20 | 183° S | 11h-15h | pluie | 1.6 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 28 | 179° S | 12h-15h | couvert | 0.4 | 11°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 230° SO | 08h-12h | pluie | 2.2 | 9°C |
| Plage d'Excenevex | 14 | 18 | 246° OSO | 08h-12h | pluie | 2.1 | 8°C |
| Plage du Vengeron | 10 | 14 | 220° SO | aucun | orage | 8.9 | 9°C |
| Plage d'Hermance | 13 | 19 | 228° SO | aucun | orage | 9.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 14 | 142° SE | aucun | pluie | 4.3 | 11°C |
| Lac du Bourget - Cap des Séselets | 13 | 17 | 213° SSO | 10h-14h | orage | 7.1 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 24 | 48 | 166° SSE | 08h-20h | pluie | 6.8 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 20 | 153° SSE | aucun | pluie | 2.5 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 233° SO | 08h-18h | orage | 16.5 | 10°C |
| La Roche-de-Glun - Base Nautique | 16 | 28 | 205° SSO | 10h-18h | orage | 13.1 | 10°C |
| Cruas - Nuclear Spot | 10 | 18 | 205° SSO | aucun | orage | 11.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 32 | 184° S | 08h-17h | pluie | 5.2 | 11°C |
| Nord du Pont de Chavanay | 18 | 32 | 184° S | 08h-17h | pluie | 5.2 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 42 | 173° S | 08h-17h | pluie | 5.1 | 10°C |
| Saint-Cyr-sur-le-Rhône | 19 | 36 | 191° S | 08h-17h | pluie | 5.3 | 10°C |
| Saint-Romain-des-Iles | 18 | 27 | 182° S | 08h-15h | pluie | 2.7 | 10°C |
| Nord du Pont d'Arciat | 22 | 33 | 181° S | 08h-15h | pluie | 2.6 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 22 | 37 | 189° S | 08h-18h | pluie | 6.8 | 10°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 221° SO | 11h-20h | pluie | 4.8 | 10°C |
| Plage d'Excenevex | 13 | 17 | 207° SSO | 13h-17h | soleil-couvert | 0.3 | 10°C |
| Plage du Vengeron | 15 | 19 | 202° SSO | 13h-18h | couvert | 0.3 | 11°C |
| Plage d'Hermance | 13 | 21 | 241° OSO | aucun | orage | 4.8 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 13 | 124° SE | aucun | pluie | 2.8 | 10°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 158° SSE | 10h-13h | couvert | 0.1 | 12°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 31 | 175° S | 08h-17h | pluie | 1.1 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 145° SE | aucun | pluie | 1.3 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 201° SSO | 08h-16h | soleil-couvert | 0.4 | 10°C |
| La Roche-de-Glun - Base Nautique | 16 | 26 | 194° SSO | 08h-18h | soleil-couvert | 0.5 | 10°C |
| Cruas - Nuclear Spot | 10 | 18 | 185° S | aucun | couvert | 0.4 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 24 | 180° S | 08h-17h | couvert | 0.5 | 9°C |
| Nord du Pont de Chavanay | 14 | 24 | 180° S | 08h-17h | couvert | 0.5 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 30 | 191° S | 08h-17h | pluie | 0.5 | 9°C |
| Saint-Cyr-sur-le-Rhône | 15 | 30 | 191° S | 08h-17h | pluie | 0.5 | 9°C |
| Saint-Romain-des-Iles | 18 | 29 | 178° S | 08h-16h | pluie | 2.2 | 9°C |
| Nord du Pont d'Arciat | 18 | 29 | 178° S | 08h-16h | pluie | 2.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 19 | 32 | 187° S | 08h-18h | pluie | 2.1 | 9°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 15 | 210° SSO | 12h-16h | couvert | 0.3 | 8°C |
| Plage d'Excenevex | 10 | 14 | 216° SO | aucun | couvert | 0.4 | 8°C |
| Plage du Vengeron | 10 | 12 | 213° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 8 | 12 | 206° SSO | aucun | couvert | 0.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 59° ENE | aucun | pluie | 3.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 117° ESE | aucun | pluie | 2.9 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 26 | 2° N | 08h-16h | pluie | 4.8 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 9° N | 10h-15h | pluie | 1.6 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 19 | 352° N | 10h-14h | soleil-couvert | 0.2 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 2° N | aucun | soleil-couvert | 0.4 | 9°C |
| Cruas - Nuclear Spot | 11 | 22 | 359° N | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 18 | 336° NNO | aucun | pluie | 1.4 | 8°C |
| Nord du Pont de Chavanay | 6 | 18 | 336° NNO | aucun | pluie | 1.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 20 | 316° NO | aucun | pluie | 1.7 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 19 | 320° NO | aucun | pluie | 1.7 | 8°C |
| Saint-Romain-des-Iles | 9 | 19 | 297° ONO | aucun | pluie | 1.3 | 7°C |
| Nord du Pont d'Arciat | 9 | 19 | 297° ONO | aucun | pluie | 1.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 19 | 297° ONO | aucun | pluie | 1.7 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 228° SO | aucun | pluie | 7.8 | 6°C |
| Plage d'Excenevex | 9 | 14 | 228° SO | aucun | pluie | 7.8 | 6°C |
| Plage du Vengeron | 9 | 14 | 228° SO | aucun | pluie | 7.8 | 6°C |
| Plage d'Hermance | 9 | 14 | 228° SO | aucun | pluie | 7.8 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 11 | 144° SE | aucun | pluie | 9.2 | 3°C |
| Lac du Bourget - Cap des Séselets | 5 | 10 | 137° SE | aucun | pluie | 14.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 23 | 336° NNO | aucun | pluie | 10.9 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 23 | 352° N | aucun | pluie | 6.2 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 36 | 4° N | 10h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 16 | 31 | 357° N | 10h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 16 | 38 | 2° N | 11h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 32 | 337° NNO | 09h-17h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 14 | 32 | 337° NNO | 09h-17h | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 28 | 328° NNO | 08h-16h | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 14 | 31 | 332° NNO | 08h-16h | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 16 | 29 | 308° NO | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 16 | 29 | 308° NO | 08h-15h | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 22 | 312° NO | 10h-15h | couvert | 0.0 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 34° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 8 | 13 | 34° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 8 | 13 | 34° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 8 | 13 | 34° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 331° NNO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 342° NNO | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 16 | 336° NNO | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 18 | 357° N | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 9° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 7° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 16 | 36 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 359° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 21 | 359° N | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 353° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 355° N | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 7 | 11 | 335° NNO | aucun | couvert | 0.7 | 6°C |
| Nord du Pont d'Arciat | 7 | 11 | 335° NNO | aucun | couvert | 0.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 17 | 2° N | aucun | couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 16 | 64° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 8 | 18 | 44° NE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 7 | 16 | 64° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 7 | 16 | 64° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 13 | 350° N | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 335° NNO | aucun | couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 15 | 322° NO | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 15 | 9° N | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 42 | 7° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 17 | 35 | 4° N | 08h-20h | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 16 | 39 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 28 | 352° N | 08h-17h | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 12 | 28 | 352° N | 08h-17h | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 23 | 347° NNO | 08h-14h | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 348° NNO | 08h-16h | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 9 | 16 | 350° N | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 9 | 16 | 350° N | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 350° N | 09h-13h | soleil | 0.0 | 5°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 186° S | aucun | soleil-couvert | 0.6 | 7°C |
| Plage d'Excenevex | 2 | 4 | 173° S | aucun | soleil-couvert | 0.6 | 7°C |
| Plage du Vengeron | 2 | 5 | 186° S | aucun | soleil-couvert | 0.6 | 7°C |
| Plage d'Hermance | 2 | 5 | 186° S | aucun | soleil-couvert | 0.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 6 | 328° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 211° SSO | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 16 | 357° N | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 0 | 14 | 180° S | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 11° N | aucun | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 354° N | aucun | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 9 | 26 | 18° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 30° NNE | aucun | soleil | 0.0 | 7°C |
| Nord du Pont de Chavanay | 6 | 15 | 30° NNE | aucun | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 27° NNE | aucun | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 23° NNE | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 2 | 5 | 87° E | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 2 | 5 | 87° E | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 348° NNO | aucun | soleil-couvert | 0.0 | 6°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 239° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 2 | 5 | 189° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 4 | 239° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 2 | 4 | 239° OSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 106° ESE | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 21° NNE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 11 | 144° SE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 163° SSE | aucun | soleil-couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 360° N | aucun | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 333° NNO | aucun | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 9 | 23 | 19° NNE | aucun | soleil | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 36° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 4 | 11 | 36° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 56° NE | aucun | soleil-couvert | 0.1 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 30° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 6 | 103° ESE | aucun | soleil | 0.1 | 3°C |
| Nord du Pont d'Arciat | 2 | 6 | 103° ESE | aucun | soleil | 0.1 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 338° NNO | aucun | soleil-couvert | 0.1 | 4°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 206° SSO | aucun | pluie | 1.5 | 7°C |
| Plage d'Excenevex | 9 | 12 | 215° SO | aucun | couvert | 0.8 | 7°C |
| Plage du Vengeron | 9 | 12 | 206° SSO | aucun | pluie | 1.5 | 7°C |
| Plage d'Hermance | 9 | 12 | 206° SSO | aucun | pluie | 1.5 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 87° E | aucun | pluie | 1.4 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 203° SSO | aucun | pluie | 1.5 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 348° NNO | aucun | couvert | 0.7 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 21 | 340° NNO | aucun | couvert | 0.1 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 24 | 2° N | 10h-15h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 2° N | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 10 | 26 | 9° N | 11h-15h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 1° N | aucun | couvert | 0.6 | 7°C |
| Nord du Pont de Chavanay | 6 | 13 | 1° N | aucun | couvert | 0.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 352° N | aucun | couvert | 0.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 354° N | aucun | couvert | 0.7 | 6°C |
| Saint-Romain-des-Iles | 7 | 11 | 156° SSE | aucun | pluie | 2.7 | 6°C |
| Nord du Pont d'Arciat | 7 | 11 | 156° SSE | aucun | pluie | 2.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 133° SE | aucun | pluie | 1.4 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 205° SSO | aucun | couvert | 0.6 | 8°C |
| Plage d'Excenevex | 2 | 6 | 208° SSO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 7 | 205° SSO | aucun | couvert | 0.6 | 8°C |
| Plage d'Hermance | 4 | 7 | 205° SSO | aucun | couvert | 0.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 98° E | aucun | soleil-couvert | 0.6 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 16° NNE | aucun | soleil-couvert | 0.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 156° SSE | aucun | couvert | 0.6 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 168° SSE | aucun | soleil-couvert | 0.6 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 192° SSO | aucun | soleil-couvert | 0.6 | 8°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 196° SSO | aucun | soleil-couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 2 | 10 | 13° NNE | aucun | soleil-couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 183° S | aucun | pluie | 1.2 | 6°C |
| Nord du Pont de Chavanay | 4 | 10 | 183° S | aucun | pluie | 1.2 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 183° S | aucun | pluie | 1.8 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 179° S | aucun | pluie | 1.2 | 6°C |
| Saint-Romain-des-Iles | 4 | 9 | 187° S | aucun | pluie | 2.4 | 6°C |
| Nord du Pont d'Arciat | 4 | 9 | 187° S | aucun | pluie | 2.4 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 141° SE | aucun | pluie | 1.2 | 6°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 213° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 3 | 4 | 128° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 5 | 213° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 4 | 5 | 213° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 191° S | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 290° ONO | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 21 | 188° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 18 | 186° S | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 32 | 181° S | 10h-20h | soleil-couvert | 0.4 | 13°C |
| La Roche-de-Glun - Base Nautique | 16 | 33 | 183° S | 08h-20h | soleil-couvert | 0.6 | 12°C |
| Cruas - Nuclear Spot | 13 | 29 | 170° S | 11h-20h | pluie | 1.5 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 38 | 181° S | 08h-20h | soleil-couvert | 0.6 | 10°C |
| Nord du Pont de Chavanay | 16 | 38 | 181° S | 08h-20h | soleil-couvert | 0.6 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 35 | 172° S | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 18 | 44 | 176° S | 08h-20h | soleil-couvert | 0.6 | 10°C |
| Saint-Romain-des-Iles | 14 | 26 | 165° SSE | 10h-20h | soleil-couvert | 0.0 | 11°C |
| Nord du Pont d'Arciat | 14 | 26 | 165° SSE | 10h-20h | soleil-couvert | 0.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 171° S | aucun | soleil-couvert | 0.0 | 12°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 1° N | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 7 | 40° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 6 | 1° N | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 4 | 6 | 1° N | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 70° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 8° N | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 27 | 192° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 21 | 196° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 197° SSO | 08h-20h | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 16 | 35 | 197° SSO | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 13 | 29 | 183° S | 08h-20h | pluie | 2.4 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 43 | 189° S | 08h-20h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 17 | 43 | 189° S | 08h-20h | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 23 | 53 | 173° S | 08h-20h | couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 19 | 47 | 179° S | 08h-20h | couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 16 | 29 | 166° SSE | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont d'Arciat | 16 | 29 | 166° SSE | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 33 | 179° S | 12h-20h | soleil-couvert | 0.0 | 12°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 356° N | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 35° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 6 | 356° N | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 6 | 356° N | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 92° E | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 8 | 358° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 23 | 189° S | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 26 | 176° S | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 199° SSO | 13h-20h | soleil-couvert | 0.0 | 14°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 203° SSO | 12h-20h | soleil-couvert | 0.0 | 14°C |
| Cruas - Nuclear Spot | 13 | 32 | 183° S | 12h-20h | soleil-couvert | 0.6 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 34 | 186° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Nord du Pont de Chavanay | 14 | 34 | 186° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 40 | 175° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Saint-Cyr-sur-le-Rhône | 16 | 38 | 177° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Saint-Romain-des-Iles | 15 | 32 | 186° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Nord du Pont d'Arciat | 15 | 32 | 186° S | 08h-20h | soleil-couvert | 0.0 | 13°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 33 | 180° S | 16h-20h | soleil | 0.0 | 13°C |

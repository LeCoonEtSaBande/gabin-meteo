# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 26/12/2026 12:48 (Europe/Paris)
- Fichiers générés le : 2026-12-26T12:49:30+01:00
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
| Plage de la pointe - Messery | 5 | 6 | 239° OSO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 6 | 8 | 48° NE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 276° O | aucun | couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 6 | 236° SO | aucun | couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 3 | 356° N | aucun | couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 10° N | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 189° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 149° SSE | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 5° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 334° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 13 | 32 | 25° NNE | 09h-12h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 4 | 228° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 6 | 249° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 101° E | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 222° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 7 | 12 | 180° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 9 | 13 | 178° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 127° SE | aucun | soleil-couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 221° SO | aucun | couvert | 0.1 | 8°C |
| Plage d'Excenevex | 7 | 14 | 243° OSO | aucun | pluie | 0.6 | 8°C |
| Plage du Vengeron | 7 | 10 | 148° SSE | aucun | couvert | 0.2 | 9°C |
| Plage d'Hermance | 8 | 10 | 211° SSO | aucun | couvert | 0.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 10 | 339° NNO | aucun | pluie | 2.1 | 7°C |
| Lac du Bourget - Cap des Séselets | 10 | 12 | 37° NE | aucun | pluie | 0.8 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 38 | 355° N | 08h-20h | pluie | 2.8 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 22 | 39 | 5° N | 09h-20h | pluie | 0.9 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 27 | 9° N | 08h-18h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 359° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 13 | 28 | 24° NNE | 11h-17h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 336° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 14 | 353° N | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 330° NNO | aucun | soleil-couvert | 0.2 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 358° N | aucun | soleil-couvert | 0.4 | 9°C |
| Saint-Romain-des-Iles | 6 | 10 | 312° NO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 9 | 14 | 318° NO | aucun | couvert | 0.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 328° NNO | aucun | couvert | 0.5 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 218° SO | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 10 | 13 | 234° SO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 6 | 8 | 154° SSE | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 7 | 10 | 173° S | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 75° ENE | aucun | soleil-couvert | 0.6 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 349° N | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 23 | 19° NNE | 11h-20h | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 24 | 360° N | 11h-19h | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 22 | 13° NNE | 09h-20h | soleil-couvert | 0.2 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 18 | 358° N | 14h-20h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 30 | 15° NNE | 09h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 12 | 23° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 7 | 12 | 23° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 15° NNE | aucun | couvert | 0.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 7 | 15° NNE | aucun | couvert | 0.6 | 8°C |
| Saint-Romain-des-Iles | 6 | 11 | 321° NO | aucun | couvert | 0.3 | 11°C |
| Nord du Pont d'Arciat | 6 | 11 | 321° NO | aucun | couvert | 0.3 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 353° N | aucun | couvert | 0.4 | 7°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 201° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 9 | 11 | 224° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 7 | 9 | 188° S | aucun | soleil | 0.0 | 9°C |
| Plage d'Hermance | 7 | 11 | 203° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 350° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 324° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 19 | 24° NNE | 08h-14h | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 15 | 348° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 24 | 15° NNE | 08h-19h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 20 | 15° NNE | 10h-17h | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 15 | 31 | 14° NNE | 08h-20h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 14° NNE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 9 | 15 | 14° NNE | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 15° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 15° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 7 | 11 | 330° NNO | aucun | soleil-couvert | 0.2 | 10°C |
| Nord du Pont d'Arciat | 7 | 11 | 330° NNO | aucun | soleil-couvert | 0.2 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 5° N | aucun | soleil-couvert | 0.0 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 19 | 214° SO | 12h-20h | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 14 | 18 | 223° SO | 15h-20h | couvert | 0.0 | 10°C |
| Plage du Vengeron | 14 | 19 | 210° SSO | 13h-17h | couvert | 0.0 | 10°C |
| Plage d'Hermance | 12 | 17 | 199° SSO | 14h-20h | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 11° N | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 68° ENE | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 171° S | 10h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 149° SSE | 13h-16h | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 27 | 200° SSO | 09h-18h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 17 | 30 | 192° SSO | 09h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 7 | 17 | 197° SSO | aucun | couvert | 0.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 33 | 179° S | 09h-18h | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 18 | 33 | 179° S | 09h-18h | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 39 | 193° SSO | 08h-14h | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 20 | 39 | 193° SSO | 08h-20h | pluie | 0.8 | 9°C |
| Saint-Romain-des-Iles | 7 | 11 | 191° S | aucun | pluie | 0.9 | 8°C |
| Nord du Pont d'Arciat | 7 | 11 | 191° S | aucun | pluie | 0.9 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 22 | 39 | 197° SSO | 10h-14h | couvert | 0.0 | 9°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 29 | 232° SO | 08h-20h | pluie | 3.9 | 6°C |
| Plage d'Excenevex | 14 | 29 | 232° SO | 08h-20h | pluie | 3.9 | 6°C |
| Plage du Vengeron | 14 | 29 | 232° SO | 08h-20h | pluie | 3.9 | 6°C |
| Plage d'Hermance | 14 | 29 | 232° SO | 08h-20h | pluie | 3.9 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 14 | 167° SSE | aucun | pluie | 5.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 6 | 15 | 184° S | aucun | pluie | 6.4 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 15 | 180° S | aucun | pluie | 3.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 11 | 177° S | aucun | pluie | 2.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 11 | 175° S | aucun | soleil | 0.3 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 186° S | aucun | soleil-couvert | 0.6 | 10°C |
| Cruas - Nuclear Spot | 5 | 14 | 231° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 258° OSO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 5 | 13 | 258° OSO | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 20 | 247° OSO | aucun | soleil | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 257° OSO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 9 | 17 | 249° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 9 | 17 | 249° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 18 | 211° SSO | aucun | soleil-couvert | 0.3 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 21 | 36 | 234° SO | 08h-20h | pluie | 9.3 | 9°C |
| Plage d'Excenevex | 21 | 36 | 234° SO | 08h-20h | pluie | 9.3 | 9°C |
| Plage du Vengeron | 21 | 36 | 234° SO | 08h-20h | pluie | 9.3 | 9°C |
| Plage d'Hermance | 21 | 36 | 234° SO | 08h-20h | pluie | 9.3 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 24 | 185° S | 10h-15h | couvert | 0.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 12 | 27 | 205° SSO | 13h-20h | pluie | 1.7 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 33 | 160° SSE | 10h-19h | pluie | 1.8 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 25 | 168° SSE | aucun | pluie | 5.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 11 | 5° N | aucun | pluie | 1.8 | 5°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 48° NE | aucun | pluie | 2.4 | 4°C |
| Cruas - Nuclear Spot | 4 | 15 | 1° N | aucun | pluie | 3.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 14 | 6° N | aucun | pluie | 1.8 | 4°C |
| Nord du Pont de Chavanay | 2 | 14 | 6° N | aucun | pluie | 1.8 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 13 | 184° S | aucun | pluie | 1.2 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 11 | 347° NNO | aucun | pluie | 1.2 | 3°C |
| Saint-Romain-des-Iles | 6 | 12 | 281° O | aucun | soleil-couvert | 0.7 | 4°C |
| Nord du Pont d'Arciat | 6 | 12 | 281° O | aucun | soleil-couvert | 0.7 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 10 | 225° SO | aucun | couvert | 0.6 | 4°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 25 | 248° OSO | 14h-20h | pluie | 5.5 | 5°C |
| Plage d'Excenevex | 12 | 24 | 256° OSO | 15h-20h | pluie | 3.4 | 5°C |
| Plage du Vengeron | 14 | 25 | 248° OSO | 14h-20h | pluie | 5.5 | 5°C |
| Plage d'Hermance | 14 | 25 | 248° OSO | 14h-20h | pluie | 5.5 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 23 | 173° S | aucun | pluie | 9.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 15 | 281° O | aucun | pluie | 10.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 24 | 315° NO | aucun | pluie | 6.5 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 22 | 346° NNO | aucun | pluie | 3.5 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 173° S | 12h-20h | pluie | 4.3 | 5°C |
| La Roche-de-Glun - Base Nautique | 15 | 32 | 189° S | 11h-20h | pluie | 5.6 | 5°C |
| Cruas - Nuclear Spot | 10 | 22 | 194° SSO | aucun | pluie | 4.1 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 182° S | 11h-20h | pluie | 3.1 | 5°C |
| Nord du Pont de Chavanay | 14 | 31 | 182° S | 11h-20h | pluie | 3.1 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 36 | 167° SSE | 09h-20h | pluie | 5.1 | 4°C |
| Saint-Cyr-sur-le-Rhône | 15 | 33 | 174° S | 11h-20h | pluie | 3.3 | 4°C |
| Saint-Romain-des-Iles | 16 | 32 | 173° S | 10h-20h | pluie | 7.4 | 4°C |
| Nord du Pont d'Arciat | 16 | 32 | 173° S | 10h-20h | pluie | 7.4 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 35 | 186° S | 11h-20h | pluie | 5.0 | 5°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 211° SSO | aucun | pluie | 3.2 | 6°C |
| Plage d'Excenevex | 7 | 13 | 247° OSO | aucun | pluie | 1.3 | 6°C |
| Plage du Vengeron | 8 | 13 | 211° SSO | aucun | pluie | 3.2 | 6°C |
| Plage d'Hermance | 8 | 13 | 211° SSO | aucun | pluie | 3.2 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 151° SSE | aucun | pluie | 6.4 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 235° SO | aucun | pluie | 6.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 165° SSE | aucun | pluie | 7.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 169° S | aucun | pluie | 9.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 24 | 171° S | 10h-17h | pluie | 6.4 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 180° S | 08h-18h | pluie | 3.4 | 8°C |
| Cruas - Nuclear Spot | 10 | 22 | 181° S | aucun | pluie | 4.4 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 31 | 177° S | 10h-17h | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 13 | 31 | 177° S | 10h-17h | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 34 | 177° S | 08h-19h | pluie | 1.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 14 | 31 | 176° S | 09h-18h | pluie | 2.0 | 8°C |
| Saint-Romain-des-Iles | 14 | 25 | 171° S | 10h-17h | pluie | 1.6 | 8°C |
| Nord du Pont d'Arciat | 14 | 25 | 171° S | 10h-17h | pluie | 1.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 31 | 179° S | 08h-20h | pluie | 2.2 | 9°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 197° SSO | 09h-17h | pluie | 2.4 | 4°C |
| Plage d'Excenevex | 14 | 18 | 213° SSO | 08h-19h | pluie | 1.2 | 5°C |
| Plage du Vengeron | 13 | 17 | 197° SSO | 09h-17h | pluie | 2.4 | 4°C |
| Plage d'Hermance | 13 | 17 | 197° SSO | 09h-17h | pluie | 2.4 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 212° SSO | aucun | pluie | 7.3 | 1°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 198° SSO | aucun | pluie | 4.9 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 2° N | aucun | pluie | 7.3 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 354° N | aucun | pluie | 7.2 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 23° NNE | aucun | pluie | 1.8 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 7 | 39° NE | aucun | pluie | 1.2 | 7°C |
| Cruas - Nuclear Spot | 7 | 17 | 9° N | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 333° NNO | aucun | pluie | 1.2 | 7°C |
| Nord du Pont de Chavanay | 8 | 18 | 333° NNO | aucun | pluie | 1.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 319° NO | aucun | pluie | 1.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 19 | 324° NO | aucun | pluie | 1.2 | 7°C |
| Saint-Romain-des-Iles | 11 | 20 | 294° ONO | 09h-14h | couvert | 0.5 | 6°C |
| Nord du Pont d'Arciat | 11 | 20 | 294° ONO | 09h-14h | couvert | 0.5 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 301° ONO | aucun | pluie | 2.4 | 6°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 46° NE | aucun | soleil-couvert | 0.1 | 3°C |
| Plage d'Excenevex | 6 | 9 | 42° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 4 | 7 | 46° NE | aucun | soleil-couvert | 0.1 | 3°C |
| Plage d'Hermance | 4 | 7 | 46° NE | aucun | soleil-couvert | 0.1 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 336° NNO | aucun | soleil-couvert | 0.1 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 13° NNE | aucun | soleil-couvert | 0.1 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 19 | 357° N | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 19 | 351° N | aucun | couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 2° N | 08h-20h | pluie | 0.5 | 6°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 357° N | 10h-19h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 15 | 32 | 10° N | 08h-20h | couvert | 0.2 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 352° N | aucun | pluie | 2.7 | 4°C |
| Nord du Pont de Chavanay | 8 | 20 | 352° N | aucun | pluie | 2.7 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 348° NNO | aucun | pluie | 1.9 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 347° NNO | aucun | pluie | 2.6 | 4°C |
| Saint-Romain-des-Iles | 8 | 17 | 306° NO | aucun | pluie | 2.8 | 4°C |
| Nord du Pont d'Arciat | 8 | 17 | 306° NO | aucun | pluie | 2.8 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 348° NNO | aucun | pluie | 2.0 | 4°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 24° NNE | 13h-20h | soleil-couvert | 0.1 | 5°C |
| Plage d'Excenevex | 13 | 18 | 26° NNE | 12h-20h | soleil-couvert | 0.8 | 5°C |
| Plage du Vengeron | 11 | 14 | 24° NNE | 13h-20h | soleil-couvert | 0.1 | 5°C |
| Plage d'Hermance | 11 | 14 | 24° NNE | 13h-20h | soleil-couvert | 0.1 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 21 | 4° N | aucun | pluie | 2.4 | 1°C |
| Lac du Bourget - Cap des Séselets | 8 | 20 | 1° N | aucun | soleil-couvert | 0.6 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 348° NNO | aucun | pluie | 1.8 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 29 | 348° NNO | aucun | pluie | 1.2 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 42 | 355° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 19 | 37 | 353° N | 08h-20h | couvert | 0.6 | 5°C |
| Cruas - Nuclear Spot | 22 | 48 | 1° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 347° NNO | 08h-20h | couvert | 0.6 | 4°C |
| Nord du Pont de Chavanay | 13 | 29 | 347° NNO | 08h-20h | couvert | 0.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 341° NNO | 08h-20h | couvert | 0.6 | 4°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 339° NNO | 08h-20h | couvert | 0.6 | 4°C |
| Saint-Romain-des-Iles | 13 | 23 | 345° NNO | 08h-17h | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 13 | 23 | 345° NNO | 08h-17h | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 24 | 341° NNO | 08h-20h | pluie | 1.2 | 4°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 217° SO | aucun | pluie | 3.4 | 3°C |
| Plage d'Excenevex | 8 | 12 | 217° SO | aucun | pluie | 2.7 | 3°C |
| Plage du Vengeron | 10 | 15 | 217° SO | aucun | pluie | 3.4 | 3°C |
| Plage d'Hermance | 10 | 15 | 217° SO | aucun | pluie | 3.4 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 219° SO | aucun | pluie | 2.5 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 211° SSO | aucun | pluie | 2.5 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 19 | 18° NNE | aucun | couvert | 0.2 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 20 | 2° N | aucun | couvert | 0.2 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 32 | 18° NNE | 08h-13h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 10 | 28 | 13° NNE | aucun | soleil-couvert | 0.7 | 5°C |
| Cruas - Nuclear Spot | 12 | 28 | 17° NNE | 08h-17h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 14 | 20° NNE | aucun | couvert | 0.8 | 4°C |
| Nord du Pont de Chavanay | 5 | 14 | 20° NNE | aucun | couvert | 0.8 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 148° SSE | aucun | pluie | 1.5 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 10° N | aucun | pluie | 1.4 | 4°C |
| Saint-Romain-des-Iles | 5 | 8 | 175° S | aucun | pluie | 2.7 | 4°C |
| Nord du Pont d'Arciat | 5 | 8 | 175° S | aucun | pluie | 2.7 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 132° SE | aucun | pluie | 2.8 | 3°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 225° SO | aucun | couvert | 0.6 | 6°C |
| Plage d'Excenevex | 5 | 8 | 214° SO | aucun | couvert | 0.6 | 7°C |
| Plage du Vengeron | 6 | 10 | 225° SO | aucun | couvert | 0.6 | 6°C |
| Plage d'Hermance | 6 | 10 | 225° SO | aucun | couvert | 0.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 110° ESE | aucun | couvert | 0.6 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 225° SO | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 19 | 360° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 19 | 348° NNO | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 15° NNE | 10h-19h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 9° N | aucun | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 13 | 30 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 9° N | aucun | soleil-couvert | 0.6 | 8°C |
| Nord du Pont de Chavanay | 4 | 10 | 9° N | aucun | soleil-couvert | 0.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 302° ONO | aucun | soleil-couvert | 0.6 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 349° N | aucun | soleil-couvert | 0.6 | 7°C |
| Saint-Romain-des-Iles | 2 | 4 | 250° OSO | aucun | couvert | 0.6 | 7°C |
| Nord du Pont d'Arciat | 2 | 4 | 250° OSO | aucun | couvert | 0.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 4° N | aucun | pluie | 1.2 | 6°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 209° SSO | 11h-15h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 13 | 221° SO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 10 | 13 | 209° SSO | 11h-15h | couvert | 0.0 | 8°C |
| Plage d'Hermance | 10 | 13 | 209° SSO | 11h-15h | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 102° ESE | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 23° NNE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 208° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 196° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 15 | 8° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 331° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 7 | 22 | 20° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 82° E | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 7 | 82° E | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 124° SE | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 105° ESE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 5 | 10 | 157° SSE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 10 | 157° SSE | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 148° SSE | aucun | couvert | 0.0 | 5°C |

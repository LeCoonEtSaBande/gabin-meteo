# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 29/12/2026 02:10 (Europe/Paris)
- Fichiers générés le : 2026-12-29T02:15:21+01:00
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

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 211° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 227° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 7 | 209° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 6 | 8 | 205° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 338° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 167° SSE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 20 | 1° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 13 | 342° NNO | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 11° N | 08h-17h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 21° NNE | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 16 | 32 | 16° NNE | 08h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 355° N | aucun | soleil | 0.0 | 11°C |
| Nord du Pont de Chavanay | 7 | 13 | 348° NNO | aucun | soleil | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 350° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 8° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 6 | 11 | 306° NO | aucun | soleil-couvert | 0.3 | 10°C |
| Nord du Pont d'Arciat | 5 | 8 | 303° ONO | aucun | soleil-couvert | 0.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 338° NNO | aucun | soleil-couvert | 0.0 | 9°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 216° SO | 17h-20h | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 13 | 18 | 235° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 12 | 15 | 213° SSO | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 11 | 16 | 211° SSO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 12° NNE | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 63° ENE | aucun | couvert | 0.1 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 33 | 170° S | 12h-20h | couvert | 0.2 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 149° SSE | aucun | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 26 | 198° SSO | 11h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 26 | 189° S | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 15 | 193° SSO | aucun | couvert | 0.1 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 163° SSE | 14h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 14 | 25 | 179° S | 15h-20h | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 40 | 178° S | 14h-20h | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 15 | 33 | 197° SSO | 14h-20h | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 11 | 18 | 184° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 7 | 10 | 202° SSO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 25 | 40 | 184° S | 15h-20h | pluie | 0.5 | 10°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 22 | 41 | 211° SSO | 08h-17h | pluie | 4.0 | 8°C |
| Plage d'Excenevex | 21 | 30 | 232° SO | 08h-18h | orage | 5.1 | 8°C |
| Plage du Vengeron | 20 | 28 | 212° SSO | 08h-20h | pluie | 1.1 | 8°C |
| Plage d'Hermance | 22 | 33 | 219° SO | 08h-20h | pluie | 4.1 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 18 | 222° SO | aucun | pluie | 1.5 | 8°C |
| Lac du Bourget - Cap des Séselets | 10 | 12 | 170° S | aucun | pluie | 1.1 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 159° SSE | aucun | couvert | 0.4 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 128° SE | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 13 | 189° S | aucun | pluie | 1.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 9 | 15 | 187° S | aucun | couvert | 0.7 | 11°C |
| Cruas - Nuclear Spot | 5 | 11 | 178° S | aucun | couvert | 0.6 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 298° ONO | aucun | couvert | 0.1 | 11°C |
| Nord du Pont de Chavanay | 8 | 16 | 298° ONO | aucun | couvert | 0.1 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 176° S | aucun | couvert | 0.3 | 10°C |
| Saint-Cyr-sur-le-Rhône | 8 | 15 | 176° S | aucun | couvert | 0.3 | 10°C |
| Saint-Romain-des-Iles | 14 | 23 | 252° OSO | 14h-17h | couvert | 0.2 | 9°C |
| Nord du Pont d'Arciat | 14 | 23 | 252° OSO | 14h-17h | couvert | 0.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 20 | 275° O | aucun | pluie | 1.1 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 35 | 52 | 214° SO | 08h-20h | pluie | 6.1 | 6°C |
| Plage d'Excenevex | 30 | 50 | 218° SO | 08h-20h | pluie | 3.9 | 7°C |
| Plage du Vengeron | 31 | 46 | 203° SSO | 08h-20h | pluie | 3.8 | 7°C |
| Plage d'Hermance | 32 | 52 | 210° SSO | 08h-20h | pluie | 2.8 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 16 | 25 | 210° SSO | 10h-20h | orage | 8.5 | 7°C |
| Lac du Bourget - Cap des Séselets | 21 | 29 | 174° S | 12h-20h | orage | 8.8 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 26 | 50 | 156° SSE | 11h-20h | orage | 8.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 19 | 34 | 131° SE | 12h-20h | orage | 18.5 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 26 | 40 | 182° S | 08h-20h | pluie | 1.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 24 | 40 | 185° S | 08h-20h | couvert | 0.7 | 8°C |
| Cruas - Nuclear Spot | 18 | 32 | 172° S | 11h-20h | couvert | 0.7 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 25 | 44 | 172° S | 08h-20h | pluie | 1.0 | 6°C |
| Nord du Pont de Chavanay | 25 | 44 | 172° S | 08h-20h | pluie | 1.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 24 | 49 | 187° S | 08h-20h | pluie | 1.4 | 6°C |
| Saint-Cyr-sur-le-Rhône | 24 | 49 | 187° S | 08h-20h | pluie | 1.4 | 6°C |
| Saint-Romain-des-Iles | 27 | 42 | 176° S | 08h-19h | orage | 15.8 | 6°C |
| Nord du Pont d'Arciat | 27 | 42 | 176° S | 08h-19h | orage | 15.8 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 29 | 48 | 193° SSO | 08h-20h | pluie | 4.1 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 39° NE | aucun | pluie | 6.2 | 3°C |
| Plage d'Excenevex | 13 | 16 | 31° NNE | aucun | pluie | 6.4 | 3°C |
| Plage du Vengeron | 10 | 16 | 28° NNE | aucun | pluie | 8.0 | 3°C |
| Plage d'Hermance | 10 | 15 | 39° NE | aucun | pluie | 7.1 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 23 | 150° SSE | aucun | pluie | 15.9 | 3°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 360° N | aucun | pluie | 17.6 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 32 | 159° SSE | 09h-17h | orage | 18.3 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 3° N | aucun | pluie | 15.5 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 24 | 170° S | 12h-16h | pluie | 2.9 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 189° S | 12h-16h | pluie | 2.6 | 10°C |
| Cruas - Nuclear Spot | 10 | 21 | 171° S | aucun | pluie | 8.8 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 172° S | aucun | pluie | 12.3 | 8°C |
| Nord du Pont de Chavanay | 10 | 23 | 172° S | aucun | pluie | 12.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 182° S | aucun | pluie | 10.5 | 7°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 171° S | aucun | pluie | 12.0 | 8°C |
| Saint-Romain-des-Iles | 8 | 14 | 154° SSE | aucun | pluie | 7.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 14 | 154° SSE | aucun | pluie | 7.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 338° NNO | aucun | pluie | 10.2 | 5°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 18 | 310° NO | aucun | pluie | 6.9 | 4°C |
| Plage d'Excenevex | 9 | 18 | 310° NO | aucun | pluie | 6.9 | 4°C |
| Plage du Vengeron | 9 | 18 | 310° NO | aucun | pluie | 6.9 | 4°C |
| Plage d'Hermance | 9 | 18 | 310° NO | aucun | pluie | 6.9 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 18 | 321° NO | aucun | pluie | 20.1 | 1°C |
| Lac du Bourget - Cap des Séselets | 8 | 25 | 347° NNO | aucun | orage | 20.2 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 30 | 329° NNO | 15h-20h | pluie | 8.8 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 32 | 342° NNO | 15h-20h | pluie | 7.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 43 | 358° N | 08h-20h | soleil-couvert | 0.3 | 4°C |
| La Roche-de-Glun - Base Nautique | 18 | 39 | 354° N | 08h-20h | soleil-couvert | 0.9 | 3°C |
| Cruas - Nuclear Spot | 19 | 43 | 359° N | 08h-20h | soleil-couvert | 0.6 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 33 | 346° NNO | 08h-20h | couvert | 0.6 | 2°C |
| Nord du Pont de Chavanay | 15 | 33 | 346° NNO | 08h-20h | couvert | 0.6 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 28 | 350° N | 08h-20h | pluie | 1.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 14 | 32 | 347° NNO | 08h-20h | couvert | 0.9 | 2°C |
| Saint-Romain-des-Iles | 14 | 27 | 341° NNO | 08h-20h | soleil-couvert | 0.9 | 2°C |
| Nord du Pont d'Arciat | 14 | 27 | 341° NNO | 08h-20h | soleil-couvert | 0.9 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 26 | 346° NNO | 08h-20h | soleil-couvert | 0.9 | 2°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 41° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 10 | 15 | 41° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 10 | 15 | 41° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 10 | 15 | 41° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 10 | 346° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 7 | 16 | 358° N | aucun | soleil-couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 29 | 344° NNO | 08h-16h | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 33 | 351° N | 08h-16h | soleil-couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 33 | 2° N | 08h-17h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 352° N | 08h-14h | couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 13 | 31 | 11° N | 08h-17h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 339° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 8 | 20 | 339° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 327° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 342° NNO | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 6 | 12 | 355° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 6 | 12 | 355° N | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 340° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 253° OSO | 11h-20h | pluie | 4.0 | 5°C |
| Plage d'Excenevex | 14 | 22 | 216° SO | 11h-20h | pluie | 3.4 | 6°C |
| Plage du Vengeron | 12 | 15 | 253° OSO | 11h-20h | pluie | 4.0 | 5°C |
| Plage d'Hermance | 12 | 15 | 253° OSO | 11h-20h | pluie | 4.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 16 | 148° SSE | aucun | pluie | 3.1 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 280° O | aucun | pluie | 2.8 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 160° SSE | aucun | pluie | 8.1 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 157° SSE | aucun | pluie | 5.6 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 196° SSO | aucun | pluie | 4.2 | 3°C |
| La Roche-de-Glun - Base Nautique | 11 | 21 | 200° SSO | 12h-15h | pluie | 1.2 | 3°C |
| Cruas - Nuclear Spot | 4 | 10 | 228° SO | aucun | pluie | 1.2 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 16 | 152° SSE | aucun | pluie | 2.4 | 4°C |
| Nord du Pont de Chavanay | 6 | 16 | 152° SSE | aucun | pluie | 2.4 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 165° SSE | aucun | pluie | 3.1 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 151° SSE | aucun | pluie | 1.2 | 4°C |
| Saint-Romain-des-Iles | 5 | 12 | 180° S | aucun | pluie | 2.5 | 3°C |
| Nord du Pont d'Arciat | 5 | 12 | 180° S | aucun | pluie | 2.5 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 13 | 183° S | aucun | pluie | 1.9 | 3°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 191° S | 08h-14h | pluie | 8.2 | 3°C |
| Plage d'Excenevex | 13 | 21 | 215° SO | 08h-14h | pluie | 5.5 | 4°C |
| Plage du Vengeron | 12 | 18 | 191° S | 08h-14h | pluie | 8.2 | 3°C |
| Plage d'Hermance | 12 | 18 | 191° S | 08h-14h | pluie | 8.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 169° S | aucun | pluie | 12.2 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 18 | 179° S | aucun | pluie | 15.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 24 | 345° NNO | aucun | orage | 33.9 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 26 | 337° NNO | aucun | pluie | 29.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 24 | 5° N | aucun | pluie | 5.8 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 28 | 4° N | aucun | pluie | 4.0 | 4°C |
| Cruas - Nuclear Spot | 7 | 21 | 12° NNE | aucun | soleil-couvert | 0.2 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 32 | 346° NNO | aucun | pluie | 3.5 | 4°C |
| Nord du Pont de Chavanay | 6 | 32 | 346° NNO | aucun | pluie | 3.5 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 298° ONO | 11h-17h | pluie | 1.9 | 5°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 292° ONO | aucun | pluie | 3.9 | 4°C |
| Saint-Romain-des-Iles | 16 | 30 | 304° NO | 08h-16h | pluie | 3.0 | 4°C |
| Nord du Pont d'Arciat | 16 | 30 | 304° NO | 08h-16h | pluie | 3.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 26 | 302° ONO | 11h-17h | pluie | 1.9 | 5°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 15° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 8 | 12 | 32° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 13 | 15° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 13 | 15° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 66° ENE | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 34° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 1° N | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 18 | 360° N | aucun | soleil-couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 358° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 27 | 355° N | 09h-20h | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 14 | 31 | 6° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 20 | 343° NNO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 9 | 20 | 343° NNO | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 17 | 338° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 338° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 5 | 10 | 330° NNO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 5 | 10 | 330° NNO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 16 | 336° NNO | aucun | couvert | 0.0 | 5°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 16 | 31° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 9 | 15 | 27° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Plage du Vengeron | 10 | 16 | 31° NNE | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 10 | 16 | 31° NNE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 317° NO | aucun | soleil | 0.0 | -4°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 35° NE | aucun | soleil | 0.0 | -1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 10 | 117° ESE | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 12 | 157° SSE | aucun | soleil-couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 7° N | 10h-16h | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 4° N | aucun | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 12 | 27 | 22° NNE | 08h-16h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 16 | 29° NNE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 6 | 16 | 29° NNE | aucun | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 34° NE | aucun | soleil | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 23° NNE | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 7 | 333° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 7 | 333° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 11 | 21° NNE | aucun | soleil-couvert | 0.0 | 1°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 179° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 2 | 4 | 63° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 179° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 5 | 179° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 2 | 90° E | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 29° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 158° SSE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 169° S | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 2° N | aucun | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 337° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 8 | 18 | 23° NNE | aucun | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 29° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 3 | 8 | 29° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 67° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 28° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 145° SE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 2 | 6 | 145° SE | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 4 | 330° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 169° S | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 6 | 101° E | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 4 | 6 | 169° S | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 4 | 6 | 169° S | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 3 | 281° O | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 27° NNE | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 167° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 175° S | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 1° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 348° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 8 | 18 | 357° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 55° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 7 | 55° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 90° E | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 41° NE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 2 | 7 | 154° SSE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 2 | 7 | 154° SSE | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 5 | 162° SSE | aucun | couvert | 0.0 | 6°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 7 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 6 | 8 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 6 | 8 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 320° NO | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 36° NE | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 153° SSE | aucun | soleil | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 180° S | aucun | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 25 | 2° N | 08h-16h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 19 | 358° N | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 14 | 30 | 13° NNE | 08h-16h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 12 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 12 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 11 | 336° NNO | aucun | soleil | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 5 | 10 | 341° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 5 | 10 | 341° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 6° N | aucun | soleil-couvert | 0.0 | 9°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 2 | 5 | 94° E | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 3 | 5 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 3 | 5 | 219° SO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 1 | 5 | 216° SO | aucun | soleil | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 5 | 11 | 7° N | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 12 | 167° SSE | aucun | soleil | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 183° S | aucun | soleil | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 185° S | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 183° S | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 4 | 12 | 211° SSO | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 10 | 22 | 164° SSE | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 170° S | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 166° SSE | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 7 | 12 | 163° SSE | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 7 | 12 | 163° SSE | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 150° SSE | aucun | soleil-couvert | 0.0 |  |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 30/12/2026 13:58 (Europe/Paris)
- Fichiers générés le : 2026-12-30T14:02:16+01:00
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

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 24 | 205° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 14 | 217° SO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 13 | 17 | 213° SSO | 17h-20h | couvert | 0.0 | 10°C |
| Plage d'Hermance | 17 | 22 | 205° SSO | 17h-20h | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 9 | 344° NNO | aucun | couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 185° S | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 32 | 195° SSO | 12h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 175° S | 14h-20h | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 24 | 195° SSO | 11h-19h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 25 | 203° SSO | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 9 | 17 | 190° S | aucun | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 28 | 173° S | 15h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 16 | 29 | 176° S | 16h-20h | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 39 | 181° S | 14h-20h | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 15 | 34 | 195° SSO | 15h-20h | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 6 | 10 | 188° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 7 | 11 | 197° SSO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 23 | 38 | 195° SSO | 16h-20h | couvert | 0.0 | 7°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 24 | 31 | 239° OSO | 08h-20h | pluie | 1.8 | 8°C |
| Plage d'Excenevex | 19 | 22 | 227° SO | 08h-20h | pluie | 1.4 | 8°C |
| Plage du Vengeron | 20 | 23 | 223° SO | 08h-20h | pluie | 4.9 | 8°C |
| Plage d'Hermance | 22 | 30 | 230° SO | 08h-20h | pluie | 1.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 12 | 16 | 352° N | aucun | pluie | 6.7 | 8°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 207° SSO | aucun | pluie | 4.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 12 | 177° S | aucun | couvert | 0.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 50° NE | aucun | soleil-couvert | 0.5 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 12 | 194° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 186° S | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 7 | 14 | 191° S | aucun | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 13 | 175° S | aucun | soleil-couvert | 0.2 | 10°C |
| Nord du Pont de Chavanay | 11 | 28 | 281° O | aucun | couvert | 0.4 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 253° OSO | aucun | pluie | 0.7 | 10°C |
| Saint-Cyr-sur-le-Rhône | 8 | 20 | 191° S | aucun | pluie | 0.8 | 10°C |
| Saint-Romain-des-Iles | 13 | 22 | 238° OSO | aucun | soleil-couvert | 0.4 | 9°C |
| Nord du Pont d'Arciat | 11 | 18 | 242° OSO | aucun | pluie | 1.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 17 | 289° ONO | aucun | pluie | 1.8 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 34 | 52 | 213° SSO | 08h-20h | orage | 21.7 | 7°C |
| Plage d'Excenevex | 28 | 42 | 212° SSO | 08h-20h | orage | 15.0 | 7°C |
| Plage du Vengeron | 29 | 43 | 206° SSO | 08h-20h | orage | 14.3 | 7°C |
| Plage d'Hermance | 30 | 49 | 210° SSO | 08h-20h | orage | 13.6 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 15 | 22 | 164° SSE | 10h-20h | orage | 21.8 | 7°C |
| Lac du Bourget - Cap des Séselets | 21 | 29 | 158° SSE | 10h-20h | pluie | 5.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 26 | 50 | 154° SSE | 10h-20h | orage | 16.9 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 21 | 38 | 129° SE | 12h-20h | orage | 11.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 30 | 46 | 180° S | 08h-20h | pluie | 4.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 27 | 47 | 185° S | 09h-20h | pluie | 4.0 | 7°C |
| Cruas - Nuclear Spot | 21 | 36 | 175° S | 11h-20h | pluie | 1.7 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 27 | 48 | 172° S | 08h-19h | pluie | 2.9 | 6°C |
| Nord du Pont de Chavanay | 27 | 48 | 172° S | 10h-19h | pluie | 2.9 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 26 | 53 | 183° S | 08h-19h | pluie | 2.4 | 6°C |
| Saint-Cyr-sur-le-Rhône | 26 | 53 | 183° S | 09h-19h | pluie | 2.4 | 6°C |
| Saint-Romain-des-Iles | 28 | 42 | 175° S | 08h-20h | pluie | 7.8 | 7°C |
| Nord du Pont d'Arciat | 28 | 42 | 175° S | 08h-20h | pluie | 7.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 32 | 53 | 189° S | 08h-20h | pluie | 4.1 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 12 | 231° SO | aucun | pluie | 6.8 | 3°C |
| Plage d'Excenevex | 6 | 10 | 248° OSO | aucun | pluie | 9.2 | 3°C |
| Plage du Vengeron | 5 | 6 | 32° NNE | aucun | pluie | 8.8 | 4°C |
| Plage d'Hermance | 4 | 8 | 212° SSO | aucun | pluie | 8.7 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 13 | 314° NO | aucun | pluie | 18.3 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 304° NO | aucun | orage | 20.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 33 | 150° SSE | 08h-14h | pluie | 12.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 133° SE | 08h-11h | pluie | 1.1 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 16 | 202° SSO | aucun | pluie | 2.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 12 | 18 | 197° SSO | aucun | pluie | 2.0 | 8°C |
| Cruas - Nuclear Spot | 11 | 20 | 34° NE | aucun | pluie | 1.1 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 22° NNE | aucun | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 9 | 15 | 22° NNE | aucun | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 352° N | aucun | pluie | 3.4 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 10 | 352° N | aucun | pluie | 3.4 | 6°C |
| Saint-Romain-des-Iles | 8 | 13 | 322° NO | aucun | pluie | 2.1 | 6°C |
| Nord du Pont d'Arciat | 8 | 13 | 322° NO | aucun | pluie | 2.1 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 315° NO | aucun | pluie | 3.4 | 5°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 205° SSO | aucun | pluie | 0.8 | 4°C |
| Plage d'Excenevex | 10 | 12 | 227° SO | aucun | soleil-couvert | 0.3 | 4°C |
| Plage du Vengeron | 6 | 8 | 307° NO | aucun | pluie | 1.2 | 4°C |
| Plage d'Hermance | 7 | 10 | 180° S | aucun | pluie | 1.2 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 12 | 300° ONO | aucun | pluie | 1.1 | 3°C |
| Lac du Bourget - Cap des Séselets | 9 | 11 | 313° NO | aucun | pluie | 2.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 25 | 1° N | 09h-20h | orage | 9.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 4° N | aucun | pluie | 3.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 10° N | aucun | pluie | 3.2 | 4°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 3° N | aucun | pluie | 3.5 | 4°C |
| Cruas - Nuclear Spot | 13 | 30 | 6° N | 13h-17h | soleil | 0.1 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 349° N | aucun | pluie | 3.2 | 4°C |
| Nord du Pont de Chavanay | 8 | 20 | 349° N | aucun | pluie | 3.2 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 335° NNO | aucun | soleil-couvert | 0.4 | 3°C |
| Saint-Cyr-sur-le-Rhône | 8 | 20 | 342° NNO | aucun | soleil-couvert | 0.4 | 3°C |
| Saint-Romain-des-Iles | 8 | 15 | 304° NO | aucun | soleil-couvert | 0.1 | 3°C |
| Nord du Pont d'Arciat | 8 | 15 | 304° NO | aucun | soleil-couvert | 0.1 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 16 | 329° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 32° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 4 | 7 | 32° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 4 | 7 | 32° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 4 | 7 | 32° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 119° ESE | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 71° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 10 | 132° SE | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 13 | 216° SO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 9° N | 08h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 2° N | 10h-20h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 17 | 38 | 10° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 345° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 10 | 23 | 345° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 338° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 340° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 8 | 15 | 348° NNO | aucun | couvert | 0.3 | 3°C |
| Nord du Pont d'Arciat | 8 | 15 | 348° NNO | aucun | couvert | 0.3 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 19 | 339° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 20 | 224° SO | 08h-14h | pluie | 4.0 | 7°C |
| Plage d'Excenevex | 12 | 20 | 224° SO | 08h-14h | pluie | 4.0 | 7°C |
| Plage du Vengeron | 12 | 20 | 224° SO | 08h-14h | pluie | 4.0 | 7°C |
| Plage d'Hermance | 12 | 20 | 224° SO | 08h-14h | pluie | 4.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 180° S | aucun | pluie | 11.7 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 218° SO | aucun | pluie | 13.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 20 | 337° NNO | aucun | pluie | 9.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 24 | 355° N | aucun | pluie | 4.3 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 9 | 52° NE | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 333° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 5 | 18 | 349° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 16° NNE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 8 | 16° NNE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 13 | 299° ONO | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 4° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 8 | 17 | 290° ONO | aucun | pluie | 1.3 | 6°C |
| Nord du Pont d'Arciat | 8 | 17 | 290° ONO | aucun | pluie | 1.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 289° ONO | aucun | couvert | 0.7 | 3°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 21 | 225° SO | 14h-20h | pluie | 6.0 | 5°C |
| Plage d'Excenevex | 14 | 23 | 230° SO | 13h-20h | pluie | 4.9 | 6°C |
| Plage du Vengeron | 15 | 21 | 225° SO | 14h-20h | pluie | 6.0 | 5°C |
| Plage d'Hermance | 15 | 21 | 225° SO | 14h-20h | pluie | 6.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 16 | 141° SE | aucun | pluie | 4.9 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 214° SO | aucun | pluie | 4.7 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 18 | 341° NNO | aucun | pluie | 3.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 21 | 344° NNO | aucun | pluie | 3.5 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 13 | 177° S | aucun | couvert | 0.6 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 15 | 198° SSO | aucun | couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 6 | 16 | 17° NNE | aucun | couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 20 | 164° SSE | aucun | pluie | 1.9 | 7°C |
| Nord du Pont de Chavanay | 10 | 20 | 164° SSE | aucun | pluie | 1.9 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 165° SSE | 17h-20h | pluie | 1.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 18 | 162° SSE | aucun | pluie | 1.9 | 6°C |
| Saint-Romain-des-Iles | 10 | 21 | 179° S | 17h-20h | pluie | 4.4 | 6°C |
| Nord du Pont d'Arciat | 10 | 21 | 179° S | 17h-20h | pluie | 4.4 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 176° S | aucun | pluie | 3.5 | 6°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 214° SO | aucun | pluie | 7.2 | 7°C |
| Plage d'Excenevex | 12 | 30 | 234° SO | aucun | pluie | 7.9 | 6°C |
| Plage du Vengeron | 8 | 10 | 214° SO | aucun | pluie | 7.2 | 7°C |
| Plage d'Hermance | 8 | 10 | 214° SO | aucun | pluie | 7.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 16 | 179° S | aucun | pluie | 16.6 | 2°C |
| Lac du Bourget - Cap des Séselets | 6 | 21 | 218° SO | aucun | pluie | 9.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 328° NNO | aucun | pluie | 14.5 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 19 | 325° NO | aucun | pluie | 15.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 14° NNE | aucun | pluie | 5.5 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 25° NNE | aucun | pluie | 5.5 | 7°C |
| Cruas - Nuclear Spot | 11 | 22 | 6° N | 13h-16h | pluie | 1.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 20 | 10° N | aucun | pluie | 9.1 | 7°C |
| Nord du Pont de Chavanay | 6 | 20 | 10° N | aucun | pluie | 9.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 21 | 199° SSO | aucun | pluie | 9.7 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 21 | 347° NNO | aucun | pluie | 9.1 | 7°C |
| Saint-Romain-des-Iles | 11 | 19 | 356° N | aucun | pluie | 6.6 | 6°C |
| Nord du Pont d'Arciat | 11 | 19 | 356° N | aucun | pluie | 6.6 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 20 | 203° SSO | aucun | pluie | 7.8 | 6°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 195° SSO | 08h-18h | soleil-couvert | 0.6 | 5°C |
| Plage d'Excenevex | 17 | 23 | 191° S | 08h-20h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 14 | 19 | 195° SSO | 08h-18h | soleil-couvert | 0.6 | 5°C |
| Plage d'Hermance | 14 | 19 | 195° SSO | 08h-18h | soleil-couvert | 0.6 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 140° SE | aucun | couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 180° S | aucun | pluie | 1.8 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 18 | 345° NNO | aucun | pluie | 1.2 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 21 | 350° N | aucun | pluie | 1.2 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 49° NE | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 68° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 7 | 17 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 352° N | aucun | couvert | 0.7 | 6°C |
| Nord du Pont de Chavanay | 4 | 9 | 352° N | aucun | couvert | 0.7 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 314° NO | aucun | couvert | 0.1 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 321° NO | aucun | couvert | 0.7 | 5°C |
| Saint-Romain-des-Iles | 8 | 14 | 287° ONO | aucun | couvert | 0.3 | 5°C |
| Nord du Pont d'Arciat | 8 | 14 | 287° ONO | aucun | couvert | 0.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 11 | 317° NO | aucun | pluie | 3.8 | 5°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 19 | 225° SO | 08h-20h | pluie | 23.7 | 8°C |
| Plage d'Excenevex | 22 | 25 | 222° SO | 08h-20h | pluie | 21.2 | 8°C |
| Plage du Vengeron | 17 | 19 | 225° SO | 08h-20h | pluie | 23.7 | 8°C |
| Plage d'Hermance | 17 | 19 | 225° SO | 08h-20h | pluie | 23.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 18 | 137° SE | aucun | pluie | 24.6 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 14 | 203° SSO | aucun | pluie | 19.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 10 | 147° SSE | aucun | pluie | 9.6 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 138° SE | aucun | pluie | 9.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 179° S | aucun | pluie | 1.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 192° SSO | 08h-16h | couvert | 0.6 | 8°C |
| Cruas - Nuclear Spot | 6 | 14 | 183° S | aucun | pluie | 1.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 28 | 156° SSE | 08h-19h | couvert | 0.6 | 9°C |
| Nord du Pont de Chavanay | 13 | 28 | 156° SSE | 08h-19h | couvert | 0.6 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 28 | 167° SSE | 08h-20h | pluie | 2.1 | 9°C |
| Saint-Cyr-sur-le-Rhône | 13 | 27 | 164° SSE | 08h-19h | couvert | 0.6 | 9°C |
| Saint-Romain-des-Iles | 8 | 21 | 180° S | aucun | pluie | 11.8 | 9°C |
| Nord du Pont d'Arciat | 8 | 21 | 180° S | aucun | pluie | 11.8 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 30 | 196° SSO | 08h-20h | pluie | 2.7 | 9°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 11 | 77° ENE | aucun | pluie | 3.6 | 3°C |
| Plage d'Excenevex | 6 | 10 | 60° ENE | aucun | pluie | 1.2 | 3°C |
| Plage du Vengeron | 5 | 11 | 77° ENE | aucun | pluie | 3.6 | 3°C |
| Plage d'Hermance | 5 | 11 | 77° ENE | aucun | pluie | 3.6 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 12 | 324° NO | aucun | soleil-couvert | 0.6 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 12 | 360° N | aucun | soleil-couvert | 0.6 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 24 | 339° NNO | aucun | pluie | 1.8 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 25 | 339° NNO | aucun | pluie | 1.8 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 8° N | 08h-19h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 0° N | 08h-17h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 14 | 31 | 4° N | 08h-18h | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 347° NNO | 11h-14h | soleil-couvert | 0.6 | 4°C |
| Nord du Pont de Chavanay | 11 | 24 | 347° NNO | 11h-14h | soleil-couvert | 0.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 341° NNO | aucun | pluie | 1.8 | 4°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 343° NNO | 11h-15h | soleil-couvert | 0.9 | 4°C |
| Saint-Romain-des-Iles | 9 | 17 | 325° NO | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 9 | 17 | 325° NO | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 339° NNO | aucun | couvert | 0.6 | 3°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 14 | 214° SO | aucun | soleil-couvert | 0.1 | 2°C |
| Plage d'Excenevex | 11 | 16 | 233° SO | 11h-16h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 8 | 14 | 214° SO | aucun | soleil-couvert | 0.1 | 2°C |
| Plage d'Hermance | 8 | 14 | 214° SO | aucun | soleil-couvert | 0.1 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 270° O | aucun | soleil | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 238° OSO | aucun | pluie | 1.2 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 359° N | aucun | soleil-couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 358° N | aucun | soleil | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 11° N | aucun | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 1° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 9 | 20 | 9° N | aucun | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 46° NE | aucun | soleil-couvert | 0.6 | 2°C |
| Nord du Pont de Chavanay | 3 | 8 | 46° NE | aucun | soleil-couvert | 0.6 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 29° NNE | aucun | soleil-couvert | 0.7 | 2°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 35° NE | aucun | soleil-couvert | 0.7 | 2°C |
| Saint-Romain-des-Iles | 2 | 7 | 288° ONO | aucun | soleil-couvert | 0.1 | 2°C |
| Nord du Pont d'Arciat | 2 | 7 | 288° ONO | aucun | soleil-couvert | 0.1 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 302° ONO | aucun | pluie | 1.2 | 2°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 22° NNE | aucun | pluie | 2.4 | 1°C |
| Plage d'Excenevex | 11 | 14 | 18° NNE | aucun | pluie | 1.2 | 1°C |
| Plage du Vengeron | 8 | 10 | 22° NNE | aucun | pluie | 2.4 | 1°C |
| Plage d'Hermance | 8 | 10 | 22° NNE | aucun | pluie | 2.4 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 32° NNE | aucun | couvert | 0.6 | -2°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 189° S | aucun | pluie | 2.4 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 354° N | aucun | pluie | 1.3 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 22 | 347° NNO | aucun | soleil-couvert | 0.1 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 6° N | 15h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 11 | 26 | 357° N | aucun | soleil-couvert | 0.6 | 2°C |
| Cruas - Nuclear Spot | 12 | 29 | 15° NNE | 08h-20h | soleil-couvert | 0.6 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 346° NNO | 13h-16h | soleil-couvert | 0.4 | 2°C |
| Nord du Pont de Chavanay | 10 | 23 | 346° NNO | 13h-16h | soleil-couvert | 0.4 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 339° NNO | aucun | pluie | 1.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 344° NNO | 13h-16h | couvert | 0.4 | 2°C |
| Saint-Romain-des-Iles | 11 | 19 | 349° N | 12h-15h | couvert | 0.2 | 2°C |
| Nord du Pont d'Arciat | 11 | 19 | 349° N | 12h-15h | couvert | 0.2 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 341° NNO | aucun | pluie | 1.8 | 1°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 21 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Plage d'Excenevex | 16 | 22 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Plage du Vengeron | 15 | 21 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Plage d'Hermance | 15 | 21 | 27° NNE | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 9° N | aucun | couvert | 0.0 | -3°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 29° NNE | aucun | couvert | 0.0 | -1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 10° N | aucun | couvert | 0.0 | -6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 359° N | aucun | couvert | 0.0 | -5°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 9° N | 08h-20h | soleil-couvert | 0.0 | 1°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 6° N | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Cruas - Nuclear Spot | 17 | 37 | 16° NNE | 08h-20h | soleil | 0.0 | 1°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 352° N | 08h-16h | soleil-couvert | 0.0 | 0°C |
| Nord du Pont de Chavanay | 11 | 24 | 352° N | 08h-16h | soleil-couvert | 0.0 | 0°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 352° N | aucun | soleil-couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 350° N | 10h-15h | soleil-couvert | 0.0 | 0°C |
| Saint-Romain-des-Iles | 11 | 20 | 4° N | 12h-15h | soleil | 0.0 | 0°C |
| Nord du Pont d'Arciat | 11 | 20 | 4° N | 12h-15h | soleil | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 352° N | aucun | soleil | 0.0 | 0°C |

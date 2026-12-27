# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 27/12/2026 22:29 (Europe/Paris)
- Fichiers générés le : 2026-12-27T22:32:05+01:00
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

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 204° SSO | aucun | couvert | 0.2 | 8°C |
| Plage d'Excenevex | 9 | 13 | 191° S | aucun | pluie | 1.0 | 8°C |
| Plage du Vengeron | 8 | 12 | 181° S | aucun | couvert | 0.2 | 8°C |
| Plage d'Hermance | 9 | 12 | 204° SSO | aucun | couvert | 0.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 0 | 333° NNO | aucun | pluie | 0.8 | 8°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 20° NNE | aucun | couvert | 0.6 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 42 | 353° N | 09h-20h | couvert | 0.2 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 22 | 39 | 3° N | 10h-20h | couvert | 0.2 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 27 | 359° N | 08h-19h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 23 | 342° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 13 | 30 | 14° NNE | 10h-17h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 7° N | aucun | soleil-couvert | 0.6 | 10°C |
| Nord du Pont de Chavanay | 8 | 15 | 12° NNE | aucun | couvert | 0.5 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 343° NNO | aucun | couvert | 0.3 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 30° NNE | aucun | couvert | 0.2 | 9°C |
| Saint-Romain-des-Iles | 5 | 7 | 167° SSE | aucun | pluie | 1.1 | 9°C |
| Nord du Pont d'Arciat | 9 | 14 | 307° NO | aucun | pluie | 1.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 31° NNE | aucun | couvert | 0.2 | 8°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 237° OSO | 10h-13h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 13 | 245° OSO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 6 | 9 | 157° SSE | aucun | couvert | 0.1 | 8°C |
| Plage d'Hermance | 8 | 12 | 247° OSO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 6 | 348° NNO | aucun | couvert | 0.5 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 6 | 150° SSE | aucun | couvert | 0.1 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 37 | 357° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 28 | 350° N | 11h-20h | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 25 | 7° N | 08h-20h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 12° NNE | aucun | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 14 | 29 | 17° NNE | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 351° N | aucun | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 9 | 17 | 332° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 329° NNO | aucun | couvert | 0.3 | 11°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 360° N | aucun | couvert | 0.2 | 11°C |
| Saint-Romain-des-Iles | 7 | 12 | 286° ONO | aucun | couvert | 0.3 | 10°C |
| Nord du Pont d'Arciat | 6 | 12 | 313° NO | aucun | couvert | 0.5 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 317° NO | aucun | couvert | 0.3 | 9°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 207° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 5 | 6 | 213° SSO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 8 | 11 | 207° SSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 6 | 8 | 192° SSO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 25° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 6° N | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 18 | 26° NNE | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 12 | 334° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 13° NNE | 08h-17h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 20° NNE | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 31 | 15° NNE | 08h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 347° NNO | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 9 | 16 | 309° NO | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 339° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 358° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 6 | 10 | 311° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 7 | 11 | 308° NO | aucun | soleil-couvert | 0.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 335° NNO | aucun | soleil-couvert | 0.0 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 214° SO | 14h-20h | couvert | 0.0 | 10°C |
| Plage d'Excenevex | 14 | 19 | 226° SO | aucun | couvert | 0.0 | 10°C |
| Plage du Vengeron | 14 | 19 | 200° SSO | 14h-20h | couvert | 0.0 | 10°C |
| Plage d'Hermance | 14 | 22 | 197° SSO | 15h-20h | couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 21° NNE | aucun | couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 51° NE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 35 | 173° S | 10h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 148° SSE | 14h-18h | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 26 | 198° SSO | 10h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 16 | 28 | 192° SSO | 10h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 14 | 193° SSO | aucun | couvert | 0.1 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 28 | 169° S | 12h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 16 | 28 | 169° S | 12h-20h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 33 | 188° S | 10h-20h | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 17 | 33 | 188° S | 10h-20h | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 8 | 12 | 190° S | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 8 | 12 | 190° S | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 20 | 34 | 195° SSO | 15h-20h | couvert | 0.0 | 9°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 23 | 36 | 217° SO | 08h-20h | pluie | 2.5 | 7°C |
| Plage d'Excenevex | 20 | 33 | 218° SO | 08h-20h | pluie | 3.0 | 6°C |
| Plage du Vengeron | 18 | 26 | 213° SSO | 08h-14h | pluie | 2.3 | 7°C |
| Plage d'Hermance | 19 | 31 | 217° SO | 08h-16h | pluie | 3.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 19 | 226° SO | aucun | pluie | 3.9 | 6°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 172° S | aucun | soleil-couvert | 0.4 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 23 | 159° SSE | 09h-12h | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 15 | 127° SE | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 16 | 185° S | aucun | soleil-couvert | 0.5 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 191° S | aucun | soleil-couvert | 0.7 | 10°C |
| Cruas - Nuclear Spot | 7 | 12 | 173° S | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 155° SSE | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 9 | 15 | 155° SSE | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 16 | 174° S | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 9 | 16 | 174° S | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 9 | 13 | 179° S | aucun | soleil-couvert | 0.1 | 9°C |
| Nord du Pont d'Arciat | 9 | 13 | 179° S | aucun | soleil-couvert | 0.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 184° S | aucun | couvert | 0.6 | 9°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 27 | 39 | 216° SO | 08h-20h | pluie | 2.9 | 6°C |
| Plage d'Excenevex | 18 | 24 | 217° SO | 08h-20h | pluie | 2.4 | 6°C |
| Plage du Vengeron | 17 | 24 | 213° SSO | 08h-19h | pluie | 2.4 | 6°C |
| Plage d'Hermance | 18 | 28 | 217° SO | 10h-17h | couvert | 0.9 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 15 | 131° SE | aucun | orage | 4.7 | 6°C |
| Lac du Bourget - Cap des Séselets | 12 | 17 | 138° SE | 12h-15h | couvert | 0.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 23 | 45 | 165° SSE | 10h-20h | pluie | 2.4 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 136° SE | 12h-19h | pluie | 5.9 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 30 | 170° S | 14h-20h | pluie | 2.4 | 8°C |
| La Roche-de-Glun - Base Nautique | 16 | 31 | 179° S | 09h-20h | pluie | 3.4 | 7°C |
| Cruas - Nuclear Spot | 13 | 29 | 175° S | 13h-20h | pluie | 1.4 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 29 | 176° S | 11h-20h | pluie | 3.2 | 6°C |
| Nord du Pont de Chavanay | 14 | 29 | 176° S | 11h-20h | pluie | 3.2 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 31 | 172° S | 11h-20h | pluie | 2.2 | 6°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 175° S | 11h-20h | pluie | 3.1 | 6°C |
| Saint-Romain-des-Iles | 15 | 24 | 177° S | 11h-14h | couvert | 0.5 | 5°C |
| Nord du Pont d'Arciat | 15 | 24 | 177° S | 11h-14h | couvert | 0.5 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 30 | 180° S | 09h-20h | pluie | 2.8 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Plage d'Excenevex | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Plage du Vengeron | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Plage d'Hermance | 17 | 27 | 227° SO | 08h-20h | pluie | 23.6 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 20 | 145° SE | aucun | orage | 34.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 10 | 24 | 174° S | aucun | orage | 42.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 24 | 148° SSE | aucun | orage | 29.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 19 | 155° SSE | aucun | orage | 34.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 21 | 25° NNE | aucun | pluie | 1.2 | 4°C |
| La Roche-de-Glun - Base Nautique | 6 | 17 | 16° NNE | aucun | pluie | 1.8 | 4°C |
| Cruas - Nuclear Spot | 6 | 19 | 18° NNE | aucun | soleil-couvert | 0.9 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 23 | 334° NNO | aucun | pluie | 1.8 | 4°C |
| Nord du Pont de Chavanay | 9 | 23 | 334° NNO | aucun | pluie | 1.8 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 24 | 324° NO | 11h-16h | soleil-couvert | 0.6 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 23 | 329° NNO | aucun | pluie | 1.2 | 4°C |
| Saint-Romain-des-Iles | 13 | 25 | 312° NO | 08h-18h | soleil-couvert | 0.5 | 3°C |
| Nord du Pont d'Arciat | 13 | 25 | 312° NO | 08h-18h | soleil-couvert | 0.5 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 24 | 314° NO | aucun | pluie | 2.7 | 3°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Plage d'Excenevex | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Plage du Vengeron | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Plage d'Hermance | 11 | 20 | 249° OSO | aucun | pluie | 12.3 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 163° SSE | aucun | orage | 20.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 6 | 14 | 147° SSE | aucun | orage | 19.7 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 22 | 326° NO | aucun | pluie | 9.4 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 19 | 347° NNO | aucun | pluie | 6.8 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 358° N | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 3 | 11 | 3° N | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 7 | 14 | 359° N | aucun | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 15 | 328° NNO | aucun | soleil-couvert | 0.6 | 3°C |
| Nord du Pont de Chavanay | 2 | 15 | 328° NNO | aucun | soleil-couvert | 0.6 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 171° S | aucun | pluie | 1.2 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 16 | 323° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 8 | 14 | 289° ONO | aucun | soleil-couvert | 0.6 | 2°C |
| Nord du Pont d'Arciat | 8 | 14 | 289° ONO | aucun | soleil-couvert | 0.6 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 324° NO | aucun | soleil-couvert | 0.6 | 1°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 29° NNE | aucun | soleil | 0.0 | 1°C |
| Plage d'Excenevex | 4 | 9 | 28° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Plage du Vengeron | 5 | 9 | 29° NNE | aucun | soleil | 0.0 | 1°C |
| Plage d'Hermance | 5 | 9 | 29° NNE | aucun | soleil | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 77° ENE | aucun | soleil | 0.0 | -5°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 21° NNE | aucun | soleil-couvert | 0.0 | -2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 174° S | aucun | soleil-couvert | 0.0 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 190° S | aucun | soleil-couvert | 0.0 | -6°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 26 | 12° NNE | 11h-15h | soleil | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 1° N | aucun | soleil | 0.0 | 2°C |
| Cruas - Nuclear Spot | 10 | 25 | 19° NNE | 09h-15h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 9° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 6 | 15 | 9° N | aucun | soleil-couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 358° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 3° N | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 2 | 7 | 2° N | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 7 | 2° N | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 359° N | aucun | soleil-couvert | 0.0 | 1°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 249° OSO | 15h-20h | pluie | 0.6 | 4°C |
| Plage d'Excenevex | 13 | 17 | 252° OSO | 17h-20h | pluie | 0.5 | 3°C |
| Plage du Vengeron | 14 | 19 | 249° OSO | 15h-20h | pluie | 0.6 | 4°C |
| Plage d'Hermance | 14 | 19 | 249° OSO | 15h-20h | pluie | 0.6 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 177° S | aucun | pluie | 0.8 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 12° NNE | aucun | pluie | 0.6 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 20 | 159° SSE | aucun | couvert | 0.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 157° SSE | aucun | couvert | 0.4 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 191° S | aucun | pluie | 0.6 | 4°C |
| La Roche-de-Glun - Base Nautique | 13 | 29 | 195° SSO | 13h-20h | pluie | 0.8 | 4°C |
| Cruas - Nuclear Spot | 6 | 16 | 207° SSO | aucun | pluie | 0.8 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 181° S | 14h-20h | pluie | 0.7 | 4°C |
| Nord du Pont de Chavanay | 13 | 29 | 181° S | 14h-20h | pluie | 0.7 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 35 | 174° S | 13h-20h | pluie | 0.8 | 4°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 175° S | 13h-20h | pluie | 0.8 | 4°C |
| Saint-Romain-des-Iles | 13 | 24 | 182° S | 16h-20h | pluie | 1.0 | 2°C |
| Nord du Pont d'Arciat | 13 | 24 | 182° S | 16h-20h | pluie | 1.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 32 | 185° S | 15h-20h | pluie | 0.6 | 4°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 227° SO | 08h-11h | pluie | 7.2 | 7°C |
| Plage d'Excenevex | 12 | 19 | 219° SO | 08h-17h | pluie | 16.4 | 8°C |
| Plage du Vengeron | 12 | 18 | 227° SO | 08h-11h | pluie | 7.2 | 7°C |
| Plage d'Hermance | 12 | 18 | 227° SO | 08h-11h | pluie | 7.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 14 | 142° SE | aucun | pluie | 24.7 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 185° S | aucun | pluie | 30.5 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 155° SSE | aucun | pluie | 32.1 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 136° SE | aucun | pluie | 30.1 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 179° S | aucun | pluie | 8.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 195° SSO | 08h-11h | pluie | 4.4 | 7°C |
| Cruas - Nuclear Spot | 5 | 14 | 200° SSO | aucun | pluie | 6.1 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 26 | 169° S | aucun | pluie | 11.1 | 7°C |
| Nord du Pont de Chavanay | 12 | 26 | 169° S | aucun | pluie | 11.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 31 | 167° SSE | aucun | pluie | 14.2 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 27 | 167° SSE | aucun | pluie | 11.7 | 6°C |
| Saint-Romain-des-Iles | 5 | 16 | 183° S | aucun | pluie | 23.9 | 5°C |
| Nord du Pont d'Arciat | 5 | 16 | 183° S | aucun | pluie | 23.9 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 28 | 185° S | aucun | pluie | 19.8 | 6°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 23 | 187° S | 10h-19h | pluie | 7.8 | 9°C |
| Plage d'Excenevex | 23 | 30 | 201° SSO | 08h-20h | pluie | 7.8 | 11°C |
| Plage du Vengeron | 17 | 23 | 187° S | 10h-19h | pluie | 7.8 | 9°C |
| Plage d'Hermance | 17 | 23 | 187° S | 10h-19h | pluie | 7.8 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 101° E | aucun | pluie | 11.4 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 173° S | aucun | pluie | 11.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 14 | 358° N | aucun | pluie | 15.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 15 | 337° NNO | aucun | pluie | 12.6 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 22° NNE | aucun | couvert | 0.0 | 13°C |
| La Roche-de-Glun - Base Nautique | 5 | 10 | 197° SSO | aucun | couvert | 0.0 | 13°C |
| Cruas - Nuclear Spot | 3 | 11 | 323° NO | aucun | soleil-couvert | 0.0 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 138° SE | aucun | couvert | 0.6 | 13°C |
| Nord du Pont de Chavanay | 3 | 7 | 138° SE | aucun | couvert | 0.6 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 184° S | aucun | pluie | 1.8 | 12°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 165° SSE | aucun | couvert | 0.6 | 12°C |
| Saint-Romain-des-Iles | 10 | 19 | 267° O | aucun | pluie | 3.6 | 12°C |
| Nord du Pont d'Arciat | 10 | 19 | 267° O | aucun | pluie | 3.6 | 12°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 258° OSO | aucun | pluie | 3.6 | 12°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 230° SO | 08h-20h | pluie | 5.1 | 10°C |
| Plage d'Excenevex | 17 | 24 | 228° SO | 08h-20h | pluie | 2.6 | 10°C |
| Plage du Vengeron | 13 | 19 | 230° SO | 08h-20h | pluie | 5.1 | 10°C |
| Plage d'Hermance | 13 | 19 | 230° SO | 08h-20h | pluie | 5.1 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 126° SE | aucun | pluie | 5.4 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 208° SSO | aucun | pluie | 6.2 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 7 | 143° SE | aucun | pluie | 1.5 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 159° SSE | aucun | soleil-couvert | 0.1 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 11 | 184° S | aucun | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 3 | 10 | 163° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 3 | 9 | 198° SSO | aucun | soleil-couvert | 0.0 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 142° SE | aucun | couvert | 0.6 | 12°C |
| Nord du Pont de Chavanay | 6 | 15 | 142° SE | aucun | couvert | 0.6 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 156° SSE | aucun | couvert | 0.7 | 12°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 142° SE | aucun | couvert | 0.6 | 12°C |
| Saint-Romain-des-Iles | 10 | 18 | 181° S | aucun | pluie | 3.3 | 11°C |
| Nord du Pont d'Arciat | 10 | 18 | 181° S | aucun | pluie | 3.3 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 17 | 182° S | aucun | pluie | 7.9 | 11°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 237° OSO | aucun | pluie | 6.1 | 9°C |
| Plage d'Excenevex | 3 | 4 | 200° SSO | aucun | pluie | 5.4 | 9°C |
| Plage du Vengeron | 6 | 7 | 237° OSO | aucun | pluie | 6.1 | 9°C |
| Plage d'Hermance | 6 | 7 | 237° OSO | aucun | pluie | 6.1 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 15 | 134° SE | aucun | pluie | 1.2 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 222° SO | aucun | couvert | 0.6 | 12°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 156° SSE | aucun | couvert | 0.6 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 180° S | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 9 | 194° SSO | aucun | couvert | 0.0 | 13°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 167° SSE | aucun | couvert | 0.0 | 13°C |
| Cruas - Nuclear Spot | 2 | 6 | 264° O | aucun | soleil-couvert | 0.0 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 171° S | aucun | couvert | 0.0 | 13°C |
| Nord du Pont de Chavanay | 3 | 10 | 171° S | aucun | couvert | 0.0 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 196° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 170° S | aucun | couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 4 | 6 | 210° SSO | aucun | pluie | 3.7 | 9°C |
| Nord du Pont d'Arciat | 4 | 6 | 210° SSO | aucun | pluie | 3.7 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 14 | 27° NNE | aucun | couvert | 0.0 | 11°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 211° SSO | aucun | pluie | 6.6 | 7°C |
| Plage d'Excenevex | 12 | 19 | 221° SO | aucun | pluie | 4.8 | 7°C |
| Plage du Vengeron | 9 | 13 | 211° SSO | aucun | pluie | 6.6 | 7°C |
| Plage d'Hermance | 9 | 13 | 211° SSO | aucun | pluie | 6.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 18 | 276° O | aucun | pluie | 4.2 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 17 | 319° NO | aucun | pluie | 2.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 342° NNO | aucun | pluie | 5.4 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 24 | 340° NNO | aucun | pluie | 6.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 35 | 7° N | 11h-20h | soleil-couvert | 0.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 3° N | 11h-18h | soleil-couvert | 0.3 | 8°C |
| Cruas - Nuclear Spot | 15 | 34 | 12° NNE | 11h-20h | soleil-couvert | 0.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 27 | 346° NNO | aucun | soleil-couvert | 0.6 | 8°C |
| Nord du Pont de Chavanay | 11 | 27 | 346° NNO | aucun | soleil-couvert | 0.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 29 | 338° NNO | aucun | soleil-couvert | 0.6 | 7°C |
| Saint-Cyr-sur-le-Rhône | 11 | 28 | 341° NNO | aucun | soleil-couvert | 0.6 | 7°C |
| Saint-Romain-des-Iles | 9 | 28 | 318° NO | aucun | soleil-couvert | 0.6 | 7°C |
| Nord du Pont d'Arciat | 9 | 28 | 318° NO | aucun | soleil-couvert | 0.6 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 28 | 339° NNO | aucun | pluie | 4.8 | 7°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 212° SSO | aucun | couvert | 0.0 |  |
| Plage d'Excenevex | 4 | 6 | 213° SSO | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 7 | 9 | 212° SSO | aucun | couvert | 0.0 |  |
| Plage d'Hermance | 7 | 9 | 212° SSO | aucun | couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 176° S | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 234° SO | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 177° S | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 189° S | aucun | couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 15 | 8° N | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 2 | 7 | 112° ESE | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 5 | 20 | 10° N | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 67° ENE | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 2 | 7 | 67° ENE | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 4 | 196° SSO | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 65° ENE | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 3 | 5 | 233° SO | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 3 | 5 | 233° SO | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 139° SE | aucun | couvert | 0.0 |  |

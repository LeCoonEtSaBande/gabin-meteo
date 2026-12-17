# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 17/12/2026 22:23 (Europe/Paris)
- Fichiers générés le : 2026-12-17T22:26:49+01:00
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
| Plage de la pointe - Messery | 8 | 10 | 103° ESE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 9 | 12 | 84° E | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 8 | 35° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 9 | 12 | 80° E | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 341° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 137° SE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 41 | 193° SSO | 08h-20h | couvert | 0.3 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 0 | 180° S | 12h-16h | couvert | 0.0 | 13°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 20 | 211° SSO | 09h-16h | couvert | 0.0 | 14°C |
| La Roche-de-Glun - Base Nautique | 12 | 28 | 181° S | 13h-16h | couvert | 0.0 | 14°C |
| Cruas - Nuclear Spot | 10 | 20 | 193° SSO | aucun | couvert | 0.6 | 14°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 183° S | 08h-20h | couvert | 0.2 | 14°C |
| Nord du Pont de Chavanay | 17 | 30 | 189° S | 08h-20h | couvert | 0.1 | 14°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 25 | 168° SSE | aucun | soleil-couvert | 0.0 | 14°C |
| Saint-Cyr-sur-le-Rhône | 13 | 29 | 189° S | 11h-17h | couvert | 0.0 | 14°C |
| Saint-Romain-des-Iles | 12 | 22 | 175° S | aucun | soleil-couvert | 0.0 | 13°C |
| Nord du Pont d'Arciat | 10 | 14 | 157° SSE | aucun | soleil-couvert | 0.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 16 | 184° S | aucun | soleil-couvert | 0.0 | 12°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 12 | 184° S | aucun | pluie | 1.8 | 6°C |
| Plage d'Excenevex | 12 | 18 | 227° SO | aucun | couvert | 0.7 | 7°C |
| Plage du Vengeron | 12 | 16 | 221° SO | 17h-20h | pluie | 1.1 | 6°C |
| Plage d'Hermance | 14 | 19 | 221° SO | aucun | pluie | 1.7 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 10 | 352° N | aucun | couvert | 0.7 | 9°C |
| Lac du Bourget - Cap des Séselets | 6 | 9 | 14° NNE | aucun | pluie | 1.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 23 | 46 | 180° S | 08h-20h | pluie | 1.3 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 216° SO | aucun | couvert | 0.2 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 195° SSO | 10h-15h | pluie | 7.4 | 12°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 169° S | aucun | pluie | 5.9 | 12°C |
| Cruas - Nuclear Spot | 8 | 18 | 191° S | aucun | orage | 13.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 180° S | 09h-12h | couvert | 0.3 | 13°C |
| Nord du Pont de Chavanay | 12 | 22 | 187° S | aucun | couvert | 0.2 | 13°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 27 | 170° S | 10h-13h | couvert | 0.0 | 13°C |
| Saint-Cyr-sur-le-Rhône | 11 | 25 | 193° SSO | 10h-14h | soleil-couvert | 0.2 | 13°C |
| Saint-Romain-des-Iles | 13 | 21 | 178° S | 11h-15h | soleil-couvert | 0.3 | 12°C |
| Nord du Pont d'Arciat | 13 | 20 | 185° S | 12h-15h | soleil-couvert | 0.2 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 24 | 189° S | 12h-16h | couvert | 0.2 | 12°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 21 | 226° SO | 09h-12h | pluie | 4.2 | 9°C |
| Plage d'Excenevex | 11 | 15 | 237° OSO | 08h-12h | pluie | 3.7 | 8°C |
| Plage du Vengeron | 10 | 12 | 230° SO | aucun | orage | 19.8 | 9°C |
| Plage d'Hermance | 12 | 19 | 224° SO | aucun | orage | 19.4 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 14 | 131° SE | aucun | pluie | 6.4 | 11°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 202° SSO | aucun | orage | 20.6 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 22 | 45 | 166° SSE | 08h-20h | orage | 18.6 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 20 | 149° SSE | aucun | pluie | 4.2 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 25 | 201° SSO | 08h-16h | pluie | 3.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 12 | 30 | 183° S | 10h-16h | pluie | 2.8 | 12°C |
| Cruas - Nuclear Spot | 13 | 25 | 198° SSO | aucun | orage | 17.1 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 30 | 179° S | 08h-16h | pluie | 2.5 | 12°C |
| Nord du Pont de Chavanay | 16 | 29 | 181° S | 08h-16h | pluie | 3.1 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 43 | 171° S | 08h-17h | orage | 7.3 | 12°C |
| Saint-Cyr-sur-le-Rhône | 16 | 36 | 196° SSO | 08h-16h | pluie | 3.3 | 12°C |
| Saint-Romain-des-Iles | 18 | 29 | 181° S | 08h-15h | orage | 7.9 | 11°C |
| Nord du Pont d'Arciat | 22 | 33 | 183° S | 08h-15h | orage | 8.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 25 | 42 | 190° S | 08h-17h | orage | 4.9 | 12°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 20 | 242° OSO | 11h-17h | pluie | 1.1 | 10°C |
| Plage d'Excenevex | 12 | 16 | 251° OSO | 12h-16h | pluie | 1.0 | 10°C |
| Plage du Vengeron | 13 | 16 | 198° SSO | 12h-18h | pluie | 1.5 | 10°C |
| Plage d'Hermance | 12 | 16 | 237° OSO | aucun | pluie | 2.1 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 16 | 126° SE | aucun | pluie | 3.8 | 10°C |
| Lac du Bourget - Cap des Séselets | 12 | 18 | 170° S | aucun | pluie | 4.1 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 32 | 174° S | 08h-15h | pluie | 3.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 146° SE | aucun | pluie | 3.8 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 22 | 188° S | 09h-16h | couvert | 0.2 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 25 | 186° S | 08h-16h | pluie | 0.7 | 9°C |
| Cruas - Nuclear Spot | 10 | 17 | 197° SSO | aucun | pluie | 4.5 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 26 | 172° S | 09h-16h | couvert | 0.5 | 9°C |
| Nord du Pont de Chavanay | 15 | 26 | 172° S | 09h-16h | couvert | 0.5 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 32 | 186° S | 08h-17h | couvert | 0.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 16 | 32 | 186° S | 08h-17h | couvert | 0.6 | 8°C |
| Saint-Romain-des-Iles | 16 | 24 | 180° S | 08h-14h | couvert | 0.3 | 9°C |
| Nord du Pont d'Arciat | 16 | 24 | 180° S | 08h-14h | couvert | 0.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 19 | 32 | 189° S | 08h-17h | pluie | 1.2 | 8°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 13 | 195° SSO | 10h-13h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 9 | 13 | 203° SSO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 10 | 13 | 204° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 8 | 12 | 190° S | aucun | couvert | 0.4 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 63° ENE | aucun | couvert | 0.6 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 288° ONO | aucun | soleil-couvert | 0.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 22 | 8° N | 08h-18h | pluie | 1.8 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 20 | 7° N | 10h-15h | soleil-couvert | 0.4 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 15 | 13° NNE | aucun | soleil-couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 12 | 22° NNE | aucun | soleil-couvert | 0.2 | 8°C |
| Cruas - Nuclear Spot | 11 | 22 | 16° NNE | 11h-15h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 3° N | aucun | soleil-couvert | 0.4 | 8°C |
| Nord du Pont de Chavanay | 6 | 14 | 3° N | aucun | soleil-couvert | 0.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 348° NNO | aucun | pluie | 1.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 348° NNO | aucun | pluie | 1.1 | 7°C |
| Saint-Romain-des-Iles | 8 | 17 | 320° NO | aucun | pluie | 1.0 | 8°C |
| Nord du Pont d'Arciat | 8 | 17 | 320° NO | aucun | pluie | 1.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 121° ESE | aucun | soleil-couvert | 0.5 | 8°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 20 | 215° SO | 08h-14h | pluie | 1.7 | 6°C |
| Plage d'Excenevex | 12 | 16 | 213° SSO | aucun | pluie | 1.4 | 6°C |
| Plage du Vengeron | 10 | 15 | 208° SSO | aucun | pluie | 1.2 | 5°C |
| Plage d'Hermance | 10 | 15 | 179° S | aucun | pluie | 1.3 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 10 | 332° NNO | aucun | pluie | 11.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 349° N | aucun | pluie | 5.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 34 | 358° N | 09h-20h | orage | 32.7 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 18 | 32 | 6° N | 12h-20h | pluie | 5.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 34 | 4° N | 12h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 352° N | 12h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 16 | 34 | 7° N | 13h-20h | soleil-couvert | 0.1 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 330° NNO | 11h-20h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 14 | 31 | 330° NNO | 11h-20h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 319° NO | 10h-17h | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 326° NO | 11h-19h | couvert | 0.3 | 6°C |
| Saint-Romain-des-Iles | 14 | 26 | 310° NO | 08h-18h | couvert | 0.3 | 5°C |
| Nord du Pont d'Arciat | 14 | 26 | 310° NO | 08h-18h | couvert | 0.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 320° NO | 11h-16h | couvert | 0.6 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 19° NNE | aucun | couvert | 0.1 | 8°C |
| Plage d'Excenevex | 5 | 7 | 19° NNE | aucun | couvert | 0.1 | 8°C |
| Plage du Vengeron | 5 | 7 | 19° NNE | aucun | couvert | 0.1 | 8°C |
| Plage d'Hermance | 5 | 7 | 19° NNE | aucun | couvert | 0.1 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 315° NO | aucun | couvert | 0.4 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 39° NE | aucun | couvert | 0.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 13 | 328° NNO | aucun | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 15 | 4° N | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 35 | 2° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 29 | 358° N | 08h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 18 | 41 | 16° NNE | 08h-20h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 350° N | 10h-18h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 24 | 350° N | 10h-18h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 339° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 343° NNO | 11h-16h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 8 | 15 | 324° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 8 | 15 | 324° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 19 | 339° NNO | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 29 | 36° NE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 18 | 29 | 36° NE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 18 | 29 | 36° NE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 18 | 29 | 36° NE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 10 | 350° N | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 5 | 11 | 347° NNO | aucun | couvert | 0.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 14 | 324° NO | aucun | couvert | 0.3 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 14 | 356° N | aucun | couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 34 | 10° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 13 | 29 | 5° N | 08h-18h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 15 | 34 | 17° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 21 | 355° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 10 | 21 | 355° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 347° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 347° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 5 | 11 | 334° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 5 | 11 | 334° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 16 | 339° NNO | aucun | soleil-couvert | 0.0 | 5°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 3° N | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 3 | 5 | 93° E | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 4 | 3° N | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 2 | 4 | 3° N | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 68° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 41° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 9 | 171° S | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 11 | 188° S | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 31 | 11° N | 08h-18h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 25 | 10° N | 10h-16h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 13 | 30 | 18° NNE | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 13° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 7 | 16 | 13° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 358° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 3° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 6 | 304° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 3 | 6 | 304° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 355° N | aucun | soleil-couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 9 | 41° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 8 | 47° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 5 | 9 | 41° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 9 | 41° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 47° NE | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 23° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 202° SSO | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 207° SSO | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 22 | 18° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 8 | 19 | 11° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 10 | 27 | 26° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 14 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 5 | 14 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 347° NNO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 7° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 2 | 7 | 319° NO | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 2 | 7 | 319° NO | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 1° N | aucun | couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 182° S | aucun | soleil-couvert | 0.0 | 11°C |
| Plage d'Excenevex | 4 | 4 | 128° SE | aucun | soleil-couvert | 0.0 | 11°C |
| Plage du Vengeron | 4 | 5 | 182° S | aucun | soleil-couvert | 0.0 | 11°C |
| Plage d'Hermance | 4 | 5 | 182° S | aucun | soleil-couvert | 0.0 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 111° ESE | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 297° ONO | aucun | soleil | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 176° S | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 180° S | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 8 | 15° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 1 | 8 | 295° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 2 | 8 | 62° ENE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 22° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 2 | 7 | 22° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 90° E | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 95° E | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 2 | 7 | 83° E | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 2 | 7 | 83° E | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 317° NO | aucun | soleil-couvert | 0.0 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 229° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 3 | 4 | 177° S | aucun | soleil-couvert | 0.0 | 10°C |
| Plage du Vengeron | 4 | 5 | 229° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 4 | 5 | 229° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 5 | 132° SE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 248° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 185° S | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 200° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 185° S | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 190° S | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 3 | 11 | 210° SSO | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 159° SSE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 3 | 9 | 159° SSE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 159° SSE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 8 | 153° SSE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 7 | 131° SE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 7 | 131° SE | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 164° SSE | aucun | couvert | 0.0 | 3°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 236° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 9 | 220° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 7 | 12 | 236° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 7 | 12 | 236° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 120° ESE | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 287° ONO | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 20 | 177° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 18 | 182° S | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 176° S | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 187° S | 13h-20h | couvert | 0.6 | 10°C |
| Cruas - Nuclear Spot | 12 | 27 | 171° S | aucun | pluie | 1.9 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 32 | 184° S | 08h-20h | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 14 | 32 | 184° S | 08h-20h | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 37 | 174° S | 08h-20h | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 16 | 33 | 178° S | 08h-20h | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 12 | 22 | 173° S | 13h-20h | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 12 | 22 | 173° S | 13h-20h | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 27 | 184° S | 09h-20h | soleil-couvert | 0.0 | 10°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 231° SO | aucun | pluie | 1.9 | 8°C |
| Plage d'Excenevex | 3 | 6 | 136° SE | aucun | pluie | 2.0 | 8°C |
| Plage du Vengeron | 6 | 7 | 231° SO | aucun | pluie | 1.9 | 8°C |
| Plage d'Hermance | 6 | 7 | 231° SO | aucun | pluie | 1.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 13 | 140° SE | aucun | pluie | 1.8 | 5°C |
| Lac du Bourget - Cap des Séselets | 1 | 11 | 240° OSO | aucun | pluie | 2.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 24 | 175° S | aucun | pluie | 6.7 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 24 | 172° S | aucun | pluie | 10.1 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 25 | 188° S | aucun | pluie | 11.2 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 29 | 190° S | 08h-11h | couvert | 0.8 | 9°C |
| Cruas - Nuclear Spot | 12 | 34 | 161° SSE | 08h-20h | pluie | 12.5 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 37 | 185° S | 08h-16h | pluie | 7.2 | 9°C |
| Nord du Pont de Chavanay | 14 | 37 | 185° S | 08h-16h | pluie | 7.2 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 44 | 174° S | 08h-17h | orage | 12.6 | 10°C |
| Saint-Cyr-sur-le-Rhône | 16 | 38 | 179° S | 08h-16h | pluie | 7.8 | 9°C |
| Saint-Romain-des-Iles | 16 | 29 | 182° S | 08h-16h | pluie | 1.8 | 10°C |
| Nord du Pont d'Arciat | 16 | 29 | 182° S | 08h-16h | pluie | 1.8 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 37 | 178° S | 08h-20h | pluie | 14.3 | 10°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 38° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 7 | 12 | 33° NNE | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 8 | 12 | 38° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 8 | 12 | 38° NE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 50° NE | aucun | couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 7 | 17 | 30° NNE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 28 | 187° S | aucun | pluie | 22.2 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 24 | 190° S | aucun | pluie | 27.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 28 | 165° SSE | 08h-14h | pluie | 13.9 | 11°C |
| La Roche-de-Glun - Base Nautique | 17 | 34 | 190° S | 08h-20h | pluie | 22.9 | 11°C |
| Cruas - Nuclear Spot | 14 | 38 | 159° SSE | 08h-17h | pluie | 24.4 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 39 | 177° S | aucun | pluie | 19.9 | 10°C |
| Nord du Pont de Chavanay | 10 | 39 | 177° S | aucun | pluie | 19.9 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 33 | 165° SSE | 11h-20h | pluie | 12.9 | 10°C |
| Saint-Cyr-sur-le-Rhône | 13 | 38 | 176° S | 11h-20h | pluie | 14.4 | 10°C |
| Saint-Romain-des-Iles | 18 | 33 | 183° S | 12h-20h | pluie | 2.8 | 8°C |
| Nord du Pont d'Arciat | 18 | 33 | 183° S | 12h-20h | pluie | 2.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 132° SE | aucun | pluie | 10.2 | 7°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 344° NNO | aucun | couvert | 0.0 |  |
| Plage d'Excenevex | 2 | 6 | 355° N | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 2 | 5 | 344° NNO | aucun | couvert | 0.0 |  |
| Plage d'Hermance | 2 | 5 | 344° NNO | aucun | couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 1 | 7 | 53° NE | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 12 | 36° NE | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 178° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 12 | 195° SSO | aucun | couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 20 | 14° NNE | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 1 | 18 | 350° N | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 1 | 17 | 339° NNO | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 34° NE | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 3 | 8 | 34° NE | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 11 | 349° N | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 32° NNE | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 2 | 5 | 345° NNO | aucun | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 2 | 5 | 345° NNO | aucun | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 7 | 326° NO | aucun | couvert | 0.0 |  |

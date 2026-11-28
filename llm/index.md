# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 28/11/2026 23:52 (Europe/Paris)
- Fichiers générés le : 2026-11-28T23:53:12+01:00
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

### sam. 28/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 47° NE | 08h-15h | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 17 | 25 | 26° NNE | 08h-14h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 13 | 17 | 44° NE | 09h-13h | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 14 | 18 | 47° NE | 08h-14h | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 329° NNO | aucun | soleil | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 8 | 11 | 20° NNE | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 11 | 186° S | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 6 | 142° SE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 21 | 1° N | 08h-11h | soleil | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 328° NNO | aucun | soleil | 0.0 | 7°C |
| Cruas - Nuclear Spot | 13 | 26 | 19° NNE | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 9° N | aucun | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 3 | 13 | 357° N | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 352° N | aucun | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 7 | 27° NNE | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 5 | 78° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 4 | 6 | 66° ENE | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 45° NE | aucun | soleil | 0.0 | 3°C |

### dim. 29/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 201° SSO | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 5 | 221° SO | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 2 | 3 | 238° OSO | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 4 | 5 | 174° S | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 356° N | aucun | couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 5 | 183° S | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 10 | 352° N | aucun | couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 4 | 326° NO | aucun | couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 213° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 152° SSE | aucun | couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 3 | 6 | 211° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 2 | 297° ONO | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 2 | 3 | 284° ONO | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 318° NO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 238° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 4 | 273° O | aucun | pluie | 1.5 | 6°C |
| Nord du Pont d'Arciat | 3 | 5 | 184° S | aucun | pluie | 1.8 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 3 | 312° NO | aucun | couvert | 0.0 | 5°C |

### lun. 30/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 51° NE | 14h-18h | soleil | 0.0 | 10°C |
| Plage d'Excenevex | 15 | 19 | 25° NNE | 14h-20h | soleil | 0.0 | 9°C |
| Plage du Vengeron | 9 | 12 | 46° NE | aucun | soleil | 0.0 | 9°C |
| Plage d'Hermance | 9 | 13 | 56° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 8° N | aucun | soleil | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 330° NNO | aucun | soleil | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 13 | 39° NE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 9 | 335° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 7° N | 08h-17h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 12 | 350° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 14 | 28 | 18° NNE | 08h-19h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 20° NNE | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 8 | 14 | 35° NE | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 342° NNO | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 25° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 6 | 10 | 41° NE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 6 | 9 | 355° N | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 11 | 23° NNE | aucun | couvert | 0.0 | 4°C |

### mar. 01/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 1 | 2 | 45° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 6 | 8 | 45° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 5 | 94° E | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 7 | 95° E | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 225° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 2 | 201° SSO | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 6 | 180° S | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 8 | 201° SSO | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 5 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 2 | 6 | 63° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 5 | 10 | 9° N | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 165° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 2 | 6 | 165° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 1 | 5 | 90° E | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 1 | 5 | 90° E | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 4 | 5 | 175° S | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 4 | 5 | 175° S | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 129° SE | aucun | couvert | 0.0 | 5°C |

### mer. 02/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 209° SSO | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 2 | 3 | 248° OSO | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 2 | 2 | 225° SO | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 2 | 3 | 212° SSO | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 320° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 128° SE | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 186° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 197° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 15 | 198° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 14 | 188° S | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 4 | 7 | 209° SSO | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 155° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 4 | 8 | 155° SSE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 187° S | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 187° S | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 6 | 10 | 207° SSO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 6 | 10 | 207° SSO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 325° NO | aucun | couvert | 0.0 | 6°C |

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 42° NE | aucun | pluie | 3.8 | 9°C |
| Plage d'Excenevex | 14 | 19 | 31° NNE | 16h-20h | couvert | 0.0 | 8°C |
| Plage du Vengeron | 9 | 14 | 23° NNE | aucun | couvert | 0.8 | 8°C |
| Plage d'Hermance | 9 | 14 | 23° NNE | aucun | pluie | 3.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 295° ONO | aucun | couvert | 0.4 | 9°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 340° NNO | aucun | couvert | 0.5 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 17 | 36° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 15 | 342° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 5° N | 15h-19h | couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 9 | 18 | 358° N | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 10 | 22 | 12° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 2° N | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 14 | 2° N | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 355° N | aucun | couvert | 0.9 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 357° N | aucun | couvert | 0.6 | 9°C |
| Saint-Romain-des-Iles | 6 | 11 | 353° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 6 | 11 | 353° N | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 356° N | aucun | couvert | 0.6 | 9°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 12 | 33° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 7 | 12 | 33° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 7 | 12 | 33° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 7 | 12 | 33° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 340° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 8 | 347° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 5 | 14° NNE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 36° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 10° N | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 1° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 11 | 23 | 22° NNE | 12h-18h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 11 | 11° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 5 | 11 | 11° N | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 341° NNO | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 20° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 10 | 351° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 3 | 10 | 351° N | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 343° NNO | aucun | soleil-couvert | 0.0 | 7°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 40° NE | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 9 | 14 | 40° NE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 9 | 14 | 40° NE | aucun | couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 14 | 40° NE | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 339° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 11° N | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 360° N | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 3 | 172° S | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 21 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 17 | 352° N | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 9 | 22 | 27° NNE | aucun | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 23° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 5 | 13 | 23° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 10 | 350° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 14° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 5 | 9 | 20° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 9 | 20° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 339° NNO | aucun | soleil-couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 39° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 8 | 12 | 38° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 8 | 13 | 39° NE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 8 | 13 | 39° NE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 321° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 30° NNE | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 27° NNE | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 329° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 5° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 5 | 12 | 347° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 7 | 16 | 30° NNE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 25° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 4 | 9 | 25° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 20° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 23° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 7 | 28° NNE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 7 | 28° NNE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 352° N | aucun | soleil-couvert | 0.0 | 4°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 12 | 43° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 5 | 11 | 48° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 5 | 12 | 43° NE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 5 | 12 | 43° NE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 307° NO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 20° NNE | aucun | soleil | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 5 | 15° NNE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 17° NNE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 16 | 10° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 5 | 13 | 351° N | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 6 | 15 | 35° NE | aucun | soleil | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 10 | 38° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 3 | 10 | 38° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 36° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 2 | 6 | 113° ESE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 6 | 113° ESE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 7° N | aucun | soleil-couvert | 0.0 | 3°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 227° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 2 | 4 | 221° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 6 | 227° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 6 | 227° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 267° O | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 230° SO | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 358° N | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 353° N | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 17 | 360° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 336° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 6 | 16 | 12° NNE | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 37° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 11 | 37° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 39° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 30° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 8 | 48° NE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 8 | 48° NE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 350° N | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 5 | 107° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 3 | 5 | 48° NE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 2 | 5 | 107° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 2 | 5 | 107° ESE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 9 | 257° OSO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 194° SSO | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 10 | 184° S | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 12 | 196° SSO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 4° N | aucun | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 347° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 5 | 14 | 29° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 31° NNE | aucun | couvert | 0.0 | 0°C |
| Nord du Pont de Chavanay | 4 | 10 | 31° NNE | aucun | couvert | 0.0 | 0°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 37° NE | aucun | couvert | 0.0 | 0°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 25° NNE | aucun | couvert | 0.0 | 0°C |
| Saint-Romain-des-Iles | 2 | 7 | 18° NNE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 2 | 7 | 18° NNE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 9 | 25° NNE | aucun | soleil-couvert | 0.0 | 1°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 37° NE | aucun | pluie | 1.4 | 2°C |
| Plage d'Excenevex | 12 | 16 | 20° NNE | aucun | couvert | 0.7 | 3°C |
| Plage du Vengeron | 9 | 13 | 37° NE | aucun | pluie | 1.4 | 2°C |
| Plage d'Hermance | 9 | 13 | 37° NE | aucun | pluie | 1.4 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 266° O | aucun | pluie | 1.9 | -1°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 208° SSO | aucun | pluie | 1.1 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 354° N | aucun | couvert | 0.9 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 14 | 348° NNO | aucun | couvert | 0.8 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 20 | 9° N | aucun | couvert | 0.1 | 3°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 6° N | aucun | couvert | 0.2 | 2°C |
| Cruas - Nuclear Spot | 9 | 22 | 5° N | aucun | couvert | 0.1 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 13° NNE | aucun | pluie | 1.0 | 2°C |
| Nord du Pont de Chavanay | 6 | 13 | 13° NNE | aucun | pluie | 1.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 343° NNO | aucun | pluie | 1.6 | 2°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 360° N | aucun | pluie | 1.6 | 2°C |
| Saint-Romain-des-Iles | 8 | 14 | 340° NNO | aucun | pluie | 1.9 | 1°C |
| Nord du Pont d'Arciat | 8 | 14 | 340° NNO | aucun | pluie | 1.9 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 340° NNO | aucun | couvert | 0.9 | 2°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 15 | 25° NNE | aucun | couvert | 0.1 | 0°C |
| Plage d'Excenevex | 12 | 20 | 19° NNE | 08h-13h | couvert | 0.0 | 0°C |
| Plage du Vengeron | 8 | 15 | 25° NNE | aucun | couvert | 0.1 | 0°C |
| Plage d'Hermance | 8 | 15 | 25° NNE | aucun | couvert | 0.1 | 0°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 19 | 335° NNO | aucun | couvert | 0.6 | -4°C |
| Lac du Bourget - Cap des Séselets | 6 | 16 | 358° N | aucun | soleil-couvert | 0.0 | -1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 27 | 336° NNO | aucun | pluie | 3.1 | -6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 29 | 336° NNO | aucun | pluie | 2.5 | -6°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 42 | 355° N | 08h-20h | soleil-couvert | 0.0 | 0°C |
| La Roche-de-Glun - Base Nautique | 17 | 36 | 348° NNO | 08h-20h | soleil-couvert | 0.0 | -1°C |
| Cruas - Nuclear Spot | 16 | 38 | 2° N | 08h-20h | soleil-couvert | 0.0 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 339° NNO | 08h-16h | couvert | 0.0 | -1°C |
| Nord du Pont de Chavanay | 12 | 29 | 339° NNO | 08h-16h | couvert | 0.0 | -1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 337° NNO | 08h-16h | soleil-couvert | 0.0 | -2°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 335° NNO | 08h-17h | couvert | 0.0 | -2°C |
| Saint-Romain-des-Iles | 13 | 22 | 330° NNO | 08h-16h | soleil-couvert | 0.0 | -2°C |
| Nord du Pont d'Arciat | 13 | 22 | 330° NNO | 08h-16h | soleil-couvert | 0.0 | -2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 26 | 335° NNO | 08h-14h | couvert | 0.0 | -1°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 20° NNE | 17h-20h | couvert | 0.0 | -1°C |
| Plage d'Excenevex | 12 | 18 | 13° NNE | 17h-20h | couvert | 0.0 | -1°C |
| Plage du Vengeron | 14 | 20 | 20° NNE | 17h-20h | couvert | 0.0 | -1°C |
| Plage d'Hermance | 14 | 20 | 20° NNE | 17h-20h | couvert | 0.0 | -1°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 12° NNE | aucun | couvert | 0.0 | -3°C |
| Lac du Bourget - Cap des Séselets | 6 | 15 | 45° NE | aucun | couvert | 0.1 | -1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 11 | 189° S | aucun | pluie | 2.1 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 15 | 142° SE | aucun | pluie | 2.2 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 349° N | aucun | pluie | 6.6 | -1°C |
| La Roche-de-Glun - Base Nautique | 4 | 11 | 27° NNE | aucun | pluie | 6.6 | -1°C |
| Cruas - Nuclear Spot | 4 | 17 | 4° N | aucun | pluie | 6.6 | 0°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 168° SSE | aucun | pluie | 5.0 | -1°C |
| Nord du Pont de Chavanay | 4 | 10 | 168° SSE | aucun | pluie | 5.0 | -1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 142° SE | aucun | pluie | 2.8 | -1°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 156° SSE | aucun | pluie | 4.2 | -1°C |
| Saint-Romain-des-Iles | 7 | 12 | 356° N | aucun | couvert | 0.0 | -1°C |
| Nord du Pont d'Arciat | 7 | 12 | 356° N | aucun | couvert | 0.0 | -1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 137° SE | aucun | couvert | 0.8 | 0°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 46° NE | aucun | soleil | 0.0 |  |
| Plage d'Excenevex | 13 | 19 | 30° NNE | 09h-13h | soleil | 0.0 |  |
| Plage du Vengeron | 11 | 17 | 46° NE | aucun | soleil | 0.0 |  |
| Plage d'Hermance | 11 | 17 | 46° NE | aucun | soleil | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 7 | 17 | 3° N | aucun | soleil | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 22° NNE | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 23 | 351° N | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 24 | 343° NNO | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 8° N | 08h-13h | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 14 | 29 | 4° N | 08h-13h | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 13 | 32 | 15° NNE | 08h-13h | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 333° NNO | aucun | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 10 | 22 | 333° NNO | aucun | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 331° NNO | aucun | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 326° NO | aucun | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 12 | 21 | 338° NNO | 08h-13h | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 12 | 21 | 338° NNO | 08h-13h | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 347° NNO | aucun | soleil-couvert | 0.0 |  |

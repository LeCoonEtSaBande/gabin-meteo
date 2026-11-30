# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 30/11/2026 18:11 (Europe/Paris)
- Fichiers générés le : 2026-11-30T18:12:42+01:00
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

### lun. 30/11/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 40° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 12 | 17 | 36° NE | 16h-19h | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 5 | 7 | 28° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 8 | 10 | 40° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 351° N | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 9 | 13 | 36° NE | aucun | soleil | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 358° N | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 15 | 342° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 8° N | 09h-17h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 357° N | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 14 | 28 | 21° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 350° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 9 | 16 | 347° NNO | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 351° N | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 18° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 8 | 13 | 359° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 8 | 14 | 357° N | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 10 | 348° NNO | aucun | couvert | 0.0 | 5°C |

### mar. 01/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 3 | 169° S | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 9 | 35° NE | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 6 | 288° ONO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 150° SSE | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 335° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 150° SSE | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 9 | 190° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 9 | 180° S | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 25° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 6 | 344° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 7 | 15 | 18° NNE | aucun | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 2 | 253° OSO | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 2 | 3 | 318° NO | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 117° ESE | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 30° NNE | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 7 | 180° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 7 | 194° SSO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 3 | 70° ENE | aucun | couvert | 0.0 | 5°C |

### mer. 02/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 225° SO | aucun | couvert | 0.0 | 4°C |
| Plage d'Excenevex | 4 | 5 | 219° SO | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 2 | 2 | 234° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 2 | 3 | 198° SSO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 325° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 2 | 139° SE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 6 | 189° S | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 211° SSO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 17 | 198° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 15 | 192° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 6 | 12 | 210° SSO | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 146° SE | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 4 | 8 | 146° SE | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 178° S | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 178° S | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 8 | 201° SSO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 9 | 202° SSO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 32° NNE | aucun | couvert | 0.0 | 5°C |

### jeu. 03/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 94° E | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 12 | 16 | 46° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 6 | 36° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 5 | 8 | 86° E | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 347° NNO | aucun | couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 14° NNE | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 34° NE | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 246° OSO | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 2 | 4 | 14° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 3 | 328° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 5 | 7 | 15° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 7 | 9° N | aucun | soleil-couvert | 0.1 | 7°C |
| Nord du Pont de Chavanay | 5 | 7 | 9° N | aucun | soleil-couvert | 0.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 6 | 354° N | aucun | couvert | 0.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 6 | 354° N | aucun | couvert | 0.2 | 7°C |
| Saint-Romain-des-Iles | 3 | 6 | 45° NE | aucun | couvert | 0.7 | 5°C |
| Nord du Pont d'Arciat | 3 | 6 | 45° NE | aucun | couvert | 0.7 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 348° NNO | aucun | couvert | 0.1 | 6°C |

### ven. 04/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 97° E | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 8 | 10 | 70° ENE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 33° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 7 | 80° E | aucun | soleil | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 345° NNO | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 360° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 8 | 164° SSE | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 330° NNO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 6 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 3 | 5 | 324° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 5 | 8 | 356° N | aucun | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 7 | 25° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 7 | 25° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 360° N | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 360° N | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 5 | 7 | 40° NE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 5 | 7 | 40° NE | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 353° N | aucun | couvert | 0.0 | 4°C |

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 86° E | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 8 | 11 | 50° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 5 | 7 | 61° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 6 | 9 | 72° ENE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 331° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 7° N | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 23° NNE | aucun | soleil | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 5 | 343° NNO | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 5° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 355° N | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 9 | 21 | 19° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 6 | 14 | 30° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 359° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 27° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 5 | 9 | 32° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 9 | 32° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 360° N | aucun | couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 6 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 6 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 4 | 6 | 6° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 2 | 139° SE | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 323° NO | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 346° NNO | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 31° NNE | aucun | soleil | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 8° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 329° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 6 | 15 | 23° NNE | aucun | soleil | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 36° NE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 3 | 9 | 36° NE | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 32° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 27° NNE | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 6 | 120° ESE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 2 | 6 | 120° ESE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 348° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 38° NE | 10h-18h | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 12 | 19 | 38° NE | 10h-18h | soleil | 0.0 | 5°C |
| Plage du Vengeron | 12 | 19 | 38° NE | 10h-18h | soleil | 0.0 | 5°C |
| Plage d'Hermance | 12 | 19 | 38° NE | 10h-18h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 308° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 356° N | aucun | couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 329° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 35° NE | aucun | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 3° N | 13h-18h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 355° N | aucun | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 11 | 25 | 11° N | 17h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 6 | 14 | 21° NNE | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 12 | 360° N | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 16° NNE | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 4 | 11 | 331° NNO | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 4 | 11 | 331° NNO | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 11 | 12° NNE | aucun | couvert | 0.0 | 4°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 22° NNE | aucun | pluie | 2.4 | 4°C |
| Plage d'Excenevex | 15 | 20 | 23° NNE | aucun | pluie | 2.4 | 5°C |
| Plage du Vengeron | 14 | 18 | 22° NNE | aucun | pluie | 2.4 | 4°C |
| Plage d'Hermance | 14 | 18 | 22° NNE | aucun | pluie | 2.4 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 8° N | aucun | pluie | 3.6 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 37° NE | aucun | pluie | 3.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 22 | 347° NNO | aucun | pluie | 3.8 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 25 | 340° NNO | aucun | pluie | 3.7 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 5° N | 14h-20h | couvert | 0.6 | 6°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 1° N | 16h-20h | couvert | 0.4 | 5°C |
| Cruas - Nuclear Spot | 12 | 28 | 14° NNE | aucun | couvert | 0.6 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 20 | 350° N | aucun | pluie | 1.8 | 5°C |
| Nord du Pont de Chavanay | 9 | 20 | 350° N | aucun | pluie | 1.8 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 19 | 348° NNO | aucun | pluie | 2.4 | 5°C |
| Saint-Cyr-sur-le-Rhône | 8 | 20 | 345° NNO | aucun | pluie | 1.8 | 5°C |
| Saint-Romain-des-Iles | 8 | 18 | 321° NO | aucun | pluie | 2.4 | 5°C |
| Nord du Pont d'Arciat | 8 | 18 | 321° NO | aucun | pluie | 2.4 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 350° N | aucun | pluie | 2.4 | 5°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 20 | 29 | 26° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 18 | 28 | 30° NNE | 08h-20h | couvert | 0.0 | 3°C |
| Plage du Vengeron | 20 | 29 | 26° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 20 | 29 | 26° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 330° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 6 | 23 | 33° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 347° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 346° NNO | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 37 | 2° N | 08h-20h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 357° N | 08h-20h | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 14 | 38 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 26 | 348° NNO | 08h-12h | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 10 | 26 | 348° NNO | 08h-12h | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 26 | 343° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 27 | 342° NNO | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 12 | 24 | 3° N | 08h-12h | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 12 | 24 | 3° N | 08h-12h | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 24 | 354° N | aucun | soleil-couvert | 0.0 | 4°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 6 | 13 | 43° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 6 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 6 | 13 | 46° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 278° O | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 233° SO | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 216° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 5 | 225° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 6° N | 09h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 357° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 13 | 28 | 24° NNE | 08h-20h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 22° NNE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 17 | 22° NNE | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 14 | 349° N | aucun | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 10° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 5 | 12 | 347° NNO | aucun | couvert | 0.0 | 0°C |
| Nord du Pont d'Arciat | 5 | 12 | 347° NNO | aucun | couvert | 0.0 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 346° NNO | aucun | couvert | 0.0 | 1°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 27° NNE | 11h-20h | soleil | 0.0 | 5°C |
| Plage d'Excenevex | 10 | 15 | 29° NNE | 12h-17h | soleil | 0.0 | 4°C |
| Plage du Vengeron | 12 | 17 | 27° NNE | 11h-20h | soleil | 0.0 | 5°C |
| Plage d'Hermance | 12 | 17 | 27° NNE | 11h-20h | soleil | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 304° NO | aucun | couvert | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 226° SO | aucun | couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 360° N | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 342° NNO | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 10° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 1° N | 11h-15h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 14 | 31 | 16° NNE | 08h-20h | soleil | 0.0 | 2°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 10° N | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 7 | 16 | 10° N | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 15 | 343° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 356° N | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 7 | 14 | 343° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 7 | 14 | 343° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 12 | 346° NNO | aucun | soleil-couvert | 0.0 | 1°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 206° SSO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 7 | 10 | 215° SO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 7 | 10 | 206° SSO | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 7 | 10 | 206° SSO | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 252° OSO | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 214° SO | aucun | couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 6° N | aucun | couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 14 | 349° N | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 19° NNE | 08h-20h | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 14° NNE | 08h-15h | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 15 | 33 | 20° NNE | 08h-20h | couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 19 | 352° N | aucun | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 9 | 19 | 352° N | aucun | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 338° NNO | aucun | couvert | 0.1 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 18 | 345° NNO | aucun | couvert | 0.1 | 4°C |
| Saint-Romain-des-Iles | 7 | 16 | 337° NNO | aucun | couvert | 0.2 | 5°C |
| Nord du Pont d'Arciat | 7 | 16 | 337° NNO | aucun | couvert | 0.2 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 346° NNO | aucun | couvert | 0.1 | 4°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 16 | 220° SO | aucun | pluie | 8.4 | 4°C |
| Plage d'Excenevex | 10 | 16 | 239° OSO | aucun | pluie | 8.4 | 4°C |
| Plage du Vengeron | 10 | 16 | 220° SO | aucun | pluie | 8.4 | 4°C |
| Plage d'Hermance | 10 | 16 | 220° SO | aucun | pluie | 8.4 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 153° SSE | aucun | pluie | 9.6 | 1°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 64° ENE | aucun | pluie | 6.6 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 23 | 345° NNO | aucun | pluie | 14.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 24 | 339° NNO | aucun | pluie | 11.5 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 360° N | 16h-20h | couvert | 0.4 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 356° N | 14h-20h | soleil-couvert | 0.6 | 7°C |
| Cruas - Nuclear Spot | 16 | 34 | 9° N | 16h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 24 | 342° NNO | 17h-20h | couvert | 0.6 | 7°C |
| Nord du Pont de Chavanay | 11 | 24 | 342° NNO | 17h-20h | couvert | 0.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 337° NNO | 13h-19h | pluie | 1.9 | 6°C |
| Saint-Cyr-sur-le-Rhône | 10 | 24 | 336° NNO | 14h-18h | pluie | 1.0 | 6°C |
| Saint-Romain-des-Iles | 11 | 25 | 324° NO | 13h-19h | pluie | 1.9 | 6°C |
| Nord du Pont d'Arciat | 11 | 25 | 324° NO | 13h-19h | pluie | 1.9 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 25 | 338° NNO | aucun | pluie | 4.8 | 6°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 10 | 18 | 22° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 7 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 7 | 16 | 36° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 14 | 346° NNO | aucun | couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 47° NE | aucun | couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 20 | 360° N | aucun | couvert | 0.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 21 | 348° NNO | aucun | couvert | 0.6 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 4° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 358° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 18 | 38 | 11° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 354° N | 08h-15h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 25 | 354° N | 08h-15h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 355° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 352° N | 08h-14h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 7 | 18 | 336° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 7 | 18 | 336° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 352° N | aucun | couvert | 0.1 | 6°C |

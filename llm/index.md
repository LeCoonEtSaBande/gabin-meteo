# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 23/12/2026 23:00 (Europe/Paris)
- Fichiers générés le : 2026-12-23T23:04:11+01:00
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

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 12 | 325° NO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 7 | 10 | 308° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 8 | 328° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 6 | 305° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 0 | 302° ONO | aucun | couvert | 0.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 9 | 11 | 23° NNE | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 20 | 38 | 355° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 0 | 353° N | 10h-20h | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 29 | 14° NNE | 08h-20h | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 7° N | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 17 | 34 | 11° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 7° N | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 14 | 350° N | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 334° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 24° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 5 | 12 | 317° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 8 | 12 | 331° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 360° N | aucun | soleil-couvert | 0.0 | 7°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 212° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 219° SO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 252° OSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 5 | 7 | 222° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 5° N | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 231° SO | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 26 | 353° N | 08h-20h | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 353° N | 12h-15h | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 21 | 1° N | 11h-20h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 336° NNO | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 13 | 25 | 21° NNE | 08h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 14 | 35° NE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 8 | 15 | 36° NE | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 18° NNE | aucun | soleil | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 32° NNE | aucun | soleil | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 6 | 207° SSO | aucun | soleil | 0.0 | 9°C |
| Nord du Pont d'Arciat | 5 | 8 | 198° SSO | aucun | soleil | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 5° N | aucun | soleil | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 23° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 7 | 75° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 8 | 11° N | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 4 | 6 | 19° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 260° O | aucun | soleil-couvert | 0.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 336° NNO | 17h-20h | soleil-couvert | 0.0 | 11°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 40° NE | 11h-15h | couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 351° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 30 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 20 | 17° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 22 | 42 | 20° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 19° NNE | 10h-20h | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 12 | 21 | 340° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 328° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 17 | 5° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 7 | 11 | 12° NNE | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 8 | 11 | 348° NNO | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 349° N | aucun | soleil-couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 199° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 7 | 9 | 93° E | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 5 | 254° OSO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 3 | 5 | 167° SSE | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 352° N | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 171° S | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 7 | 180° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 8 | 197° SSO | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 22 | 4° N | 08h-11h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 356° N | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 14 | 31 | 15° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 11 | 39° NE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 6 | 11 | 39° NE | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 65° ENE | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 65° ENE | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 9 | 180° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 6 | 9 | 180° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 107° ESE | aucun | couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 16 | 43° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 15 | 24 | 31° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 7 | 11 | 13° NNE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 10 | 15 | 37° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 326° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 323° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 17 | 22° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 342° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 29 | 13° NNE | 08h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 16 | 25 | 12° NNE | 11h-20h | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 18 | 34 | 13° NNE | 09h-20h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 22° NNE | aucun | couvert | 0.2 | 8°C |
| Nord du Pont de Chavanay | 9 | 15 | 22° NNE | aucun | couvert | 0.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 353° N | aucun | couvert | 0.7 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 355° N | aucun | couvert | 0.7 | 8°C |
| Saint-Romain-des-Iles | 6 | 10 | 153° SSE | aucun | pluie | 4.0 | 6°C |
| Nord du Pont d'Arciat | 6 | 10 | 153° SSE | aucun | pluie | 4.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 353° N | aucun | pluie | 1.9 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 42° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 57° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 13° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 5 | 25° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 338° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 317° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 10 | 338° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 360° N | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 9° N | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 3° N | 11h-16h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 13 | 29 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 17 | 358° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 7 | 17 | 358° N | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 347° NNO | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 352° N | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 5 | 10 | 356° N | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 5 | 10 | 356° N | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 354° N | aucun | couvert | 0.0 | 8°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 243° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 6 | 243° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 6 | 243° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 4 | 6 | 243° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 114° ESE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 7 | 118° ESE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 141° SE | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 20° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 8° N | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 353° N | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 10 | 23 | 24° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 5 | 12 | 38° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 34° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 29° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 5 | 101° E | aucun | soleil | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 5 | 101° E | aucun | soleil | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 347° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 24 | 244° OSO | 09h-18h | pluie | 4.7 | 8°C |
| Plage d'Excenevex | 15 | 24 | 244° OSO | 09h-18h | pluie | 4.7 | 8°C |
| Plage du Vengeron | 15 | 24 | 244° OSO | 09h-18h | pluie | 4.7 | 8°C |
| Plage d'Hermance | 15 | 24 | 244° OSO | 09h-18h | pluie | 4.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 132° SE | aucun | pluie | 13.1 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 233° SO | aucun | pluie | 13.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 17 | 143° SE | aucun | pluie | 6.7 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 15 | 192° SSO | aucun | pluie | 6.6 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 8 | 181° S | aucun | couvert | 0.1 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 10 | 163° SSE | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 3 | 8 | 222° SO | aucun | couvert | 0.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 149° SSE | aucun | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 3 | 9 | 149° SSE | aucun | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 325° NO | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 4 | 169° S | aucun | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 2 | 7 | 157° SSE | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 7 | 157° SSE | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 153° SSE | aucun | couvert | 0.0 | 3°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 17 | 226° SO | aucun | pluie | 6.2 | 4°C |
| Plage d'Excenevex | 12 | 21 | 240° OSO | aucun | pluie | 8.5 | 5°C |
| Plage du Vengeron | 10 | 17 | 226° SO | aucun | pluie | 6.2 | 4°C |
| Plage d'Hermance | 10 | 17 | 226° SO | aucun | pluie | 6.2 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 185° S | aucun | pluie | 15.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 203° SSO | aucun | pluie | 9.8 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 151° SSE | aucun | pluie | 14.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 148° SSE | aucun | pluie | 15.3 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 158° SSE | aucun | pluie | 3.2 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 184° S | aucun | pluie | 3.4 | 7°C |
| Cruas - Nuclear Spot | 3 | 8 | 184° S | aucun | pluie | 3.7 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 168° SSE | aucun | pluie | 3.7 | 7°C |
| Nord du Pont de Chavanay | 6 | 14 | 168° SSE | aucun | pluie | 3.7 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 16 | 178° S | aucun | pluie | 1.9 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 166° SSE | aucun | pluie | 4.9 | 6°C |
| Saint-Romain-des-Iles | 5 | 8 | 218° SO | aucun | pluie | 3.3 | 5°C |
| Nord du Pont d'Arciat | 5 | 8 | 218° SO | aucun | pluie | 3.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 180° S | aucun | pluie | 3.1 | 6°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 22 | 203° SSO | 08h-14h | pluie | 1.3 | 2°C |
| Plage d'Excenevex | 14 | 25 | 217° SO | 08h-20h | pluie | 1.3 | 3°C |
| Plage du Vengeron | 11 | 22 | 203° SSO | 08h-14h | pluie | 1.3 | 2°C |
| Plage d'Hermance | 11 | 22 | 203° SSO | 08h-14h | pluie | 1.3 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 191° S | aucun | pluie | 5.6 | -1°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 211° SSO | aucun | pluie | 3.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 4° N | aucun | pluie | 4.3 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 176° S | aucun | pluie | 3.8 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 13 | 9° N | aucun | pluie | 1.5 | 5°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 235° SO | aucun | pluie | 1.6 | 4°C |
| Cruas - Nuclear Spot | 2 | 10 | 358° N | aucun | pluie | 1.7 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 12 | 191° S | aucun | pluie | 4.6 | 4°C |
| Nord du Pont de Chavanay | 2 | 12 | 191° S | aucun | pluie | 4.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 12 | 259° O | aucun | pluie | 3.2 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 10 | 250° OSO | aucun | pluie | 2.1 | 4°C |
| Saint-Romain-des-Iles | 11 | 18 | 306° NO | aucun | pluie | 1.4 | 2°C |
| Nord du Pont d'Arciat | 11 | 18 | 306° NO | aucun | pluie | 1.4 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 10 | 209° SSO | aucun | pluie | 4.5 | 2°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 251° OSO | 08h-20h | pluie | 2.1 | 3°C |
| Plage d'Excenevex | 12 | 18 | 226° SO | 08h-20h | pluie | 1.7 | 4°C |
| Plage du Vengeron | 13 | 18 | 251° OSO | 08h-20h | pluie | 2.1 | 3°C |
| Plage d'Hermance | 13 | 18 | 251° OSO | 08h-20h | pluie | 2.1 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 165° SSE | aucun | pluie | 2.8 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 12 | 238° OSO | aucun | pluie | 3.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 18 | 166° SSE | aucun | pluie | 2.5 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 162° SSE | aucun | pluie | 2.5 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 26 | 177° S | aucun | pluie | 1.5 | 2°C |
| La Roche-de-Glun - Base Nautique | 16 | 30 | 183° S | 17h-20h | pluie | 1.4 | 2°C |
| Cruas - Nuclear Spot | 9 | 19 | 188° S | aucun | pluie | 1.5 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 32 | 175° S | 16h-20h | pluie | 1.5 | 2°C |
| Nord du Pont de Chavanay | 15 | 32 | 175° S | 16h-20h | pluie | 1.5 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 38 | 174° S | 14h-20h | pluie | 2.9 | 3°C |
| Saint-Cyr-sur-le-Rhône | 16 | 35 | 173° S | 15h-20h | pluie | 1.8 | 2°C |
| Saint-Romain-des-Iles | 16 | 29 | 176° S | 14h-20h | pluie | 5.0 | 3°C |
| Nord du Pont d'Arciat | 16 | 29 | 176° S | 14h-20h | pluie | 5.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 31 | 175° S | 16h-20h | pluie | 2.2 | 2°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 26 | 192° SSO | 08h-20h | pluie | 2.8 | 5°C |
| Plage d'Excenevex | 18 | 26 | 197° SSO | 08h-20h | pluie | 2.1 | 5°C |
| Plage du Vengeron | 14 | 26 | 192° SSO | 08h-20h | pluie | 2.8 | 5°C |
| Plage d'Hermance | 14 | 26 | 192° SSO | 08h-20h | pluie | 2.8 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 139° SE | aucun | pluie | 6.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 4 | 23 | 208° SSO | aucun | pluie | 11.9 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 15 | 317° NO | aucun | pluie | 2.2 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 13 | 319° NO | aucun | pluie | 2.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 152° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 148° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 5 | 11 | 175° S | aucun | pluie | 7.2 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 151° SSE | aucun | soleil | 0.0 | 6°C |
| Nord du Pont de Chavanay | 5 | 12 | 151° SSE | aucun | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 193° SSO | aucun | soleil | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 170° S | aucun | soleil | 0.0 | 6°C |
| Saint-Romain-des-Iles | 10 | 19 | 276° O | aucun | pluie | 2.0 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 276° O | aucun | pluie | 2.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 12 | 172° S | aucun | pluie | 1.3 | 5°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 21 | 200° SSO | 08h-17h | pluie | 2.2 | 5°C |
| Plage d'Excenevex | 18 | 24 | 207° SSO | 08h-19h | soleil-couvert | 0.6 | 5°C |
| Plage du Vengeron | 14 | 21 | 200° SSO | 08h-17h | pluie | 2.2 | 5°C |
| Plage d'Hermance | 14 | 21 | 200° SSO | 08h-17h | pluie | 2.2 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 163° SSE | aucun | pluie | 1.8 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 14 | 199° SSO | aucun | pluie | 6.1 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 11 | 40° NE | aucun | pluie | 12.1 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 8 | 77° ENE | aucun | pluie | 10.2 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 9 | 166° SSE | aucun | soleil-couvert | 0.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 152° SSE | aucun | soleil-couvert | 0.6 | 7°C |
| Cruas - Nuclear Spot | 2 | 6 | 317° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 7 | 108° ESE | aucun | soleil-couvert | 0.6 | 6°C |
| Nord du Pont de Chavanay | 3 | 7 | 108° ESE | aucun | soleil-couvert | 0.6 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 190° S | aucun | pluie | 5.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 2 | 9 | 106° ESE | aucun | soleil-couvert | 0.6 | 5°C |
| Saint-Romain-des-Iles | 9 | 21 | 277° O | aucun | pluie | 2.0 | 5°C |
| Nord du Pont d'Arciat | 9 | 21 | 277° O | aucun | pluie | 2.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 92° E | aucun | pluie | 5.4 | 3°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 206° SSO | 10h-20h | pluie | 6.7 | 5°C |
| Plage d'Excenevex | 19 | 27 | 216° SO | 09h-20h | pluie | 5.5 | 6°C |
| Plage du Vengeron | 14 | 20 | 206° SSO | 10h-20h | pluie | 6.7 | 5°C |
| Plage d'Hermance | 14 | 20 | 206° SSO | 10h-20h | pluie | 6.7 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 14 | 135° SE | aucun | pluie | 9.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 15 | 191° S | aucun | pluie | 10.5 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 149° SSE | aucun | pluie | 17.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 130° SE | aucun | pluie | 16.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 16 | 178° S | aucun | pluie | 1.8 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 19 | 195° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 3 | 10 | 236° SO | aucun | pluie | 1.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 184° S | aucun | pluie | 1.3 | 8°C |
| Nord du Pont de Chavanay | 6 | 13 | 184° S | aucun | pluie | 1.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 17 | 178° S | aucun | soleil-couvert | 0.7 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 188° S | aucun | pluie | 1.8 | 8°C |
| Saint-Romain-des-Iles | 7 | 12 | 245° OSO | aucun | pluie | 3.1 | 7°C |
| Nord du Pont d'Arciat | 7 | 12 | 245° OSO | aucun | pluie | 3.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 169° S | aucun | pluie | 6.6 | 7°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 198° SSO | 08h-12h | pluie | 2.5 | 4°C |
| Plage d'Excenevex | 17 | 24 | 210° SSO | 08h-12h | couvert | 0.5 | 4°C |
| Plage du Vengeron | 13 | 19 | 198° SSO | 08h-12h | pluie | 2.5 | 4°C |
| Plage d'Hermance | 13 | 19 | 198° SSO | 08h-12h | pluie | 2.5 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 12 | 142° SE | aucun | pluie | 1.7 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 182° S | aucun | pluie | 2.8 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 145° SE | aucun | pluie | 3.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 8 | 152° SSE | aucun | pluie | 6.2 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 10 | 178° S | aucun | pluie | 2.5 | 4°C |
| La Roche-de-Glun - Base Nautique | 5 | 11 | 204° SSO | aucun | pluie | 1.9 | 3°C |
| Cruas - Nuclear Spot | 3 | 9 | 207° SSO | aucun | couvert | 0.7 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 15 | 166° SSE | aucun | pluie | 2.0 | 3°C |
| Nord du Pont de Chavanay | 7 | 15 | 166° SSE | aucun | pluie | 2.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 168° SSE | aucun | pluie | 1.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 15 | 170° S | aucun | pluie | 1.9 | 2°C |
| Saint-Romain-des-Iles | 3 | 10 | 199° SSO | aucun | pluie | 7.0 | 3°C |
| Nord du Pont d'Arciat | 3 | 10 | 199° SSO | aucun | pluie | 7.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 20 | 190° S | aucun | pluie | 2.0 | 3°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 19 | 203° SSO | 08h-13h | soleil-couvert | 0.6 |  |
| Plage d'Excenevex | 14 | 25 | 212° SSO | 08h-13h | soleil-couvert | 0.6 |  |
| Plage du Vengeron | 11 | 19 | 203° SSO | 08h-13h | soleil-couvert | 0.6 |  |
| Plage d'Hermance | 11 | 19 | 203° SSO | 08h-13h | soleil-couvert | 0.6 |  |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 123° ESE | aucun | couvert | 0.6 |  |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 227° SO | aucun | soleil-couvert | 0.6 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 333° NNO | aucun | pluie | 1.8 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 333° NNO | aucun | pluie | 1.2 |  |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 8 | 61° ENE | aucun | soleil-couvert | 0.6 |  |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 75° ENE | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 2 | 7 | 300° ONO | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 2 | 12 | 75° ENE | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 2 | 12 | 75° ENE | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 201° SSO | aucun | soleil | 0.6 |  |
| Saint-Cyr-sur-le-Rhône | 0 | 7 | 307° NO | aucun | soleil-couvert | 0.6 |  |
| Saint-Romain-des-Iles | 5 | 10 | 307° NO | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont d'Arciat | 5 | 10 | 307° NO | aucun | soleil-couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 292° ONO | aucun | soleil-couvert | 0.0 |  |

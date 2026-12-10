# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 10/12/2026 22:04 (Europe/Paris)
- Fichiers générés le : 2026-12-10T22:07:29+01:00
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

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 0 | 211° SSO | 08h-20h | pluie | 1.7 | 9°C |
| Plage d'Excenevex | 14 | 20 | 205° SSO | 17h-20h | pluie | 1.3 | 9°C |
| Plage du Vengeron | 13 | 17 | 204° SSO | aucun | pluie | 1.4 | 9°C |
| Plage d'Hermance | 13 | 17 | 186° S | 14h-20h | pluie | 1.3 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 0 | 35° NE | aucun | pluie | 1.7 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 8 | 200° SSO | aucun | pluie | 1.1 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 0 | 357° N | 08h-12h | couvert | 0.1 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 309° NO | 08h-11h | couvert | 0.1 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 13 | 357° N | aucun | pluie | 1.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 328° NNO | aucun | pluie | 1.2 | 11°C |
| Cruas - Nuclear Spot | 12 | 21 | 13° NNE | 11h-14h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 6 | 149° SSE | aucun | pluie | 1.9 | 8°C |
| Nord du Pont de Chavanay | 3 | 5 | 190° S | aucun | pluie | 2.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 169° S | aucun | pluie | 2.7 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 9 | 220° SO | aucun | pluie | 3.0 | 9°C |
| Saint-Romain-des-Iles | 8 | 13 | 174° S | aucun | pluie | 2.7 | 10°C |
| Nord du Pont d'Arciat | 9 | 12 | 188° S | aucun | pluie | 2.7 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 187° S | aucun | pluie | 6.3 | 5°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 195° SSO | 11h-14h | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 9 | 13 | 226° SO | aucun | couvert | 0.1 | 9°C |
| Plage du Vengeron | 9 | 12 | 293° ONO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 10 | 13 | 184° S | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 10 | 8° N | aucun | couvert | 0.8 | 8°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 8° N | aucun | couvert | 0.3 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 18 | 36 | 354° N | 08h-20h | pluie | 1.2 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 18 | 31 | 2° N | 08h-20h | couvert | 0.7 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 25 | 7° N | 08h-20h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 351° N | aucun | soleil | 0.0 | 10°C |
| Cruas - Nuclear Spot | 12 | 25 | 25° NNE | 12h-18h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 354° N | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 8 | 15 | 356° N | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 333° NNO | aucun | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 354° N | aucun | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 7 | 12 | 313° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 10 | 16 | 317° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 336° NNO | aucun | couvert | 0.1 | 7°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 79° E | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 10 | 13 | 47° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 2 | 3 | 156° SSE | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 3 | 5 | 150° SSE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 250° OSO | aucun | soleil | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 8 | 11 | 344° NNO | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 31° NNE | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 335° NNO | aucun | soleil | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 25 | 17° NNE | 08h-18h | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 13 | 331° NNO | aucun | soleil | 0.0 | 8°C |
| Cruas - Nuclear Spot | 17 | 34 | 18° NNE | 08h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 12° NNE | aucun | soleil | 0.0 | 8°C |
| Nord du Pont de Chavanay | 8 | 13 | 359° N | aucun | soleil | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 349° N | aucun | soleil | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 14° NNE | aucun | soleil | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 8 | 52° NE | aucun | soleil | 0.0 | 6°C |
| Nord du Pont d'Arciat | 6 | 9 | 343° NNO | aucun | soleil | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 7 | 325° NO | aucun | soleil | 0.0 | 5°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 240° OSO | 08h-18h | pluie | 1.0 | 7°C |
| Plage d'Excenevex | 9 | 12 | 244° OSO | aucun | couvert | 0.8 | 7°C |
| Plage du Vengeron | 4 | 6 | 183° S | aucun | pluie | 1.7 | 8°C |
| Plage d'Hermance | 10 | 15 | 230° SO | aucun | pluie | 1.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 142° SE | aucun | pluie | 1.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 176° S | aucun | pluie | 2.4 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 31° NNE | aucun | pluie | 1.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 10 | 342° NNO | aucun | pluie | 1.8 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 14 | 343° NNO | aucun | couvert | 0.5 | 9°C |
| La Roche-de-Glun - Base Nautique | 7 | 10 | 327° NNO | aucun | couvert | 0.7 | 9°C |
| Cruas - Nuclear Spot | 8 | 16 | 11° N | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 3 | 129° SE | aucun | pluie | 1.9 | 7°C |
| Nord du Pont de Chavanay | 3 | 3 | 129° SE | aucun | pluie | 1.9 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 4 | 207° SSO | aucun | pluie | 2.1 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 4 | 207° SSO | aucun | pluie | 2.1 | 8°C |
| Saint-Romain-des-Iles | 8 | 12 | 181° S | aucun | pluie | 2.0 | 6°C |
| Nord du Pont d'Arciat | 8 | 12 | 181° S | aucun | pluie | 2.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 39° NE | aucun | pluie | 3.6 | 4°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 213° SSO | aucun | couvert | 0.2 | 7°C |
| Plage d'Excenevex | 4 | 5 | 31° NNE | aucun | couvert | 0.4 | 7°C |
| Plage du Vengeron | 5 | 7 | 28° NNE | aucun | couvert | 0.1 | 8°C |
| Plage d'Hermance | 4 | 6 | 52° NE | aucun | couvert | 0.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 278° O | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 327° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 26 | 13° NNE | 08h-20h | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 24 | 360° N | 10h-17h | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 30 | 348° NNO | 08h-20h | pluie | 1.8 | 9°C |
| La Roche-de-Glun - Base Nautique | 16 | 25 | 338° NNO | 09h-20h | pluie | 1.1 | 9°C |
| Cruas - Nuclear Spot | 15 | 29 | 2° N | 09h-20h | pluie | 0.7 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 1° N | aucun | pluie | 3.1 | 9°C |
| Nord du Pont de Chavanay | 9 | 16 | 1° N | aucun | pluie | 3.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 360° N | aucun | pluie | 3.7 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 360° N | aucun | pluie | 3.7 | 8°C |
| Saint-Romain-des-Iles | 4 | 7 | 51° NE | aucun | pluie | 4.4 | 9°C |
| Nord du Pont d'Arciat | 4 | 7 | 51° NE | aucun | pluie | 4.4 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 327° NNO | aucun | pluie | 4.0 | 8°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 356° N | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 5 | 216° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 5 | 356° N | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 3 | 5 | 356° N | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 31° NNE | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 10 | 178° S | aucun | soleil | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 199° SSO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 14° NNE | 08h-12h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 1° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 11 | 26 | 18° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 15 | 2° N | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 5 | 15 | 2° N | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 360° N | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 354° N | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 3 | 4 | 188° S | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 3 | 4 | 188° S | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 313° NO | aucun | soleil-couvert | 0.0 | 10°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 13 | 253° OSO | aucun | soleil | 0.0 | 11°C |
| Plage d'Excenevex | 7 | 13 | 253° OSO | aucun | soleil | 0.0 | 11°C |
| Plage du Vengeron | 7 | 13 | 253° OSO | aucun | soleil | 0.0 | 11°C |
| Plage d'Hermance | 7 | 13 | 253° OSO | aucun | soleil | 0.0 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 129° SE | aucun | soleil | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 130° SE | aucun | soleil | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 17 | 151° SSE | aucun | soleil | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 15 | 221° SO | aucun | soleil | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 24 | 202° SSO | 11h-16h | couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 195° SSO | 08h-20h | couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 7 | 16 | 211° SSO | aucun | couvert | 0.9 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 30 | 185° S | 08h-20h | couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 14 | 30 | 185° S | 08h-20h | couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 177° S | 08h-18h | soleil-couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 181° S | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 8 | 13 | 195° SSO | aucun | couvert | 0.0 | 11°C |
| Nord du Pont d'Arciat | 8 | 13 | 195° SSO | aucun | couvert | 0.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 190° S | aucun | couvert | 0.0 | 12°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 266° O | aucun | pluie | 3.7 | 8°C |
| Plage d'Excenevex | 7 | 9 | 220° SO | aucun | pluie | 2.5 | 8°C |
| Plage du Vengeron | 5 | 8 | 266° O | aucun | pluie | 3.7 | 8°C |
| Plage d'Hermance | 5 | 8 | 266° O | aucun | pluie | 3.7 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 118° ESE | aucun | pluie | 1.6 | 7°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 121° ESE | aucun | pluie | 2.7 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 18 | 169° S | aucun | pluie | 1.2 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 14 | 162° SSE | aucun | couvert | 0.7 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 1 | 6 | 4° N | aucun | pluie | 4.2 | 10°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 140° SE | aucun | pluie | 6.6 | 10°C |
| Cruas - Nuclear Spot | 1 | 6 | 326° NO | aucun | pluie | 3.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 8 | 62° ENE | aucun | pluie | 10.2 | 10°C |
| Nord du Pont de Chavanay | 2 | 8 | 62° ENE | aucun | pluie | 10.2 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 14 | 196° SSO | aucun | pluie | 9.6 | 9°C |
| Saint-Cyr-sur-le-Rhône | 3 | 16 | 180° S | aucun | pluie | 15.0 | 9°C |
| Saint-Romain-des-Iles | 2 | 5 | 291° ONO | aucun | couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 2 | 5 | 291° ONO | aucun | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 13 | 97° E | aucun | pluie | 2.4 | 9°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 26 | 217° SO | 08h-20h | pluie | 12.5 | 7°C |
| Plage d'Excenevex | 21 | 31 | 217° SO | 08h-20h | pluie | 11.8 | 8°C |
| Plage du Vengeron | 18 | 26 | 217° SO | 08h-20h | pluie | 12.5 | 7°C |
| Plage d'Hermance | 18 | 26 | 217° SO | 08h-20h | pluie | 12.5 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 20 | 132° SE | aucun | pluie | 9.5 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 15 | 215° SO | aucun | pluie | 8.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 163° SSE | aucun | pluie | 5.3 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 161° SSE | aucun | pluie | 4.2 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 169° S | 12h-20h | couvert | 0.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 187° S | 10h-20h | couvert | 0.1 | 8°C |
| Cruas - Nuclear Spot | 8 | 19 | 193° SSO | aucun | couvert | 0.1 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 32 | 171° S | 12h-20h | couvert | 0.9 | 7°C |
| Nord du Pont de Chavanay | 15 | 32 | 171° S | 12h-20h | couvert | 0.9 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 32 | 170° S | 09h-20h | pluie | 1.7 | 7°C |
| Saint-Cyr-sur-le-Rhône | 15 | 31 | 165° SSE | 11h-20h | pluie | 1.0 | 7°C |
| Saint-Romain-des-Iles | 13 | 26 | 183° S | 10h-20h | pluie | 3.5 | 7°C |
| Nord du Pont d'Arciat | 13 | 26 | 183° S | 10h-20h | pluie | 3.5 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 36 | 190° S | 09h-20h | pluie | 3.3 | 7°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 28 | 207° SSO | 08h-20h | pluie | 9.6 | 9°C |
| Plage d'Excenevex | 23 | 29 | 217° SO | 08h-20h | pluie | 5.0 | 9°C |
| Plage du Vengeron | 18 | 28 | 207° SSO | 08h-20h | pluie | 9.6 | 9°C |
| Plage d'Hermance | 18 | 28 | 207° SSO | 08h-20h | pluie | 9.6 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 27 | 202° SSO | aucun | pluie | 22.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 20 | 193° SSO | aucun | pluie | 23.9 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 21 | 137° SE | aucun | pluie | 11.6 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 19 | 143° SE | aucun | pluie | 7.9 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 190° S | aucun | pluie | 6.9 | 12°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 196° SSO | 08h-12h | pluie | 4.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 17 | 184° S | aucun | pluie | 2.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 28 | 180° S | aucun | pluie | 5.4 | 10°C |
| Nord du Pont de Chavanay | 11 | 28 | 180° S | aucun | pluie | 5.4 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 20 | 197° SSO | aucun | pluie | 8.4 | 11°C |
| Saint-Cyr-sur-le-Rhône | 8 | 26 | 180° S | aucun | pluie | 6.7 | 9°C |
| Saint-Romain-des-Iles | 11 | 19 | 240° OSO | 12h-16h | soleil-couvert | 0.6 | 11°C |
| Nord du Pont d'Arciat | 11 | 19 | 240° OSO | 12h-16h | soleil-couvert | 0.6 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 29 | 200° SSO | aucun | pluie | 8.5 | 8°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 22 | 213° SSO | 08h-20h | pluie | 17.2 | 6°C |
| Plage d'Excenevex | 20 | 30 | 212° SSO | 08h-20h | pluie | 11.9 | 6°C |
| Plage du Vengeron | 16 | 22 | 213° SSO | 08h-20h | pluie | 17.2 | 6°C |
| Plage d'Hermance | 16 | 22 | 213° SSO | 08h-20h | pluie | 17.2 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 27 | 201° SSO | aucun | pluie | 15.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 9 | 31 | 213° SSO | aucun | pluie | 17.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 161° SSE | aucun | pluie | 6.8 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 154° SSE | aucun | pluie | 6.4 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 29 | 183° S | 10h-18h | pluie | 1.4 | 10°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 188° S | 08h-20h | pluie | 3.6 | 10°C |
| Cruas - Nuclear Spot | 11 | 24 | 191° S | 11h-16h | soleil-couvert | 0.3 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 25 | 173° S | aucun | pluie | 3.7 | 9°C |
| Nord du Pont de Chavanay | 10 | 25 | 173° S | aucun | pluie | 3.7 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 28 | 168° SSE | 08h-15h | pluie | 3.2 | 9°C |
| Saint-Cyr-sur-le-Rhône | 10 | 24 | 167° SSE | aucun | pluie | 2.5 | 9°C |
| Saint-Romain-des-Iles | 11 | 22 | 247° OSO | aucun | pluie | 7.9 | 8°C |
| Nord du Pont d'Arciat | 11 | 22 | 247° OSO | aucun | pluie | 7.9 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 22 | 185° S | aucun | pluie | 3.9 | 9°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 23 | 205° SSO | 08h-20h | pluie | 10.4 | 6°C |
| Plage d'Excenevex | 24 | 30 | 225° SO | 08h-20h | pluie | 7.7 | 6°C |
| Plage du Vengeron | 17 | 23 | 205° SSO | 08h-20h | pluie | 10.4 | 6°C |
| Plage d'Hermance | 17 | 23 | 205° SSO | 08h-20h | pluie | 10.4 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 20 | 155° SSE | aucun | pluie | 10.1 | 2°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 194° SSO | aucun | pluie | 7.8 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 117° ESE | aucun | pluie | 7.4 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 113° ESE | aucun | pluie | 7.4 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 30 | 176° S | 12h-20h | pluie | 2.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 34 | 191° S | 12h-20h | pluie | 2.7 | 8°C |
| Cruas - Nuclear Spot | 12 | 28 | 195° SSO | 15h-20h | pluie | 1.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 30 | 172° S | 12h-20h | pluie | 5.6 | 8°C |
| Nord du Pont de Chavanay | 12 | 30 | 172° S | 12h-20h | pluie | 5.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 35 | 184° S | 12h-20h | pluie | 6.9 | 8°C |
| Saint-Cyr-sur-le-Rhône | 12 | 33 | 175° S | 13h-20h | pluie | 5.1 | 8°C |
| Saint-Romain-des-Iles | 14 | 30 | 193° SSO | 13h-20h | pluie | 7.0 | 7°C |
| Nord du Pont d'Arciat | 14 | 30 | 193° SSO | 13h-20h | pluie | 7.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 29 | 200° SSO | 14h-20h | pluie | 5.7 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 23 | 30 | 201° SSO | 08h-20h | orage | 36.8 | 10°C |
| Plage d'Excenevex | 32 | 43 | 207° SSO | 08h-20h | orage | 34.9 | 10°C |
| Plage du Vengeron | 23 | 30 | 201° SSO | 08h-20h | orage | 36.8 | 10°C |
| Plage d'Hermance | 23 | 30 | 201° SSO | 08h-20h | orage | 36.8 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 30 | 202° SSO | aucun | pluie | 29.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 10 | 34 | 201° SSO | aucun | pluie | 23.1 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 133° SE | aucun | pluie | 15.5 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 135° SE | aucun | pluie | 14.7 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 185° S | 08h-19h | couvert | 0.6 | 13°C |
| La Roche-de-Glun - Base Nautique | 14 | 26 | 205° SSO | 08h-20h | pluie | 2.2 | 12°C |
| Cruas - Nuclear Spot | 11 | 23 | 165° SSE | 11h-15h | couvert | 0.3 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 27 | 171° S | 08h-15h | pluie | 2.4 | 12°C |
| Nord du Pont de Chavanay | 13 | 27 | 171° S | 08h-15h | pluie | 2.4 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 185° S | 08h-15h | pluie | 4.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 12 | 26 | 175° S | 08h-14h | pluie | 2.1 | 11°C |
| Saint-Romain-des-Iles | 11 | 22 | 212° SSO | 08h-13h | pluie | 4.8 | 11°C |
| Nord du Pont d'Arciat | 11 | 22 | 212° SSO | 08h-13h | pluie | 4.8 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 27 | 195° SSO | 08h-15h | pluie | 5.2 | 10°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 233° SO | 13h-20h | pluie | 6.3 | 9°C |
| Plage d'Excenevex | 14 | 23 | 228° SO | 16h-20h | pluie | 3.7 | 9°C |
| Plage du Vengeron | 12 | 16 | 233° SO | 13h-20h | pluie | 6.3 | 9°C |
| Plage d'Hermance | 12 | 16 | 233° SO | 13h-20h | pluie | 6.3 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 19 | 130° SE | aucun | pluie | 5.5 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 220° SO | aucun | pluie | 5.7 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 9 | 138° SE | aucun | couvert | 0.7 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 135° SE | aucun | couvert | 0.6 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 11 | 162° SSE | aucun | couvert | 0.6 | 11°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 183° S | aucun | couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 4 | 13 | 8° N | aucun | couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 21 | 155° SSE | aucun | pluie | 3.6 | 12°C |
| Nord du Pont de Chavanay | 6 | 21 | 155° SSE | aucun | pluie | 3.6 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 24 | 159° SSE | aucun | pluie | 7.8 | 11°C |
| Saint-Cyr-sur-le-Rhône | 6 | 17 | 153° SSE | aucun | pluie | 3.6 | 11°C |
| Saint-Romain-des-Iles | 9 | 18 | 192° SSO | aucun | pluie | 2.4 | 10°C |
| Nord du Pont d'Arciat | 9 | 18 | 192° SSO | aucun | pluie | 2.4 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 184° S | aucun | pluie | 2.4 | 11°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 27 | 209° SSO | 15h-20h | pluie | 13.1 | 9°C |
| Plage d'Excenevex | 22 | 30 | 213° SSO | 16h-20h | pluie | 6.1 | 9°C |
| Plage du Vengeron | 16 | 27 | 209° SSO | 15h-20h | pluie | 13.1 | 9°C |
| Plage d'Hermance | 16 | 27 | 209° SSO | 15h-20h | pluie | 13.1 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 26 | 179° S | aucun | pluie | 14.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 24 | 201° SSO | aucun | pluie | 16.3 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 24 | 177° S | aucun | pluie | 9.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 23 | 190° S | aucun | pluie | 8.8 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 27 | 203° SSO | 08h-17h | pluie | 5.4 | 11°C |
| La Roche-de-Glun - Base Nautique | 16 | 32 | 203° SSO | 08h-19h | pluie | 5.4 | 11°C |
| Cruas - Nuclear Spot | 9 | 23 | 199° SSO | aucun | pluie | 6.1 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 14 | 31 | 194° SSO | 08h-17h | pluie | 2.2 | 11°C |
| Nord du Pont de Chavanay | 14 | 31 | 194° SSO | 08h-17h | pluie | 2.2 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 42 | 181° S | 08h-18h | pluie | 2.6 | 12°C |
| Saint-Cyr-sur-le-Rhône | 16 | 36 | 186° S | 08h-17h | pluie | 3.0 | 11°C |
| Saint-Romain-des-Iles | 14 | 25 | 193° SSO | 08h-18h | pluie | 8.0 | 11°C |
| Nord du Pont d'Arciat | 14 | 25 | 193° SSO | 08h-18h | pluie | 8.0 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 19 | 41 | 194° SSO | 08h-19h | pluie | 3.6 | 12°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 23 | 218° SO | aucun | soleil-couvert | 0.6 |  |
| Plage d'Excenevex | 14 | 28 | 220° SO | aucun | soleil-couvert | 0.0 |  |
| Plage du Vengeron | 11 | 23 | 218° SO | aucun | soleil-couvert | 0.6 |  |
| Plage d'Hermance | 11 | 23 | 218° SO | aucun | soleil-couvert | 0.6 |  |
| Lac d'Annecy - Plage de Sévrier | 6 | 18 | 300° ONO | aucun | pluie | 1.2 |  |
| Lac du Bourget - Cap des Séselets | 5 | 16 | 274° O | aucun | pluie | 1.2 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 33 | 350° N | aucun | pluie | 4.2 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 35 | 337° NNO | aucun | pluie | 3.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 20° NNE | aucun | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 351° N | aucun | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 8 | 19 | 338° NNO | aucun | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 11 | 26 | 323° NO | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 11 | 26 | 323° NO | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 27 | 311° NO | 08h-13h | soleil | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 12 | 29 | 317° NO | 09h-13h | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 16 | 28 | 298° ONO | 08h-13h | soleil-couvert | 0.0 |  |
| Nord du Pont d'Arciat | 16 | 28 | 298° ONO | 08h-13h | soleil-couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 313° NO | 08h-13h | soleil-couvert | 0.0 |  |

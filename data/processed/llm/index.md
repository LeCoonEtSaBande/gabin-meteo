# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 19/12/2026 21:22 (Europe/Paris)
- Fichiers générés le : 2026-12-19T21:23:24+01:00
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

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 211° SSO | 08h-11h | pluie | 3.6 | 9°C |
| Plage d'Excenevex | 10 | 16 | 241° OSO | aucun | orage | 14.1 | 8°C |
| Plage du Vengeron | 12 | 17 | 234° SO | aucun | orage | 12.8 | 9°C |
| Plage d'Hermance | 11 | 16 | 195° SSO | aucun | orage | 13.3 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 0 | 146° SE | 08h-11h | pluie | 0.8 | 11°C |
| Lac du Bourget - Cap des Séselets | 16 | 22 | 219° SO | 08h-13h | pluie | 1.9 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 22 | 44 | 181° S | 08h-20h | soleil-couvert | 0.6 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 21 | 156° SSE | aucun | couvert | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 24 | 210° SSO | 08h-12h | pluie | 0.5 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 31 | 194° SSO | 10h-14h | couvert | 0.4 | 13°C |
| Cruas - Nuclear Spot | 7 | 13 | 201° SSO | aucun | orage | 12.4 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 26 | 174° S | 08h-17h | pluie | 1.6 | 11°C |
| Nord du Pont de Chavanay | 15 | 28 | 180° S | 08h-17h | pluie | 1.4 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 40 | 168° SSE | 08h-17h | pluie | 2.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 16 | 35 | 194° SSO | 08h-17h | couvert | 0.9 | 11°C |
| Saint-Romain-des-Iles | 17 | 30 | 181° S | 08h-14h | pluie | 4.6 | 10°C |
| Nord du Pont d'Arciat | 20 | 31 | 181° S | 08h-14h | pluie | 4.6 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 25 | 44 | 188° S | 08h-17h | pluie | 2.0 | 12°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 24 | 201° SSO | 14h-18h | couvert | 0.6 | 8°C |
| Plage d'Excenevex | 14 | 18 | 210° SSO | 14h-17h | pluie | 1.6 | 8°C |
| Plage du Vengeron | 17 | 22 | 208° SSO | 14h-18h | pluie | 1.9 | 8°C |
| Plage d'Hermance | 16 | 23 | 203° SSO | 13h-18h | couvert | 0.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 14 | 34 | 246° OSO | aucun | pluie | 2.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 10 | 13 | 171° S | aucun | pluie | 2.9 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 13 | 21 | 218° SO | 10h-15h | pluie | 1.1 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 143° SE | aucun | pluie | 3.9 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 13 | 170° S | aucun | soleil-couvert | 0.3 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 18 | 176° S | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 5 | 9 | 198° SSO | aucun | pluie | 2.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 14 | 158° SSE | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 7 | 12 | 165° SSE | aucun | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 23 | 175° S | aucun | couvert | 0.1 | 10°C |
| Saint-Cyr-sur-le-Rhône | 9 | 21 | 195° SSO | aucun | soleil-couvert | 0.1 | 10°C |
| Saint-Romain-des-Iles | 12 | 19 | 187° S | aucun | couvert | 0.2 | 10°C |
| Nord du Pont d'Arciat | 12 | 18 | 180° S | 10h-15h | couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 25 | 188° S | 08h-13h | couvert | 0.0 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 211° SSO | 10h-19h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 12 | 229° SO | aucun | couvert | 0.1 | 8°C |
| Plage du Vengeron | 8 | 11 | 205° SSO | aucun | couvert | 0.3 | 8°C |
| Plage d'Hermance | 9 | 14 | 181° S | aucun | couvert | 0.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 81° E | aucun | pluie | 3.3 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 7 | 149° SSE | aucun | pluie | 2.8 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 31° NNE | aucun | pluie | 11.4 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 18 | 5° N | aucun | pluie | 4.1 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 14 | 31° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 24° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 15 | 17° NNE | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 13 | 345° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 7 | 16 | 343° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 312° NO | aucun | soleil-couvert | 0.1 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 360° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 9 | 17 | 305° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 10 | 16 | 302° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 296° ONO | aucun | soleil-couvert | 0.2 | 9°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 223° SO | 08h-11h | pluie | 3.9 | 6°C |
| Plage d'Excenevex | 9 | 12 | 242° OSO | aucun | pluie | 3.2 | 6°C |
| Plage du Vengeron | 9 | 13 | 216° SO | aucun | pluie | 3.7 | 6°C |
| Plage d'Hermance | 8 | 12 | 216° SO | aucun | pluie | 4.4 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 8 | 329° NNO | aucun | pluie | 12.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 9 | 12 | 185° S | aucun | pluie | 10.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 22 | 2° N | 13h-20h | pluie | 17.4 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 3° N | 13h-20h | pluie | 8.9 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 31 | 6° N | 12h-20h | couvert | 0.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 16 | 26 | 2° N | 13h-20h | couvert | 0.4 | 7°C |
| Cruas - Nuclear Spot | 17 | 34 | 15° NNE | 13h-20h | couvert | 0.3 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 26 | 340° NNO | 11h-20h | couvert | 0.1 | 7°C |
| Nord du Pont de Chavanay | 15 | 26 | 340° NNO | 11h-20h | couvert | 0.1 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 23 | 340° NNO | 11h-17h | couvert | 0.8 | 6°C |
| Saint-Cyr-sur-le-Rhône | 12 | 23 | 340° NNO | 11h-17h | couvert | 0.8 | 6°C |
| Saint-Romain-des-Iles | 14 | 23 | 320° NO | 08h-20h | pluie | 1.1 | 7°C |
| Nord du Pont d'Arciat | 14 | 23 | 320° NO | 08h-20h | pluie | 1.1 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 20 | 333° NNO | 13h-17h | couvert | 0.4 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 188° S | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 4 | 5 | 165° SSE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 174° S | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 162° SSE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 332° NNO | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 9 | 329° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 26 | 9° N | 08h-20h | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 26 | 359° N | 11h-20h | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 16° NNE | 08h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 14° NNE | 09h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 18 | 35 | 11° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 336° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 9 | 16 | 336° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 15° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 15° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 5 | 7 | 171° S | aucun | couvert | 0.3 | 7°C |
| Nord du Pont d'Arciat | 5 | 7 | 171° S | aucun | couvert | 0.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 321° NO | aucun | couvert | 0.1 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 214° SO | aucun | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 9 | 54° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 9 | 54° NE | aucun | soleil | 0.0 | 8°C |
| Plage d'Hermance | 6 | 9 | 54° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 311° NO | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 3 | 63° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 15 | 42° NE | aucun | soleil | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 357° N | aucun | soleil-couvert | 0.0 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 3° N | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 2° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 12 | 30 | 5° N | 08h-12h | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 29° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 6 | 15 | 29° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 34° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 21° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 2 | 4 | 192° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 2 | 4 | 192° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 143° SE | aucun | soleil-couvert | 0.0 | 9°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 7° N | aucun | soleil | 0.0 | 11°C |
| Plage d'Excenevex | 5 | 6 | 7° N | aucun | soleil | 0.0 | 11°C |
| Plage du Vengeron | 5 | 6 | 7° N | aucun | soleil | 0.0 | 11°C |
| Plage d'Hermance | 5 | 6 | 7° N | aucun | soleil | 0.0 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 120° ESE | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 73° ENE | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 5 | 112° ESE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 4 | 212° SSO | aucun | soleil | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 32 | 11° N | 10h-20h | couvert | 0.1 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 23 | 8° N | 15h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 36 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 13 | 360° N | aucun | couvert | 0.3 | 10°C |
| Nord du Pont de Chavanay | 5 | 13 | 360° N | aucun | couvert | 0.3 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 336° NNO | aucun | couvert | 0.3 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 346° NNO | aucun | couvert | 0.6 | 9°C |
| Saint-Romain-des-Iles | 3 | 6 | 294° ONO | aucun | couvert | 0.3 | 9°C |
| Nord du Pont d'Arciat | 3 | 6 | 294° ONO | aucun | couvert | 0.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 340° NNO | aucun | soleil-couvert | 0.3 | 9°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 12°C |
| Plage d'Excenevex | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 12°C |
| Plage du Vengeron | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 12°C |
| Plage d'Hermance | 4 | 6 | 332° NNO | aucun | soleil | 0.0 | 12°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 111° ESE | aucun | soleil | 0.0 | 13°C |
| Lac du Bourget - Cap des Séselets | 4 | 7 | 95° E | aucun | soleil | 0.0 | 13°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 11 | 115° ESE | aucun | soleil | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 6 | 215° SO | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 25 | 17° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 7 | 18 | 19° NNE | aucun | couvert | 0.1 | 10°C |
| Cruas - Nuclear Spot | 12 | 28 | 21° NNE | 08h-12h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 12 | 54° NE | aucun | couvert | 0.2 | 9°C |
| Nord du Pont de Chavanay | 4 | 12 | 54° NE | aucun | couvert | 0.2 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 4° N | aucun | couvert | 0.3 | 9°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 44° NE | aucun | couvert | 0.2 | 9°C |
| Saint-Romain-des-Iles | 3 | 7 | 209° SSO | aucun | couvert | 0.2 | 10°C |
| Nord du Pont d'Arciat | 3 | 7 | 209° SSO | aucun | couvert | 0.2 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 12 | 13° NNE | aucun | couvert | 0.2 | 8°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 37° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 10 | 16 | 34° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 8 | 12 | 37° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 8 | 12 | 37° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 20 | 7° N | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 8 | 19 | 17° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 34 | 352° N | 11h-17h | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 35 | 349° N | 13h-16h | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 45 | 3° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 18 | 38 | 1° N | 08h-20h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 20 | 43 | 8° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 30 | 348° NNO | 08h-20h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 13 | 30 | 348° NNO | 08h-20h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 27 | 343° NNO | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 13 | 29 | 346° NNO | 08h-20h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 10 | 18 | 344° NNO | aucun | soleil-couvert | 0.6 | 6°C |
| Nord du Pont d'Arciat | 10 | 18 | 344° NNO | aucun | soleil-couvert | 0.6 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 25 | 347° NNO | 08h-16h | couvert | 0.0 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 18 | 32° NNE | 08h-11h | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 13 | 19 | 29° NNE | 08h-12h | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 12 | 18 | 32° NNE | 08h-11h | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 12 | 18 | 32° NNE | 08h-11h | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 19 | 16° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 3 | 14 | 22° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 18 | 6° N | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 18 | 351° N | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 33 | 6° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 15 | 30 | 360° N | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 18 | 40 | 11° N | 08h-20h | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 351° N | 08h-16h | couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 11 | 25 | 351° N | 08h-16h | couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 23 | 347° NNO | 08h-12h | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 11 | 25 | 347° NNO | 08h-15h | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 9 | 16 | 343° NNO | aucun | couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 9 | 16 | 343° NNO | aucun | couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 23 | 350° N | 08h-11h | couvert | 0.0 | 5°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 211° SSO | aucun | couvert | 0.3 | 4°C |
| Plage d'Excenevex | 3 | 7 | 194° SSO | aucun | couvert | 0.2 | 5°C |
| Plage du Vengeron | 4 | 8 | 211° SSO | aucun | couvert | 0.3 | 4°C |
| Plage d'Hermance | 4 | 8 | 211° SSO | aucun | couvert | 0.3 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 266° O | aucun | soleil-couvert | 0.2 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 180° S | aucun | couvert | 0.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 193° SSO | aucun | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 185° S | aucun | couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 19 | 3° N | aucun | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 360° N | aucun | couvert | 0.1 | 6°C |
| Cruas - Nuclear Spot | 9 | 21 | 18° NNE | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 37° NE | aucun | couvert | 0.1 | 6°C |
| Nord du Pont de Chavanay | 2 | 7 | 37° NE | aucun | couvert | 0.1 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 90° E | aucun | couvert | 0.2 | 5°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 10° N | aucun | couvert | 0.1 | 5°C |
| Saint-Romain-des-Iles | 4 | 6 | 162° SSE | aucun | pluie | 0.7 | 6°C |
| Nord du Pont d'Arciat | 4 | 6 | 162° SSE | aucun | pluie | 0.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 5 | 135° SE | aucun | couvert | 0.4 | 4°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 14 | 218° SO | aucun | pluie | 1.8 | 6°C |
| Plage d'Excenevex | 5 | 13 | 220° SO | aucun | pluie | 1.8 | 6°C |
| Plage du Vengeron | 6 | 14 | 218° SO | aucun | pluie | 1.8 | 6°C |
| Plage d'Hermance | 6 | 14 | 218° SO | aucun | pluie | 1.8 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 141° SE | aucun | pluie | 1.2 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 59° ENE | aucun | pluie | 1.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 348° NNO | aucun | pluie | 2.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 19 | 341° NNO | aucun | pluie | 2.4 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 2° N | 12h-20h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 359° N | 13h-20h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 12 | 30 | 4° N | 13h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 19 | 355° N | aucun | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 9 | 19 | 355° N | aucun | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 350° N | aucun | soleil-couvert | 0.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 350° N | aucun | pluie | 1.8 | 7°C |
| Saint-Romain-des-Iles | 8 | 15 | 344° NNO | aucun | couvert | 0.6 | 8°C |
| Nord du Pont d'Arciat | 8 | 15 | 344° NNO | aucun | couvert | 0.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 231° SO | 11h-20h | pluie | 0.7 | 7°C |
| Plage d'Excenevex | 12 | 17 | 234° SO | 16h-20h | pluie | 0.7 | 7°C |
| Plage du Vengeron | 13 | 18 | 231° SO | 11h-20h | pluie | 0.7 | 7°C |
| Plage d'Hermance | 13 | 18 | 231° SO | 11h-20h | pluie | 0.7 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 181° S | aucun | pluie | 0.5 | 5°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 276° O | aucun | couvert | 0.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 21 | 178° S | aucun | couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 172° S | aucun | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 187° S | 14h-20h | pluie | 0.5 | 7°C |
| La Roche-de-Glun - Base Nautique | 15 | 34 | 190° S | 12h-20h | couvert | 0.1 | 7°C |
| Cruas - Nuclear Spot | 8 | 17 | 201° SSO | aucun | couvert | 0.3 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 35 | 183° S | 14h-20h | couvert | 0.3 | 8°C |
| Nord du Pont de Chavanay | 12 | 35 | 183° S | 14h-20h | couvert | 0.3 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 36 | 172° S | 14h-20h | couvert | 0.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 13 | 35 | 175° S | 13h-20h | couvert | 0.2 | 7°C |
| Saint-Romain-des-Iles | 13 | 24 | 181° S | 15h-20h | couvert | 0.4 | 5°C |
| Nord du Pont d'Arciat | 13 | 24 | 181° S | 15h-20h | couvert | 0.4 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 35 | 194° SSO | 16h-20h | couvert | 0.3 | 7°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 217° SO | 08h-20h | pluie | 2.5 | 6°C |
| Plage d'Excenevex | 16 | 22 | 232° SO | 08h-20h | pluie | 1.3 | 7°C |
| Plage du Vengeron | 13 | 17 | 217° SO | 08h-20h | pluie | 2.5 | 6°C |
| Plage d'Hermance | 13 | 17 | 217° SO | 08h-20h | pluie | 2.5 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 19 | 200° SSO | aucun | pluie | 3.8 | 4°C |
| Lac du Bourget - Cap des Séselets | 1 | 9 | 175° S | aucun | pluie | 6.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 15 | 160° SSE | aucun | pluie | 3.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 15 | 162° SSE | aucun | pluie | 3.6 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 13 | 172° S | aucun | soleil | 0.6 | 9°C |
| La Roche-de-Glun - Base Nautique | 8 | 22 | 194° SSO | aucun | soleil | 0.6 | 8°C |
| Cruas - Nuclear Spot | 2 | 13 | 223° SO | aucun | pluie | 1.8 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 24 | 176° S | aucun | soleil | 0.0 | 9°C |
| Nord du Pont de Chavanay | 6 | 24 | 176° S | aucun | soleil | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 24 | 183° S | aucun | soleil | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 7 | 25 | 179° S | aucun | soleil | 0.0 | 9°C |
| Saint-Romain-des-Iles | 8 | 19 | 212° SSO | aucun | soleil | 0.6 | 8°C |
| Nord du Pont d'Arciat | 8 | 19 | 212° SSO | aucun | soleil | 0.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 26 | 195° SSO | aucun | soleil | 0.0 | 9°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 251° OSO | aucun | pluie | 1.5 | 8°C |
| Plage d'Excenevex | 5 | 12 | 290° ONO | aucun | pluie | 1.2 | 7°C |
| Plage du Vengeron | 9 | 13 | 251° OSO | aucun | pluie | 1.5 | 8°C |
| Plage d'Hermance | 9 | 13 | 251° OSO | aucun | pluie | 1.5 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 126° SE | aucun | pluie | 1.5 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 14 | 260° O | aucun | pluie | 1.6 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 29 | 164° SSE | aucun | pluie | 1.3 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 27 | 157° SSE | aucun | pluie | 0.7 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 211° SSO | 11h-20h | pluie | 2.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 30 | 208° SSO | 10h-20h | pluie | 1.7 | 8°C |
| Cruas - Nuclear Spot | 7 | 33 | 208° SSO | aucun | pluie | 2.3 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 38 | 194° SSO | 09h-20h | pluie | 1.9 | 8°C |
| Nord du Pont de Chavanay | 16 | 38 | 194° SSO | 09h-20h | pluie | 1.9 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 20 | 41 | 184° S | 08h-20h | pluie | 6.7 | 8°C |
| Saint-Cyr-sur-le-Rhône | 18 | 38 | 188° S | 08h-20h | pluie | 3.1 | 8°C |
| Saint-Romain-des-Iles | 20 | 37 | 180° S | 08h-20h | pluie | 1.9 | 7°C |
| Nord du Pont d'Arciat | 20 | 37 | 180° S | 08h-20h | pluie | 1.9 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 42 | 208° SSO | 08h-20h | pluie | 6.2 | 8°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 224° SO | 08h-13h | soleil-couvert | 0.6 |  |
| Plage d'Excenevex | 16 | 23 | 232° SO | 08h-13h | couvert | 0.0 |  |
| Plage du Vengeron | 14 | 19 | 224° SO | 08h-13h | soleil-couvert | 0.6 |  |
| Plage d'Hermance | 14 | 19 | 224° SO | 08h-13h | soleil-couvert | 0.6 |  |
| Lac d'Annecy - Plage de Sévrier | 7 | 17 | 156° SSE | aucun | couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 178° S | aucun | couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 22 | 174° S | aucun | couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 20 | 174° S | aucun | soleil-couvert | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 20 | 185° S | aucun | couvert | 0.6 |  |
| La Roche-de-Glun - Base Nautique | 12 | 23 | 188° S | 08h-13h | couvert | 0.6 |  |
| Cruas - Nuclear Spot | 5 | 16 | 197° SSO | aucun | soleil-couvert | 0.6 |  |
| Centrale de Saint-Alban-du-Rhône | 13 | 30 | 169° S | 08h-13h | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 13 | 30 | 169° S | 08h-13h | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 27 | 179° S | 08h-13h | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 14 | 30 | 170° S | 08h-13h | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 13 | 23 | 169° S | 10h-13h | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 13 | 23 | 169° S | 10h-13h | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 27 | 186° S | 08h-13h | soleil-couvert | 0.0 |  |

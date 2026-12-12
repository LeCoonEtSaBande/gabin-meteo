# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 12/12/2026 21:54 (Europe/Paris)
- Fichiers générés le : 2026-12-12T21:57:25+01:00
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

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 224° SO | aucun | soleil | 0.0 | 6°C |
| Plage d'Excenevex | 10 | 14 | 42° NE | aucun | soleil | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 252° OSO | aucun | soleil | 0.0 | 6°C |
| Plage d'Hermance | 5 | 8 | 61° ENE | aucun | soleil | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 6 | 337° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 24° NNE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 34 | 352° N | 08h-12h | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 0 | 341° NNO | 08h-12h | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 25 | 8° N | 08h-18h | soleil | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 10° N | aucun | soleil | 0.0 | 8°C |
| Cruas - Nuclear Spot | 16 | 32 | 18° NNE | 08h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 17 | 351° N | aucun | soleil | 0.0 | 8°C |
| Nord du Pont de Chavanay | 8 | 14 | 336° NNO | aucun | soleil | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 9 | 358° N | aucun | soleil | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 13° NNE | aucun | soleil | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 4 | 76° ENE | aucun | soleil | 0.0 | 7°C |
| Nord du Pont d'Arciat | 4 | 5 | 58° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 5° N | aucun | soleil | 0.0 | 6°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 226° SO | 09h-20h | pluie | 1.7 | 8°C |
| Plage d'Excenevex | 7 | 11 | 217° SO | aucun | pluie | 1.6 | 7°C |
| Plage du Vengeron | 9 | 14 | 157° SSE | aucun | pluie | 2.0 | 7°C |
| Plage d'Hermance | 12 | 16 | 186° S | 12h-18h | couvert | 0.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 5 | 182° S | aucun | pluie | 5.6 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 174° S | aucun | pluie | 3.7 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 356° N | aucun | pluie | 3.2 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 14 | 322° NO | aucun | pluie | 2.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 12 | 2° N | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 4 | 8 | 309° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 9 | 17 | 16° NNE | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 4 | 200° SSO | aucun | couvert | 0.7 | 8°C |
| Nord du Pont de Chavanay | 2 | 3 | 191° S | aucun | soleil-couvert | 0.8 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 119° ESE | aucun | pluie | 0.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 216° SO | aucun | pluie | 1.3 | 8°C |
| Saint-Romain-des-Iles | 6 | 10 | 182° S | aucun | pluie | 2.7 | 8°C |
| Nord du Pont d'Arciat | 6 | 10 | 196° SSO | aucun | pluie | 3.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 5 | 126° SE | aucun | pluie | 2.1 | 6°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 240° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 3 | 189° S | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 6 | 7 | 252° OSO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 231° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 309° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 357° N | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 21 | 28° NNE | 14h-20h | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 352° N | 14h-19h | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 353° N | 11h-20h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 13 | 20 | 347° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 17 | 34 | 9° N | 10h-20h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 17 | 8° N | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 9 | 16 | 12° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 357° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 2° N | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 4 | 223° SO | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 4 | 223° SO | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 4 | 311° NO | aucun | couvert | 0.0 | 5°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 236° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 5 | 229° SO | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 6 | 233° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 5 | 232° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 351° N | aucun | soleil | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 4 | 139° SE | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 11 | 176° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 6 | 223° SO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 18 | 10° N | 08h-12h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 9 | 13 | 10° N | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 14 | 31 | 10° N | 08h-15h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 13 | 6° N | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 7 | 13 | 6° N | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 11° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 11° N | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 4 | 65° ENE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 3 | 4 | 65° ENE | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 99° E | aucun | couvert | 0.0 | 5°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 253° OSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 6 | 8 | 234° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 8 | 10 | 189° S | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 2 | 3 | 225° SO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 332° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 3 | 3 | 107° ESE | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 31 | 173° S | 10h-20h | soleil-couvert | 0.0 | 12°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 179° S | aucun | soleil-couvert | 0.0 | 14°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 26 | 205° SSO | 08h-20h | soleil-couvert | 0.1 | 12°C |
| La Roche-de-Glun - Base Nautique | 16 | 28 | 199° SSO | 09h-20h | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 8 | 14 | 211° SSO | aucun | couvert | 0.2 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 31 | 175° S | 09h-20h | soleil-couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 17 | 31 | 175° S | 09h-20h | soleil-couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 37 | 194° SSO | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 19 | 37 | 194° SSO | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 14 | 20 | 182° S | 17h-20h | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 14 | 20 | 182° S | 17h-20h | soleil-couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 18 | 32 | 198° SSO | 11h-20h | soleil-couvert | 0.0 | 12°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 202° SSO | 13h-16h | pluie | 3.4 | 9°C |
| Plage d'Excenevex | 13 | 16 | 194° SSO | 13h-16h | pluie | 3.7 | 9°C |
| Plage du Vengeron | 12 | 15 | 196° SSO | aucun | pluie | 7.0 | 9°C |
| Plage d'Hermance | 11 | 16 | 204° SSO | aucun | pluie | 5.8 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 4° N | aucun | pluie | 7.3 | 9°C |
| Lac du Bourget - Cap des Séselets | 6 | 9 | 114° ESE | aucun | pluie | 7.9 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 23 | 46 | 165° SSE | 08h-20h | pluie | 6.4 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 18 | 167° SSE | aucun | pluie | 1.2 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 15 | 173° S | aucun | pluie | 8.5 | 10°C |
| La Roche-de-Glun - Base Nautique | 9 | 17 | 178° S | aucun | pluie | 5.4 | 10°C |
| Cruas - Nuclear Spot | 6 | 16 | 185° S | aucun | pluie | 3.9 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 145° SE | aucun | pluie | 4.2 | 10°C |
| Nord du Pont de Chavanay | 7 | 16 | 145° SE | aucun | pluie | 4.2 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 156° SSE | aucun | pluie | 3.9 | 10°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 154° SSE | aucun | pluie | 4.2 | 9°C |
| Saint-Romain-des-Iles | 6 | 13 | 175° S | aucun | pluie | 5.1 | 9°C |
| Nord du Pont d'Arciat | 6 | 13 | 175° S | aucun | pluie | 5.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 185° S | aucun | pluie | 5.7 | 9°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 22° NNE | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 5 | 8 | 22° NNE | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 5 | 8 | 22° NNE | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 5 | 8 | 22° NNE | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 3 | 90° E | aucun | couvert | 0.1 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 110° ESE | aucun | pluie | 0.9 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 38 | 159° SSE | 08h-14h | couvert | 0.4 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 29 | 170° S | aucun | pluie | 7.9 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 20 | 185° S | aucun | pluie | 10.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 12 | 23 | 195° SSO | 08h-12h | pluie | 3.9 | 9°C |
| Cruas - Nuclear Spot | 12 | 26 | 184° S | aucun | pluie | 12.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 27 | 190° S | 08h-12h | pluie | 2.1 | 9°C |
| Nord du Pont de Chavanay | 10 | 27 | 190° S | 08h-12h | pluie | 2.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 38 | 174° S | 08h-15h | pluie | 1.7 | 9°C |
| Saint-Cyr-sur-le-Rhône | 12 | 33 | 182° S | 08h-13h | pluie | 2.1 | 9°C |
| Saint-Romain-des-Iles | 14 | 25 | 181° S | 08h-14h | pluie | 1.1 | 9°C |
| Nord du Pont d'Arciat | 14 | 25 | 181° S | 08h-14h | pluie | 1.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 33 | 173° S | 08h-12h | pluie | 1.1 | 9°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 24 | 242° OSO | 10h-20h | pluie | 1.0 | 11°C |
| Plage d'Excenevex | 15 | 24 | 242° OSO | 10h-20h | pluie | 1.0 | 11°C |
| Plage du Vengeron | 15 | 24 | 242° OSO | 10h-20h | pluie | 1.0 | 11°C |
| Plage d'Hermance | 15 | 24 | 242° OSO | 10h-20h | pluie | 1.0 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 16 | 141° SE | aucun | pluie | 1.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 6 | 15 | 132° SE | aucun | pluie | 1.7 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 16 | 139° SE | aucun | soleil-couvert | 0.3 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 10 | 167° SSE | aucun | soleil-couvert | 0.6 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 189° S | 13h-20h | pluie | 2.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 29 | 191° S | 12h-20h | pluie | 1.2 | 9°C |
| Cruas - Nuclear Spot | 10 | 22 | 187° S | aucun | pluie | 3.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 32 | 175° S | 11h-20h | couvert | 0.7 | 8°C |
| Nord du Pont de Chavanay | 13 | 32 | 175° S | 11h-20h | couvert | 0.7 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 37 | 178° S | 11h-20h | pluie | 1.3 | 7°C |
| Saint-Cyr-sur-le-Rhône | 13 | 32 | 170° S | 11h-20h | couvert | 0.7 | 8°C |
| Saint-Romain-des-Iles | 16 | 32 | 173° S | 10h-20h | pluie | 4.0 | 7°C |
| Nord du Pont d'Arciat | 16 | 32 | 173° S | 10h-20h | pluie | 4.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 37 | 193° SSO | 12h-20h | pluie | 3.7 | 8°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 24 | 203° SSO | 08h-20h | pluie | 9.9 | 4°C |
| Plage d'Excenevex | 22 | 29 | 216° SO | 08h-20h | pluie | 5.2 | 5°C |
| Plage du Vengeron | 17 | 24 | 203° SSO | 08h-20h | pluie | 9.9 | 4°C |
| Plage d'Hermance | 17 | 24 | 203° SSO | 08h-20h | pluie | 9.9 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 22 | 211° SSO | aucun | pluie | 7.7 | 2°C |
| Lac du Bourget - Cap des Séselets | 7 | 22 | 198° SSO | aucun | pluie | 11.3 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 17 | 357° N | aucun | pluie | 8.1 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 19 | 308° NO | aucun | pluie | 7.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 20 | 184° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 6 | 24 | 196° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 4 | 18 | 214° SO | aucun | soleil-couvert | 0.6 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 20 | 270° O | aucun | pluie | 2.4 | 8°C |
| Nord du Pont de Chavanay | 6 | 20 | 270° O | aucun | pluie | 2.4 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 22 | 259° O | aucun | pluie | 1.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 8 | 20 | 270° O | aucun | pluie | 3.0 | 7°C |
| Saint-Romain-des-Iles | 13 | 23 | 269° O | 11h-18h | couvert | 0.8 | 5°C |
| Nord du Pont d'Arciat | 13 | 23 | 269° O | 11h-18h | couvert | 0.8 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 263° O | aucun | pluie | 3.0 | 7°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 16 | 209° SSO | 08h-15h | pluie | 2.6 | 3°C |
| Plage d'Excenevex | 12 | 20 | 224° SO | 08h-13h | pluie | 2.4 | 4°C |
| Plage du Vengeron | 11 | 16 | 209° SSO | 08h-15h | pluie | 2.6 | 3°C |
| Plage d'Hermance | 11 | 16 | 209° SSO | 08h-15h | pluie | 2.6 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 162° SSE | aucun | pluie | 3.6 | 0°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 213° SSO | aucun | pluie | 3.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 20 | 357° N | aucun | pluie | 3.2 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 21 | 352° N | aucun | pluie | 2.5 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 11° N | 12h-20h | couvert | 0.4 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 357° N | 14h-20h | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 10 | 24 | 22° NNE | aucun | soleil-couvert | 0.6 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 18 | 335° NNO | aucun | pluie | 4.8 | 4°C |
| Nord du Pont de Chavanay | 9 | 18 | 335° NNO | aucun | pluie | 4.8 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 20 | 328° NNO | aucun | pluie | 4.8 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 19 | 330° NNO | aucun | pluie | 4.8 | 4°C |
| Saint-Romain-des-Iles | 13 | 22 | 298° ONO | 08h-14h | pluie | 1.8 | 4°C |
| Nord du Pont d'Arciat | 13 | 22 | 298° ONO | 08h-14h | pluie | 1.8 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 330° NNO | aucun | pluie | 6.6 | 4°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 228° SO | aucun | pluie | 7.2 | 3°C |
| Plage d'Excenevex | 8 | 13 | 237° OSO | aucun | pluie | 5.4 | 4°C |
| Plage du Vengeron | 10 | 14 | 228° SO | aucun | pluie | 7.2 | 3°C |
| Plage d'Hermance | 10 | 14 | 228° SO | aucun | pluie | 7.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 137° SE | aucun | pluie | 6.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 340° NNO | aucun | pluie | 6.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 12° NNE | aucun | pluie | 4.3 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 358° N | aucun | pluie | 4.2 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 18 | 13° NNE | aucun | couvert | 0.7 | 5°C |
| La Roche-de-Glun - Base Nautique | 3 | 14 | 4° N | aucun | pluie | 1.3 | 4°C |
| Cruas - Nuclear Spot | 10 | 28 | 8° N | aucun | couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 6 | 153° SSE | aucun | pluie | 2.6 | 3°C |
| Nord du Pont de Chavanay | 2 | 6 | 153° SSE | aucun | pluie | 2.6 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 160° SSE | aucun | pluie | 3.2 | 2°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 153° SSE | aucun | pluie | 2.6 | 3°C |
| Saint-Romain-des-Iles | 7 | 13 | 175° S | aucun | pluie | 6.8 | 3°C |
| Nord du Pont d'Arciat | 7 | 13 | 175° S | aucun | pluie | 6.8 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 12 | 138° SE | aucun | pluie | 5.8 | 2°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 11 | 224° SO | aucun | couvert | 0.9 | 8°C |
| Plage d'Excenevex | 11 | 15 | 224° SO | aucun | couvert | 0.8 | 8°C |
| Plage du Vengeron | 8 | 11 | 224° SO | aucun | couvert | 0.9 | 8°C |
| Plage d'Hermance | 8 | 11 | 224° SO | aucun | couvert | 0.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 104° ESE | aucun | pluie | 1.3 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 174° S | aucun | pluie | 1.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 20 | 346° NNO | aucun | pluie | 1.2 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 19 | 320° NO | aucun | pluie | 1.2 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 15 | 20° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 18° NNE | aucun | soleil-couvert | 0.6 | 9°C |
| Cruas - Nuclear Spot | 10 | 22 | 21° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 16° NNE | aucun | pluie | 1.3 | 10°C |
| Nord du Pont de Chavanay | 4 | 10 | 16° NNE | aucun | pluie | 1.3 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 74° ENE | aucun | couvert | 0.7 | 9°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 18° NNE | aucun | couvert | 0.7 | 9°C |
| Saint-Romain-des-Iles | 8 | 16 | 297° ONO | aucun | couvert | 0.4 | 9°C |
| Nord du Pont d'Arciat | 8 | 16 | 297° ONO | aucun | couvert | 0.4 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 8 | 184° S | aucun | pluie | 1.4 | 8°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 12 | 185° S | aucun | pluie | 10.8 | 7°C |
| Plage d'Excenevex | 6 | 8 | 108° ESE | aucun | pluie | 1.8 | 7°C |
| Plage du Vengeron | 6 | 12 | 185° S | aucun | pluie | 10.8 | 7°C |
| Plage d'Hermance | 6 | 12 | 185° S | aucun | pluie | 10.8 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 81° E | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 25° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 22 | 352° N | aucun | couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 23 | 344° NNO | aucun | couvert | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 32 | 2° N | 08h-20h | soleil | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 13 | 28 | 358° N | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 15 | 34 | 7° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 19 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 9 | 19 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 336° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 342° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 9 | 17 | 324° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 9 | 17 | 324° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 17 | 337° NNO | aucun | soleil | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 13 | 32° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 6 | 11 | 40° NE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 7 | 13 | 32° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 7 | 13 | 32° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 4 | 72° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 5 | 12 | 17° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 164° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 174° S | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 17 | 175° S | aucun | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 19 | 186° S | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 7 | 24 | 25° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 184° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 10 | 22 | 184° S | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 24 | 174° S | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 11 | 23 | 174° S | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 5 | 11 | 168° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 5 | 11 | 168° SSE | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 16 | 141° SE | aucun | soleil-couvert | 0.0 | 6°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 285° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 49° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 6 | 285° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 285° ONO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 114° ESE | aucun | soleil | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 346° NNO | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 19 | 186° S | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 18 | 170° S | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 200° SSO | 12h-16h | couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 198° SSO | 08h-20h | soleil-couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 10 | 22 | 189° S | aucun | couvert | 0.6 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 34 | 185° S | 08h-20h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 15 | 34 | 185° S | 08h-20h | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 33 | 175° S | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Saint-Cyr-sur-le-Rhône | 16 | 35 | 177° S | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 13 | 22 | 167° SSE | 09h-18h | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 13 | 22 | 167° SSE | 09h-18h | soleil-couvert | 0.0 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 26 | 182° S | 08h-20h | soleil-couvert | 0.0 | 11°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 7 | 327° NNO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Excenevex | 3 | 5 | 39° NE | aucun | couvert | 0.0 |  |
| Plage du Vengeron | 3 | 7 | 327° NNO | aucun | soleil-couvert | 0.0 |  |
| Plage d'Hermance | 3 | 7 | 327° NNO | aucun | soleil-couvert | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 261° O | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 8° N | aucun | soleil-couvert | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 22 | 188° S | aucun | soleil-couvert | 0.0 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 19 | 190° S | aucun | soleil | 0.0 |  |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 28 | 200° SSO | 08h-13h | soleil-couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 188° S | 08h-13h | soleil-couvert | 0.0 |  |
| Cruas - Nuclear Spot | 9 | 22 | 193° SSO | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 16 | 37 | 185° S | 08h-13h | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 16 | 37 | 185° S | 08h-13h | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 38 | 171° S | 08h-13h | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 18 | 40 | 177° S | 08h-13h | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 15 | 26 | 170° S | 08h-13h | soleil-couvert | 0.0 |  |
| Nord du Pont d'Arciat | 15 | 26 | 170° S | 08h-13h | soleil-couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 28 | 177° S | 08h-13h | soleil-couvert | 0.0 |  |

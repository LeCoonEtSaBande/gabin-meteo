# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 13/12/2026 21:06 (Europe/Paris)
- Fichiers générés le : 2026-12-13T21:10:09+01:00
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

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 221° SO | 08h-18h | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 10 | 0 | 216° SO | aucun | couvert | 0.1 | 7°C |
| Plage du Vengeron | 9 | 13 | 149° SSE | aucun | couvert | 0.2 | 8°C |
| Plage d'Hermance | 12 | 0 | 185° S | 14h-17h | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 0 | 344° NNO | aucun | pluie | 1.6 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 7 | 208° SSO | aucun | couvert | 0.9 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 2° N | 11h-14h | couvert | 0.1 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 0 | 331° NNO | aucun | couvert | 0.9 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 12 | 360° N | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 4 | 6 | 6° N | aucun | couvert | 0.2 | 9°C |
| Cruas - Nuclear Spot | 8 | 13 | 42° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 5 | 155° SSE | aucun | soleil-couvert | 0.2 | 7°C |
| Nord du Pont de Chavanay | 3 | 5 | 153° SSE | aucun | couvert | 0.4 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 115° ESE | aucun | couvert | 0.1 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 216° SO | aucun | couvert | 0.2 | 7°C |
| Saint-Romain-des-Iles | 6 | 10 | 162° SSE | aucun | couvert | 0.4 | 8°C |
| Nord du Pont d'Arciat | 8 | 11 | 177° S | aucun | pluie | 1.3 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 6 | 141° SE | aucun | couvert | 0.7 | 4°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 220° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 55° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 221° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 6 | 8 | 229° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 349° N | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 6 | 31° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 30 | 351° N | 12h-20h | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 25 | 323° NO | 08h-20h | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 25 | 5° N | 12h-20h | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 340° NNO | aucun | soleil-couvert | 0.1 | 10°C |
| Cruas - Nuclear Spot | 16 | 32 | 11° N | 08h-20h | soleil | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 13 | 353° N | aucun | couvert | 0.1 | 10°C |
| Nord du Pont de Chavanay | 7 | 12 | 347° NNO | aucun | couvert | 0.2 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 5 | 122° ESE | aucun | couvert | 0.2 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 3° N | aucun | couvert | 0.1 | 10°C |
| Saint-Romain-des-Iles | 4 | 7 | 341° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 5 | 8 | 347° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 4 | 62° ENE | aucun | soleil-couvert | 0.0 | 6°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 203° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 4 | 6 | 260° O | aucun | soleil | 0.0 | 7°C |
| Plage du Vengeron | 3 | 3 | 261° O | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 6 | 193° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 356° N | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 143° SE | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 12 | 185° S | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 6 | 223° SO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 16 | 6° N | aucun | soleil | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 4 | 9 | 343° NNO | aucun | soleil | 0.0 | 11°C |
| Cruas - Nuclear Spot | 13 | 28 | 21° NNE | 08h-13h | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 4 | 172° S | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 12 | 319° NO | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 133° SE | aucun | soleil | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 28° NNE | aucun | soleil | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 3 | 180° S | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont d'Arciat | 3 | 4 | 93° E | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 4 | 122° ESE | aucun | soleil-couvert | 0.0 | 4°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 8 | 250° OSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 60° ENE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 7 | 9 | 197° SSO | aucun | couvert | 0.0 | 11°C |
| Plage d'Hermance | 4 | 6 | 191° S | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 350° N | aucun | couvert | 0.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 55° NE | aucun | couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 19 | 35 | 172° S | 09h-20h | couvert | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 178° S | aucun | soleil-couvert | 0.0 | 14°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 28 | 203° SSO | 08h-20h | couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 18 | 31 | 197° SSO | 10h-20h | couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 8 | 13 | 212° SSO | aucun | couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 17 | 30 | 179° S | 09h-20h | couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 17 | 30 | 179° S | 09h-20h | couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 18 | 35 | 194° SSO | 08h-20h | couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 18 | 35 | 194° SSO | 08h-20h | couvert | 0.0 | 12°C |
| Saint-Romain-des-Iles | 12 | 17 | 189° S | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 12 | 17 | 189° S | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 29 | 194° SSO | 11h-20h | soleil-couvert | 0.0 | 12°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 245° OSO | aucun | couvert | 0.0 | 10°C |
| Plage d'Excenevex | 7 | 9 | 256° OSO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 201° SSO | aucun | couvert | 0.0 | 11°C |
| Plage d'Hermance | 5 | 8 | 219° SO | aucun | couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 70° ENE | aucun | couvert | 0.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 73° ENE | aucun | couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 26 | 54 | 165° SSE | 08h-20h | couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 21 | 179° S | 13h-16h | couvert | 0.0 | 12°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 30 | 207° SSO | 08h-17h | orage | 27.1 | 11°C |
| La Roche-de-Glun - Base Nautique | 16 | 30 | 202° SSO | 08h-16h | orage | 18.2 | 11°C |
| Cruas - Nuclear Spot | 14 | 28 | 181° S | 08h-14h | orage | 10.3 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 30 | 174° S | 08h-15h | orage | 7.4 | 10°C |
| Nord du Pont de Chavanay | 16 | 30 | 174° S | 08h-15h | orage | 7.4 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 32 | 186° S | 08h-15h | pluie | 5.1 | 10°C |
| Saint-Cyr-sur-le-Rhône | 16 | 32 | 186° S | 08h-15h | pluie | 5.1 | 10°C |
| Saint-Romain-des-Iles | 15 | 24 | 201° SSO | aucun | orage | 14.1 | 9°C |
| Nord du Pont d'Arciat | 15 | 24 | 201° SSO | aucun | orage | 14.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 29 | 208° SSO | 11h-15h | pluie | 4.1 | 9°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 14 | 247° OSO | aucun | couvert | 0.5 | 9°C |
| Plage d'Excenevex | 10 | 14 | 247° OSO | aucun | couvert | 0.2 | 9°C |
| Plage du Vengeron | 10 | 14 | 247° OSO | aucun | couvert | 0.5 | 9°C |
| Plage d'Hermance | 10 | 14 | 247° OSO | aucun | couvert | 0.4 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 129° SE | aucun | pluie | 1.4 | 8°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 155° SSE | aucun | pluie | 1.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 27 | 58 | 161° SSE | 08h-18h | pluie | 2.5 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 12 | 30 | 169° S | 14h-17h | couvert | 0.9 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 23 | 194° SSO | aucun | pluie | 2.4 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 24 | 198° SSO | 11h-14h | couvert | 0.6 | 10°C |
| Cruas - Nuclear Spot | 9 | 19 | 177° S | aucun | pluie | 3.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 182° S | 09h-16h | couvert | 0.3 | 9°C |
| Nord du Pont de Chavanay | 11 | 25 | 182° S | 09h-16h | couvert | 0.3 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 29 | 172° S | 08h-18h | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 30 | 174° S | 08h-17h | couvert | 0.3 | 9°C |
| Saint-Romain-des-Iles | 12 | 22 | 179° S | 11h-16h | couvert | 0.3 | 9°C |
| Nord du Pont d'Arciat | 12 | 22 | 179° S | 11h-16h | couvert | 0.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 22 | 187° S | 12h-20h | couvert | 0.0 | 10°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 17 | 29 | 246° OSO | 10h-17h | pluie | 5.2 | 8°C |
| Plage d'Excenevex | 17 | 29 | 246° OSO | 10h-17h | pluie | 5.2 | 8°C |
| Plage du Vengeron | 17 | 29 | 246° OSO | 10h-17h | pluie | 5.2 | 8°C |
| Plage d'Hermance | 17 | 29 | 246° OSO | 10h-17h | pluie | 5.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 14 | 151° SSE | aucun | pluie | 10.3 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 12 | 138° SE | aucun | pluie | 14.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 22 | 152° SSE | aucun | pluie | 7.4 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 18 | 169° S | aucun | pluie | 7.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 189° S | 08h-18h | pluie | 2.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 16 | 33 | 190° S | 08h-19h | pluie | 3.0 | 9°C |
| Cruas - Nuclear Spot | 9 | 23 | 193° SSO | aucun | pluie | 3.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 35 | 181° S | 08h-18h | pluie | 3.5 | 9°C |
| Nord du Pont de Chavanay | 16 | 35 | 181° S | 08h-18h | pluie | 3.5 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 19 | 41 | 174° S | 08h-20h | pluie | 6.6 | 9°C |
| Saint-Cyr-sur-le-Rhône | 17 | 40 | 175° S | 08h-19h | pluie | 6.0 | 8°C |
| Saint-Romain-des-Iles | 14 | 32 | 173° S | 08h-20h | pluie | 6.3 | 9°C |
| Nord du Pont d'Arciat | 14 | 32 | 173° S | 08h-20h | pluie | 6.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 15 | 33 | 181° S | 08h-20h | pluie | 5.1 | 9°C |

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 243° OSO | aucun | pluie | 1.7 | 9°C |
| Plage d'Excenevex | 10 | 15 | 243° OSO | aucun | pluie | 1.7 | 9°C |
| Plage du Vengeron | 10 | 15 | 243° OSO | aucun | pluie | 1.7 | 9°C |
| Plage d'Hermance | 10 | 15 | 243° OSO | aucun | pluie | 1.7 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 10 | 122° ESE | aucun | pluie | 6.5 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 15 | 234° SO | aucun | pluie | 6.8 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 14 | 153° SSE | aucun | pluie | 4.8 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 12 | 170° S | aucun | pluie | 2.2 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 201° SSO | aucun | pluie | 1.2 | 7°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 194° SSO | aucun | pluie | 2.4 | 7°C |
| Cruas - Nuclear Spot | 6 | 14 | 190° S | aucun | soleil-couvert | 0.6 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 24 | 174° S | aucun | pluie | 3.7 | 8°C |
| Nord du Pont de Chavanay | 8 | 24 | 174° S | aucun | pluie | 3.7 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 24 | 171° S | aucun | soleil-couvert | 0.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 7 | 24 | 173° S | aucun | pluie | 5.0 | 7°C |
| Saint-Romain-des-Iles | 10 | 19 | 222° SO | aucun | soleil-couvert | 0.7 | 8°C |
| Nord du Pont d'Arciat | 10 | 19 | 222° SO | aucun | soleil-couvert | 0.7 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 23 | 193° SSO | aucun | pluie | 1.3 | 8°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 21 | 209° SSO | 08h-20h | pluie | 17.3 | 4°C |
| Plage d'Excenevex | 19 | 25 | 217° SO | 08h-20h | pluie | 12.9 | 5°C |
| Plage du Vengeron | 15 | 21 | 209° SSO | 08h-20h | pluie | 17.3 | 4°C |
| Plage d'Hermance | 15 | 21 | 209° SSO | 08h-20h | pluie | 17.3 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 14 | 162° SSE | aucun | pluie | 17.2 | 2°C |
| Lac du Bourget - Cap des Séselets | 5 | 14 | 199° SSO | aucun | pluie | 21.1 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 112° ESE | aucun | pluie | 18.1 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 115° ESE | aucun | pluie | 13.3 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 14 | 177° S | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 6 | 16 | 187° S | aucun | soleil-couvert | 0.1 | 8°C |
| Cruas - Nuclear Spot | 3 | 8 | 169° S | aucun | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 15 | 166° SSE | aucun | pluie | 3.0 | 8°C |
| Nord du Pont de Chavanay | 4 | 15 | 166° SSE | aucun | pluie | 3.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 160° SSE | aucun | pluie | 3.7 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 14 | 178° S | aucun | pluie | 4.3 | 7°C |
| Saint-Romain-des-Iles | 11 | 20 | 271° O | 08h-14h | couvert | 0.7 | 8°C |
| Nord du Pont d'Arciat | 11 | 20 | 271° O | 08h-14h | couvert | 0.7 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 14 | 262° O | aucun | pluie | 1.9 | 7°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 23 | 196° SSO | 08h-17h | pluie | 3.6 | 4°C |
| Plage d'Excenevex | 19 | 27 | 208° SSO | 08h-18h | pluie | 2.3 | 5°C |
| Plage du Vengeron | 15 | 23 | 196° SSO | 08h-17h | pluie | 3.6 | 4°C |
| Plage d'Hermance | 15 | 23 | 196° SSO | 08h-17h | pluie | 3.6 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 24 | 140° SE | aucun | pluie | 8.5 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 16 | 170° S | aucun | pluie | 18.2 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 16 | 123° ESE | aucun | pluie | 13.3 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 16 | 118° ESE | aucun | pluie | 15.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 22 | 208° SSO | aucun | pluie | 1.2 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 28 | 215° SO | aucun | pluie | 2.4 | 8°C |
| Cruas - Nuclear Spot | 4 | 15 | 293° ONO | aucun | soleil-couvert | 0.8 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 30 | 155° SSE | aucun | pluie | 3.6 | 7°C |
| Nord du Pont de Chavanay | 5 | 30 | 155° SSE | aucun | pluie | 3.6 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 17 | 294° ONO | aucun | pluie | 2.7 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 197° SSO | aucun | pluie | 2.9 | 7°C |
| Saint-Romain-des-Iles | 10 | 19 | 290° ONO | aucun | pluie | 2.2 | 6°C |
| Nord du Pont d'Arciat | 10 | 19 | 290° ONO | aucun | pluie | 2.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 26 | 205° SSO | aucun | pluie | 7.9 | 6°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 197° SSO | aucun | pluie | 5.2 | 3°C |
| Plage d'Excenevex | 11 | 15 | 216° SO | 10h-16h | pluie | 2.2 | 4°C |
| Plage du Vengeron | 9 | 14 | 197° SSO | aucun | pluie | 5.2 | 3°C |
| Plage d'Hermance | 9 | 14 | 197° SSO | aucun | pluie | 5.2 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 214° SO | aucun | pluie | 3.4 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 193° SSO | aucun | pluie | 3.8 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 359° N | aucun | pluie | 6.6 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 22 | 349° N | aucun | pluie | 5.3 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 358° N | 11h-18h | pluie | 4.5 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 351° N | 12h-19h | pluie | 3.0 | 6°C |
| Cruas - Nuclear Spot | 10 | 22 | 353° N | aucun | pluie | 1.1 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 22 | 336° NNO | aucun | pluie | 3.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 22 | 336° NNO | aucun | pluie | 3.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 24 | 319° NO | 10h-16h | pluie | 2.9 | 5°C |
| Saint-Cyr-sur-le-Rhône | 11 | 25 | 328° NNO | 12h-16h | pluie | 1.1 | 5°C |
| Saint-Romain-des-Iles | 11 | 21 | 307° NO | 09h-18h | pluie | 1.5 | 4°C |
| Nord du Pont d'Arciat | 11 | 21 | 307° NO | 09h-18h | pluie | 1.5 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 21 | 312° NO | aucun | pluie | 4.8 | 5°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 187° S | aucun | pluie | 5.4 | 3°C |
| Plage d'Excenevex | 5 | 8 | 212° SSO | aucun | pluie | 2.7 | 3°C |
| Plage du Vengeron | 4 | 8 | 187° S | aucun | pluie | 5.4 | 3°C |
| Plage d'Hermance | 4 | 8 | 187° S | aucun | pluie | 5.4 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 297° ONO | aucun | couvert | 0.2 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 67° ENE | aucun | pluie | 2.4 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 22 | 351° N | aucun | couvert | 0.7 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 22 | 348° NNO | aucun | couvert | 0.0 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 29 | 5° N | 08h-19h | soleil-couvert | 0.6 | 5°C |
| La Roche-de-Glun - Base Nautique | 11 | 26 | 3° N | 08h-17h | soleil-couvert | 0.4 | 4°C |
| Cruas - Nuclear Spot | 12 | 28 | 15° NNE | 09h-16h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 2° N | aucun | pluie | 1.3 | 4°C |
| Nord du Pont de Chavanay | 8 | 20 | 2° N | aucun | pluie | 1.3 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 17 | 344° NNO | aucun | pluie | 3.1 | 4°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 345° NNO | aucun | pluie | 1.3 | 4°C |
| Saint-Romain-des-Iles | 8 | 13 | 311° NO | aucun | pluie | 1.3 | 4°C |
| Nord du Pont d'Arciat | 8 | 13 | 311° NO | aucun | pluie | 1.3 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 16 | 354° N | aucun | pluie | 1.3 | 4°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 43° NE | 08h-17h | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 13 | 19 | 32° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 12 | 17 | 43° NE | 08h-17h | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 12 | 17 | 43° NE | 08h-17h | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 18 | 9° N | aucun | couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 9 | 22 | 30° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 350° N | aucun | couvert | 0.7 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 21 | 342° NNO | aucun | couvert | 0.6 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 37 | 4° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 16 | 33 | 359° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 17 | 39 | 10° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 350° N | 09h-18h | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 13 | 29 | 350° N | 09h-18h | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 26 | 351° N | 10h-17h | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 350° N | 09h-18h | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 10 | 18 | 358° N | aucun | soleil-couvert | 0.6 | 3°C |
| Nord du Pont d'Arciat | 10 | 18 | 358° N | aucun | soleil-couvert | 0.6 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 24 | 356° N | 10h-15h | soleil-couvert | 0.0 | 3°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 16 | 230° SO | aucun | couvert | 0.3 | 1°C |
| Plage d'Excenevex | 9 | 15 | 231° SO | aucun | couvert | 0.2 | 2°C |
| Plage du Vengeron | 10 | 16 | 230° SO | aucun | couvert | 0.3 | 1°C |
| Plage d'Hermance | 10 | 16 | 230° SO | aucun | couvert | 0.3 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 130° SE | aucun | couvert | 0.3 | -2°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 231° SO | aucun | couvert | 0.2 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 14 | 13° NNE | aucun | couvert | 0.2 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 14 | 359° N | aucun | couvert | 0.1 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 28 | 11° N | 08h-15h | couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 4° N | 08h-14h | couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 14 | 32 | 9° N | 08h-16h | couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 348° NNO | aucun | couvert | 0.1 | 3°C |
| Nord du Pont de Chavanay | 8 | 18 | 348° NNO | aucun | couvert | 0.1 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 15 | 337° NNO | aucun | couvert | 0.1 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 17 | 338° NNO | aucun | couvert | 0.1 | 2°C |
| Saint-Romain-des-Iles | 8 | 14 | 175° S | aucun | couvert | 0.9 | 2°C |
| Nord du Pont d'Arciat | 8 | 14 | 175° S | aucun | couvert | 0.9 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 11 | 147° SSE | aucun | couvert | 0.1 | 2°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 22 | 224° SO | 12h-20h | pluie | 10.1 | 4°C |
| Plage d'Excenevex | 12 | 20 | 213° SSO | 08h-20h | pluie | 8.3 | 4°C |
| Plage du Vengeron | 13 | 22 | 224° SO | 12h-20h | pluie | 10.1 | 4°C |
| Plage d'Hermance | 13 | 22 | 224° SO | 12h-20h | pluie | 10.1 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 32 | 164° SSE | aucun | pluie | 9.8 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 198° SSO | aucun | pluie | 11.5 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 17 | 148° SSE | aucun | pluie | 9.5 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 16 | 125° SE | aucun | pluie | 9.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 28 | 161° SSE | aucun | pluie | 6.5 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 32 | 200° SSO | 16h-20h | pluie | 4.7 | 6°C |
| Cruas - Nuclear Spot | 7 | 25 | 186° S | aucun | pluie | 4.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 28 | 167° SSE | aucun | pluie | 9.7 | 5°C |
| Nord du Pont de Chavanay | 10 | 28 | 167° SSE | aucun | pluie | 9.7 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 30 | 157° SSE | aucun | pluie | 11.6 | 4°C |
| Saint-Cyr-sur-le-Rhône | 9 | 26 | 175° S | aucun | pluie | 10.3 | 4°C |
| Saint-Romain-des-Iles | 10 | 37 | 279° O | aucun | pluie | 14.7 | 4°C |
| Nord du Pont d'Arciat | 10 | 37 | 279° O | aucun | pluie | 14.7 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 40 | 205° SSO | 15h-20h | pluie | 9.3 | 4°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 18 | 37° NE | aucun | soleil | 0.0 |  |
| Plage d'Excenevex | 11 | 21 | 37° NE | aucun | soleil | 0.0 |  |
| Plage du Vengeron | 9 | 18 | 37° NE | aucun | soleil | 0.0 |  |
| Plage d'Hermance | 9 | 18 | 37° NE | aucun | soleil | 0.0 |  |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 355° N | aucun | soleil-couvert | 0.0 |  |
| Lac du Bourget - Cap des Séselets | 2 | 11 | 15° NNE | aucun | soleil | 0.0 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 26 | 349° N | aucun | couvert | 0.6 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 28 | 342° NNO | aucun | couvert | 0.6 |  |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 39 | 358° N | 08h-13h | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 17 | 39 | 350° N | 08h-13h | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 17 | 39 | 360° N | 08h-13h | soleil-couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 14 | 37 | 340° NNO | 08h-13h | couvert | 0.0 |  |
| Nord du Pont de Chavanay | 14 | 37 | 340° NNO | 08h-13h | couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 32 | 341° NNO | 08h-13h | couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 13 | 36 | 339° NNO | 08h-13h | couvert | 0.0 |  |
| Saint-Romain-des-Iles | 11 | 31 | 333° NNO | 08h-11h | couvert | 0.0 |  |
| Nord du Pont d'Arciat | 11 | 31 | 333° NNO | 08h-11h | couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 29 | 347° NNO | aucun | couvert | 0.0 |  |

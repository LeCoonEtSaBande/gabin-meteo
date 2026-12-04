# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 05/12/2026 00:58 (Europe/Paris)
- Fichiers générés le : 2026-12-05T00:59:47+01:00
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

### sam. 05/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 46° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Excenevex | 12 | 15 | 28° NNE | aucun | couvert | 0.0 | 5°C |
| Plage du Vengeron | 8 | 10 | 55° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 8 | 11 | 52° NE | aucun | couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 7 | 332° NNO | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 11 | 15 | 35° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 5 | 13° NNE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 10 | 345° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 23 | 8° N | 09h-20h | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 340° NNO | aucun | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 13 | 26 | 21° NNE | 10h-20h | soleil-couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 22° NNE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 16 | 31° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 358° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 21° NNE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 8 | 12 | 32° NNE | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 12 | 27° NNE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 9 | 4° N | aucun | couvert | 0.0 | 5°C |

### dim. 06/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 56° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 13 | 14 | 25° NNE | 08h-12h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 8 | 10 | 53° NE | aucun | couvert | 0.0 | 5°C |
| Plage d'Hermance | 8 | 12 | 59° ENE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 4 | 342° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 6 | 8 | 9° N | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 3 | 35° NE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 7 | 338° NNO | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 4° N | 10h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 14 | 348° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 14 | 28 | 21° NNE | 08h-20h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 25° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 19 | 29° NNE | 12h-15h | soleil | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 353° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 11 | 29° NNE | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 6 | 11 | 2° N | aucun | couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 8 | 11 | 42° NE | aucun | couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 358° N | aucun | couvert | 0.0 | 4°C |

### lun. 07/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 52° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 15 | 19 | 35° NE | 08h-12h | couvert | 0.0 | 4°C |
| Plage du Vengeron | 10 | 12 | 44° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 10 | 14 | 52° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 18° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 5 | 7 | 360° N | aucun | soleil | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 4 | 22° NNE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 223° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 18 | 358° N | 08h-16h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 16 | 334° NNO | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 9 | 17 | 24° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 12 | 21° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 8 | 12 | 21° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 21° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 21° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 5 | 9 | 48° NE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 5 | 9 | 48° NE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 8 | 8° N | aucun | soleil-couvert | 0.0 | 1°C |

### mar. 08/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 215° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 4 | 5 | 209° SSO | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 2 | 3 | 218° SO | aucun | couvert | 0.0 | 1°C |
| Plage d'Hermance | 4 | 5 | 174° S | aucun | couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 7 | 354° N | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 4 | 357° N | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 17 | 36° NE | aucun | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 10 | 320° NO | aucun | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 22 | 353° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 11 | 18 | 351° N | 10h-20h | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 14 | 27 | 12° NNE | 12h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 16 | 29° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 9 | 16 | 29° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 21° NNE | aucun | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 21° NNE | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 4 | 5 | 41° NE | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 4 | 5 | 41° NE | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 7° N | aucun | couvert | 0.0 | 1°C |

### mer. 09/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 236° SO | 11h-19h | pluie | 3.7 | 5°C |
| Plage d'Excenevex | 10 | 12 | 242° OSO | aucun | pluie | 2.5 | 6°C |
| Plage du Vengeron | 6 | 10 | 238° OSO | aucun | pluie | 2.9 | 6°C |
| Plage d'Hermance | 9 | 14 | 225° SO | aucun | pluie | 3.5 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 7 | 339° NNO | aucun | pluie | 2.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 4 | 128° SE | aucun | pluie | 2.2 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 20 | 35° NE | 10h-15h | couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 340° NNO | aucun | pluie | 1.3 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 21 | 10° N | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 338° NNO | aucun | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 10 | 23 | 14° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 11° N | aucun | couvert | 0.3 | 4°C |
| Nord du Pont de Chavanay | 3 | 8 | 11° N | aucun | couvert | 0.3 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 122° ESE | aucun | couvert | 0.3 | 3°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 347° NNO | aucun | couvert | 0.3 | 3°C |
| Saint-Romain-des-Iles | 4 | 7 | 153° SSE | aucun | pluie | 1.3 | 2°C |
| Nord du Pont d'Arciat | 4 | 7 | 153° SSE | aucun | pluie | 1.3 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 140° SE | aucun | pluie | 1.5 | 2°C |

### jeu. 10/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 251° OSO | 11h-15h | pluie | 3.2 | 8°C |
| Plage d'Excenevex | 12 | 19 | 251° OSO | 11h-15h | pluie | 3.2 | 8°C |
| Plage du Vengeron | 12 | 19 | 251° OSO | 11h-15h | pluie | 3.2 | 8°C |
| Plage d'Hermance | 12 | 19 | 251° OSO | 11h-15h | pluie | 3.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 141° SE | aucun | pluie | 12.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 122° ESE | aucun | pluie | 17.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 12 | 338° NNO | aucun | pluie | 11.7 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 355° N | aucun | pluie | 9.8 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 4 | 174° S | aucun | pluie | 1.4 | 8°C |
| La Roche-de-Glun - Base Nautique | 4 | 6 | 190° S | aucun | pluie | 2.0 | 8°C |
| Cruas - Nuclear Spot | 2 | 6 | 90° E | aucun | couvert | 0.9 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 7 | 171° S | aucun | pluie | 6.8 | 8°C |
| Nord du Pont de Chavanay | 4 | 7 | 171° S | aucun | pluie | 6.8 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 177° S | aucun | pluie | 10.9 | 7°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 174° S | aucun | pluie | 8.1 | 8°C |
| Saint-Romain-des-Iles | 4 | 14 | 162° SSE | aucun | orage | 24.8 | 7°C |
| Nord du Pont d'Arciat | 4 | 14 | 162° SSE | aucun | orage | 24.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 7 | 148° SSE | aucun | pluie | 15.2 | 6°C |

### ven. 11/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 212° SSO | aucun | pluie | 1.6 | 9°C |
| Plage d'Excenevex | 2 | 4 | 212° SSO | aucun | pluie | 1.6 | 9°C |
| Plage du Vengeron | 2 | 4 | 212° SSO | aucun | pluie | 1.6 | 9°C |
| Plage d'Hermance | 2 | 4 | 212° SSO | aucun | pluie | 1.6 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 317° NO | aucun | pluie | 1.4 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 344° NNO | aucun | pluie | 2.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 23 | 332° NNO | aucun | pluie | 1.2 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 22 | 357° N | aucun | couvert | 0.9 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 21 | 50 | 2° N | 08h-20h | couvert | 0.6 | 6°C |
| La Roche-de-Glun - Base Nautique | 18 | 41 | 357° N | 08h-20h | couvert | 0.6 | 6°C |
| Cruas - Nuclear Spot | 22 | 48 | 7° N | 08h-20h | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 16 | 38 | 350° N | 08h-20h | couvert | 0.6 | 5°C |
| Nord du Pont de Chavanay | 16 | 38 | 350° N | 08h-20h | couvert | 0.6 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 35 | 352° N | 08h-20h | couvert | 0.6 | 5°C |
| Saint-Cyr-sur-le-Rhône | 16 | 38 | 348° NNO | 08h-20h | couvert | 0.6 | 5°C |
| Saint-Romain-des-Iles | 15 | 26 | 6° N | 08h-20h | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 15 | 26 | 6° N | 08h-20h | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 33 | 358° N | 08h-20h | soleil-couvert | 0.6 | 6°C |

### sam. 12/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 33° NNE | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 10 | 14 | 22° NNE | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 8 | 12 | 33° NNE | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 8 | 12 | 33° NNE | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 356° N | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 24° NNE | aucun | couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 13 | 17° NNE | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 12 | 353° N | aucun | couvert | 0.1 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 31 | 6° N | 08h-20h | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 13 | 27 | 357° N | 08h-20h | couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 16 | 36 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 22 | 355° N | aucun | couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 9 | 22 | 355° N | aucun | couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 20 | 352° N | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 9 | 21 | 350° N | aucun | couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 8 | 16 | 354° N | aucun | couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 8 | 16 | 354° N | aucun | couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 20 | 352° N | aucun | couvert | 0.0 | 3°C |

### dim. 13/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 17° NNE | 09h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 13 | 19 | 20° NNE | 08h-20h | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 14 | 20 | 17° NNE | 09h-20h | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 14 | 20 | 17° NNE | 09h-20h | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 15 | 354° N | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 38° NE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 358° N | aucun | couvert | 0.0 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 16 | 346° NNO | aucun | couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 38 | 8° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 14 | 30 | 4° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 18 | 38 | 16° NNE | 08h-20h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 352° N | 10h-16h | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 11 | 25 | 352° N | 10h-16h | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 352° N | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 349° N | 10h-16h | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 8 | 16 | 353° N | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 8 | 16 | 353° N | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 22 | 348° NNO | aucun | soleil | 0.0 | 2°C |

### lun. 14/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 23 | 25° NNE | aucun | soleil | 0.0 | 4°C |
| Plage d'Excenevex | 9 | 18 | 20° NNE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 12 | 23 | 25° NNE | aucun | soleil | 0.0 | 4°C |
| Plage d'Hermance | 12 | 23 | 25° NNE | aucun | soleil | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 311° NO | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 337° NNO | aucun | soleil | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 4 | 171° S | aucun | soleil | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 185° S | aucun | soleil | 0.0 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 22 | 12° NNE | aucun | soleil | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 6 | 17 | 354° N | aucun | soleil | 0.0 | 3°C |
| Cruas - Nuclear Spot | 11 | 26 | 19° NNE | 08h-11h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 58° ENE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont de Chavanay | 4 | 11 | 58° ENE | aucun | soleil | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 8 | 58° ENE | aucun | soleil | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 49° NE | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 3 | 10 | 315° NO | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 10 | 315° NO | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 133° SE | aucun | soleil-couvert | 0.0 | 1°C |

### mar. 15/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 139° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 5 | 72° ENE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 5 | 139° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 5 | 139° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 230° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 16° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 148° SSE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 144° SE | aucun | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 3 | 6 | 11° N | aucun | soleil-couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 326° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 3 | 6 | 354° N | aucun | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 1 | 6 | 141° SE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 1 | 6 | 141° SE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 152° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 2 | 6 | 153° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 130° SE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 2 | 6 | 130° SE | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 139° SE | aucun | soleil-couvert | 0.0 | 4°C |

### mer. 16/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 2 | 4 | 273° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 2 | 4 | 47° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 2 | 4 | 273° O | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 2 | 4 | 273° O | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 5 | 270° O | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 16° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 9 | 186° S | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 190° S | aucun | couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 11 | 186° S | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 13 | 193° SSO | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 3 | 8 | 227° SO | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 10 | 184° S | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 4 | 10 | 184° S | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 187° S | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 182° S | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 7 | 213° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 7 | 213° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 147° SSE | aucun | couvert | 0.0 | 5°C |

### jeu. 17/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 208° SSO | 10h-15h | soleil | 0.0 | 8°C |
| Plage d'Excenevex | 14 | 18 | 226° SO | 09h-16h | soleil | 0.0 | 9°C |
| Plage du Vengeron | 12 | 17 | 208° SSO | 10h-15h | soleil | 0.0 | 8°C |
| Plage d'Hermance | 12 | 17 | 208° SSO | 10h-15h | soleil | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 11 | 195° SSO | aucun | soleil | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 254° OSO | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 174° S | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 166° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 16 | 181° S | aucun | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 203° SSO | aucun | couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 4 | 11 | 273° O | aucun | couvert | 0.6 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 183° S | 08h-12h | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 11 | 25 | 183° S | 08h-12h | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 170° S | aucun | soleil | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 11 | 25 | 178° S | 08h-13h | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 7 | 15 | 179° S | aucun | soleil | 0.0 | 8°C |
| Nord du Pont d'Arciat | 7 | 15 | 179° S | aucun | soleil | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 190° S | aucun | soleil | 0.0 | 9°C |

### ven. 18/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 18 | 238° OSO | 15h-20h | pluie | 1.6 | 7°C |
| Plage d'Excenevex | 10 | 14 | 237° OSO | aucun | pluie | 1.3 | 8°C |
| Plage du Vengeron | 13 | 18 | 238° OSO | 15h-20h | pluie | 1.6 | 7°C |
| Plage d'Hermance | 13 | 18 | 238° OSO | 15h-20h | pluie | 1.6 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 14 | 161° SSE | aucun | pluie | 2.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 277° O | aucun | pluie | 1.3 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 18 | 163° SSE | aucun | pluie | 1.2 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 15 | 162° SSE | aucun | pluie | 1.3 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 192° SSO | 17h-20h | couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 195° SSO | 17h-20h | couvert | 0.4 | 8°C |
| Cruas - Nuclear Spot | 8 | 19 | 193° SSO | aucun | soleil-couvert | 0.3 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 27 | 176° S | 17h-20h | couvert | 0.4 | 7°C |
| Nord du Pont de Chavanay | 12 | 27 | 176° S | 17h-20h | couvert | 0.4 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 14 | 29 | 173° S | 16h-20h | couvert | 0.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 13 | 28 | 173° S | 17h-20h | couvert | 0.3 | 7°C |
| Saint-Romain-des-Iles | 14 | 24 | 182° S | 14h-20h | pluie | 2.2 | 7°C |
| Nord du Pont d'Arciat | 14 | 24 | 182° S | 14h-20h | pluie | 2.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 14 | 30 | 189° S | 16h-20h | couvert | 0.8 | 7°C |

### sam. 19/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 17 | 193° SSO | 08h-13h | pluie | 1.2 |  |
| Plage d'Excenevex | 14 | 20 | 209° SSO | 08h-13h | pluie | 1.8 |  |
| Plage du Vengeron | 12 | 17 | 193° SSO | 08h-13h | pluie | 1.2 |  |
| Plage d'Hermance | 12 | 17 | 193° SSO | 08h-13h | pluie | 1.2 |  |
| Lac d'Annecy - Plage de Sévrier | 4 | 14 | 142° SE | aucun | pluie | 2.4 |  |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 207° SSO | aucun | pluie | 3.6 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 6 | 17° NNE | aucun | pluie | 3.6 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 22° NNE | aucun | pluie | 4.2 |  |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 10 | 187° S | aucun | couvert | 0.6 |  |
| La Roche-de-Glun - Base Nautique | 6 | 15 | 206° SSO | aucun | couvert | 0.6 |  |
| Cruas - Nuclear Spot | 2 | 8 | 267° O | aucun | pluie | 1.2 |  |
| Centrale de Saint-Alban-du-Rhône | 4 | 17 | 181° S | aucun | couvert | 0.6 |  |
| Nord du Pont de Chavanay | 4 | 17 | 181° S | aucun | couvert | 0.6 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 16 | 180° S | aucun | couvert | 0.6 |  |
| Saint-Cyr-sur-le-Rhône | 5 | 16 | 183° S | aucun | couvert | 0.6 |  |
| Saint-Romain-des-Iles | 5 | 12 | 241° OSO | aucun | couvert | 0.6 |  |
| Nord du Pont d'Arciat | 5 | 12 | 241° OSO | aucun | couvert | 0.6 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 16 | 207° SSO | aucun | couvert | 0.6 |  |

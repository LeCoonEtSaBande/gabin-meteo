# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 02/01/2027 13:27 (Europe/Paris)
- Fichiers générés le : 2027-01-02T13:29:33+01:00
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

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 15 | 213° SSO | aucun | pluie | 3.1 | 5°C |
| Plage d'Excenevex | 6 | 10 | 333° NNO | aucun | pluie | 4.4 | 5°C |
| Plage du Vengeron | 10 | 12 | 333° NNO | aucun | pluie | 3.4 | 5°C |
| Plage d'Hermance | 9 | 12 | 344° NNO | aucun | pluie | 3.9 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 10 | 15 | 300° ONO | aucun | pluie | 6.1 | 5°C |
| Lac du Bourget - Cap des Séselets | 12 | 15 | 313° NO | 17h-20h | couvert | 0.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 17 | 33 | 352° N | 13h-20h | pluie | 4.7 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 13 | 22 | 7° N | aucun | pluie | 4.6 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 20 | 11° N | 12h-15h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 19° NNE | aucun | pluie | 2.8 | 8°C |
| Cruas - Nuclear Spot | 11 | 24 | 17° NNE | aucun | soleil-couvert | 0.6 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 18° NNE | aucun | pluie | 3.8 | 7°C |
| Nord du Pont de Chavanay | 9 | 16 | 1° N | aucun | pluie | 4.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 346° NNO | aucun | pluie | 6.2 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 360° N | aucun | pluie | 5.8 | 7°C |
| Saint-Romain-des-Iles | 6 | 11 | 348° NNO | aucun | pluie | 4.0 | 7°C |
| Nord du Pont d'Arciat | 11 | 16 | 350° N | aucun | pluie | 4.2 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 13 | 348° NNO | aucun | pluie | 4.4 | 6°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 203° SSO | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 8 | 11 | 232° SO | aucun | couvert | 0.1 | 4°C |
| Plage du Vengeron | 9 | 11 | 139° SE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 9 | 10 | 177° S | aucun | couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 10 | 353° N | aucun | couvert | 0.3 | 3°C |
| Lac du Bourget - Cap des Séselets | 7 | 8 | 313° NO | aucun | soleil-couvert | 0.5 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 22 | 359° N | 08h-19h | pluie | 3.4 | -3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 24 | 359° N | 09h-17h | pluie | 1.4 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 20 | 19° NNE | 11h-16h | soleil-couvert | 0.3 | 6°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 7° N | aucun | pluie | 1.3 | 6°C |
| Cruas - Nuclear Spot | 11 | 22 | 24° NNE | 11h-14h | soleil-couvert | 0.1 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 340° NNO | aucun | pluie | 1.1 | 5°C |
| Nord du Pont de Chavanay | 8 | 14 | 338° NNO | aucun | pluie | 1.2 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 14 | 333° NNO | aucun | soleil-couvert | 0.6 | 5°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 350° N | aucun | soleil-couvert | 0.7 | 5°C |
| Saint-Romain-des-Iles | 7 | 12 | 334° NNO | aucun | soleil-couvert | 0.2 | 4°C |
| Nord du Pont d'Arciat | 7 | 12 | 317° NO | aucun | pluie | 0.6 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 337° NNO | aucun | soleil-couvert | 0.2 | 4°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 32° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Excenevex | 9 | 11 | 46° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage du Vengeron | 7 | 8 | 40° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Plage d'Hermance | 6 | 9 | 49° NE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 9 | 311° NO | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 17° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 25 | 359° N | 13h-20h | soleil-couvert | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 24 | 5° N | 13h-18h | soleil | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 11° N | 10h-20h | soleil-couvert | 0.5 | 3°C |
| La Roche-de-Glun - Base Nautique | 13 | 22 | 7° N | 13h-20h | soleil-couvert | 0.3 | 3°C |
| Cruas - Nuclear Spot | 15 | 30 | 15° NNE | 12h-20h | soleil | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 22 | 343° NNO | 14h-20h | soleil-couvert | 0.6 | 3°C |
| Nord du Pont de Chavanay | 13 | 22 | 343° NNO | 14h-20h | soleil-couvert | 0.6 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 15 | 336° NNO | aucun | pluie | 2.3 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 15 | 336° NNO | aucun | pluie | 2.3 | 2°C |
| Saint-Romain-des-Iles | 10 | 16 | 339° NNO | aucun | pluie | 1.1 | 3°C |
| Nord du Pont d'Arciat | 10 | 16 | 339° NNO | aucun | pluie | 1.1 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 328° NNO | aucun | pluie | 1.4 | 2°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 219° SO | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 6 | 8 | 63° ENE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 3 | 4 | 189° S | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 3 | 5 | 159° SSE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 162° SSE | aucun | soleil | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 11 | 349° N | aucun | soleil | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 18 | 41° NE | 08h-16h | soleil | 0.0 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 343° NNO | aucun | soleil-couvert | 0.0 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 21 | 15° NNE | 08h-20h | soleil | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 5° N | aucun | soleil | 0.0 | 4°C |
| Cruas - Nuclear Spot | 17 | 32 | 7° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 17° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 10 | 18 | 17° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 11 | 338° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 11 | 338° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 4 | 7 | 120° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 4 | 7 | 120° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 353° N | aucun | soleil-couvert | 0.0 | 3°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 13 | 232° SO | aucun | pluie | 1.9 | 8°C |
| Plage d'Excenevex | 9 | 12 | 245° OSO | aucun | pluie | 1.1 | 8°C |
| Plage du Vengeron | 5 | 6 | 158° SSE | aucun | pluie | 2.3 | 9°C |
| Plage d'Hermance | 7 | 11 | 240° OSO | aucun | pluie | 2.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 111° ESE | aucun | pluie | 1.7 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 5 | 86° E | aucun | pluie | 1.1 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 17 | 31° NNE | aucun | couvert | 0.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 338° NNO | aucun | soleil-couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 15 | 348° NNO | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 12 | 322° NO | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 18 | 1° N | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 2 | 148° SSE | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 2 | 2 | 148° SSE | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 2 | 222° SO | aucun | couvert | 0.1 | 8°C |
| Saint-Cyr-sur-le-Rhône | 2 | 2 | 222° SO | aucun | couvert | 0.1 | 9°C |
| Saint-Romain-des-Iles | 6 | 9 | 189° S | aucun | pluie | 1.1 | 8°C |
| Nord du Pont d'Arciat | 6 | 9 | 189° S | aucun | pluie | 1.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 2 | 69° ENE | aucun | couvert | 0.7 | 8°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Plage d'Excenevex | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Plage du Vengeron | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Plage d'Hermance | 14 | 21 | 218° SO | 12h-20h | pluie | 13.5 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 13 | 144° SE | aucun | pluie | 23.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 5 | 13 | 171° S | aucun | orage | 24.9 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 11 | 122° ESE | aucun | orage | 23.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 7 | 171° S | aucun | pluie | 17.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 10 | 175° S | aucun | soleil-couvert | 0.0 | 12°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 185° S | aucun | couvert | 0.0 | 12°C |
| Cruas - Nuclear Spot | 5 | 11 | 184° S | aucun | soleil-couvert | 0.0 | 13°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 165° SSE | aucun | couvert | 0.0 | 12°C |
| Nord du Pont de Chavanay | 6 | 13 | 165° SSE | aucun | couvert | 0.0 | 12°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 17 | 175° S | aucun | couvert | 0.0 | 12°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 170° S | aucun | couvert | 0.0 | 11°C |
| Saint-Romain-des-Iles | 6 | 11 | 180° S | aucun | pluie | 1.1 | 11°C |
| Nord du Pont d'Arciat | 6 | 11 | 180° S | aucun | pluie | 1.1 | 11°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 17 | 190° S | aucun | couvert | 0.9 | 11°C |

### ven. 08/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 15 | 216° SO | aucun | pluie | 1.9 | 8°C |
| Plage d'Excenevex | 8 | 20 | 222° SO | aucun | pluie | 2.2 | 8°C |
| Plage du Vengeron | 7 | 15 | 216° SO | aucun | pluie | 1.9 | 8°C |
| Plage d'Hermance | 7 | 15 | 216° SO | aucun | pluie | 1.9 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 7 | 304° NO | aucun | pluie | 3.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 323° NO | aucun | couvert | 0.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 24 | 334° NNO | aucun | soleil-couvert | 0.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 21 | 350° N | aucun | soleil-couvert | 0.6 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 25 | 11° N | aucun | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 11 | 22 | 12° NNE | aucun | couvert | 0.6 | 9°C |
| Cruas - Nuclear Spot | 11 | 24 | 9° N | aucun | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 352° N | aucun | pluie | 1.2 | 9°C |
| Nord du Pont de Chavanay | 6 | 15 | 352° N | aucun | pluie | 1.2 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 339° NNO | aucun | pluie | 1.8 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 12 | 347° NNO | aucun | pluie | 1.8 | 8°C |
| Saint-Romain-des-Iles | 7 | 14 | 323° NO | aucun | pluie | 1.8 | 8°C |
| Nord du Pont d'Arciat | 7 | 14 | 323° NO | aucun | pluie | 1.8 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 14 | 337° NNO | aucun | pluie | 2.4 | 8°C |

### sam. 09/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 6 | 171° S | aucun | orage | 20.5 | 5°C |
| Plage d'Excenevex | 4 | 7 | 126° SE | aucun | pluie | 2.6 | 4°C |
| Plage du Vengeron | 3 | 6 | 171° S | aucun | orage | 20.5 | 5°C |
| Plage d'Hermance | 3 | 6 | 171° S | aucun | orage | 20.5 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 6 | 106° ESE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 2 | 8 | 18° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 24 | 346° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 25 | 347° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 33 | 8° N | 08h-20h | soleil | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 9° N | 08h-20h | soleil | 0.0 | 6°C |
| Cruas - Nuclear Spot | 16 | 35 | 9° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 21 | 359° N | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 21 | 359° N | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 19 | 349° N | aucun | soleil | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 20 | 355° N | aucun | soleil | 0.0 | 5°C |
| Saint-Romain-des-Iles | 9 | 16 | 310° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 9 | 16 | 310° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 14 | 341° NNO | aucun | soleil-couvert | 0.0 | 5°C |

### dim. 10/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 180° S | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 3 | 10 | 82° E | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 5 | 8 | 180° S | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 5 | 8 | 180° S | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 278° O | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 201° SSO | aucun | soleil-couvert | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 8 | 180° S | aucun | soleil-couvert | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 18 | 97° E | aucun | soleil-couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 5° N | aucun | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 8 | 19 | 356° N | aucun | soleil-couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 11 | 26 | 12° NNE | 08h-14h | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 10° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 6 | 15 | 10° N | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 307° NO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 2° N | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Romain-des-Iles | 2 | 6 | 289° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 2 | 6 | 289° ONO | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 318° NO | aucun | soleil-couvert | 0.0 | 3°C |

### lun. 11/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 213° SSO | aucun | couvert | 0.2 | 8°C |
| Plage d'Excenevex | 9 | 11 | 218° SO | aucun | couvert | 0.1 | 8°C |
| Plage du Vengeron | 9 | 12 | 213° SSO | aucun | couvert | 0.2 | 8°C |
| Plage d'Hermance | 9 | 12 | 213° SSO | aucun | couvert | 0.2 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 206° SSO | aucun | couvert | 0.1 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 276° O | aucun | couvert | 0.1 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 146° SE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 161° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 177° S | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 4 | 12 | 186° S | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 4 | 11 | 189° S | aucun | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 9 | 138° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 9 | 138° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 167° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 150° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 6 | 125° SE | aucun | couvert | 0.1 | 5°C |
| Nord du Pont d'Arciat | 2 | 6 | 125° SE | aucun | couvert | 0.1 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 176° S | aucun | couvert | 0.0 | 5°C |

### mar. 12/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 14 | 210° SSO | 10h-14h | soleil-couvert | 0.7 | 9°C |
| Plage d'Excenevex | 12 | 15 | 219° SO | 10h-15h | soleil-couvert | 0.6 | 9°C |
| Plage du Vengeron | 11 | 14 | 210° SSO | 10h-14h | soleil-couvert | 0.7 | 9°C |
| Plage d'Hermance | 11 | 14 | 210° SSO | 10h-14h | soleil-couvert | 0.7 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 125° SE | aucun | pluie | 3.1 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 6 | 210° SSO | aucun | pluie | 5.4 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 14 | 349° N | aucun | pluie | 9.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 10 | 143° SE | aucun | pluie | 9.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 347° NNO | aucun | pluie | 3.7 | 10°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 339° NNO | aucun | pluie | 5.5 | 8°C |
| Cruas - Nuclear Spot | 6 | 14 | 356° N | aucun | couvert | 0.7 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 343° NNO | aucun | pluie | 8.4 | 7°C |
| Nord du Pont de Chavanay | 3 | 8 | 343° NNO | aucun | pluie | 8.4 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 2° N | aucun | pluie | 6.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 345° NNO | aucun | pluie | 8.4 | 6°C |
| Saint-Romain-des-Iles | 3 | 7 | 322° NO | aucun | pluie | 1.8 | 7°C |
| Nord du Pont d'Arciat | 3 | 7 | 322° NO | aucun | pluie | 1.8 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 355° N | aucun | pluie | 4.2 | 6°C |

### mer. 13/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 27° NNE | 08h-19h | soleil | 0.0 | 3°C |
| Plage d'Excenevex | 13 | 18 | 24° NNE | 08h-15h | soleil-couvert | 0.0 | 2°C |
| Plage du Vengeron | 13 | 19 | 27° NNE | 08h-19h | soleil | 0.0 | 3°C |
| Plage d'Hermance | 13 | 19 | 27° NNE | 08h-19h | soleil | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 13 | 6° N | aucun | soleil | 0.0 | 1°C |
| Lac du Bourget - Cap des Séselets | 6 | 18 | 38° NE | aucun | soleil | 0.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 18 | 353° N | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 17 | 343° NNO | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 28 | 7° N | 08h-14h | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 12 | 27 | 359° N | 08h-11h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 12 | 28 | 21° NNE | 08h-16h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 20 | 357° N | aucun | soleil | 0.0 | 3°C |
| Nord du Pont de Chavanay | 8 | 20 | 357° N | aucun | soleil | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 331° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 344° NNO | aucun | soleil | 0.0 | 2°C |
| Saint-Romain-des-Iles | 8 | 13 | 334° NNO | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 8 | 13 | 334° NNO | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 18 | 328° NNO | aucun | soleil | 0.0 | 2°C |

### jeu. 14/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 154° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 3 | 10 | 66° ENE | aucun | couvert | 0.0 | 4°C |
| Plage du Vengeron | 4 | 7 | 154° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 4 | 7 | 154° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 224° SO | aucun | soleil | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 12° NNE | aucun | soleil | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 13 | 163° SSE | aucun | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 11 | 166° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 192° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 193° SSO | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 8 | 17 | 197° SSO | aucun | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 13 | 158° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 6 | 13 | 158° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 9 | 182° S | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 168° SSE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 3 | 8 | 153° SSE | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 8 | 153° SSE | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 7 | 130° SE | aucun | soleil-couvert | 0.0 | 4°C |

### ven. 15/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Excenevex | 5 | 9 | 37° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 6 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Plage d'Hermance | 6 | 10 | 31° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 85° E | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 8° N | aucun | soleil-couvert | 0.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 164° SSE | aucun | couvert | 0.2 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 13 | 159° SSE | aucun | couvert | 0.3 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 9 | 175° S | aucun | pluie | 0.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 13 | 191° S | aucun | pluie | 0.5 | 6°C |
| Cruas - Nuclear Spot | 3 | 7 | 15° NNE | aucun | pluie | 1.8 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 15 | 176° S | aucun | couvert | 0.4 | 6°C |
| Nord du Pont de Chavanay | 7 | 15 | 176° S | aucun | couvert | 0.4 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 187° S | aucun | couvert | 0.2 | 4°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 173° S | aucun | couvert | 0.3 | 5°C |
| Saint-Romain-des-Iles | 3 | 8 | 166° SSE | aucun | couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 3 | 8 | 166° SSE | aucun | couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 151° SSE | aucun | couvert | 0.1 | 4°C |

### sam. 16/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 224° SO | aucun | pluie | 3.0 | 5°C |
| Plage d'Excenevex | 3 | 6 | 245° OSO | aucun | pluie | 1.2 | 6°C |
| Plage du Vengeron | 5 | 8 | 224° SO | aucun | pluie | 3.0 | 5°C |
| Plage d'Hermance | 5 | 8 | 224° SO | aucun | pluie | 3.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 125° SE | aucun | pluie | 3.6 | 5°C |
| Lac du Bourget - Cap des Séselets | 2 | 7 | 9° N | aucun | pluie | 1.8 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 169° S | aucun | pluie | 4.2 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 5 | 162° SSE | aucun | pluie | 1.8 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 180° S | aucun | pluie | 1.3 | 9°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 182° S | aucun | soleil-couvert | 0.7 | 9°C |
| Cruas - Nuclear Spot | 4 | 10 | 224° SO | aucun | pluie | 2.3 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 13 | 177° S | aucun | pluie | 3.1 | 9°C |
| Nord du Pont de Chavanay | 4 | 13 | 177° S | aucun | pluie | 3.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 177° S | aucun | pluie | 1.3 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 170° S | aucun | soleil-couvert | 0.7 | 8°C |
| Saint-Romain-des-Iles | 4 | 8 | 167° SSE | aucun | pluie | 1.2 | 6°C |
| Nord du Pont d'Arciat | 4 | 8 | 167° SSE | aucun | pluie | 1.2 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 120° ESE | aucun | pluie | 2.0 | 8°C |

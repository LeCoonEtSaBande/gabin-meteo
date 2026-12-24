# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 24/12/2026 13:39 (Europe/Paris)
- Fichiers générés le : 2026-12-24T13:42:53+01:00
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

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 11 | 217° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 200° SSO | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 3 | 4 | 234° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 6 | 8 | 225° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 20° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 167° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 14 | 0 | 344° NNO | 08h-20h | soleil | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 11 | 19 | 325° NO | 12h-15h | soleil | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 22 | 354° N | 11h-19h | soleil | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 16 | 335° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 12 | 24 | 22° NNE | 08h-18h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 9 | 30° NNE | aucun | soleil | 0.0 | 10°C |
| Nord du Pont de Chavanay | 5 | 7 | 36° NE | aucun | soleil | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 6 | 356° N | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 9 | 30° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 3 | 6 | 210° SSO | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 5 | 8 | 200° SSO | aucun | soleil | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 3 | 108° ESE | aucun | soleil-couvert | 0.0 | 7°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 47° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 7 | 79° E | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 6 | 7 | 8° N | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 5 | 7 | 13° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 32° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 12° NNE | 15h-20h | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 15 | 28 | 350° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 16 | 27 | 313° NO | 09h-20h | soleil-couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 33 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 9 | 20 | 356° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 22 | 44 | 21° NNE | 08h-20h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 344° NNO | 17h-20h | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 10 | 19 | 336° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 301° ONO | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 6 | 14 | 9° N | aucun | soleil-couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 6 | 9 | 358° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 10 | 14 | 340° NNO | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 12 | 343° NNO | aucun | couvert | 0.0 | 7°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 198° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 6 | 220° SO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 170° S | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 4 | 6 | 174° S | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 343° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 176° S | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 8 | 173° S | aucun | soleil | 0.0 | 11°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 10 | 199° SSO | aucun | soleil | 0.0 | 11°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 16 | 15° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 3 | 5 | 332° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 14 | 26 | 21° NNE | aucun | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 9 | 151° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 5 | 9 | 151° SSE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 185° S | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 185° S | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 8 | 12 | 180° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 8 | 12 | 180° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 142° SE | aucun | couvert | 0.0 | 7°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 5 | 48° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 12 | 15 | 42° NE | aucun | soleil-couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 7 | 28° NNE | aucun | soleil | 0.0 | 9°C |
| Plage d'Hermance | 5 | 7 | 67° ENE | aucun | soleil | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 8 | 318° NO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 6 | 7 | 315° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 14° NNE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 358° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 16° NNE | 12h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 13 | 19 | 4° N | 12h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 31 | 12° NNE | 12h-20h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 12 | 28° NNE | aucun | couvert | 0.4 | 9°C |
| Nord du Pont de Chavanay | 8 | 12 | 28° NNE | aucun | couvert | 0.4 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 57° ENE | aucun | pluie | 1.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 7 | 57° ENE | aucun | pluie | 1.0 | 8°C |
| Saint-Romain-des-Iles | 7 | 11 | 157° SSE | aucun | pluie | 1.1 | 8°C |
| Nord du Pont d'Arciat | 7 | 11 | 157° SSE | aucun | pluie | 1.1 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 128° SE | aucun | pluie | 3.2 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 180° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 4 | 144° SE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 3 | 281° O | aucun | soleil-couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 4 | 155° SSE | aucun | soleil-couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 336° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 4 | 5 | 347° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 5 | 180° S | aucun | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 6 | 348° NNO | aucun | couvert | 0.0 | 7°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 25 | 10° N | 08h-14h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 17 | 12° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 17 | 33 | 4° N | 08h-14h | soleil-couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 36° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 9 | 15 | 36° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 13° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 25° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 5 | 7 | 197° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 5 | 7 | 197° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 347° NNO | aucun | soleil-couvert | 0.0 | 6°C |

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
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 12° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 4 | 10 | 335° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 7 | 18 | 28° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 78° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 3 | 8 | 78° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 7 | 78° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 3 | 8 | 66° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 4 | 186° S | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 3 | 4 | 186° S | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 6 | 160° SSE | aucun | soleil-couvert | 0.0 | 7°C |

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
| Portes-lès-Valence - Parking des Surfeurs | 8 | 17 | 195° SSO | aucun | couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 199° SSO | aucun | couvert | 0.4 | 8°C |
| Cruas - Nuclear Spot | 4 | 12 | 218° SO | aucun | pluie | 0.6 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 25 | 193° SSO | aucun | pluie | 1.2 | 8°C |
| Nord du Pont de Chavanay | 6 | 25 | 193° SSO | aucun | pluie | 1.2 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 19 | 184° S | aucun | pluie | 0.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 7 | 24 | 182° S | aucun | pluie | 0.7 | 7°C |
| Saint-Romain-des-Iles | 3 | 8 | 145° SE | aucun | pluie | 0.5 | 4°C |
| Nord du Pont d'Arciat | 3 | 8 | 145° SE | aucun | pluie | 0.5 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 16 | 151° SSE | aucun | pluie | 0.7 | 6°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 208° SSO | aucun | pluie | 10.5 | 4°C |
| Plage d'Excenevex | 9 | 13 | 229° SO | aucun | pluie | 8.0 | 5°C |
| Plage du Vengeron | 8 | 12 | 208° SSO | aucun | pluie | 10.5 | 4°C |
| Plage d'Hermance | 8 | 12 | 208° SSO | aucun | pluie | 10.5 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 153° SSE | aucun | pluie | 12.2 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 205° SSO | aucun | pluie | 11.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 5° N | aucun | pluie | 13.9 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 336° NNO | aucun | pluie | 12.1 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 8 | 18 | 17° NNE | aucun | pluie | 10.2 | 6°C |
| La Roche-de-Glun - Base Nautique | 6 | 12 | 21° NNE | aucun | pluie | 12.0 | 6°C |
| Cruas - Nuclear Spot | 9 | 21 | 15° NNE | aucun | pluie | 9.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 8 | 354° N | aucun | pluie | 12.0 | 6°C |
| Nord du Pont de Chavanay | 4 | 8 | 354° N | aucun | pluie | 12.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 11 | 324° NO | aucun | pluie | 13.2 | 5°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 333° NNO | aucun | pluie | 12.6 | 5°C |
| Saint-Romain-des-Iles | 6 | 10 | 305° NO | aucun | pluie | 5.4 | 5°C |
| Nord du Pont d'Arciat | 6 | 10 | 305° NO | aucun | pluie | 5.4 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 324° NO | aucun | pluie | 12.1 | 5°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 16 | 212° SSO | 16h-20h | pluie | 2.9 | 4°C |
| Plage d'Excenevex | 11 | 15 | 226° SO | aucun | pluie | 4.3 | 5°C |
| Plage du Vengeron | 12 | 16 | 212° SSO | 16h-20h | pluie | 2.9 | 4°C |
| Plage d'Hermance | 12 | 16 | 212° SSO | 16h-20h | pluie | 2.9 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 155° SSE | aucun | pluie | 5.7 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 14 | 213° SSO | aucun | pluie | 5.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 153° SSE | aucun | pluie | 5.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 135° SE | aucun | pluie | 5.9 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 23 | 193° SSO | 13h-16h | couvert | 0.9 | 6°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 189° S | 12h-17h | pluie | 1.6 | 6°C |
| Cruas - Nuclear Spot | 8 | 18 | 194° SSO | aucun | pluie | 3.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 24 | 168° SSE | aucun | pluie | 1.2 | 5°C |
| Nord du Pont de Chavanay | 10 | 24 | 168° SSE | aucun | pluie | 1.2 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 24 | 169° S | 12h-16h | couvert | 0.9 | 4°C |
| Saint-Cyr-sur-le-Rhône | 10 | 24 | 167° SSE | aucun | pluie | 1.3 | 5°C |
| Saint-Romain-des-Iles | 10 | 19 | 172° S | aucun | pluie | 5.7 | 3°C |
| Nord du Pont d'Arciat | 10 | 19 | 172° S | aucun | pluie | 5.7 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 25 | 186° S | aucun | pluie | 2.8 | 5°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 16 | 223° SO | 12h-17h | pluie | 1.8 | 2°C |
| Plage d'Excenevex | 10 | 23 | 218° SO | aucun | pluie | 1.6 | 3°C |
| Plage du Vengeron | 10 | 16 | 223° SO | 12h-17h | pluie | 1.8 | 2°C |
| Plage d'Hermance | 10 | 16 | 223° SO | 12h-17h | pluie | 1.8 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 16 | 147° SSE | aucun | pluie | 5.1 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 208° SSO | aucun | pluie | 6.3 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 11 | 146° SE | aucun | pluie | 6.1 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 159° SSE | aucun | pluie | 2.7 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 189° S | 12h-17h | pluie | 1.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 193° SSO | 11h-19h | pluie | 3.0 | 5°C |
| Cruas - Nuclear Spot | 8 | 19 | 186° S | aucun | pluie | 1.8 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 13 | 29 | 156° SSE | 10h-16h | couvert | 0.9 | 4°C |
| Nord du Pont de Chavanay | 13 | 29 | 156° SSE | 10h-16h | couvert | 0.9 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 26 | 163° SSE | 10h-16h | pluie | 1.9 | 4°C |
| Saint-Cyr-sur-le-Rhône | 13 | 27 | 157° SSE | 10h-15h | couvert | 0.8 | 4°C |
| Saint-Romain-des-Iles | 9 | 18 | 173° S | aucun | pluie | 7.9 | 2°C |
| Nord du Pont d'Arciat | 9 | 18 | 173° S | aucun | pluie | 7.9 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 22 | 182° S | 10h-14h | pluie | 2.3 | 4°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 199° SSO | aucun | pluie | 1.6 | 2°C |
| Plage d'Excenevex | 11 | 20 | 221° SO | 08h-13h | soleil-couvert | 0.6 | 2°C |
| Plage du Vengeron | 9 | 14 | 199° SSO | aucun | pluie | 1.6 | 2°C |
| Plage d'Hermance | 9 | 14 | 199° SSO | aucun | pluie | 1.6 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 12 | 230° SO | aucun | pluie | 1.8 | -2°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 198° SSO | aucun | couvert | 0.6 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 20 | 341° NNO | aucun | pluie | 1.2 | -4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 21 | 341° NNO | aucun | couvert | 0.6 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 23 | 18° NNE | 13h-18h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 9 | 19 | 8° N | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 10 | 23 | 15° NNE | 13h-17h | couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 18 | 345° NNO | aucun | couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 8 | 18 | 345° NNO | aucun | couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 335° NNO | aucun | couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 8 | 20 | 338° NNO | aucun | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 12 | 24 | 304° NO | 08h-11h | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 12 | 24 | 304° NO | 08h-11h | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 17 | 305° NO | aucun | couvert | 0.6 | 1°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 12 | 47° NE | aucun | soleil | 0.0 | 2°C |
| Plage d'Excenevex | 10 | 15 | 19° NNE | 09h-12h | soleil | 0.0 | 2°C |
| Plage du Vengeron | 8 | 12 | 47° NE | aucun | soleil | 0.0 | 2°C |
| Plage d'Hermance | 8 | 12 | 47° NE | aucun | soleil | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 14 | 6° N | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 3 | 10 | 36° NE | aucun | soleil | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 16 | 11° N | aucun | couvert | 0.0 | -5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 3° N | aucun | couvert | 0.0 | -4°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 34 | 7° N | 08h-20h | soleil-couvert | 0.0 | 2°C |
| La Roche-de-Glun - Base Nautique | 14 | 28 | 360° N | 08h-19h | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 18 | 40 | 13° NNE | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 25 | 350° N | 09h-15h | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 11 | 25 | 350° N | 09h-15h | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 352° N | 10h-13h | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 347° NNO | 08h-15h | couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 5 | 13 | 346° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 5 | 13 | 346° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 18 | 351° N | aucun | soleil | 0.0 | 2°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 241° OSO | 16h-20h | pluie | 0.7 | 3°C |
| Plage d'Excenevex | 9 | 13 | 235° SO | aucun | pluie | 0.5 | 3°C |
| Plage du Vengeron | 13 | 17 | 241° OSO | 16h-20h | pluie | 0.7 | 3°C |
| Plage d'Hermance | 13 | 17 | 241° OSO | 16h-20h | pluie | 0.7 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 10 | 151° SSE | aucun | pluie | 0.7 | 1°C |
| Lac du Bourget - Cap des Séselets | 4 | 10 | 360° N | aucun | pluie | 1.1 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 165° SSE | aucun | pluie | 0.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 16 | 155° SSE | aucun | pluie | 0.6 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 190° S | aucun | pluie | 0.6 | 5°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 198° SSO | 17h-20h | pluie | 0.7 | 4°C |
| Cruas - Nuclear Spot | 6 | 13 | 207° SSO | aucun | pluie | 0.5 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 28 | 191° S | aucun | pluie | 0.6 | 4°C |
| Nord du Pont de Chavanay | 12 | 28 | 191° S | aucun | pluie | 0.6 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 33 | 177° S | 16h-20h | pluie | 0.8 | 3°C |
| Saint-Cyr-sur-le-Rhône | 12 | 30 | 184° S | 17h-20h | pluie | 0.6 | 3°C |
| Saint-Romain-des-Iles | 11 | 18 | 182° S | aucun | pluie | 2.2 | 1°C |
| Nord du Pont d'Arciat | 11 | 18 | 182° S | aucun | pluie | 2.2 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 31 | 189° S | 16h-20h | pluie | 1.0 | 2°C |

### mer. 06/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 19 | 231° SO | 08h-14h | pluie | 4.9 | 6°C |
| Plage d'Excenevex | 12 | 16 | 236° SO | 08h-14h | pluie | 4.3 | 7°C |
| Plage du Vengeron | 12 | 19 | 231° SO | 08h-14h | pluie | 4.9 | 6°C |
| Plage d'Hermance | 12 | 19 | 231° SO | 08h-14h | pluie | 4.9 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 15 | 151° SSE | aucun | pluie | 7.2 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 6 | 45° NE | aucun | pluie | 6.6 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 19 | 158° SSE | aucun | pluie | 11.7 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 17 | 146° SE | aucun | pluie | 11.6 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 9 | 19 | 176° S | aucun | pluie | 3.8 | 5°C |
| La Roche-de-Glun - Base Nautique | 12 | 26 | 193° SSO | 08h-14h | pluie | 3.6 | 5°C |
| Cruas - Nuclear Spot | 5 | 12 | 217° SO | aucun | pluie | 3.9 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 168° SSE | 08h-12h | pluie | 3.5 | 5°C |
| Nord du Pont de Chavanay | 12 | 29 | 168° SSE | 08h-12h | pluie | 3.5 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 15 | 33 | 168° SSE | 08h-13h | pluie | 2.4 | 4°C |
| Saint-Cyr-sur-le-Rhône | 12 | 30 | 165° SSE | 08h-11h | pluie | 2.4 | 4°C |
| Saint-Romain-des-Iles | 6 | 23 | 181° S | aucun | pluie | 2.0 | 4°C |
| Nord du Pont d'Arciat | 6 | 23 | 181° S | aucun | pluie | 2.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 13 | 30 | 182° S | 08h-12h | pluie | 2.0 | 5°C |

### jeu. 07/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 18 | 26 | 31° NNE | 11h-20h | pluie | 3.9 | 4°C |
| Plage d'Excenevex | 20 | 28 | 28° NNE | 11h-20h | pluie | 2.1 | 3°C |
| Plage du Vengeron | 18 | 26 | 31° NNE | 11h-20h | pluie | 3.9 | 4°C |
| Plage d'Hermance | 18 | 26 | 31° NNE | 11h-20h | pluie | 3.9 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 31 | 17° NNE | 17h-20h | couvert | 0.3 | 2°C |
| Lac du Bourget - Cap des Séselets | 8 | 26 | 32° NNE | aucun | pluie | 3.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 24 | 346° NNO | aucun | pluie | 5.6 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 25 | 339° NNO | aucun | pluie | 4.9 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 22 | 43 | 355° N | 15h-20h | pluie | 4.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 21 | 41 | 346° NNO | 15h-20h | pluie | 4.5 | 6°C |
| Cruas - Nuclear Spot | 20 | 43 | 5° N | 15h-20h | pluie | 2.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 18 | 39 | 340° NNO | 16h-20h | pluie | 2.8 | 6°C |
| Nord du Pont de Chavanay | 18 | 39 | 340° NNO | 16h-20h | pluie | 2.8 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 17 | 35 | 343° NNO | 14h-20h | pluie | 2.4 | 5°C |
| Saint-Cyr-sur-le-Rhône | 18 | 38 | 340° NNO | 15h-20h | pluie | 3.0 | 6°C |
| Saint-Romain-des-Iles | 16 | 33 | 345° NNO | 12h-20h | couvert | 0.8 | 3°C |
| Nord du Pont d'Arciat | 16 | 33 | 345° NNO | 12h-20h | couvert | 0.8 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 35 | 347° NNO | 14h-20h | soleil-couvert | 0.6 | 6°C |

# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 22/12/2026 13:51 (Europe/Paris)
- Fichiers générés le : 2026-12-22T13:52:41+01:00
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

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 7 | 207° SSO | aucun | pluie | 1.6 | 7°C |
| Plage d'Excenevex | 4 | 6 | 236° SO | aucun | pluie | 1.1 | 7°C |
| Plage du Vengeron | 7 | 10 | 213° SSO | aucun | pluie | 1.3 | 7°C |
| Plage d'Hermance | 5 | 6 | 217° SO | aucun | pluie | 1.4 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 8 | 351° N | aucun | couvert | 0.5 | 7°C |
| Lac du Bourget - Cap des Séselets | 13 | 16 | 225° SO | aucun | pluie | 2.8 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 22 | 210° SSO | 14h-17h | pluie | 2.1 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 16 | 211° SSO | aucun | pluie | 2.1 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 18 | 13° NNE | aucun | pluie | 2.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 339° NNO | aucun | pluie | 2.3 | 8°C |
| Cruas - Nuclear Spot | 11 | 22 | 22° NNE | 17h-20h | couvert | 0.5 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 19 | 331° NNO | aucun | pluie | 4.1 | 9°C |
| Nord du Pont de Chavanay | 10 | 20 | 322° NO | aucun | pluie | 5.6 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 21 | 172° S | aucun | pluie | 5.3 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 22 | 208° SSO | aucun | pluie | 7.9 | 8°C |
| Saint-Romain-des-Iles | 11 | 19 | 314° NO | 15h-18h | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 13 | 21 | 311° NO | 11h-18h | couvert | 0.3 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 20 | 185° S | aucun | pluie | 6.1 | 7°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 212° SSO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 3 | 4 | 112° ESE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 5 | 7 | 347° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 10 | 12 | 343° NNO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 10 | 324° NO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 7° N | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 21 | 40 | 353° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 18 | 31 | 356° N | 08h-20h | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 29 | 14° NNE | 08h-20h | soleil-couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 4° N | aucun | soleil-couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 16 | 33 | 20° NNE | 08h-20h | soleil | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 20 | 335° NNO | 12h-16h | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 9 | 16 | 332° NNO | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 340° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 15 | 7° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 6 | 13 | 331° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 8 | 13 | 322° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 12 | 353° N | aucun | soleil-couvert | 0.0 | 7°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 215° SO | aucun | couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 4 | 172° S | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 2 | 4 | 231° SO | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 2 | 4 | 198° SSO | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 2 | 79° E | aucun | soleil | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 60° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 39° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 13 | 351° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 10° N | 09h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 10 | 17 | 8° N | aucun | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 18 | 37 | 8° N | 08h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 15 | 30° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 9 | 16 | 30° NNE | aucun | soleil-couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 10 | 23° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 6 | 10 | 23° NNE | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 3 | 6 | 190° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 4 | 5 | 192° SSO | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 28° NNE | aucun | soleil-couvert | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 360° N | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 6 | 8 | 72° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 5 | 16° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 4 | 5 | 71° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 103° ESE | aucun | soleil-couvert | 0.0 | 11°C |
| Lac du Bourget - Cap des Séselets | 11 | 14 | 327° NNO | aucun | soleil-couvert | 0.0 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 41° NE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 16 | 347° NNO | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 27 | 9° N | 08h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 19 | 2° N | 12h-20h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 20 | 37 | 10° N | 08h-20h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 14 | 357° N | aucun | couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 9 | 14 | 357° N | aucun | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 8 | 10° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 4 | 8 | 10° N | aucun | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 4 | 5 | 20° NNE | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 4 | 5 | 20° NNE | aucun | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 6 | 335° NNO | aucun | couvert | 0.0 | 8°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 202° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 222° SO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 4 | 137° SE | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 143° SE | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 356° N | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 42° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 14 | 44° NE | aucun | soleil | 0.0 | 8°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 7 | 315° NO | aucun | soleil-couvert | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 28 | 352° N | 08h-14h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 14 | 20 | 337° NNO | 08h-13h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 32 | 12° NNE | 08h-14h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 10 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 6 | 10 | 46° NE | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 9 | 42° NE | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 5 | 12 | 38° NE | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 2 | 6 | 87° E | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 2 | 6 | 87° E | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 8 | 340° NNO | aucun | couvert | 0.0 | 9°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 14 | 39° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 9 | 14 | 39° NE | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 9 | 14 | 39° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 9 | 14 | 39° NE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 12 | 342° NNO | aucun | couvert | 0.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 7 | 16 | 357° N | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 27 | 335° NNO | 11h-17h | couvert | 0.3 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 25 | 348° NNO | aucun | couvert | 0.3 | 3°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 38 | 2° N | 08h-20h | couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 16 | 33 | 358° N | 08h-20h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 18 | 43 | 8° N | 08h-20h | couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 27 | 347° NNO | 13h-20h | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 11 | 27 | 347° NNO | 13h-20h | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 23 | 349° N | 12h-15h | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 11 | 24 | 334° NNO | 13h-20h | couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 9 | 18 | 2° N | aucun | pluie | 1.2 | 8°C |
| Nord du Pont d'Arciat | 9 | 18 | 2° N | aucun | pluie | 1.2 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 10 | 24 | 356° N | aucun | couvert | 0.3 | 8°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 52° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 4 | 7 | 52° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage du Vengeron | 4 | 7 | 52° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 4 | 7 | 52° NE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 3 | 204° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 6 | 149° SSE | aucun | soleil-couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 7 | 332° NNO | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 13° NNE | aucun | soleil | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 28 | 13° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 9 | 22 | 2° N | aucun | soleil-couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 11 | 33 | 20° NNE | 08h-12h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 14 | 16° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 5 | 14 | 16° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 355° N | aucun | soleil-couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 358° N | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 3 | 8 | 318° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont d'Arciat | 3 | 8 | 318° NO | aucun | soleil-couvert | 0.0 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 3 | 16 | 348° NNO | aucun | soleil-couvert | 0.0 | 4°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 6 | 235° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 4 | 6 | 234° SO | aucun | couvert | 0.0 | 8°C |
| Plage du Vengeron | 4 | 6 | 235° SO | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 4 | 6 | 235° SO | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 9 | 222° SO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 2 | 4 | 114° ESE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 3 | 360° N | aucun | soleil | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 6 | 293° ONO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 9 | 359° N | aucun | soleil-couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 8 | 322° NO | aucun | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 1 | 6 | 360° N | aucun | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 8 | 13° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Nord du Pont de Chavanay | 2 | 8 | 13° NNE | aucun | soleil-couvert | 0.0 | 5°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 7 | 41° NE | aucun | soleil-couvert | 0.1 | 5°C |
| Saint-Cyr-sur-le-Rhône | 2 | 7 | 34° NE | aucun | soleil-couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 2 | 5 | 101° E | aucun | soleil-couvert | 0.0 | 4°C |
| Nord du Pont d'Arciat | 2 | 5 | 101° E | aucun | soleil-couvert | 0.0 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 5 | 313° NO | aucun | soleil-couvert | 0.1 | 4°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 222° SO | aucun | pluie | 7.0 | 5°C |
| Plage d'Excenevex | 5 | 8 | 247° OSO | aucun | pluie | 5.1 | 6°C |
| Plage du Vengeron | 5 | 8 | 222° SO | aucun | pluie | 7.0 | 5°C |
| Plage d'Hermance | 5 | 8 | 222° SO | aucun | pluie | 7.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 217° SO | aucun | pluie | 5.1 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 228° SO | aucun | pluie | 5.8 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 191° S | aucun | pluie | 2.5 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 15 | 187° S | aucun | pluie | 2.5 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 11 | 355° N | aucun | pluie | 5.7 | 5°C |
| La Roche-de-Glun - Base Nautique | 5 | 9 | 341° NNO | aucun | pluie | 6.3 | 5°C |
| Cruas - Nuclear Spot | 6 | 12 | 20° NNE | aucun | pluie | 3.3 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 6 | 44° NE | aucun | pluie | 8.1 | 4°C |
| Nord du Pont de Chavanay | 3 | 6 | 44° NE | aucun | pluie | 8.1 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 5 | 331° NNO | aucun | pluie | 9.2 | 4°C |
| Saint-Cyr-sur-le-Rhône | 3 | 6 | 33° NNE | aucun | pluie | 8.7 | 4°C |
| Saint-Romain-des-Iles | 2 | 4 | 171° S | aucun | pluie | 5.5 | 4°C |
| Nord du Pont d'Arciat | 2 | 4 | 171° S | aucun | pluie | 5.5 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 1 | 3 | 56° NE | aucun | pluie | 6.8 | 4°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 25° NNE | 16h-20h | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 15 | 21 | 26° NNE | 11h-20h | soleil-couvert | 0.0 | 5°C |
| Plage du Vengeron | 14 | 19 | 25° NNE | 16h-20h | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 14 | 19 | 25° NNE | 16h-20h | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 8 | 20 | 12° NNE | aucun | couvert | 0.0 | 2°C |
| Lac du Bourget - Cap des Séselets | 7 | 18 | 19° NNE | aucun | soleil-couvert | 0.6 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 17 | 352° N | aucun | pluie | 1.3 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 18 | 346° NNO | aucun | pluie | 1.3 | 0°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 2° N | 08h-20h | couvert | 0.0 | 5°C |
| La Roche-de-Glun - Base Nautique | 16 | 32 | 356° N | 08h-20h | couvert | 0.0 | 5°C |
| Cruas - Nuclear Spot | 17 | 37 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 5°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 27 | 339° NNO | 10h-20h | couvert | 0.0 | 4°C |
| Nord du Pont de Chavanay | 11 | 27 | 339° NNO | 10h-20h | couvert | 0.0 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 21 | 357° N | 12h-16h | couvert | 0.0 | 4°C |
| Saint-Cyr-sur-le-Rhône | 11 | 26 | 334° NNO | 11h-20h | couvert | 0.0 | 4°C |
| Saint-Romain-des-Iles | 10 | 17 | 350° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont d'Arciat | 10 | 17 | 350° N | aucun | soleil-couvert | 0.0 | 3°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 354° N | 11h-20h | couvert | 0.0 | 5°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 22 | 31° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Excenevex | 9 | 22 | 28° NNE | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 11 | 22 | 31° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Plage d'Hermance | 11 | 22 | 31° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 276° O | aucun | couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 12 | 37° NE | aucun | couvert | 0.0 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 330° NNO | aucun | couvert | 0.0 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 221° SO | aucun | couvert | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 27 | 9° N | 08h-16h | couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 10 | 27 | 359° N | aucun | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 14 | 34 | 15° NNE | 08h-20h | soleil | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 21 | 351° N | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 7 | 21 | 351° N | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 19 | 327° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Cyr-sur-le-Rhône | 7 | 21 | 339° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 7 | 16 | 333° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Nord du Pont d'Arciat | 7 | 16 | 333° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 19 | 327° NNO | aucun | soleil-couvert | 0.0 | 2°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 8 | 236° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Excenevex | 4 | 7 | 191° S | aucun | soleil-couvert | 0.0 | 4°C |
| Plage du Vengeron | 5 | 8 | 236° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Plage d'Hermance | 5 | 8 | 236° SO | aucun | soleil-couvert | 0.0 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 8 | 108° ESE | aucun | soleil-couvert | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 22° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 6 | 349° N | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 10 | 172° S | aucun | soleil-couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 15 | 9° N | aucun | soleil-couvert | 0.0 | 3°C |
| La Roche-de-Glun - Base Nautique | 3 | 9 | 340° NNO | aucun | soleil-couvert | 0.0 | 2°C |
| Cruas - Nuclear Spot | 5 | 17 | 26° NNE | aucun | couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 97° E | aucun | couvert | 0.0 | 1°C |
| Nord du Pont de Chavanay | 2 | 7 | 97° E | aucun | couvert | 0.0 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 8 | 207° SSO | aucun | couvert | 0.0 | 1°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 214° SO | aucun | couvert | 0.0 | 1°C |
| Saint-Romain-des-Iles | 3 | 6 | 215° SO | aucun | couvert | 0.0 | 1°C |
| Nord du Pont d'Arciat | 3 | 6 | 215° SO | aucun | couvert | 0.0 | 1°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 6 | 222° SO | aucun | couvert | 0.0 | 1°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 10 | 15 | 233° SO | aucun | pluie | 5.3 | 7°C |
| Plage d'Excenevex | 5 | 11 | 223° SO | aucun | pluie | 4.3 | 6°C |
| Plage du Vengeron | 10 | 15 | 233° SO | aucun | pluie | 5.3 | 7°C |
| Plage d'Hermance | 10 | 15 | 233° SO | aucun | pluie | 5.3 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 15 | 193° SSO | aucun | pluie | 5.3 | 4°C |
| Lac du Bourget - Cap des Séselets | 2 | 10 | 251° OSO | aucun | pluie | 4.9 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 26 | 156° SSE | aucun | pluie | 7.3 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 27 | 160° SSE | aucun | pluie | 3.5 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 22 | 199° SSO | aucun | pluie | 3.1 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 29 | 194° SSO | 13h-20h | pluie | 2.4 | 9°C |
| Cruas - Nuclear Spot | 9 | 28 | 203° SSO | aucun | pluie | 5.4 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 15 | 31 | 179° S | 14h-20h | pluie | 1.4 | 9°C |
| Nord du Pont de Chavanay | 15 | 31 | 179° S | 14h-20h | pluie | 1.4 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 35 | 178° S | 08h-20h | pluie | 2.8 | 9°C |
| Saint-Cyr-sur-le-Rhône | 15 | 31 | 173° S | 08h-20h | pluie | 2.1 | 9°C |
| Saint-Romain-des-Iles | 12 | 22 | 180° S | 08h-14h | pluie | 2.4 | 8°C |
| Nord du Pont d'Arciat | 12 | 22 | 180° S | 08h-14h | pluie | 2.4 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 16 | 32 | 186° S | 08h-18h | pluie | 2.1 | 9°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 196° SSO | aucun | couvert | 0.7 | 5°C |
| Plage d'Excenevex | 10 | 14 | 222° SO | aucun | couvert | 0.6 | 5°C |
| Plage du Vengeron | 9 | 12 | 196° SSO | aucun | couvert | 0.7 | 5°C |
| Plage d'Hermance | 9 | 12 | 196° SSO | aucun | couvert | 0.7 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 118° ESE | aucun | soleil-couvert | 0.7 | 0°C |
| Lac du Bourget - Cap des Séselets | 1 | 9 | 175° S | aucun | pluie | 3.0 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 16 | 345° NNO | aucun | pluie | 4.1 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 17 | 348° NNO | aucun | pluie | 3.4 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 14 | 8° N | aucun | pluie | 3.6 | 6°C |
| La Roche-de-Glun - Base Nautique | 4 | 12 | 10° N | aucun | pluie | 3.0 | 6°C |
| Cruas - Nuclear Spot | 6 | 12 | 360° N | aucun | pluie | 1.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 9 | 332° NNO | aucun | pluie | 3.6 | 6°C |
| Nord du Pont de Chavanay | 3 | 9 | 332° NNO | aucun | pluie | 3.6 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 11 | 313° NO | aucun | pluie | 1.8 | 6°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 320° NO | aucun | pluie | 2.4 | 6°C |
| Saint-Romain-des-Iles | 6 | 14 | 282° ONO | aucun | soleil-couvert | 0.7 | 6°C |
| Nord du Pont d'Arciat | 6 | 14 | 282° ONO | aucun | soleil-couvert | 0.7 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 316° NO | aucun | pluie | 2.4 | 6°C |

### mar. 05/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 19 | 210° SSO | 08h-17h | pluie | 3.0 | 4°C |
| Plage d'Excenevex | 16 | 22 | 216° SO | 08h-18h | pluie | 2.4 | 4°C |
| Plage du Vengeron | 14 | 19 | 210° SSO | 08h-17h | pluie | 3.0 | 4°C |
| Plage d'Hermance | 14 | 19 | 210° SSO | 08h-17h | pluie | 3.0 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 12 | 130° SE | aucun | pluie | 3.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 201° SSO | aucun | pluie | 6.0 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 8 | 37° NE | aucun | pluie | 8.6 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 33° NNE | aucun | pluie | 3.7 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 14 | 156° SSE | aucun | soleil-couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 3 | 10 | 284° ONO | aucun | soleil-couvert | 0.3 | 7°C |
| Cruas - Nuclear Spot | 2 | 8 | 223° SO | aucun | soleil-couvert | 0.9 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 2 | 7 | 173° S | aucun | soleil-couvert | 0.2 | 7°C |
| Nord du Pont de Chavanay | 2 | 7 | 173° S | aucun | soleil-couvert | 0.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 13 | 267° O | aucun | soleil-couvert | 0.1 | 6°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 188° S | aucun | soleil-couvert | 0.2 | 6°C |
| Saint-Romain-des-Iles | 10 | 17 | 275° O | aucun | couvert | 0.1 | 5°C |
| Nord du Pont d'Arciat | 10 | 17 | 275° O | aucun | couvert | 0.1 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 13 | 80° E | aucun | pluie | 4.3 | 3°C |

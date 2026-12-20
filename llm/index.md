# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 20/12/2026 11:57 (Europe/Paris)
- Fichiers générés le : 2026-12-20T12:01:12+01:00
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

### dim. 20/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 21 | 29 | 207° SSO | 13h-18h | pluie | 0.8 | 8°C |
| Plage d'Excenevex | 16 | 23 | 229° SO | 14h-18h | couvert | 0.7 | 8°C |
| Plage du Vengeron | 16 | 23 | 200° SSO | 13h-18h | pluie | 2.3 | 8°C |
| Plage d'Hermance | 20 | 29 | 210° SSO | 13h-17h | pluie | 1.1 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 14 | 2° N | aucun | pluie | 2.5 | 8°C |
| Lac du Bourget - Cap des Séselets | 10 | 0 | 188° S | aucun | pluie | 4.2 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 23 | 194° SSO | 10h-14h | soleil-couvert | 0.1 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 12 | 163° SSE | aucun | pluie | 2.7 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 18 | 190° S | aucun | couvert | 0.1 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 176° S | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 8 | 15 | 190° S | aucun | pluie | 1.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 16 | 158° SSE | aucun | couvert | 0.3 | 9°C |
| Nord du Pont de Chavanay | 7 | 13 | 173° S | aucun | pluie | 0.8 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 22 | 176° S | aucun | couvert | 0.7 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 203° SSO | aucun | couvert | 0.9 | 9°C |
| Saint-Romain-des-Iles | 10 | 16 | 191° S | aucun | pluie | 1.3 | 10°C |
| Nord du Pont d'Arciat | 11 | 16 | 202° SSO | 11h-14h | couvert | 0.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 19 | 189° S | 08h-13h | couvert | 0.1 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 218° SO | 10h-16h | couvert | 0.4 | 7°C |
| Plage d'Excenevex | 9 | 13 | 221° SO | aucun | pluie | 1.3 | 7°C |
| Plage du Vengeron | 8 | 11 | 207° SSO | aucun | couvert | 0.6 | 7°C |
| Plage d'Hermance | 9 | 11 | 189° S | aucun | pluie | 1.2 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 7 | 185° S | aucun | pluie | 3.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 144° SE | aucun | pluie | 3.8 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 19 | 358° N | aucun | pluie | 6.8 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 354° N | aucun | pluie | 2.6 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 11 | 17° NNE | aucun | pluie | 0.7 | 11°C |
| La Roche-de-Glun - Base Nautique | 2 | 4 | 211° SSO | aucun | soleil-couvert | 0.3 | 10°C |
| Cruas - Nuclear Spot | 6 | 12 | 14° NNE | aucun | soleil | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 12 | 356° N | aucun | soleil-couvert | 0.0 | 11°C |
| Nord du Pont de Chavanay | 6 | 14 | 331° NNO | aucun | couvert | 0.0 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 12 | 316° NO | aucun | soleil-couvert | 0.1 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 10 | 340° NNO | aucun | soleil-couvert | 0.5 | 10°C |
| Saint-Romain-des-Iles | 11 | 19 | 305° NO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 14 | 22 | 299° ONO | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 13 | 297° ONO | aucun | soleil-couvert | 0.5 | 9°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 236° SO | aucun | pluie | 2.5 | 7°C |
| Plage d'Excenevex | 7 | 10 | 235° SO | aucun | pluie | 2.3 | 7°C |
| Plage du Vengeron | 7 | 9 | 231° SO | aucun | pluie | 2.5 | 7°C |
| Plage d'Hermance | 6 | 8 | 188° S | aucun | pluie | 3.1 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 6 | 338° NNO | aucun | pluie | 6.3 | 6°C |
| Lac du Bourget - Cap des Séselets | 11 | 15 | 197° SSO | aucun | pluie | 6.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 20 | 2° N | 14h-20h | pluie | 2.8 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 17 | 5° N | aucun | pluie | 5.9 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 18 | 27 | 7° N | 13h-20h | pluie | 1.1 | 8°C |
| La Roche-de-Glun - Base Nautique | 14 | 23 | 359° N | 15h-20h | couvert | 0.7 | 8°C |
| Cruas - Nuclear Spot | 16 | 30 | 18° NNE | 13h-20h | couvert | 0.2 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 20 | 343° NNO | 14h-20h | couvert | 0.4 | 7°C |
| Nord du Pont de Chavanay | 12 | 20 | 343° NNO | 14h-20h | couvert | 0.4 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 16 | 342° NNO | aucun | pluie | 2.7 | 6°C |
| Saint-Cyr-sur-le-Rhône | 9 | 16 | 342° NNO | aucun | pluie | 2.7 | 6°C |
| Saint-Romain-des-Iles | 13 | 21 | 325° NO | 13h-20h | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 13 | 21 | 325° NO | 13h-20h | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 16 | 335° NNO | aucun | pluie | 1.3 | 7°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 4 | 330° NNO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 3 | 4 | 173° S | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 34° NE | aucun | couvert | 0.0 | 7°C |
| Plage d'Hermance | 3 | 4 | 117° ESE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 9 | 13 | 322° NO | aucun | soleil-couvert | 0.1 | 7°C |
| Lac du Bourget - Cap des Séselets | 8 | 10 | 336° NNO | aucun | couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 28 | 359° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 15 | 27 | 356° N | 08h-20h | couvert | 0.0 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 31 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 16 | 26 | 15° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 20 | 40 | 9° N | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 19 | 356° N | 11h-14h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 11 | 19 | 356° N | 11h-14h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 16 | 11° N | aucun | couvert | 0.0 | 5°C |
| Saint-Cyr-sur-le-Rhône | 8 | 16 | 11° N | aucun | couvert | 0.0 | 5°C |
| Saint-Romain-des-Iles | 7 | 12 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 7 | 12 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 14 | 353° N | aucun | soleil-couvert | 0.0 | 5°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 17 | 214° SO | 12h-20h | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 10 | 13 | 225° SO | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 5 | 7 | 169° S | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 7 | 11 | 230° SO | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 4 | 68° ENE | aucun | couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 3 | 4 | 130° SE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 34° NE | aucun | soleil | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 13 | 347° NNO | aucun | soleil | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 21 | 32 | 9° N | 08h-18h | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 13 | 20 | 13° NNE | 08h-14h | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 22 | 44 | 5° N | 08h-14h | couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 18° NNE | aucun | couvert | 0.0 | 9°C |
| Nord du Pont de Chavanay | 8 | 15 | 18° NNE | aucun | couvert | 0.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 10 | 2° N | aucun | couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 5 | 10 | 2° N | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 1 | 3 | 98° E | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 1 | 3 | 98° E | aucun | couvert | 0.0 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 332° NNO | aucun | couvert | 0.0 | 8°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 232° SO | aucun | couvert | 0.0 | 10°C |
| Plage d'Excenevex | 4 | 7 | 232° SO | aucun | couvert | 0.0 | 10°C |
| Plage du Vengeron | 4 | 7 | 232° SO | aucun | couvert | 0.0 | 10°C |
| Plage d'Hermance | 4 | 7 | 232° SO | aucun | couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 6 | 120° ESE | aucun | soleil-couvert | 0.0 | 9°C |
| Lac du Bourget - Cap des Séselets | 4 | 9 | 63° ENE | aucun | soleil-couvert | 0.0 | 9°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 20 | 342° NNO | aucun | couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 22 | 347° NNO | aucun | couvert | 0.0 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 27 | 11° N | 14h-20h | couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 21 | 1° N | 17h-20h | couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 13 | 29 | 12° NNE | 08h-20h | couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 17 | 356° N | aucun | couvert | 0.3 | 11°C |
| Nord du Pont de Chavanay | 8 | 17 | 356° N | aucun | couvert | 0.3 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 328° NNO | aucun | couvert | 0.9 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 16 | 346° NNO | aucun | couvert | 0.3 | 10°C |
| Saint-Romain-des-Iles | 6 | 9 | 311° NO | aucun | couvert | 0.9 | 10°C |
| Nord du Pont d'Arciat | 6 | 9 | 311° NO | aucun | couvert | 0.9 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 12 | 344° NNO | aucun | couvert | 0.7 | 10°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 6 | 14° NNE | aucun | soleil | 0.0 | 11°C |
| Plage d'Excenevex | 5 | 6 | 14° NNE | aucun | soleil | 0.0 | 11°C |
| Plage du Vengeron | 5 | 6 | 14° NNE | aucun | soleil | 0.0 | 11°C |
| Plage d'Hermance | 5 | 6 | 14° NNE | aucun | soleil | 0.0 | 11°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 9 | 112° ESE | aucun | soleil | 0.0 | 10°C |
| Lac du Bourget - Cap des Séselets | 3 | 7 | 32° NNE | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 9 | 122° ESE | aucun | soleil | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 5 | 191° S | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 29 | 8° N | 08h-15h | couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 10 | 23 | 7° N | aucun | soleil-couvert | 0.0 | 11°C |
| Cruas - Nuclear Spot | 11 | 33 | 9° N | 08h-20h | soleil-couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 3° N | aucun | couvert | 0.2 | 11°C |
| Nord du Pont de Chavanay | 6 | 15 | 3° N | aucun | couvert | 0.2 | 11°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 12 | 16° NNE | aucun | couvert | 0.2 | 10°C |
| Saint-Cyr-sur-le-Rhône | 5 | 13 | 350° N | aucun | couvert | 0.2 | 10°C |
| Saint-Romain-des-Iles | 5 | 10 | 277° O | aucun | couvert | 0.1 | 9°C |
| Nord du Pont d'Arciat | 5 | 10 | 277° O | aucun | couvert | 0.1 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 10 | 331° NNO | aucun | couvert | 0.2 | 9°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 200° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 5 | 7 | 203° SSO | aucun | soleil-couvert | 0.1 | 7°C |
| Plage du Vengeron | 5 | 7 | 200° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 5 | 7 | 200° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 15 | 4° N | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 33° NNE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 30 | 351° N | aucun | soleil-couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 33 | 348° NNO | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 19 | 39 | 359° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 18 | 35 | 355° N | 08h-18h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 17 | 36 | 5° N | 08h-20h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 349° N | 08h-15h | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 12 | 29 | 349° N | 08h-15h | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 343° NNO | 08h-14h | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 12 | 27 | 345° NNO | 08h-15h | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 8 | 14 | 317° NO | aucun | couvert | 0.1 | 6°C |
| Nord du Pont d'Arciat | 8 | 14 | 317° NO | aucun | couvert | 0.1 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 20 | 341° NNO | aucun | couvert | 0.2 | 6°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 190° S | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Excenevex | 5 | 8 | 45° NE | aucun | soleil-couvert | 0.0 | 8°C |
| Plage du Vengeron | 3 | 5 | 190° S | aucun | soleil-couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 5 | 190° S | aucun | soleil-couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 8 | 288° ONO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 1 | 7 | 351° N | aucun | soleil | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 20 | 1° N | aucun | couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 20 | 353° N | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 34 | 7° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| La Roche-de-Glun - Base Nautique | 14 | 31 | 6° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Cruas - Nuclear Spot | 15 | 36 | 6° N | 08h-20h | soleil-couvert | 0.0 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 22 | 358° N | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 10 | 22 | 358° N | aucun | soleil-couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 19 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Cyr-sur-le-Rhône | 9 | 22 | 355° N | aucun | soleil-couvert | 0.0 | 8°C |
| Saint-Romain-des-Iles | 7 | 16 | 316° NO | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 7 | 16 | 316° NO | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 17 | 344° NNO | aucun | soleil-couvert | 0.0 | 8°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 3 | 5 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Excenevex | 3 | 7 | 76° ENE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage du Vengeron | 3 | 5 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Plage d'Hermance | 3 | 5 | 28° NNE | aucun | soleil-couvert | 0.0 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 279° O | aucun | soleil | 0.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 1 | 5 | 6° N | aucun | soleil-couvert | 0.0 | 4°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 7 | 195° SSO | aucun | soleil-couvert | 0.0 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 7 | 201° SSO | aucun | soleil-couvert | 0.0 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 15 | 32 | 10° N | 08h-16h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 7° N | 08h-13h | couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 16 | 37 | 14° NNE | 08h-16h | soleil | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 7 | 16 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 7 | 16 | 357° N | aucun | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 5 | 12 | 344° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 15 | 349° N | aucun | soleil-couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 3 | 7 | 347° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 3 | 7 | 347° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 12 | 326° NO | aucun | couvert | 0.0 | 6°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 12 | 219° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Excenevex | 9 | 16 | 226° SO | aucun | soleil-couvert | 0.0 | 10°C |
| Plage du Vengeron | 9 | 12 | 219° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Plage d'Hermance | 9 | 12 | 219° SO | aucun | soleil-couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 210° SSO | aucun | soleil-couvert | 0.0 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 251° OSO | aucun | soleil-couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 22 | 188° S | aucun | soleil-couvert | 0.0 | 10°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 18 | 196° SSO | aucun | soleil | 0.0 | 10°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 22 | 173° S | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 12 | 24 | 195° SSO | 08h-20h | couvert | 0.6 | 10°C |
| Cruas - Nuclear Spot | 12 | 26 | 162° SSE | aucun | pluie | 2.5 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 29 | 178° S | 09h-20h | couvert | 0.7 | 10°C |
| Nord du Pont de Chavanay | 12 | 29 | 178° S | 09h-20h | couvert | 0.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 33 | 178° S | 10h-20h | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 14 | 33 | 179° S | 09h-20h | couvert | 0.1 | 10°C |
| Saint-Romain-des-Iles | 6 | 11 | 185° S | aucun | soleil-couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 6 | 11 | 185° S | aucun | soleil-couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 26 | 198° SSO | 16h-20h | soleil-couvert | 0.0 | 10°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 6 | 9 | 233° SO | aucun | pluie | 8.2 | 6°C |
| Plage d'Excenevex | 4 | 10 | 240° OSO | aucun | pluie | 9.2 | 7°C |
| Plage du Vengeron | 6 | 9 | 233° SO | aucun | pluie | 8.2 | 6°C |
| Plage d'Hermance | 6 | 9 | 233° SO | aucun | pluie | 8.2 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 114° ESE | aucun | pluie | 10.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 43° NE | aucun | pluie | 10.3 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 21 | 161° SSE | aucun | pluie | 2.8 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 157° SSE | aucun | pluie | 2.8 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 22 | 185° S | aucun | orage | 22.6 | 11°C |
| La Roche-de-Glun - Base Nautique | 11 | 23 | 196° SSO | 10h-18h | pluie | 6.8 | 10°C |
| Cruas - Nuclear Spot | 9 | 24 | 190° S | aucun | orage | 21.1 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 29 | 187° S | aucun | orage | 10.7 | 10°C |
| Nord du Pont de Chavanay | 11 | 29 | 187° S | aucun | orage | 10.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 13 | 32 | 183° S | 08h-17h | pluie | 3.6 | 10°C |
| Saint-Cyr-sur-le-Rhône | 12 | 32 | 183° S | 08h-14h | pluie | 4.3 | 10°C |
| Saint-Romain-des-Iles | 12 | 22 | 293° ONO | aucun | pluie | 9.7 | 9°C |
| Nord du Pont d'Arciat | 12 | 22 | 293° ONO | aucun | pluie | 9.7 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 11 | 23 | 185° S | 11h-17h | pluie | 1.8 | 10°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 7 | 151° SSE | aucun | pluie | 6.1 | 3°C |
| Plage d'Excenevex | 5 | 8 | 37° NE | aucun | pluie | 7.3 | 3°C |
| Plage du Vengeron | 4 | 7 | 151° SSE | aucun | pluie | 6.1 | 3°C |
| Plage d'Hermance | 4 | 7 | 151° SSE | aucun | pluie | 6.1 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 349° N | aucun | pluie | 4.9 | 0°C |
| Lac du Bourget - Cap des Séselets | 2 | 5 | 157° SSE | aucun | pluie | 1.8 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 18 | 350° N | aucun | pluie | 1.5 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 20 | 345° NNO | aucun | soleil-couvert | 0.7 | 1°C |
| Portes-lès-Valence - Parking des Surfeurs | 13 | 26 | 0° N | 17h-20h | couvert | 0.3 | 4°C |
| La Roche-de-Glun - Base Nautique | 12 | 25 | 354° N | aucun | pluie | 1.2 | 4°C |
| Cruas - Nuclear Spot | 11 | 24 | 8° N | aucun | soleil-couvert | 0.6 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 19 | 342° NNO | aucun | pluie | 4.9 | 4°C |
| Nord du Pont de Chavanay | 8 | 19 | 342° NNO | aucun | pluie | 4.9 | 4°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 334° NNO | aucun | pluie | 4.3 | 5°C |
| Saint-Cyr-sur-le-Rhône | 8 | 18 | 336° NNO | aucun | pluie | 4.9 | 4°C |
| Saint-Romain-des-Iles | 9 | 15 | 325° NO | aucun | pluie | 3.1 | 4°C |
| Nord du Pont d'Arciat | 9 | 15 | 325° NO | aucun | pluie | 3.1 | 4°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 336° NNO | aucun | pluie | 2.5 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 13 | 51° NE | aucun | soleil | 0.0 | 3°C |
| Plage d'Excenevex | 10 | 15 | 29° NNE | aucun | soleil | 0.0 | 4°C |
| Plage du Vengeron | 8 | 13 | 51° NE | aucun | soleil | 0.0 | 3°C |
| Plage d'Hermance | 8 | 13 | 51° NE | aucun | soleil | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 7 | 19 | 4° N | aucun | soleil-couvert | 0.0 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 13 | 13° NNE | aucun | soleil-couvert | 0.0 | 2°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 6 | 27 | 331° NNO | aucun | pluie | 1.2 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 6 | 29 | 330° NNO | aucun | couvert | 0.6 | -2°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 36 | 356° N | 08h-20h | soleil-couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 16 | 34 | 349° N | 08h-19h | soleil-couvert | 0.0 | 3°C |
| Cruas - Nuclear Spot | 16 | 36 | 3° N | 08h-20h | soleil-couvert | 0.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 26 | 332° NNO | 08h-13h | soleil-couvert | 0.0 | 2°C |
| Nord du Pont de Chavanay | 11 | 26 | 332° NNO | 08h-13h | soleil-couvert | 0.0 | 2°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 24 | 328° NNO | aucun | soleil-couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 11 | 26 | 328° NNO | 08h-13h | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 10 | 21 | 327° NNO | aucun | soleil | 0.0 | 2°C |
| Nord du Pont d'Arciat | 10 | 21 | 327° NNO | aucun | soleil | 0.0 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 24 | 332° NNO | aucun | soleil-couvert | 0.0 | 3°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 13 | 19 | 25° NNE | 17h-20h | soleil | 0.0 | 1°C |
| Plage d'Excenevex | 12 | 18 | 20° NNE | aucun | soleil-couvert | 0.0 | 1°C |
| Plage du Vengeron | 13 | 19 | 25° NNE | 17h-20h | soleil | 0.0 | 1°C |
| Plage d'Hermance | 13 | 19 | 25° NNE | 17h-20h | soleil | 0.0 | 1°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 12 | 19° NNE | aucun | soleil-couvert | 0.0 | -2°C |
| Lac du Bourget - Cap des Séselets | 4 | 11 | 39° NE | aucun | soleil-couvert | 0.6 | 0°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 3 | 13 | 357° N | aucun | soleil | 0.0 | -1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 18 | 340° NNO | aucun | soleil | 0.0 | -1°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 30 | 13° NNE | 15h-20h | pluie | 1.5 | 2°C |
| La Roche-de-Glun - Base Nautique | 13 | 26 | 10° N | 17h-20h | couvert | 0.9 | 2°C |
| Cruas - Nuclear Spot | 14 | 32 | 23° NNE | 15h-20h | pluie | 1.0 | 3°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 23 | 357° N | aucun | pluie | 7.8 | 1°C |
| Nord du Pont de Chavanay | 10 | 23 | 357° N | aucun | pluie | 7.8 | 1°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 346° NNO | aucun | pluie | 7.8 | 0°C |
| Saint-Cyr-sur-le-Rhône | 10 | 22 | 349° N | aucun | pluie | 8.4 | 1°C |
| Saint-Romain-des-Iles | 10 | 17 | 346° NNO | aucun | pluie | 7.2 | 0°C |
| Nord du Pont d'Arciat | 10 | 17 | 346° NNO | aucun | pluie | 7.2 | 0°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 18 | 346° NNO | aucun | pluie | 4.8 | 0°C |

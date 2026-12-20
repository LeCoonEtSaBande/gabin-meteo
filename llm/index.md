# Gabin-meteo — prévisions de vent des spots (Rhône-Alpes / Léman)

- Prévisions collectées le : 20/12/2026 21:36 (Europe/Paris)
- Fichiers générés le : 2026-12-20T21:40:25+01:00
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
| Plage de la pointe - Messery | 16 | 18 | 205° SSO | aucun | pluie | 1.3 | 8°C |
| Plage d'Excenevex | 11 | 13 | 214° SO | aucun | pluie | 1.6 | 8°C |
| Plage du Vengeron | 13 | 18 | 206° SSO | 14h-17h | couvert | 0.9 | 8°C |
| Plage d'Hermance | 14 | 20 | 209° SSO | aucun | pluie | 1.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 11 | 14 | 2° N | aucun | pluie | 2.9 | 8°C |
| Lac du Bourget - Cap des Séselets | 12 | 14 | 149° SSE | aucun | pluie | 2.7 | 10°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 12 | 23 | 194° SSO | 10h-15h | soleil-couvert | 0.0 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 0 | 141° SE | aucun | soleil-couvert | 0.4 | 9°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 15 | 191° S | aucun | couvert | 0.6 | 10°C |
| La Roche-de-Glun - Base Nautique | 8 | 17 | 162° SSE | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 6 | 12 | 191° S | aucun | pluie | 3.1 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 15 | 161° SSE | aucun | couvert | 0.1 | 10°C |
| Nord du Pont de Chavanay | 7 | 14 | 157° SSE | aucun | couvert | 0.3 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 11 | 22 | 167° SSE | aucun | pluie | 0.7 | 10°C |
| Saint-Cyr-sur-le-Rhône | 7 | 17 | 207° SSO | aucun | pluie | 0.7 | 10°C |
| Saint-Romain-des-Iles | 11 | 17 | 184° S | aucun | pluie | 3.7 | 9°C |
| Nord du Pont d'Arciat | 10 | 13 | 195° SSO | aucun | pluie | 3.3 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 12 | 19 | 192° SSO | aucun | pluie | 3.2 | 10°C |

### lun. 21/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 12 | 15 | 213° SSO | 10h-16h | couvert | 0.4 | 7°C |
| Plage d'Excenevex | 9 | 13 | 216° SO | aucun | pluie | 1.0 | 6°C |
| Plage du Vengeron | 10 | 14 | 216° SO | aucun | couvert | 0.4 | 7°C |
| Plage d'Hermance | 10 | 12 | 189° S | aucun | pluie | 1.1 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 6 | 185° S | aucun | pluie | 4.3 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 6 | 163° SSE | aucun | pluie | 4.2 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 10 | 18 | 356° N | aucun | pluie | 9.2 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 350° N | aucun | pluie | 3.1 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 11 | 19° NNE | aucun | soleil-couvert | 0.3 | 10°C |
| La Roche-de-Glun - Base Nautique | 2 | 5 | 319° NO | aucun | pluie | 1.9 | 10°C |
| Cruas - Nuclear Spot | 6 | 12 | 21° NNE | aucun | soleil | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 9 | 17 | 314° NO | aucun | couvert | 0.7 | 10°C |
| Nord du Pont de Chavanay | 9 | 18 | 308° NO | aucun | couvert | 0.7 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 6 | 14 | 279° O | aucun | couvert | 0.7 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 285° ONO | aucun | pluie | 1.5 | 10°C |
| Saint-Romain-des-Iles | 10 | 17 | 310° NO | aucun | couvert | 0.0 | 9°C |
| Nord du Pont d'Arciat | 11 | 18 | 302° ONO | aucun | couvert | 0.2 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 10 | 310° NO | aucun | pluie | 3.3 | 9°C |

### mar. 22/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 8 | 10 | 222° SO | aucun | pluie | 3.7 | 6°C |
| Plage d'Excenevex | 7 | 9 | 238° OSO | aucun | pluie | 3.4 | 6°C |
| Plage du Vengeron | 4 | 5 | 151° SSE | aucun | pluie | 3.6 | 6°C |
| Plage d'Hermance | 6 | 9 | 205° SSO | aucun | pluie | 3.8 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 3 | 5 | 306° NO | aucun | pluie | 5.8 | 6°C |
| Lac du Bourget - Cap des Séselets | 5 | 6 | 171° S | aucun | pluie | 5.7 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 11 | 18 | 5° N | 16h-20h | couvert | 0.7 | 0°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 10 | 16 | 2° N | aucun | pluie | 8.3 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 16 | 25 | 8° N | 15h-20h | couvert | 0.3 | 8°C |
| La Roche-de-Glun - Base Nautique | 13 | 21 | 1° N | aucun | pluie | 3.5 | 8°C |
| Cruas - Nuclear Spot | 14 | 28 | 15° NNE | 15h-20h | couvert | 0.1 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 19 | 341° NNO | 16h-20h | couvert | 0.2 | 8°C |
| Nord du Pont de Chavanay | 11 | 18 | 344° NNO | aucun | pluie | 1.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 9 | 18 | 325° NO | aucun | pluie | 1.6 | 8°C |
| Saint-Cyr-sur-le-Rhône | 8 | 14 | 342° NNO | aucun | pluie | 2.4 | 8°C |
| Saint-Romain-des-Iles | 11 | 18 | 325° NO | aucun | couvert | 0.0 | 8°C |
| Nord du Pont d'Arciat | 11 | 18 | 325° NO | 14h-18h | couvert | 0.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 15 | 334° NNO | aucun | pluie | 1.4 | 8°C |

### mer. 23/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 5 | 342° NNO | aucun | couvert | 0.0 | 7°C |
| Plage d'Excenevex | 2 | 4 | 185° S | aucun | couvert | 0.0 | 7°C |
| Plage du Vengeron | 4 | 5 | 21° NNE | aucun | couvert | 0.0 | 8°C |
| Plage d'Hermance | 3 | 4 | 140° SE | aucun | couvert | 0.0 | 7°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 8 | 287° ONO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Bourget - Cap des Séselets | 7 | 9 | 336° NNO | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 16 | 28 | 358° N | 08h-20h | couvert | 0.0 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 14 | 25 | 359° N | 08h-20h | couvert | 0.0 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 20 | 31 | 10° N | 08h-20h | couvert | 0.0 | 7°C |
| La Roche-de-Glun - Base Nautique | 17 | 27 | 7° N | 08h-20h | soleil-couvert | 0.0 | 7°C |
| Cruas - Nuclear Spot | 20 | 40 | 12° NNE | 08h-20h | soleil-couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 11 | 21 | 3° N | 10h-18h | soleil-couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 11 | 21 | 3° N | 10h-18h | soleil-couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 18 | 351° N | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 10 | 18 | 351° N | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 8 | 13 | 353° N | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 8 | 13 | 353° N | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 9 | 16 | 350° N | aucun | soleil-couvert | 0.0 | 6°C |

### jeu. 24/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 5 | 7 | 202° SSO | aucun | couvert | 0.0 | 8°C |
| Plage d'Excenevex | 3 | 4 | 220° SO | aucun | couvert | 0.0 | 6°C |
| Plage du Vengeron | 4 | 5 | 225° SO | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 5 | 7 | 187° S | aucun | couvert | 0.0 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 1 | 2 | 98° E | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 2 | 3 | 66° ENE | aucun | soleil-couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 41° NE | aucun | soleil-couvert | 0.0 | 4°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 7 | 13 | 354° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 17 | 25 | 1° N | 08h-20h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 17 | 16° NNE | aucun | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 18 | 37 | 5° N | 08h-20h | couvert | 0.0 | 8°C |
| Centrale de Saint-Alban-du-Rhône | 10 | 18 | 353° N | aucun | couvert | 0.0 | 8°C |
| Nord du Pont de Chavanay | 10 | 18 | 353° N | aucun | couvert | 0.0 | 8°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 3° N | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 7 | 13 | 3° N | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 7 | 180° S | aucun | couvert | 0.0 | 6°C |
| Nord du Pont d'Arciat | 4 | 7 | 180° S | aucun | couvert | 0.0 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 10 | 341° NNO | aucun | couvert | 0.0 | 7°C |

### ven. 25/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 9 | 231° SO | aucun | soleil-couvert | 0.3 | 10°C |
| Plage d'Excenevex | 3 | 5 | 207° SSO | aucun | soleil-couvert | 0.3 | 10°C |
| Plage du Vengeron | 4 | 5 | 225° SO | aucun | soleil-couvert | 0.3 | 10°C |
| Plage d'Hermance | 5 | 8 | 242° OSO | aucun | soleil-couvert | 0.3 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 4 | 225° SO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 47° NE | aucun | couvert | 0.0 | 7°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 9 | 16 | 34° NE | aucun | couvert | 0.0 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 9 | 15 | 336° NNO | aucun | couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 29 | 12° NNE | 11h-20h | couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 10 | 20 | 10° N | aucun | couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 16 | 35 | 13° NNE | 08h-20h | couvert | 0.0 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 27° NNE | aucun | couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 5 | 12 | 27° NNE | aucun | couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 4 | 7 | 327° NNO | aucun | couvert | 0.0 | 10°C |
| Saint-Cyr-sur-le-Rhône | 4 | 11 | 348° NNO | aucun | couvert | 0.0 | 10°C |
| Saint-Romain-des-Iles | 5 | 10 | 290° ONO | aucun | couvert | 0.6 | 10°C |
| Nord du Pont d'Arciat | 5 | 10 | 290° ONO | aucun | couvert | 0.6 | 10°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 7 | 346° NNO | aucun | couvert | 0.0 | 9°C |

### sam. 26/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 7 | 10 | 32° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Excenevex | 7 | 10 | 32° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage du Vengeron | 7 | 10 | 32° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Plage d'Hermance | 7 | 10 | 32° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 5 | 307° NO | aucun | soleil-couvert | 0.0 | 8°C |
| Lac du Bourget - Cap des Séselets | 3 | 8 | 30° NNE | aucun | couvert | 0.0 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 11 | 336° NNO | aucun | soleil-couvert | 0.0 | 7°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 12 | 360° N | aucun | soleil-couvert | 0.0 | 8°C |
| Portes-lès-Valence - Parking des Surfeurs | 11 | 24 | 9° N | aucun | soleil-couvert | 0.0 | 11°C |
| La Roche-de-Glun - Base Nautique | 8 | 18 | 351° N | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 12 | 28 | 15° NNE | 08h-11h | soleil-couvert | 0.0 | 12°C |
| Centrale de Saint-Alban-du-Rhône | 5 | 12 | 332° NNO | aucun | couvert | 0.1 | 9°C |
| Nord du Pont de Chavanay | 5 | 12 | 332° NNO | aucun | couvert | 0.1 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 10 | 342° NNO | aucun | couvert | 0.7 | 9°C |
| Saint-Cyr-sur-le-Rhône | 4 | 12 | 332° NNO | aucun | couvert | 0.7 | 9°C |
| Saint-Romain-des-Iles | 4 | 10 | 305° NO | aucun | pluie | 1.2 | 9°C |
| Nord du Pont d'Arciat | 4 | 10 | 305° NO | aucun | pluie | 1.2 | 9°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 9 | 9° N | aucun | couvert | 0.7 | 9°C |

### dim. 27/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 9 | 13 | 13° NNE | aucun | couvert | 0.0 | 9°C |
| Plage d'Excenevex | 9 | 13 | 13° NNE | aucun | couvert | 0.0 | 9°C |
| Plage du Vengeron | 9 | 13 | 13° NNE | aucun | couvert | 0.0 | 9°C |
| Plage d'Hermance | 9 | 13 | 13° NNE | aucun | couvert | 0.0 | 9°C |
| Lac d'Annecy - Plage de Sévrier | 5 | 9 | 323° NO | aucun | couvert | 0.4 | 6°C |
| Lac du Bourget - Cap des Séselets | 4 | 8 | 315° NO | aucun | couvert | 0.0 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 8 | 19 | 330° NNO | aucun | couvert | 0.1 | 3°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 19 | 353° N | aucun | couvert | 0.0 | 4°C |
| Portes-lès-Valence - Parking des Surfeurs | 12 | 26 | 11° N | 08h-15h | couvert | 0.0 | 8°C |
| La Roche-de-Glun - Base Nautique | 11 | 24 | 7° N | 08h-14h | couvert | 0.0 | 8°C |
| Cruas - Nuclear Spot | 14 | 32 | 15° NNE | 08h-18h | couvert | 0.0 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 9° N | aucun | couvert | 0.0 | 7°C |
| Nord du Pont de Chavanay | 6 | 15 | 9° N | aucun | couvert | 0.0 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 2 | 9 | 5° N | aucun | couvert | 0.0 | 7°C |
| Saint-Cyr-sur-le-Rhône | 5 | 14 | 347° NNO | aucun | couvert | 0.0 | 7°C |
| Saint-Romain-des-Iles | 4 | 18 | 319° NO | aucun | couvert | 0.0 | 7°C |
| Nord du Pont d'Arciat | 4 | 18 | 319° NO | aucun | couvert | 0.0 | 7°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 2 | 16 | 12° NNE | aucun | couvert | 0.0 | 7°C |

### lun. 28/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 16 | 208° SSO | 10h-16h | couvert | 0.3 | 8°C |
| Plage d'Excenevex | 14 | 19 | 215° SO | 08h-20h | couvert | 0.1 | 8°C |
| Plage du Vengeron | 11 | 16 | 208° SSO | 10h-16h | couvert | 0.3 | 8°C |
| Plage d'Hermance | 11 | 16 | 208° SSO | 10h-16h | couvert | 0.3 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 190° S | aucun | couvert | 0.2 | 6°C |
| Lac du Bourget - Cap des Séselets | 3 | 9 | 235° SO | aucun | couvert | 0.3 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 7 | 23 | 353° N | aucun | soleil-couvert | 0.2 | 5°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 8 | 25 | 353° N | aucun | soleil-couvert | 0.1 | 5°C |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 17° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| La Roche-de-Glun - Base Nautique | 7 | 15 | 27° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Cruas - Nuclear Spot | 13 | 28 | 2° N | 08h-17h | soleil-couvert | 0.0 | 10°C |
| Centrale de Saint-Alban-du-Rhône | 3 | 8 | 14° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Nord du Pont de Chavanay | 3 | 8 | 14° NNE | aucun | soleil-couvert | 0.0 | 10°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 3 | 6 | 168° SSE | aucun | couvert | 0.0 | 9°C |
| Saint-Cyr-sur-le-Rhône | 3 | 9 | 337° NNO | aucun | couvert | 0.0 | 9°C |
| Saint-Romain-des-Iles | 4 | 7 | 182° S | aucun | pluie | 2.6 | 8°C |
| Nord du Pont d'Arciat | 4 | 7 | 182° S | aucun | pluie | 2.6 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 4 | 8 | 135° SE | aucun | pluie | 1.3 | 8°C |

### mar. 29/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 18 | 207° SSO | 11h-20h | pluie | 3.6 | 8°C |
| Plage d'Excenevex | 18 | 22 | 216° SO | 08h-20h | pluie | 3.2 | 8°C |
| Plage du Vengeron | 14 | 18 | 207° SSO | 11h-20h | pluie | 3.6 | 8°C |
| Plage d'Hermance | 14 | 18 | 207° SSO | 11h-20h | pluie | 3.6 | 8°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 14 | 131° SE | aucun | pluie | 10.0 | 5°C |
| Lac du Bourget - Cap des Séselets | 4 | 17 | 175° S | aucun | pluie | 9.5 | 8°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 14 | 109° ESE | aucun | pluie | 10.8 | 6°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 9 | 114° ESE | aucun | pluie | 6.6 | 6°C |
| Portes-lès-Valence - Parking des Surfeurs | 5 | 12 | 185° S | aucun | pluie | 1.3 | 11°C |
| La Roche-de-Glun - Base Nautique | 6 | 11 | 197° SSO | aucun | pluie | 1.3 | 11°C |
| Cruas - Nuclear Spot | 4 | 11 | 169° S | aucun | couvert | 0.7 | 11°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 11 | 30° NNE | aucun | pluie | 3.0 | 9°C |
| Nord du Pont de Chavanay | 4 | 11 | 30° NNE | aucun | pluie | 3.0 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 13 | 170° S | aucun | pluie | 7.8 | 9°C |
| Saint-Cyr-sur-le-Rhône | 3 | 7 | 182° S | aucun | pluie | 4.8 | 9°C |
| Saint-Romain-des-Iles | 6 | 11 | 204° SSO | aucun | pluie | 3.0 | 8°C |
| Nord du Pont d'Arciat | 6 | 11 | 204° SSO | aucun | pluie | 3.0 | 8°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 5 | 9 | 186° S | aucun | pluie | 4.3 | 8°C |

### mer. 30/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 16 | 28 | 196° SSO | 08h-13h | pluie | 2.4 | 6°C |
| Plage d'Excenevex | 20 | 32 | 217° SO | 08h-19h | pluie | 2.4 | 6°C |
| Plage du Vengeron | 16 | 28 | 196° SSO | 08h-13h | pluie | 2.4 | 6°C |
| Plage d'Hermance | 16 | 28 | 196° SSO | 08h-13h | pluie | 2.4 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 10 | 125° SE | aucun | pluie | 7.2 | 1°C |
| Lac du Bourget - Cap des Séselets | 6 | 18 | 194° SSO | aucun | pluie | 10.8 | 5°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 22 | 360° N | aucun | pluie | 2.4 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 4 | 25 | 351° N | aucun | pluie | 1.8 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 4 | 6 | 142° SE | aucun | pluie | 3.6 | 7°C |
| La Roche-de-Glun - Base Nautique | 3 | 7 | 168° SSE | aucun | pluie | 1.2 | 7°C |
| Cruas - Nuclear Spot | 3 | 14 | 333° NNO | aucun | pluie | 1.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 4 | 15 | 359° N | aucun | pluie | 1.2 | 7°C |
| Nord du Pont de Chavanay | 4 | 15 | 359° N | aucun | pluie | 1.2 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 15 | 321° NO | aucun | pluie | 1.8 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 333° NNO | aucun | pluie | 1.2 | 6°C |
| Saint-Romain-des-Iles | 12 | 21 | 297° ONO | 08h-14h | pluie | 1.3 | 6°C |
| Nord du Pont d'Arciat | 12 | 21 | 297° ONO | 08h-14h | pluie | 1.3 | 6°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 19 | 304° NO | aucun | pluie | 1.2 | 6°C |

### jeu. 31/12/2026

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 24 | 32 | 208° SSO | 08h-20h | pluie | 18.2 | 6°C |
| Plage d'Excenevex | 32 | 41 | 210° SSO | 08h-20h | pluie | 16.4 | 7°C |
| Plage du Vengeron | 24 | 32 | 208° SSO | 08h-20h | pluie | 18.2 | 6°C |
| Plage d'Hermance | 24 | 32 | 208° SSO | 08h-20h | pluie | 18.2 | 6°C |
| Lac d'Annecy - Plage de Sévrier | 13 | 33 | 195° SSO | 10h-16h | pluie | 8.0 | 3°C |
| Lac du Bourget - Cap des Séselets | 13 | 42 | 205° SSO | 11h-16h | pluie | 4.2 | 6°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 5 | 27 | 353° N | aucun | pluie | 16.7 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 5 | 29 | 343° NNO | aucun | pluie | 15.9 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 14 | 35 | 184° S | 08h-15h | pluie | 4.6 | 9°C |
| La Roche-de-Glun - Base Nautique | 15 | 35 | 189° S | 08h-15h | pluie | 3.6 | 8°C |
| Cruas - Nuclear Spot | 12 | 31 | 191° S | 08h-14h | pluie | 2.5 | 9°C |
| Centrale de Saint-Alban-du-Rhône | 12 | 30 | 186° S | aucun | pluie | 4.2 | 9°C |
| Nord du Pont de Chavanay | 12 | 30 | 186° S | aucun | pluie | 4.2 | 9°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 16 | 36 | 181° S | 08h-17h | pluie | 4.4 | 9°C |
| Saint-Cyr-sur-le-Rhône | 13 | 32 | 186° S | 08h-11h | pluie | 3.2 | 9°C |
| Saint-Romain-des-Iles | 25 | 44 | 277° O | 08h-20h | pluie | 4.3 | 5°C |
| Nord du Pont d'Arciat | 25 | 44 | 277° O | 08h-20h | pluie | 4.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 17 | 40 | 262° O | 08h-17h | pluie | 6.2 | 8°C |

### ven. 01/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 15 | 20 | 199° SSO | 08h-16h | pluie | 4.2 | 5°C |
| Plage d'Excenevex | 18 | 25 | 208° SSO | 08h-17h | pluie | 1.8 | 5°C |
| Plage du Vengeron | 15 | 20 | 199° SSO | 08h-16h | pluie | 4.2 | 5°C |
| Plage d'Hermance | 15 | 20 | 199° SSO | 08h-16h | pluie | 4.2 | 5°C |
| Lac d'Annecy - Plage de Sévrier | 6 | 11 | 143° SE | aucun | pluie | 1.8 | 0°C |
| Lac du Bourget - Cap des Séselets | 4 | 12 | 188° S | aucun | pluie | 5.4 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 1 | 18 | 318° NO | aucun | couvert | 0.6 | 2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 6 | 160° SSE | aucun | couvert | 0.6 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 12 | 162° SSE | aucun | couvert | 0.0 | 6°C |
| La Roche-de-Glun - Base Nautique | 8 | 15 | 173° S | aucun | couvert | 0.0 | 6°C |
| Cruas - Nuclear Spot | 3 | 7 | 263° O | aucun | couvert | 0.0 | 6°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 14 | 156° SSE | aucun | couvert | 0.0 | 6°C |
| Nord du Pont de Chavanay | 6 | 14 | 156° SSE | aucun | couvert | 0.0 | 6°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 7 | 16 | 172° S | aucun | couvert | 0.0 | 6°C |
| Saint-Cyr-sur-le-Rhône | 6 | 13 | 164° SSE | aucun | couvert | 0.0 | 6°C |
| Saint-Romain-des-Iles | 6 | 11 | 194° SSO | aucun | pluie | 1.3 | 5°C |
| Nord du Pont d'Arciat | 6 | 11 | 194° SSO | aucun | pluie | 1.3 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 6 | 15 | 186° S | aucun | pluie | 1.0 | 6°C |

### sam. 02/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 11 | 17 | 203° SSO | 09h-16h | pluie | 6.1 | 4°C |
| Plage d'Excenevex | 15 | 21 | 220° SO | 09h-20h | pluie | 5.7 | 4°C |
| Plage du Vengeron | 11 | 17 | 203° SSO | 09h-16h | pluie | 6.1 | 4°C |
| Plage d'Hermance | 11 | 17 | 203° SSO | 09h-16h | pluie | 6.1 | 4°C |
| Lac d'Annecy - Plage de Sévrier | 4 | 11 | 145° SE | aucun | pluie | 8.7 | 1°C |
| Lac du Bourget - Cap des Séselets | 3 | 11 | 230° SO | aucun | pluie | 8.1 | 3°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 10 | 159° SSE | aucun | pluie | 3.2 | 1°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 2 | 9 | 164° SSE | aucun | pluie | 3.1 | 2°C |
| Portes-lès-Valence - Parking des Surfeurs | 6 | 13 | 174° S | aucun | pluie | 1.3 | 7°C |
| La Roche-de-Glun - Base Nautique | 7 | 16 | 188° S | aucun | pluie | 1.9 | 7°C |
| Cruas - Nuclear Spot | 5 | 10 | 348° NNO | aucun | pluie | 1.2 | 7°C |
| Centrale de Saint-Alban-du-Rhône | 6 | 16 | 176° S | aucun | pluie | 1.4 | 7°C |
| Nord du Pont de Chavanay | 6 | 16 | 176° S | aucun | pluie | 1.4 | 7°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 8 | 18 | 182° S | aucun | pluie | 1.8 | 7°C |
| Saint-Cyr-sur-le-Rhône | 6 | 16 | 177° S | aucun | pluie | 2.0 | 6°C |
| Saint-Romain-des-Iles | 5 | 11 | 273° O | aucun | pluie | 2.4 | 5°C |
| Nord du Pont d'Arciat | 5 | 11 | 273° O | aucun | pluie | 2.4 | 5°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 8 | 17 | 190° S | aucun | pluie | 3.0 | 6°C |

### dim. 03/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 4 | 8 | 235° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Excenevex | 3 | 6 | 84° E | aucun | couvert | 0.0 | 3°C |
| Plage du Vengeron | 4 | 8 | 235° SO | aucun | couvert | 0.0 | 3°C |
| Plage d'Hermance | 4 | 8 | 235° SO | aucun | couvert | 0.0 | 3°C |
| Lac d'Annecy - Plage de Sévrier | 2 | 7 | 92° E | aucun | couvert | 0.0 | -1°C |
| Lac du Bourget - Cap des Séselets | 2 | 9 | 8° N | aucun | couvert | 0.0 | 1°C |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 4 | 12 | 169° S | aucun | couvert | 0.0 | -2°C |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 3 | 11 | 169° S | aucun | couvert | 0.0 | -3°C |
| Portes-lès-Valence - Parking des Surfeurs | 7 | 15 | 7° N | aucun | couvert | 0.0 | 4°C |
| La Roche-de-Glun - Base Nautique | 7 | 14 | 192° SSO | aucun | couvert | 0.0 | 4°C |
| Cruas - Nuclear Spot | 8 | 18 | 20° NNE | aucun | soleil-couvert | 0.0 | 4°C |
| Centrale de Saint-Alban-du-Rhône | 8 | 16 | 180° S | aucun | soleil-couvert | 0.0 | 3°C |
| Nord du Pont de Chavanay | 8 | 16 | 180° S | aucun | soleil-couvert | 0.0 | 3°C |
| Loire-sur-Rhône / Chasse-sur-Rhône | 10 | 19 | 174° S | aucun | couvert | 0.0 | 3°C |
| Saint-Cyr-sur-le-Rhône | 9 | 18 | 177° S | aucun | soleil-couvert | 0.0 | 2°C |
| Saint-Romain-des-Iles | 8 | 14 | 179° S | aucun | couvert | 0.1 | 2°C |
| Nord du Pont d'Arciat | 8 | 14 | 179° S | aucun | couvert | 0.1 | 2°C |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 15 | 154° SSE | aucun | couvert | 0.0 | 2°C |

### lun. 04/01/2027

| Spot | Moy. max | Raf. | Dir. | Créneau | Icône | Pluie sur le créneau, sinon 8h-20h (mm) | T° 15h |
|---|---|---|---|---|---|---|---|
| Plage de la pointe - Messery | 14 | 20 | 219° SO | 08h-13h | pluie | 1.8 |  |
| Plage d'Excenevex | 17 | 26 | 221° SO | 08h-13h | pluie | 1.2 |  |
| Plage du Vengeron | 14 | 20 | 219° SO | 08h-13h | pluie | 1.8 |  |
| Plage d'Hermance | 14 | 20 | 219° SO | 08h-13h | pluie | 1.8 |  |
| Lac d'Annecy - Plage de Sévrier | 6 | 19 | 163° SSE | aucun | pluie | 8.4 |  |
| Lac du Bourget - Cap des Séselets | 1 | 10 | 234° SO | aucun | pluie | 3.6 |  |
| Grand Lac de Laffrey - Parking du pré de la rencontre | 2 | 26 | 142° SE | aucun | pluie | 1.8 |  |
| Lac du Monteynard - Treffort - Parking du camping de la Plage | 1 | 22 | 101° E | aucun | pluie | 4.2 |  |
| Portes-lès-Valence - Parking des Surfeurs | 10 | 21 | 167° SSE | aucun | couvert | 0.0 |  |
| La Roche-de-Glun - Base Nautique | 10 | 29 | 198° SSO | aucun | couvert | 0.0 |  |
| Cruas - Nuclear Spot | 8 | 17 | 177° S | aucun | couvert | 0.0 |  |
| Centrale de Saint-Alban-du-Rhône | 6 | 15 | 242° OSO | aucun | soleil-couvert | 0.0 |  |
| Nord du Pont de Chavanay | 6 | 15 | 242° OSO | aucun | soleil-couvert | 0.0 |  |
| Loire-sur-Rhône / Chasse-sur-Rhône | 12 | 25 | 245° OSO | aucun | soleil-couvert | 0.0 |  |
| Saint-Cyr-sur-le-Rhône | 8 | 34 | 188° S | aucun | soleil-couvert | 0.0 |  |
| Saint-Romain-des-Iles | 12 | 22 | 228° SO | 10h-13h | soleil-couvert | 0.0 |  |
| Nord du Pont d'Arciat | 12 | 22 | 228° SO | 10h-13h | soleil-couvert | 0.0 |  |
| Réservoir du Grand Large - Windfoil Windsurf Meyzieu | 7 | 20 | 214° SO | aucun | soleil-couvert | 0.6 |  |

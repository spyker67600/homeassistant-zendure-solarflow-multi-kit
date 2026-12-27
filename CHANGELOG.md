# Journal des versions

## 2.1.0 — calibrage unique, chiens de garde, corrections (27/12/2026)

Mise à jour : voir [docs/INSTALLATION.md](docs/INSTALLATION.md#mettre-à-jour-depuis-la-20).

**Nouveautés**
- Calibrage enchaîné après l'étalonnage automatique Zendure (option, désactivée par défaut) : un seul cycle au lieu de deux.
- Recharge réseau jusqu'au Min SOC à la fin d'un calibrage (réglable, 0 = désactivée).
- Recharge manuelle : un bouton par kit, avec cible réglable.
- Chien de garde du pilotage : relance s'il est arrêté, rappel et réveil d'un kit qui n'obéit plus.
- Détection d'un compteur réseau **figé**, en plus du compteur indisponible.
- *Remise en ordre* : un kit resté verrouillé après un redémarrage est rendu à la régulation.
- Alerte « Ne pas redémarrer » pendant un étalonnage, un calibrage ou une recharge.
- Décompte aligné sur la date Zendure si elle est disponible, en jours de calendrier.
- SCADA : recharge manuelle, date du prochain étalonnage, état du compteur, bouton d'enchaînement.

**Corrections**
- Redémarrage de HA pendant la **charge** d'un calibrage ou pendant le filet de sécurité : le kit restait en charge et exclu de la régulation, sans fin.
- Avec **2 kits**, la marge anti-nuage ne s'activait jamais (le Kit 3 absent bloquait le « tous en bypass »).
- Avec **2 kits**, le SCADA affichait un Kit 3 vide et une fausse alerte de froid.
- *Bypass ON* réglé à 100 % : le bypass ne se déclenchait jamais. Maximum ramené à 99.
- *Calibrage fin* sous 11 % : jamais atteint, le boîtier s'arrête à 10. Minimum relevé à 11.
- Mise en sécurité à 50 W : elle s'appliquait aussi à un kit en calibrage, et laissait tourner une recharge réseau.
- Erreurs de modèle dans le journal à chaque démarrage (contrôle des jauges).
- SCADA : les éléments facultatifs non renseignés sont vraiment masqués, et la couleur de l'animation de batterie est rétablie.

**Retiré**
- Automatisation *Fin de calibrage (filet après redémarrage)*, remplacée par *Remise en ordre*.

## 2.0.0 — réécriture complète

Basée sur la régulation qui tourne en production chez l'auteur (V8.6), rendue installable par n'importe qui.

**Installation**
- Un seul package YAML + un fichier Jinja, plus de helpers à créer à la main.
- Noms d'entités réels de l'intégration MQTT locale Zendure : il suffit de renommer les appareils en `Zendure Kit1/2/3`.
- Seulement 3 lignes à adapter (compteur, gros consommateurs, téléphone).
- Valeurs conseillées appliquées automatiquement au premier démarrage.
- Tableau de bord **SCADA** animé (carte HACS html-template-card), rendu générique : éléments facultatifs (météo, Linky, gros consommateurs) configurables en tête de carte.
- Vue de secours en cartes natives (rien à installer).
- Prix du kWh réglable (coûts affichés dans le SCADA).
- Licence GPL-3.0.

**Régulation**
- Calcul des consignes dans une macro commune aux 3 kits (au lieu de 3 copies).
- 13 réglages modifiables depuis le tableau de bord, avec bornes de sécurité (le bypass OFF ne peut plus dépasser le ON).
- Marge « jour gris » cohérente entre les kits.

**Calibrage LFP**
- Fin de charge détectée sur la **tension des cellules** (vrai plein), plus sur la jauge.
- Abandon propre et notification si le vrai plein n'est pas atteint en 10 h.
- Min SOC mémorisé : restauré même après un redémarrage pendant le calibrage.
- Heure de départ calculée selon la capacité réelle du kit.
- Armement automatique en option.

**Nouveautés**
- Contrôle de plausibilité des jauges BMS, avec exclusion du kit suspect de la décharge et retour automatique.
- Alerte « kit muet » (MQTT).
- Notification centralisée : une erreur dans le service téléphone ne bloque jamais la régulation.

**Retiré de la base** (trop spécifique à une installation) : ventilation des hubs, réveil HTTP au démarrage, briefing météo, HUD financier, bascule cloud/zenSDK et export (ces deux derniers remplacés dans le SCADA par Mode hiver et Calibrage auto).

## 1.x — version initiale

Remplacée par la 2.0. Elle reste consultable dans l'historique des commits.

# Zendure Multi-Kit — régulation zéro export pour Home Assistant

<a href="https://buymeacoffee.com/spyker67600" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="50"></a>

Pilote **2 ou 3 kits Zendure SolarFlow** comme une seule installation, **en local (MQTT), sans passer par le cloud**.
Le but : consommer ton solaire et tes batteries chez toi, sans rien offrir au réseau, et sans user les relais.

> 🇬🇧 **English summary** at the bottom of this page.

---

## Ce que ça fait

| Fonction | En clair |
|---|---|
| **Zéro export** | Lit ton compteur au point de livraison et ajuste la sortie des kits pour que la maison consomme exactement ce qui est produit. |
| **Solaire direct d'abord** | Le solaire part vers la maison avant de passer par la batterie (moins de pertes). |
| **Partage intelligent des batteries** | Le manque est réparti entre les kits selon leur réserve au-dessus du Min SOC (pondération au carré) : la batterie la plus pleine travaille le plus, aucune ne fait du micro-cyclage. |
| **Kit maître** | Le kit qui produit le plus couvre la maison en premier ; changement seulement avec 100 W d'écart (pas de va-et-vient). |
| **Bypass batterie pleine** | Batterie pleine : le kit passe son solaire en direct. Hystérésis réglable (99 / 95 % par défaut) contre les claquements de relais. |
| **Renfort réseau** | Quand un kit est en bypass et qu'il reste du surplus, les autres kits s'en servent pour se charger. |
| **Mode hiver** | Les gros consommateurs (four, lave-linge, radiateurs…) ne vident pas la batterie : ils restent sur le réseau. |
| **Jour gris** | Par faible soleil, une marge de SOC plus grande évite de vider la batterie pour quelques watts. |
| **Min SOC différé** | Le Min SOC n'est envoyé au boîtier qu'une fois atteint, pour ne jamais déclencher une recharge réseau payante. |
| **Calibrage LFP** | Charge jusqu'au **vrai** plein (tension des cellules, pas la jauge), décharge lente, puis recharge au Min SOC, pour recaler la jauge du BMS. À la main ou tous les N jours, terminé avant le lever du soleil. |
| **Un seul cycle avec Zendure** 🆕 | Le boîtier s'étalonne tout seul environ une fois par mois. En option, ton calibrage s'enchaîne juste après au lieu de refaire une charge complète. |
| **Recharge manuelle** 🆕 | Un bouton par kit pour recharger sur le réseau jusqu'au niveau choisi. |
| **Contrôle des jauges** | Détecte une jauge BMS qui ment (saut sans charge, jauge contredite par la tension). Le kit est **exclu de la décharge** jusqu'au prochain vrai plein. |
| **Chiens de garde** 🆕 | Compteur perdu **ou figé** : kits bridés à 50 W. Pilotage arrêté : relancé tout seul. Kit qui n'obéit plus : rappelé puis réveillé. Kit resté bloqué après un redémarrage : remis en ordre. |
| **Autres sécurités** | Filet sous 6 % (recharge réseau jusqu'à 10 %), exclusion et alerte d'un kit muet, alerte « ne pas redémarrer » pendant un calibrage. |
| **Tout se règle sans code** | Les seuils sont dans le tableau de bord, avec des bornes qui évitent les réglages bloquants. |

---

## Prérequis

- **Home Assistant 2025.10 ou plus récent.**
- **2 ou 3 kits Zendure SolarFlow** remontés **en MQTT local** dans Home Assistant (entités `electricLevel`, `outputLimit`, `inputLimit`, `acMode`, `minSoc`, `socStatus`, et les tensions de cellules `maxVol` / `minVol` / `batCur`).
- **Un compteur de puissance au point de livraison** (Shelly EM / Pro EM, Linky + ZLinky, etc.). Positif quand tu consommes sur le réseau.
- **Internet pour l'installation seulement** : téléchargement des fichiers et activation du MQTT local dans l'appli Zendure. Ensuite, la régulation communique uniquement sur ton réseau local. Les notifications sur téléphone, la météo et la prévision solaire ont besoin d'internet.

> **Ce qui est testé.** La régulation tourne au quotidien chez l'auteur, sur 3 kits SolarFlow 800+ avec batteries AB2000. Le package générique de ce dépôt a été vérifié dans un Home Assistant de test avec des kits simulés, à 3 et à 2 kits. À **2 kits**, il n'a pas encore tourné sur du vrai matériel : retours bienvenus.

---

## Installation (résumé)

> Tu viens de la 2.0 ? Voir **[Mettre à jour](docs/INSTALLATION.md#mettre-à-jour-depuis-la-20)**.

1. **Renommer** chaque appareil Zendure en `Zendure Kit1`, `Zendure Kit2`, `Zendure Kit3` et accepter le renommage des entités.
   Renommer aussi les 3 capteurs de cellules de chaque kit en `…_pack_maxvol`, `…_pack_minvol`, `…_pack_batcur`.
2. Copier `packages/zendure_multikit.yaml` dans `config/packages/` et `custom_templates/zendure_multikit.jinja` dans `config/custom_templates/`.
3. Adapter les **3 lignes marquées ⚠️ À ADAPTER** dans le package : ton compteur, tes gros consommateurs, ton téléphone (facultatif).
4. Redémarrer Home Assistant, ajouter la vue du tableau de bord, régler tes **Min SOC**, puis activer **Zendure Pilotage actif**.

## Le tableau de bord SCADA

Un synoptique animé qui montre tout d'un coup d'œil : production PV1/PV2 de chaque kit, flux vers la batterie et la maison, consignes, Min SOC, état des jauges BMS, calibrage et prochaine date, recharge manuelle, compteurs de relais, réglages modifiables d'un clic, échanges avec le réseau. Avec 2 kits, le Kit 3 disparaît de lui-même.

![SCADA Zendure Multi-Kit](docs/images/scada.jpg)

*Capture faite avec des valeurs de démonstration.*

- Nécessite la carte **[html-template-card](https://github.com/PiotrMachowski/Home-Assistant-Lovelace-HTML-Jinja2-Template-card)** (installable depuis HACS).
- Coller `dashboards/zendure_scada_vue.yaml` dans l'éditeur de configuration brute d'un tableau de bord.
- Météo, Linky, prévision solaire et gros consommateurs sont **facultatifs** : à renseigner dans le bloc « CONFIGURATION DU SCADA » en tête de la carte. Laissés vides, ils sont simplement masqués.
- Pas de HACS ? `dashboards/zendure_multikit_vue.yaml` donne une vue simple en cartes natives.

👉 Pas à pas détaillé, avec les noms d'entités attendus : **[docs/INSTALLATION.md](docs/INSTALLATION.md)**
👉 Comment ça marche et à quoi sert chaque réglage : **[docs/FONCTIONNEMENT.md](docs/FONCTIONNEMENT.md)**
👉 Un souci : **[docs/DEPANNAGE.md](docs/DEPANNAGE.md)** · Nouveautés : **[CHANGELOG.md](CHANGELOG.md)**

---

## Contenu du dépôt

```
packages/zendure_multikit.yaml          tout le système : helpers, capteurs, automatisations
custom_templates/zendure_multikit.jinja calcul des consignes (commun aux 3 kits)
dashboards/zendure_scada_vue.yaml       SCADA : synoptique animé complet (carte HACS html-template-card)
dashboards/zendure_multikit_vue.yaml    vue simple de secours (cartes natives HA, rien à installer)
docs/                                   installation, fonctionnement, dépannage
```

---

## Sécurité

La régulation ne contourne **aucune** protection du boîtier Zendure : le Min SOC est aussi écrit dans le hub, qui le respecte même si Home Assistant s'arrête, et le BMS garde ses propres limites.
Si Home Assistant s'arrête, chaque kit **garde son dernier ordre** : il continue à sortir la même puissance (jusqu'au Min SOC du boîtier), ou à se recharger sur le réseau si une recharge était en cours. Au redémarrage, la régulation reprend la main et un kit resté bloqué est remis en ordre après quelques minutes.

**Utilisation à tes risques.** Vérifie que l'injection est autorisée dans ton pays et chez ton gestionnaire de réseau.

---

## Licence

**GPL-3.0** : tu peux utiliser, modifier et partager librement ce projet. Toute version modifiée que tu redistribues doit rester open source, sous la même licence, en citant l'auteur d'origine. Texte complet : [LICENSE](LICENSE).

---

## 🇬🇧 English summary

Home Assistant package that runs **2–3 Zendure SolarFlow kits** as one system, **locally over MQTT, without going through the cloud**, aiming at **zero grid export**.
Solar goes to the house first; the remaining need is shared between batteries weighted by their usable charge (squared), with a "master" kit, full-battery bypass with hysteresis, winter mode that keeps heavy appliances on the grid, deferred min-SOC, **LFP calibration** that detects a real full charge from **cell voltage** and can be chained right after Zendure's own monthly calibration, a **BMS gauge plausibility check** that excludes a lying gauge from discharging, one-tap manual grid charging, and several watchdogs (low-SOC rescue, lost **or frozen** grid meter, stalled control loop, unresponsive or silent kit, clean-up after a restart).
All thresholds are adjustable from the dashboard. Requires Home Assistant 2025.10+, local MQTT entities for the kits, and a grid power meter. Internet is only needed for installation (downloads, enabling local MQTT in the Zendure app) and for extras such as phone notifications and weather.
Optional animated SCADA dashboard (needs the HACS card *html-template-card*). License: GPL-3.0.
Install: rename the Zendure devices to `Zendure Kit1/2/3`, drop the package and the Jinja file in place, edit the three `⚠️ À ADAPTER` lines, restart. Docs are in French; questions in English are welcome in the issues.

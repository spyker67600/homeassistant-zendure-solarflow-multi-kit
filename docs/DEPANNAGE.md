# Dépannage

**Les consignes restent à 0**
- *Zendure Pilotage actif* est-il activé ?
- *Zendure Compteur réseau* affiche-t-il une valeur ? Sinon, revoir la ligne ⚠️ du compteur.
- Les batteries sont-elles au-dessus de Min SOC + Marge SOC ? En dessous, c'est normal : seul le solaire direct est utilisé.
- Une *Jauge suspecte* est-elle activée ? Le kit ne fait alors que du solaire direct.

**`TemplateNotFound: zendure_multikit.jinja`**
Le fichier doit être dans `config/custom_templates/` (même niveau que `configuration.yaml`), pas dans un sous-dossier. Puis *Outils de développement > YAML > Recharger les modèles personnalisés*.

**Entités `unknown` / avertissements « unknown entity sensor.zendure_kitN_… » au démarrage**
Les appareils ou les capteurs de cellules n'ont pas été renommés (étapes 2 et 3 de l'installation). Avec seulement 2 kits, les avertissements sur le Kit3 sont normaux.

**Un kit monte à 100 % tout seul**
Regarde son `socStatus` : `calibrating` = étalonnage automatique du boîtier Zendure, environ une fois par mois. C'est normal, il s'arrête seul. Il peut rester plus d'une heure à 99 % pendant la fin de charge.

**« Compteur réseau figé » alors que le compteur marche**
Il a gardé exactement la même valeur trop longtemps, ce qui arrive avec un Linky. Augmenter *Compteur figé après*, ou le mettre à 0.

**Le Pilotage global se rallume quand je le désactive**
C'est le chien de garde. Utiliser l'interrupteur *Pilotage actif*.

**Un calibrage s'est arrêté après un redémarrage**
C'est voulu : le kit est rendu à la régulation dans les minutes qui suivent. Relancer le calibrage.

**J'exporte un peu en continu**
Monter le *Coussin* de 5 en 5 W.

**Les relais claquent souvent** (compteurs de commutations élevés)
Écarter *Bypass ON* et *Bypass OFF*, monter *Écart mini avant ordre*.

**Le compteur réseau est à l'envers** (négatif quand je consomme)
Dans le capteur *Zendure Compteur réseau*, remplacer `{{ states(compteur) | float(0) }}` par `{{ - states(compteur) | float(0) }}`.

**Les notifications n'arrivent pas sur le téléphone**
Vérifier le nom du service dans le script *Zendure - Notifier* (*Outils de développement > Actions*, chercher `notify.`). Les notifications restent visibles dans Home Assistant dans tous les cas.

**Ouvrir une issue**
Joindre : version de HA, nombre et modèle de kits, une capture de la vue Zendure Multi-Kit, et les lignes du journal contenant `zendure`.

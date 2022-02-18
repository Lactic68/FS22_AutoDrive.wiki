# Création et gestion du réseau
Pour créer le réseau AD, vous avez la possibilité de partir du réseau qui sera automatiquement généré au premier chargement de votre carte pour ensuite l'adapter ; ou alors vous pouvez le créer en partant de zéro en enregistrant des trajets au fur et à mesure de vos déplacements les plus fréquents sur la carte.

## Création automatique du réseau au premier lancement
![AD-AutomaticNetworkGeneration](https://user-images.githubusercontent.com/70093234/154722177-00c29f7d-16d9-4f95-a1b4-84e37ce1a0f1.png)

Lors du premier chargement d'une carte avec AD installé, celui-ci vous demandera si vous souhaitez qu'il génère des trajets automatiquement en se basant sur les données suivantes : 
* Le réseau routier existant et sa déclaration (double sens, sens unique, carrefour) dans les données de la carte
* Les informations disponibles pour les ouvriers de base (points de vente, silos, plaçables)

Cela peut vous donner un premier démarrage mais sachez que vous serez quasiment obligatoirement obligé de modifier manuellement le réseau et de vérifier chaque route. En effet, la création automatique ne tient pas compte de l'espacement nécessaire lors des croisements et peut également faire se chevaucher des points de passage, ce qu'il faut éviter sous peine de retrouver ses chauffeurs AD bloqués.

## Enregistrement manuel des trajets
![SNAG-0029](https://user-images.githubusercontent.com/70093234/154722929-9127ebe9-288c-470a-ab3a-a76f7d688b33.png)

Une fois en mode édition (clic gauche sur le triangle en bas à droite), lorsque vous cliquez sur le bouton enregistrer (le bouton en haut à gauche), le processus d'enregistrement est lancé et un nouveau point est immédiatement placé sur l'emplacement actuel du véhicule. Si le paramètre "Connexion automatique (départ)" est activé, ce point sera automatiquement connecté au point actif actuellement sélectionné par le véhicule. Vous pouvez maintenant parcourir le chemin/la route souhaité(e) pour enregistrer autant de points que souhaitez. Lorsque vous démarrez une nouvelle carte, il est recommandé de commencer par enregistrer toutes les routes principales afin de disposer d'un réseau initial auquel connecter les destinations.

Pour enregistrer un trajet à double sens (de couleur bleue), lancer l'enregistrement avec un clic droit sur le bouton. La voie ainsi créée pourra être parcourue dans les deux sens mais uniquement par un véhicule à la fois et sur toute la longueur de trajet bleu (sauf s'ils vont dans le même sens).

Cliquez à nouveau sur le bouton d'enregistrement pour arrêter l'enregistrement. Si le paramètre "Connexion automatique (fin) est activé et qu'un point approprié est trouvé à proximité, le dernier point enregistré sera connecté à ce point. Si les deux options de connexion automatique sont désactivées, vous devrez connecter vous-même le nouveau chemin enregistré au réseau existant.

**Important**: si vous créez manuellement une connexion qui engendre un angle supérieur à 90°, AutoDrive n'utilisera pas cette connexion pendant la phase de calcul de trajectoire.

![AD-AnglesConnexion](https://user-images.githubusercontent.com/70093234/154727993-c3545f12-ab3b-464a-8237-9bf4a2526ed9.png)

![AD-AutoConnect](https://user-images.githubusercontent.com/70093234/154727966-55d4dff3-e1da-4e95-9db5-4b955bff252a.png)



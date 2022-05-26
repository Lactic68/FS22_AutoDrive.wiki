# Création du réseau
Pour créer le réseau AD, vous avez la possibilité de partir du réseau qui sera automatiquement généré au premier chargement de votre carte pour ensuite l'adapter ; ou alors vous pouvez le créer en partant de zéro en enregistrant des trajets au fur et à mesure de vos déplacements les plus fréquents sur la carte.

## Création automatique au premier lancement
![AD-AutomaticNetworkGeneration](https://user-images.githubusercontent.com/70093234/154722177-00c29f7d-16d9-4f95-a1b4-84e37ce1a0f1.png)

Lors du premier chargement d'une carte avec AD installé, celui-ci vous demandera si vous souhaitez qu'il génère des trajets automatiquement en se basant sur les données suivantes : 
* Le réseau routier existant et sa déclaration (double sens, sens unique, carrefour) dans les données de la carte
* Les informations disponibles pour les ouvriers de base (points de vente, silos, plaçables)

Cela peut vous donner un premier démarrage mais sachez que vous serez quasiment obligatoirement obligé de modifier manuellement le réseau et de vérifier chaque route. En effet, la création automatique ne tient pas compte de l'espacement nécessaire lors des croisements et peut également faire se chevaucher des points de passage, ce qu'il faut éviter sous peine de retrouver ses chauffeurs AD bloqués.

## Enregistrement manuel des trajets
![SNAG-0029](https://user-images.githubusercontent.com/70093234/154722929-9127ebe9-288c-470a-ab3a-a76f7d688b33.png)

Une fois en mode édition (clic gauche sur le triangle en bas à droite), lorsque vous cliquez sur le bouton enregistrer (le bouton en haut à gauche), le processus d'enregistrement est lancé et un nouveau point est immédiatement placé sur l'emplacement actuel du véhicule. Si le paramètre "Connexion automatique (départ)" est activé, ce point sera automatiquement connecté au point actif actuellement sélectionné par le véhicule. Vous pouvez maintenant parcourir le chemin/la route souhaité(e) pour enregistrer autant de points que nécessaire. Le trajet ainsi enregistré sera un trajet à sens unique (voie verte). 
Lorsque vous démarrez une nouvelle carte, il est recommandé de commencer par enregistrer toutes les routes principales afin de disposer d'un réseau initial auquel connecter les destinations.

Pour enregistrer un trajet à double sens (de couleur bleue), lancer l'enregistrement avec un clic droit sur le bouton. La voie ainsi créée pourra être parcourue dans les deux sens mais uniquement par un véhicule à la fois et sur toute la longueur de trajet bleu (sauf s'ils vont dans le même sens).

Cliquez à nouveau sur le bouton d'enregistrement pour arrêter l'enregistrement. Si le paramètre "Connexion automatique (fin)" est activé et qu'un point approprié est trouvé à proximité, le dernier point enregistré sera connecté à ce point. Si les deux options de connexion automatique sont désactivées, vous devrez connecter vous-même le nouveau chemin enregistré au réseau existant.

**Important**: si vous créez manuellement une connexion qui engendre un angle supérieur à 90°, AutoDrive n'utilisera pas cette connexion pendant la phase de calcul de trajectoire.

![AD-AnglesConnexion](https://user-images.githubusercontent.com/70093234/154727993-c3545f12-ab3b-464a-8237-9bf4a2526ed9.png)

![AD-AutoConnect](https://user-images.githubusercontent.com/70093234/154727966-55d4dff3-e1da-4e95-9db5-4b955bff252a.png)


# Gestion du réseau (points)
## Manipulation des points
Lorsque vous êtes en mode édition, vous pouvez manipuler les points avec le curseur et même en créer d'autres.
Par défaut, tous les points sont de couleur rouge.

 ![Point](https://user-images.githubusercontent.com/70093234/154796662-2e0ec1a8-b63a-4a59-beea-485a9c86a541.png)

Lorsque vous _**passez**_ votre curseur sur un point, il devient bleu. Le point précédent directement connecté devient rouge clair et le point suivant devient jaune. Cela vous permet de visualiser de suite l'enchaînement des 3 points (Rouge clair puis Bleu puis Jaune). Le sens du trajet est indiqué par la flèche sur les segments entre les points.

![PointRougeBleuJaune](https://user-images.githubusercontent.com/70093234/154796882-3b210d03-dbd7-4081-b923-01ef23e0ec2c.png)

Avec un clic gauche sur un point, celui-ci devient de couleur verte pour vous indiquer qu'il est sélectionné et qu'il sert de point de départ pour une future connexion.

![SNAG-0000](https://user-images.githubusercontent.com/70093234/154797497-92c42d42-2eff-4a13-af50-1b40d6e0091b.png)

En maintenant le clic droit sur un point, vous pouvez le déplacer à votre guise.

## Création de points
En mode édition, avec la touche CTRL gauche et avec un clic gauche, vous pouvez placer un point à chaque clic. Si vous maintenez la touche CTRL gauche pour chaque clic gauche, les points seront automatiquement reliés entre eux par une voie à sens unique (couleur verte).

## Suppression de points
En mode édition, avec la touche ALT gauche et un clic gauche, vous supprimez le point sélectionné.

# Les différents types de connexion
Lorsque vous connectez deux points, une ligne apparaît entre eux. Cette ligne est appelée connexion, voie ou encore segment. AD autorise la création de plusieurs types de voies.

## Voie à sens unique (verte)
Il s'agit de la voie par défaut créée entre deux points. Elle est de couleur verte et n'autorise le passage d'un véhicule que dans un seul sens. Le sens étant indiqué par la flèche située sur le milieu du segment. Pour créer une voie verte, utilisez soit l'enregistrement du trajet avec un clic gauche sur le bouton REC (en mode édition), soit le clic gauche sur le premier point et clic gauche sur le point suivant et ainsi de suite.
Si vous répétez l'opération sur une voie existante, par exemple clic gauche sur le point A et clic gauche sur le point B, la connexion existante (A vers B) sera supprimée. A l'inverse, si vous faites d'abord un clic gauche sur le point B puis sur le point A, la voie initialement à sens unique A vers B se transformera en voie à double sens (de couleur bleue).

![SNAG-0005](https://user-images.githubusercontent.com/70093234/154799191-de89ae53-3ff8-414f-9bce-73bc71c8b1c9.png)

## Voie à double sens (bleue)
Ce type de connexion permet la circulation des véhicules dans les deux sens. Elle est indispensable dans les passages étroits qui ne permettent pas le croisement des véhicules sur une même route. Vous pouvez également l'utiliser pour créer plus rapidement un réseau utilisable dans les deux sens mais en ayant à l'esprit que plusieurs véhicules ne peuvent emprunter cette voie en même temps que s'ils vont dans le même sens. Ainsi, plus votre bleue sera longue de manière ininterrompue et plus vos véhicules risquent d'attendre qu'elle soit libre.

Pour créer une voie à double sens, en mode édition puis avec un clic droit sur le bouton REC et en conduisant ou alors avec le curseur en cliquant sur le premier point du segment puis l'autre point du segment dans l'autre sens de la flèche du segment. Vous transformerez une voie à sens unique en voie à double sens.

![SNAG-0006](https://user-images.githubusercontent.com/70093234/154801356-e90e6928-9144-4ab7-8f11-2c8c85d85c15.png)

## Voie secondaire à sens unique (orange)
Les routes secondaires sont automatiquement évitées si la distance pour se rendre à votre destination n'est pas 20 fois plus longue qu'avec une route composée uniquement de voies vertes et bleues. En revanche, s'il n'y a aucun autre moyen d'atteindre la destination qu'en empruntant la voie secondaire, le chauffeur l'empruntera.
Pour créer une voie secondaire à sens unique, en mode édition puis avec la touche SHIFT gauche + clic gauche sur le bouton REC et en conduisant ou alors avec le curseur en cliquant sur le premier point du segment puis le point suivant avec la touche SHIFT gauche et le clic gauche et ainsi de suite.

Quelques exemples d'utilisation des voies secondaires : 
* Un trajet qui traverse une stabulation pour nourrir les animaux ou effectuer le paillage dont vous ne souhaitez pas qu'il soit utilisé pour du simple transit.
* Une zone de déchargement avec une grille au sol dont vous ne souhaitez pas qu'elle soit systématiquement empruntée même si il n'y a rien à décharger.
* Des chemins de terre à utiliser uniquement pour se rendre dans les champs et pas pour du transit.

![SNAG-0008](https://user-images.githubusercontent.com/70093234/154801365-108c952b-506c-483c-af8f-9ed59f15074b.png)

## Voie secondaire à double sens (brune)
Identique que les voies secondaires à sens unique sauf qu'elles peuvent être empruntées dans les deux sens et utilisent les même règles de priorités que pour les voies bleues.

Pour créer une voie secondaire à double sens, en mode édition avec la touche SHIFT gauche + clic droit sur le bouton REC et en conduisant ou alors avec le curseur en cliquant sur le premier point du segment puis l'autre point du segment dans l'autre sens de la flèche du segment. Vous transformerez une voie à sens unique en voie à double sens.

![SNAG-0009](https://user-images.githubusercontent.com/70093234/154801671-6f8904b6-dd06-4ddf-b0fd-718ab4c9654c.png)

## Voie en marche arrière (turquoise)
Force le chauffeur à emprunter cette voie en marche arrière. Pratique pour un parking ou pour reculer dans un silo bunker en U par exemple. 

Pour créer une voie en marche arrière, en mode édition clic gauche sur le bouton REC et en conduisant en marche arrière ou alors avec le curseur en cliquant sur le premier point du segment puis le point suivant avec la touche SHIFT droite et le clic gauche et ainsi de suite.

![SNAG-0007](https://user-images.githubusercontent.com/70093234/154802026-77f38c9d-4bd1-4da0-9222-82052c1dfcb8.png)

# Gestion des destinations
Votre réseau AD n'est utile que pour permettre à vos chauffeurs de se rendre à des destinations bien précises. Il est donc indispensable de créer des destinations et si possible de les organiser par dossier pour une meilleure visibilité. Il est par exemple recommandé de stocker toutes les entrées de champs dans un dossier (voir un par dizaine pour des cartes disposant de beaucoup de champs), de même pour les points de ventes ou de production.

Un point de destination est toujours matérialisé par cette icône avec son nom qui apparaît au dessus.

![SNAG-0036](https://user-images.githubusercontent.com/70093234/154803374-43891697-31bf-4854-9d23-e7936c96b021.png)

Si vous avez activé l'option dans les paramètres, les points de destinations apparaissent également dans le PDA, au menu des ouvriers.

![SNAG-0037](https://user-images.githubusercontent.com/70093234/154803512-5b2b60c0-5f34-4b68-b409-764f48870b35.png)

## Paramètres d'affichage dans le PDA
Vous disposez de deux paramètres dans les options AD pour interagir avec les points de destination dans le PDA au menu des ouvriers.
* L'affichage des marqueurs sur la carte
* La commutation des marqueurs pour vous permettre de le choisir en tant que destination juste en cliquant dessus

![AD-Afficher les marqueurs](https://user-images.githubusercontent.com/70093234/154803606-70baf9aa-91b6-4f1c-a8c5-35828c775c0d.png)


## Ajout d'une destination
En mode édition, positionnez votre véhicule de sorte que son pointeur (ligne rouge) soit sur le point qui doit devenir un point de destination puis cliquez sur le bouton "Créer une nouvelle destination". Il vous restera a nommer la destination. Les destinations sont automatiquement triées par ordre alphabétique dans la liste.

![SNAG-0038](https://user-images.githubusercontent.com/70093234/154803160-f07a7794-e8be-4233-9580-f449d9a67ece.png)

## Supprimer ou renommer une destination
En mode édition, sélectionnez la destination à supprimer depuis la liste des destinations. Celle-ci va s'afficher dans l'ATH comme étant votre destination. Cliquez sur le bouton de renommage pour avoir la possibilité de supprimer ou de renommer le point de destination.

Dans l'exemple ci-dessous nous souhaitons soit renommer, soit supprimer la destination Atelier.

![SNAG-0039](https://user-images.githubusercontent.com/70093234/154803728-8c519edb-cd29-4d85-98cc-8bb9762acc18.png)

![SNAG-0040](https://user-images.githubusercontent.com/70093234/154803758-f901bff3-8a5d-4a08-9bb1-f032e8d99861.png)

## Création d'un dossier
En mode édition, lorsque vous ouvrez la liste des destinations, vous verrez apparaître une icône verte avec un plus pour vous permettre de créer un dossier. Les dossiers sont également triés par ordre alphabétique.

![SNAG-0041](https://user-images.githubusercontent.com/70093234/154804594-c524ea84-6aa7-463b-b2c5-488f896ec7d2.png)

## Déplacement d'une destination dans un dossier
En mode édition, dans la liste des destinations, tout en restant appuyé avec le clic gauche sur la destination, glissez là dans le dossier désiré.

## Suppression d'un dossier
En mode édition, dans la liste des destinations, et seulement si le dossier est vide, vous aurez la possibilité de le supprimer en cliquant sur l'icône rouge à côté de celui-ci.

![SNAG-0042](https://user-images.githubusercontent.com/70093234/154805821-7f43daba-c132-4650-b54d-98ec86a6e170.png)

## Paramètres des dossiers
L'utilisation des dossiers dans la liste des destinations est activable ou non dans les paramètres AD (3ème onglet, "utiliser les dossiers").
Il est recommandé d'utiliser les dossiers pour organiser votre liste de destination et pour utiliser les fonctions avancées de cyclage entre les points de chargement d'un même dossier et les points de déchargement d'un autre dossier par exemple.




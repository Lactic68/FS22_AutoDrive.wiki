Les modes de conduite

AutoDrive propose différents modes pour effectuer différentes actions.


## 1. Conduite ![ModeConduite](https://user-images.githubusercontent.com/70093234/153931261-95fd4e54-276d-4fc0-9c3e-709aaf04f224.png)
Dans ce mode, le véhicule si dirigera vers le point le plus approprié (selon sa direction et sa distance actuelle) ou simplement le plus proche puis calculera automatiquement le chemin le plus court entre ce point et la destination sélectionnée afin de s'y rendre en conduite autonome. Il s'agit du mode le plus simple et le mieux adapté pour tester vos nouveaux itinéraires.


## 2. Livraison ![ModeDechargement](https://user-images.githubusercontent.com/70093234/153931293-e15dc8a9-9aa3-447c-8bc4-d487aa903692.png)
Dans ce mode, AutoDrive conduira le véhicule comme dans le mode Conduite sauf qu'il effectuera un déchargement s'il détecte une zone de déchargement à proximité immédiate du point de destination. Le point de destination doit être créé légèrement plus loin que la zone de déchargement pour prendre en compte la longueur des remorques afin que le véhicule ne s'arrête pas avant que la remorque soit elle-même dans la zone de déchargement. Le conducteur s'arrêtera à la destination, que la remorque soit vide ou non. Si vous remarquez que votre point de destination n'est pas assez éloigné, vous pouvez facilement bouger le point en mode édition avec un clic droit maintenu sur celui-ci pour le déplacer.
![MauvaisPlacementPointDechargement](https://user-images.githubusercontent.com/70093234/154048741-48c974e1-138b-40b2-a389-1dd321e2f142.png)
![BonPlacementPointDechargement](https://user-images.githubusercontent.com/70093234/154048757-926d950d-6f3f-476c-a8a1-45b489f175dd.png)



## 3. Chargement et livraison ![ModeChargeEtDecharge](https://user-images.githubusercontent.com/70093234/153931312-e59dcf73-ec7a-499a-b41e-fdc6677267bc.png)
Dans ce mode, vous devez sélectionner 2 destinations cibles : la 1ère est pour le chargement et la 2ème pour le déchargement. Vous devez également sélectionner la marchandise à charger. Si l'AutoDrive est activé, il examine le niveau de remplissage actuel des remorques/appareils connectés. Si cette valeur est supérieure au niveau de "Déchargement à" (voir illustrations ci-dessous), le conducteur se dirige directement vers la destination de livraison. Sinon, il se dirigera d'abord vers la destination de chargement. En fonction de l'option choisie dans le paramètre "Quand le silo est vide" (voir illustration ci-dessous), le conducteur attendra à la destination de chargement que le niveau de remplissage dépasse le niveau de 'Décharger le contenu' ou il continuera vers la destination de déchargement. Dans tous les cas, le conducteur essaiera d'abord de charger le type de remplissage sélectionné sur n'importe quel déclencheur disponible dans une plage juste avant le point de destination du chargement (voir illustration ci-dessous). Vous pouvez également choisir la quantité de boucles à effectuer avant de démarrer le trajet. Si vous réglez ce compteur sur 2, le conducteur s'arrêtera après avoir atteint 2 fois la destination de déchargement. Par défaut, le mode boucle est réglé sur infini.

![ComportementSiloVide](https://user-images.githubusercontent.com/70093234/154052078-c812c94a-01d1-47e0-95d8-8c0ead5104ac.png)
Comportement du conducteur tant que le remplissage minimum n'est pas atteint

![SeuilDeDéchargement](https://user-images.githubusercontent.com/70093234/154052366-d8035ba5-2bd3-4499-8b67-ce223850853b.png)
Seuil de déchargement à partir duquel le conducteur se rendra au point de déchargement

![DistanceDetectionTrigger](https://user-images.githubusercontent.com/70093234/154052567-a98a2401-d3d9-4e3d-b1b7-509c7e35847c.png)
Distance de détection du déclencheur avant d'atteindre le point de destination

![QuantiteBouclesTrajet](https://user-images.githubusercontent.com/70093234/154052646-224b3233-084f-42f9-84ba-7235293bd189.png)

Choix de la quantité de boucles à effectuer pour le trajet

### 3.1 Couplage avec le courseplay (CP)
Il y a deux étapes à réaliser dans l'ordre que vous souhaitez pour que votre conducteur puisse travailler dans un champ en suivant le courseplay et ensuite puisse aller se décharger en suivant un trajet Autodrive et revenir dans le champ pour continuer son travail.

**Création ou chargement de la course CP**

1.Depuis le menu des ouvriers, choisir la création de tâches CP:Travail.

2.Positionner le départ de la course dans le champ souhaité en pointant le curseur dans le champ et en cliquant.

3.Clic gauche pour placer le point de départ dans le champ.

4.Ouvrir le générateur de courses.

5.Choisir vos réglages pour le travail dans le champ.

6.Ouvrir le gestionnaire de course pour enregistrer celle-ci dans un dossier.

![GenerationCourseCP](https://user-images.githubusercontent.com/70093234/154101117-fbd59821-15fb-47c4-8623-43959f42ae89.png)

**Paramétrage du trajet de déchargement Autodrive (AD)**

1.Choix du champ où le conducteur devra se rendre.

2.Choix de la destination où se rendre pour se décharger.

3.Choix de la marchandise à charger.

4.Mode chargement et livraison.

5.Activation du dialogue avec le CP. Lorsque AD arrivera au champ désiré, il passera le relai à CP. Lorsque l'autochargeuse sera pleine, CP passera le relai à AD pour effectuer le trajet vers le point de déchargement.

6.Démarrage du trajet avec AD.
![CPetADChargementDechargement](https://user-images.githubusercontent.com/70093234/154110071-2a3fa4a8-610f-46cc-af71-56569b3461c0.png)
Dans l'exemple ci-dessus, chargez la même course CP que la batteuse et démarrer au premier point.


## 4. Chargement (ravitaillement)![ModeRavitaillement](https://user-images.githubusercontent.com/70093234/153931351-9617abb9-9c5d-411a-93b2-9184cf7d887e.png)
Ce mode est très similaire au mode Chargement et livraison décrit précédemment, à quelques exceptions près. Il ne tient pas compte du compteur de boucles et n'effectuera pas de déchargement une fois arrivée à la destination cible. A la place, le conducteur s'arrête et désactive l'AutoDrive. 
Ce mode est destiné à être utilisé comme mode de remplissage pour les travaux aux champs. Ainsi, les semoirs ou les pulvérisateurs peuvent être utilisés sur le terrain et, lorsqu'ils sont vides, envoyés à un point de remplissage. Une fois remplis, ils reviennent à leur destination cible (le champ où ils avaient commencé leur travail). Ce mode peut également être utilisé en conjonction avec le Courseplay. Il vous suffira d'avoir une course du courseplay chargée et d'activer la communication avec l'autodrive pour que les deux mods travaillent de concert.

### 4.1 Couplage avec le courseplay (CP)
Il y a deux étapes à réaliser dans l'ordre que vous souhaitez pour que votre conducteur puisse travailler dans un champ en suivant le courseplay et ensuite puisse aller se recharger en suivant un trajet Autodrive et revenir dans le champ pour continuer son travail.

**Création ou chargement de la course CP dans le champ**

1.Depuis le menu des ouvriers, choisir la création de tâches CP:Travail.

2.Positionner le départ de la course dans le champ souhaité en pointant le curseur dans le champ et en cliquant.

3.Clic gauche pour placer le point de départ dans le champ.

4.Ouvrir le générateur de courses.

5.Choisir vos réglages pour le travail dans le champ.

6.Ouvrir le gestionnaire de course pour enregistrer celle-ci dans un dossier.
![GenerationCourseCP](https://user-images.githubusercontent.com/70093234/154101117-fbd59821-15fb-47c4-8623-43959f42ae89.png)

**Paramétrage du ravitaillement Autodrive (AD)**

1.Choix du champ où le conducteur devra se rendre.

2.Choix de la destination où se rendre pour se ravitailler.

3.Choix de la marchandise à charger.

4.Mode chargement uniquement.

5.Activation du dialogue avec le CP. Lorsque AD arrivera au champ désiré, il passera le relai à CP.

6.Démarrage du trajet avec AD.
![RavitaillementCP](https://user-images.githubusercontent.com/70093234/154104267-91760374-2791-4931-8680-65a22ab427b4.png)


**Désactiver l'achat automatique par les ouvriers**

Pour que cela fonctionne, penser à désactiver les achats automatiques par les ouvriers.

![RavitaillementAI-Off](https://user-images.githubusercontent.com/70093234/154104858-c3145bb5-b397-4b1a-ab9c-a2dcc65913b4.png)


## 5. Déchargement de batteuse/ensileuse ![ModeBatteuse](https://user-images.githubusercontent.com/70093234/153931377-98711077-f91d-40c2-8f53-c3ace5b45d7b.png)
Dans ce mode, devez définir deux destinations. La première doit être un emplacement de champ d'où une moissonneuse active peut être atteinte. La seconde est une destination de déchargement. Il s'agit du premier mode dans lequel les conducteurs AutoDrive sont autorisés à quitter la trajectoire enregistrée et à conduire dans le champ. Ce mode est assez compliqué et implique de nombreux réglages dans le menu des paramètres. Cette documentation décrira donc d'abord le comportement de base, puis expliquera comment les paramètres affectent ce comportement.

### 5.1 Principes de base
Au démarrage, le conducteur décide s'il doit se rendre au champ ou décharger d'abord (voir Chargement et livraison). Lorsqu'il atteint l'emplacement du champ, il se signale comme étant disponible. Lorsqu'une moissonneuse-batteuse est remplie à 100 % et a déployé sa goulotte, elle passe automatiquement en revue les conducteurs signalés comme disponibles en attente au point de destination du champ et choisit celui qui est le plus proche d'elle. Seuls les conducteurs ayant la même destination que la moissonneuse-batteuse sont acceptés. Il est donc important que votre moissonneuse et vos conducteurs soient sur la même destination de champ dans l'ATH de l'Autodrive.

Important : il n'est pas nécessaire d'activer l'AutoDrive pour la moissonneuse. Vous devez juste vous assurer qu'elle dispose bien du même point de destination sélectionné que les autres conducteurs en attente.
![AD-Moissonneuse](https://user-images.githubusercontent.com/70093234/154114554-06dcce27-39af-4182-b77c-a4412d5815b2.png)

Dans l'exemple ci-dessus, la moissonneuse n'appellera que des conducteurs en attente au point de destination du Champ 01. Il y a d'ailleurs un message d'erreur pour indiquer qu'actuellement aucun conducteur n'est en attente au champ 01.

Le joueur peut également appeler le déchargeur manuellement en attribuant le raccourci clavier "Appeler le déchargeur" dans les options du jeu et en l'utilisant lorsqu'il est assis dans la moissonneuse. Si la moissonneuse est contrôlée par Courseplay, AutoDrive appellera également un déchargeur s'il détecte que le conducteur de Courseplay veut être déchargé.

Si un déchargeur est appelé à une moissonneuse, il commencera à planifier un chemin vers le tuyau étendu de la moissonneuse. Le planificateur de chemin est une implémentation complètement unique et une explication pourrait être incluse en annexe de cette documentation ultérieurement. Les concepts de base sont une division du monde simulé en cellules de grille. Ces cellules sont dimensionnées en fonction du rayon de braquage des véhicules et sont contrôlées pour vérifier qu'elles sont exemptes de fruits (voir les paramètres), de collisions, qu'elles se trouvent sur le terrain (voir les paramètres) et qu'elles ont une pente maximale acceptable pour les conducteurs IA. Une fois qu'un chemin libre a été trouvé, un certain lissage pour se débarrasser de la plupart des virages serrés est également appliqué, puis le conducteur est envoyé le long de ce chemin vers la moissonneuse.

Remarque : Dès que le chauffeur reçoit l'ordre de se rendre à la moissonneuse, le message d'état dans la barre d'information du HUD passe de "Attendre moissonneuse" à "Aller à la moissonneuse", ce qui signifie que le planificateur de trajectoire recherche activement un chemin. En fonction des performances de votre processeur et de vos paramètres ('Pathfinder time (max)'), ce processus peut prendre un certain temps et, dans des cas extrêmes, diminuer vos fps. C'est généralement le cas si le déchargeur ne parvient pas à trouver un chemin acceptable vers la moissonneuse-batteuse. Assurez-vous toujours que l'espace devant le conducteur est sans obstacle (et sans fruits) et que le chemin menant au tuyau de la moissonneuse est également sans collision (par exemple, pas d'arbres ou de fruits juste derrière la moissonneuse).

Lorsqu'il atteint la moissonneuse, il vérifie si le processus de déchargement est terminé ou si la remorque actuelle est remplie. En cas de remorques multiples, le conducteur avance jusqu'à ce qu'il détecte un processus de remplissage de la remorque suivante. Après le processus de déchargement, le conducteur commence à reculer de quelques mètres pour laisser à l'abatteuse suffisamment d'espace pour continuer à travailler. Ensuite, le conducteur attendra quelques secondes que l'abatteuse ait quitté la zone et commencera à planifier son retour au point de départ ou à se garer dans le champ. Une fois arrivé à ce point, il s'inscrit à nouveau comme déchargeur disponible et attend d'être à nouveau appelé. Si la remorque est déjà pleine, elle se dirigera directement vers la destination de déchargement avant de retourner à l'emplacement du champ.

### 5.2 Stationnement sur le terrain
Si cette option est réglée sur true dans les paramètres d'AutoDrive, le conducteur restera dans le champ après le déchargement de l'abatteuse. Il se dirigera alors vers une position de stationnement et, une fois ce point atteint, il s'enregistrera à nouveau comme déchargeur disponible ToDo : Utiliser des capteurs virtuels pour détecter les fruits à la position actuelle du véhicule au lieu de se fier aux valeurs mémorisées du path finder.

### 5.3 Restreindre au champ
Si cette option est définie sur true (vrai), l'algorithme de recherche de chemin n'acceptera que les cellules de la grille qui se trouvent sur le champ. Ce paramètre ne prend effet que si le véhicule se trouve déjà sur le terrain (démarré sur le terrain ou garé sur le terrain). Cette option devrait permettre au conducteur de rester sur le terrain, notamment lors des manœuvres de virage. Important : Si aucun chemin sans fruits ne peut être calculé dans le temps imparti (voir les paramètres), le détecteur de chemin passe en mode de repli qui ignore les fruits et les limites du champ ! A faire : Tester réellement l'emplacement du champ afin que les emplacements de départ qui sont sur le champ se comportent correctement.

### 5.4 Évitement des fruits
Cette option garantit que le chercheur de chemin n'acceptera que les cellules de la grille qui ne contiennent pas de fruits ou seulement une quantité marginale de fruits. Important : si aucun chemin sans fruits ne peut être calculé dans le temps imparti (voir les paramètres), le détecteur de chemin passera en mode de repli qui ignore les fruits et les limites du champ !

### 5.5 Pré appeler le conducteur / Chasser la moissonneuse-batteuse
Ces options peuvent être utilisées soit pour suivre simplement la moissonneuse à une certaine distance (Pré appeler le conducteur / chasser la moissonneuse-batteuse), soit pour que le déchargeur décharge activement pendant que la moissonneuse roule encore. Lorsque la moissonneuse atteint le niveau de remplissage défini (niveau de préappel), elle appelle déjà le conducteur à son emplacement actuel. Une fois que le conducteur atteint ce point, il réévalue la situation. S'il est proche de la moissonneuse (<60 mètres) et que l'option "poursuivre la moissonneuse" est activée, il commencera à la suivre en ligne de mire. Sinon, il redémarre un processus de recherche de chemin vers le nouvel emplacement de la moissonneuse. Pendant la poursuite, il détectera si le tuyau est actuellement dans le fruit ou non. S'il n'est pas dans le fruit, il commencera à cibler l'emplacement du tuyau, sinon il suivra la moissonneuse avec une certaine distance. Lorsque le conducteur atteint le niveau "Décharger à", il commence immédiatement à planifier un chemin vers la sortie du champ sélectionnée (voir les paramètres). Il est donc logique de régler le niveau à 100% dans ce mode. De cette façon, il n'essaiera pas accidentellement de couper devant la moissonneuse ou de partir avant d'être complètement rempli.
Les fichiers `.xml` :

![Image Example](readme_assets/Image11.png)

<br>

![Image Example](readme_assets/Image12.png)

Vous avez deux types de fichiers `.xml`, « Portraits » (contenant les informations sur les visages et boîtes de texte des différents personnages) et « Sprites » (contenant les informations sur chaque sprite de votre skin), nous verrons ces informations un peu plus en détail plus bas dans le document.

Vous avez certainement remarqué qu’il y a deux fichiers « Sprites », le premier se situant dans le dossier « Graphics » contient les informations des animations du jeu de base et des mods ainsi que sur le sprite « playback ».
Le second regroupe les informations sur les sprites utilisant des objets, par exemple, quand Madeline utilise la paire de jumelles (animation « Lookout »).

**Attention : si vous mettez des animations de sprites utilisant un objet dans le premier fichier Sprites.xml, ces derniers vont rester actifs même si vous changez de skin, donc gardez bien à l’esprit qu’il faut séparer les sprites avec et sans objet.**

L’intérieur d’un fichier `.xml` ressemble à ceci :

![Image Example](readme_assets/Image13.png)

<br>

![Image Example](readme_assets/Image14.png)

<br>

![Image Example](readme_assets/Image15.png)

Vous avez le chemin menant à vos sprites commençant directement depuis le dossier « Gameplay » (**n’oubliez pas le « / » à la fin de votre chemin**) et start avec sur quelle animation votre skin va commencer.

![Image Example](readme_assets/Image16.png)

Chaque ligne comme celle-ci possède une ID qui est un nom d’une animation référencée aussi dans le code même du jeu, un chemin (path) qui montre le chemin de dossiers menant jusqu’à l’animation, les frames qui sont le nombre de sprites pour une animation (exemple pour l’animation « roll » ci-dessus, les frames vont du sprite « roll0 » au sprite « roll12 »).
Mais ces frames peuvent être changées pour vous donner d’autres possibilités pour vos animations, pas besoin de faire défiler votre animation en allant juste de 0 à 12, vous pouvez faire ce que vous voulez :

![Image Example](readme_assets/Image17.png) 

Par exemple, dans cette animation avec des frames comme :

« 5 x 5, 6 x 4, 7 x 3, 8, 8, 9, 9, 10, 10, 10 »

Nous pouvons traduire cela par :

« 5, 5, 5, 5, 5, 6, 6, 6, 6, 7, 7, 7, 8, 8, 9, 9, 10, 10, 10 »

Voulant dire que sur le total des 19 frames :

-	Les 5 premières sont le sprite « 5 » 
-	Les 4 suivantes le sprite « 6 »
-	Les 3 suivantes le sprite « 7 »
-	Les 2 suivantes le sprite « 8 »
-	Les 2 autres suivantes le sprite « 9 » 
-	Les 3 dernières sont le sprite « 10 »

Le « delay » est le temps (en seconde) entre chaque sprite de l’animation (à noter que 0.1 delay = 10 FPS) :

Exemple avec l’animation « idle » ayant un « delay » de 0.1 :

![Image Example](readme_assets/Image18.png)

0 delay      0,1 delay           0,2 delay           0,3 delay        0,4 delay            0,5 delay         0,6 delay

 ![Image Example](readme_assets/Image19.gif) ![Image Example](readme_assets/Image20.gif) ![Image Example](readme_assets/Image21.gif) ![Image Example](readme_assets/Image22.gif) ![Image Example](readme_assets/Image23.gif) ![Image Example](readme_assets/Image24.gif) ![Image Example](readme_assets/Image25.gif)

![Image Example](readme_assets/Image26.png)

Dans la partie « metadata » se trouve également un chemin de dossiers mais également une variable « hair » dans laquelle se trouve la position x et y des coordonnées des pixels des cheveux sur chaque frame de l’animation. Ces coordonnées sont placées par rapport aux coordonnées d’origine du sprite (appelées « Origin » dans le fichier .xml), ces coordonnées sont séparées par un « | », ci-dessus vous voyez :

`« -2,4|-2,4|-2,4|-2,4|-2,4|-2,4|-2,4|-2,4 |-2,4 »`

Vous pouvez le visualiser ainsi :

`« x, y|x, y|x, y|x, y|x, y|x, y|x, y|x, y |x, y »`

Les premières coordonnées sont pour la frame 0, dans ce cas précis le sprite « idle0 » et les prochaines seront pour « idle1 », « idle2 » … jusqu’à « idle8 ». Comme ceci :

`«      x, y     |     x, y       |       x, y    |        x, y   |       x, y    |        x, y   |       x, y    |        x, y     |       x, y     » `

`« frame 0 | frame 1 | frame 2 | frame 3 | frame 4 | frame 5 | frame 6 | frame 7  | frame 8 »`

![Image Example](readme_assets/Image27.png)

Si vous mettez un « x » à la place des coordonnées, les pixels seront retirés. 

![Image Example](readme_assets/Image28.png)

Certaines lignes possèdent « goto » qui représente l’animation qui va se jouer à la suite de l’animation en question.

---

<br>

---

<br>

`.xml` files :

![Image Example](readme_assets/Image11.png)

<br>

![Image Example](readme_assets/Image12.png)

There are two types of .xml files: ‘Portraits’ (containing information about the faces and text boxes of the different characters) and ‘Sprites’ (containing information about each sprite in your skin). We will look at this information in more detail later in the document.

You will have noticed that there are two ‘Sprites’ files. The first, located in the “Graphics” folder, contains information about the animations in the base game and mods, as well as the ‘playback’ sprite.
The second contains information about sprites that use objects, for example, when Madeline uses the binoculars (‘Lookout’ animation).


**Please note: if you put sprite animations using an object in the first Sprites.xml file, they will remain active even if you change skins, so keep in mind that you must separate sprites with and without objects.**

The inside of an `.xml` file looks like this :

![Image Example](readme_assets/Image13.png)

<br>

![Image Example](readme_assets/Image14.png)

<br>

![Image Example](readme_assets/Image15.png)

You have the path leading to your sprites starting directly from the ‘Gameplay’ folder (**do not forget the ‘/’ at the end of your path**) and start with which animation your skin will begin with.

![Image Example](readme_assets/Image16.png)

Each line like this has an ID, which is the name of an animation also referenced in the game code itself, a path showing the folder path leading to the animation, and frames, which are the number of sprites for an animation (for example, for the ‘roll’ animation above, the frames range from sprite “roll0” to sprite ‘roll12’).
But these frames can be changed to give you other possibilities for your animations. You don't need to scroll through your animation from 0 to 12, you can do whatever you want :


![Image Example](readme_assets/Image17.png) 

For example, in this animation with frames such as :

« 5 x 5, 6 x 4, 7 x 3, 8, 8, 9, 9, 10, 10, 10 »

We can translate this as :

« 5, 5, 5, 5, 5, 6, 6, 6, 6, 7, 7, 7, 8, 8, 9, 9, 10, 10, 10 »

Meaning that out of the total of 19 frames :

-    The first 5 are the sprite ‘5’ 
-    The next 4 are the sprite ‘6’
-    The next 3 are the sprite ‘7’
-    The next 2 are the sprite ‘8’
-    The next 2 are the sprite ‘9’ 
-    The last 3 are the sprite ‘10’

The ‘delay’ is the time (in seconds) between each sprite in the animation (note that 0.1 delay = 10 FPS):

Example with the ‘idle’ animation having a ‘delay’ of 0.1 :

![Image Example](readme_assets/Image18.png)

0 delay      0,1 delay           0,2 delay           0,3 delay        0,4 delay            0,5 delay         0,6 delay

 ![Image Example](readme_assets/Image19.gif) ![Image Example](readme_assets/Image20.gif) ![Image Example](readme_assets/Image21.gif) ![Image Example](readme_assets/Image22.gif) ![Image Example](readme_assets/Image23.gif) ![Image Example](readme_assets/Image24.gif) ![Image Example](readme_assets/Image25.gif)

![Image Example](readme_assets/Image26.png)

In the ‘metadata’ section, there is also a folder path and a ‘hair’ variable containing the x and y coordinates of the hair pixels in each frame of the animation. These coordinates are relative to the sprite's original coordinates (called ‘Origin’ in the .xml file) and are separated by a ‘|’. Lik above, you can see : 

`« -2,4|-2,4|-2,4|-2,4|-2,4|-2,4|-2,4|-2,4 |-2,4 »`

You can view it like this :

`« x, y|x, y|x, y|x, y|x, y|x, y|x, y|x, y |x, y »`

The first coordinates are for frame 0, in this case the sprite ‘idle0’, and the next ones will be for ‘idle1’, “idle2” ... up to ‘idle8’. Like this :

`«      x, y     |     x, y       |       x, y    |        x, y   |       x, y    |        x, y   |       x, y    |        x, y     |       x, y     » `

`« frame 0 | frame 1 | frame 2 | frame 3 | frame 4 | frame 5 | frame 6 | frame 7  | frame 8 »`

![Image Example](readme_assets/Image27.png)

If you put an “x” in place of the coordinates, the pixels will be removed. 

![Image Example](readme_assets/Image28.png)

Some lines have ‘goto’, which represents the animation that will play after the animation in question.

---
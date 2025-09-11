![Image Example](readme_assets/Image45.png)

Maintenant, le dossier « SkinConfig »  

Il contient deux fichiers :  

### CharacterConfig

![Image Example](readme_assets/Image46.png)

- **SilhouetteMode** : Le sprite sera teinté de la couleur des cheveux si en « true » (c’est pour cela que les sprites du skin playback sont blancs).  
- **LowStaminaFlashColor** : Spécifie la couleur qui clignotera lorsque l'endurance du joueur/euse sera faible/épuisée.  
- **LowStaminaFlashHair** : Indique une endurance faible qui colorera les cheveux en plus du sprite.  
- **DeathParticleColor** : Spécifie la couleur des particules du skin quand ce dernier meurt.  

<br>

![Image Example](readme_assets/Image47.png)

- **IdleColdOptions** : Représente la probabilité que l’animation « idle » A, B ou C se joue quand il y a le mode « froid » de Core sur la map (chapitre 8) ou quand il n’y a pas de mode :  
  - 3 chances sur 9 pour avoir l’animation « idleA »  
  - 5 chances sur 9 pour avoir l’animation « idleB »  
  - 1 chance sur 9 pour avoir l’animation « idleC »  

#### Mode « froid » du chapitre 8 :

![Image Example](readme_assets/Image48.jpg)

<br>

![Image Example](readme_assets/Image49.png)

Ces deux lignes sont là si vous souhaitez activer des animations customisées que vous pouvez supprimer (informations sur le Sprites.xml dans le dossier « Graphics »).  
![Image Example](readme_assets/Image50.png)

<br>

![Image Example](readme_assets/Image51.png)

- **IdleWarmOptions** : Représente la probabilité que l’animation « idle » A, B ou C se joue quand il y a le mode « chaud » de Core sur la map (chapitre 8) :  
  - 3 chances sur 9 pour avoir l’animation « idleA »  
  - 5 chances sur 9 pour avoir l’animation « idleB »  
  - 1 chance sur 9 pour avoir l’animation « idleC »
 
#### Mode « chaud » du chapitre 8 :

![Image Example](readme_assets/Image52.png)

<br>

![Image Example](readme_assets/Image53.png)

- **IdleAnimationChance** : Représente la probabilité que les animations « idleA », « idleB », « idleC » soient jouées à la fin de l’animation « idle ».  

<br>

### HairConfig

![Image Example](readme_assets/Image54.png)

<br>

![Image Example](readme_assets/Image55.png)

<br>

![Image Example](readme_assets/Image56.png)

- **HairFlash** : Active le flash blanc qui apparaît lorsque votre nombre de dashs change.  
- **HairFloatingDashCount** : Spécifie le nombre de dashs auxquels les cheveux du skin flottent (comme quand Madeline possède deux dashs).  
- **OutlineColor** : Spécifie la couleur du contour des cheveux, et non celle du sprite.  
- **BangsOffset** : Permet de changer la position du sprite « bang » skin (à faire si ce dernier dépasse la taille de 10x10).  
- **HairOffset** : Permet de changer la position des cheveux du skin (à faire si ce dernier dépasse la taille de 10x10).  
- **Dashes** : Représente le nombre de dashs du skin (« -1 » pour la plume, « 0 » pour aucun dash etc…).  
- **Color** : Modifie la couleur des cheveux et du dash (traînée visuelle) de votre skin en agissant comme un filtre (en code HEX) en fonction de votre nombre de dashs.  
- **Scale** : Modifie la taille des cheveux de votre skin (du début à la fin) en fonction de votre nombre de dashs.  
- **Length** : Modifie la longueur des cheveux de votre skin en fonction de votre nombre de dashs.  

---

<br>

---

<br>

![Image Example](readme_assets/Image45.png)

Now, the « SkinConfig » folder 

It contains two files :

<br>

### CharacterConfig

![Image Example](readme_assets/Image46.png)

- **SilhouetteMode**: The sprite will be tinted with the hair color if set to ‘true’ (this is why the skin playback sprites are white).
- **LowStaminaFlashColor**: Specifies the colour that will flash when the player's stamina is low/exhausted.
- **LowStaminaFlashHair**: Indicates low stamina, which will colour the hair in addition to the sprite.
- **DeathParticleColour**: Specifies the colour of the skin's particles when it dies.

<br>

![Image Example](readme_assets/Image47.png)

- **IdleColdOptions** : Represents the probability that animation ‘idle’ A, B, or C will play when Core's ‘cold’ mode is on the map (chapter 8) or when there is no mode:   
  -    3 out of 9 chances of getting animation ‘idleA ‘
  -    5 out of 9 chances of having the ‘idleB’ animation
  -    1 out of 9 chances of having the ‘idleC’ animation
 

#### Chapter 8 ‘Cold’ Mode :

![Image Example](readme_assets/Image48.jpg)

<br>

![Image Example](readme_assets/Image49.png)

These two lines are there if you wish to enable custom animations that you can delete (information on Sprites.xml in the ‘Graphics’ folder) :
![Image Example](readme_assets/Image50.png)

<br>

![Image Example](readme_assets/Image51.png)

- **IdleWarmOptions**: Represents the probability that animation ‘idle’ A, B, or C will play when Core's ‘warm’ mode is active on the map (chapter 8):
  - 3 out of 9 chances of having the ‘idleA’ animation
  - 5 out of 9 chances of having the ‘idleB’ animation
  - 1 out of 9 chances of having the ‘idleC’ animation

 
#### Chapter 8 ‘Warm’ Mode :

![Image Example](readme_assets/Image52.png)

<br>

![Image Example](readme_assets/Image53.png)

- **IdleAnimationChance**: Represents the probability that animations ‘idleA’, ‘idleB’, 'idleC' will be played at the end of the ‘idle’ animation.

<br>

### HairConfig

![Image Example](readme_assets/Image54.png)

<br>

![Image Example](readme_assets/Image55.png)

<br>

![Image Example](readme_assets/Image56.png)

- **HairFlash**: Activates the white flash that appears when your dash count changes.
- **HairFloatingDashCount**: Specifies the number of dashes at which the skin's hair floats (such as when Madeline has two dashes).
- **OutlineColor**: Specifies the colour of the hair outline, not the sprite.
- **BangsOffset**: Allows you to change the position of the ‘bangs’ sprite (to be done if it exceeds the size of 10x10).
- **HairOffset**: Allows you to change the position of the skin's hair (to be done if it exceeds the size of 10x10).
- **Dashes**: Represents the number of dashes on the skin (‘-1’ for feather, ‘0’ for no dashes, etc.).
- **Color**: Changes the colour of your skin's hair and dash (visual trail) by acting as a filter (in HEX code) based on your number of dashes.
- **Scale**: Changes the size of your skin's hair (from start to finish) based on your number of dashes.
- **Length**: Changes the length of your skin's hair based on your number of dashes.	 

---
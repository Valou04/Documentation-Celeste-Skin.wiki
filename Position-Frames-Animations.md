Ceci est un point assez spécifique mais je me devais de l’écrire ici, si vous cherchez à modifier la position d’un sprite précis dans une animation, sachez que vous pouvez !

Je m’explique, si vous voulez par exemple changer la position de la frame 13 de l’animation « idleB », vous devez tout simplement avoir un fichier « .meta.yaml » avec le nom de votre frame (ici « idleB13.meta.yaml ») et vous y mettez simplement de combien de pixels vous voulez décaler votre sprite : 
 
Intérieur de votre dossier avec vos sprites :

![Image Example](readme_assets/Image63.png)

Intérieur du fichier « .meta.yaml » :

![Image Example](readme_assets/Image64.png)

*Ici, le sprite « idleB13 » sera décalé uniquement de 12 pixels à gauche.*

⚠️ **Attention : Votre fichier « .meta.yaml » doit être dans le même dossier que le sprite concerné.** 

---

<br>

---

<br>


This is a specific point, but I had to mention it here. If you want to change the position of a specific sprite in an animation, you can !

Let me explain: if, for example, you want to change the position of frame 13 of the ‘idleB’ animation, you simply need to have a ‘.meta.yaml’ file with the name of your frame (in this case, ‘idleB13.meta.yaml’) and enter the number of pixels by which you want to shift your sprite : 

Inside your folder with your sprites :

![Image Example](readme_assets/Image63.png)

Inside the ‘.meta.yaml’ file

![Image Example](readme_assets/Image64.png)

*Here, the sprite ‘idleB13’ will only be shifted 12 pixels to the left.*

⚠️ **Please note: Your ‘.meta.yaml’ file must be in the same folder as the sprite in question.** 

---
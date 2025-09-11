Ceci est un point assez spécifique mais je me devais de l’écrire ici, si vous cherchez à modifier la position d’un sprite précis dans une animation, sachez que vous pouvez !

Je m’explique, si vous voulez par exemple changer la position de la frame 13 de l’animation « idleB », vous devez tout simplement avoir un fichier « .meta.yaml » avec le nom de votre frame (ici « idleB13.meta.yaml ») et vous y mettez simplement de combien de pixels vous voulez décaler votre sprite : 
 
Intérieur de votre dossier avec vos sprites :

![Image Example](readme_assets/Image63.png)

Intérieur du fichier « .meta.yaml » :

![Image Example](readme_assets/Image64.png)

*Ici, le sprite « idleB13 » sera décalé uniquement de 12 pixels à gauche.*

⚠️ **Attention : Votre fichier « .meta.yaml » doit être dans le même dossier que le sprite concerné.** 

---

Lors de l'installation via `apt`, vous verrez probablement ce message d'erreur : 
``N: Le téléchargement est effectué en dehors du bac à sable en tant que « root »
car le fichier « /home/user/Téléchargements/afs_connexion.deb » n'est pas accessible
par l'utilisateur « _apt ». - pkgAcquire::Run (13: Permission non accordée)``
Ce message est **normal**. Il signifie simplement que vous avez tenté d’installer le paquet depuis votre répertoire personnel (`/home`), ce que l'utilisateur système `_apt` n’a **pas le droit de faire** pour des raisons de sécurité.

Pour éviter ce message et assurer une installation propre vous pouvez :

1. **Déplacez le fichier `.deb` vers `/tmp`** :
   ```bash
   mv ~/Téléchargements/afs_connexion.deb /tmp/
2. **Relancer l'installation :**
   ```bash
   sudo apt install /tmp/afs_connexion.deb

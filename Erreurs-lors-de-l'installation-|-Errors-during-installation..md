Voici la version complète mise à jour en français et en anglais, intégrant toutes les modifications mentionnées :  

---

### **FR**  

**Bienvenue dans le Wiki des erreurs fréquentes de l'application AFS Connexion !**  
Ce guide a été conçu pour vous aider à identifier et résoudre rapidement les problèmes les plus courants rencontrés lors de l'installation ou de l'utilisation de l'application.

---

### **LANGUES | LANGUAGE**  
**- [[[FR]](#fr)]**  
**- [[[EN]](#en)]**  

---

### **Table des matières**  
- [[[Erreurs très fréquentes]](#erreurs-très-fréquentes)]  
  - [[[Erreur dpkg-deb]](#erreur-dpkg-deb)]  
  - [[[Erreur sudoers]](#erreur-sudoers)]  
  - [[[Erreur de chemin d'installation]](#erreur-de-chemin-dinstallation)]  
  - [[[Erreur d'installation apt]](#erreur-dinstallation-apt)]  

---

### **Erreurs très fréquentes**  

#### **Erreur dpkg-deb**  
**`dpkg-deb: error: control directory has bad permissions 700 (must be >=0755 and <=0775)`**  

**Cause :**  
Cette erreur se produit lorsque le dossier ou les fichiers nécessaires à la création de l'archive ```.deb``` n'ont pas les permissions correctes.  

**Solution :**  
Exécutez la commande suivante pour corriger les permissions :  
```bash
chmod -R 0755 afs_connexion
```  

---

#### **Erreur sudoers**  
**Problème :** ```user is not in the sudoers file.```  

**Cause :**  
Votre utilisateur n'est pas inclus dans la liste des sudoers.  

**Solution :**  
Ajoutez votre utilisateur à la liste des sudoers avec la commande suivante :  
```bash
sudo usermod -aG sudo <votre_nom_utilisateur>
```  
Ensuite, déconnectez-vous et reconnectez-vous pour appliquer les modifications.  

---

#### **Erreur de chemin d'installation**  
**Problème :** ```Unable to locate package afs_connexion.deb```.  

**Cause :**  
Vous n'êtes pas dans le bon dossier, ou vous n'avez pas indiqué le chemin complet vers l'archive (n'oubliez pas de mettre ```./```).  

**Solution :**  
1. Assurez-vous d'être dans le dossier contenant l'archive.  
2. Sinon, utilisez le chemin complet pour l'installation :  
   ```bash
   sudo apt install /chemin/complet/vers/afs_connexion.deb
   ```  

---

#### **Erreur d'installation apt**  

**Problème :** L'installation échoue, notamment sur DEBIAN.  

**Causes possibles :**  
1. **Utilisateur non root :** Vous obtenez des erreurs comme :  
   ```  
   E: Could not open lock file ...  
   ```  
   et ou  
   ```  
   E: Unable to acquire the dpkg frontend lock ...  
   ```  
2. **Permissions insuffisantes pour l'utilisateur `_apt` :** Vous recevez un message comme :  
   ```  
   N: Download is performed unsandboxed as root as file ... couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)  
   ```  

**Solutions :**  
- **Si vous n'avez pas exécuté en root :** Ajoutez `sudo` devant votre commande :  
  ```bash
  sudo apt install ./afs_connexion.deb
  ```  

- **Si le problème concerne l'utilisateur `_apt` (fréquent sur DEBIAN) :**  
  1. Passez en root avec la commande :  
     ```bash
     su
     ```  
  2. Installez manuellement les dépendances (liste disponible dans le fichier `control` du dossier `DEBIAN`).  
  3. Déplacez les fichiers manuellement dans leurs répertoires respectifs en tant qu'utilisateur normal.  
     Consultez l'arborescence de l'archive ou du dépôt GitHub pour connaître les emplacements (ils partent tous de la racine `/` du système).  

---

### **EN**  

**Welcome to the AFS Connexion application's Common Errors Wiki!**  
This guide is designed to help you quickly identify and resolve the most common issues encountered during the installation or usage of the application.

---

### **Table of Contents**  
- [[[Frequent Errors]](#frequent-errors)]  
  - [[[dpkg-deb Error]](#dpkg-deb-error)]  
  - [[[sudoers Error]](#sudoers-error)]  
  - [[[Installation Path Error]](#installation-path-error)]  
  - [[[apt Installation Error]](#apt-installation-error)]  

---

### **Frequent Errors**  

#### **dpkg-deb Error**  
**`dpkg-deb: error: control directory has bad permissions 700 (must be >=0755 and <=0775)`**  

**Cause:**  
This error occurs when the folder or files required for creating the `.deb` archive do not have the correct permissions.  

**Solution:**  
Run the following command to fix the permissions:  
```bash
chmod -R 0755 afs_connexion
```  

---

#### **sudoers Error**  
**Problem:** ```user is not in the sudoers file.```  

**Cause:**  
Your user is not included in the sudoers list.  

**Solution:**  
Add your user to the sudoers list by running:  
```bash
sudo usermod -aG sudo <your_username>
```  
Then, log out and log back in to apply the changes.  

---

#### **Installation Path Error**  
**Problem:** ```Unable to locate package afs_connexion.deb```.  

**Cause:**  
You are not in the correct folder, or you did not specify the full path to the archive (don’t forget to include `./`).  

**Solution:**  
1. Ensure you are in the folder containing the archive.  
2. Otherwise, use the full path for installation:  
   ```bash
   sudo apt install /full/path/to/afs_connexion.deb
   ```  

---

#### **apt Installation Error**  

**Problem:** Installation fails, especially on DEBIAN.  

**Possible Causes:**  
1. **Not using root privileges:** Errors like:  
   ```  
   E: Could not open lock file ...  
   ```  
   or  
   ```  
   E: Unable to acquire the dpkg frontend lock ...  
   ```  
2. **Insufficient `_apt` user permissions:** Messages like:  
   ```  
   N: Download is performed unsandboxed as root as file ... couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)  
   ```  

**Solutions:**  
- **If you are not root:** Add `sudo` before your command:  
  ```bash
  sudo apt install ./afs_connexion.deb
  ```  

- **If the issue concerns the `_apt` user (common on DEBIAN):**  
  1. Switch to root with the command:  
     ```bash
     su
     ```  
  2. Manually install the dependencies (list available in the `control` file inside the `DEBIAN` folder).  
  3. Move the files manually to their respective directories as a normal user.  
     Refer to the archive’s or GitHub repository’s directory structure (all paths are relative to the system’s root `/`).  

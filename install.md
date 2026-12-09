# Installation pour les TPs 

## Installation du débogeur : GDB

Installation : 
```bash
sudo apt-get install gdb
```
Il existe également des interfaces graphiques permettant de faciliter l'utilisation de GDB si vous voulez en installer.

## Installation du désassembleur : Ghidra 
 Documentation : https://github.com/NationalSecurityAgency/ghidra

### 1. Installer la bonne JDK : 
Assurez-vous d'avoir une JDK en version 25+ (à l'aide de la commande `java -version`), si ce n'est pas le cas, téléchargez le tar.gz ici : [JDK 25 64-bit](https://adoptium.net/temurin/releases) pour l'installer

### 2. Télécharger Ghidra 

Téléchargez : [Ghidra release file](https://github.com/NationalSecurityAgency/ghidra/releases)

![image_ghidra.jpg](image_ghidra.jpg)

Attention : téléchargez bien le fichier `
ghidra_12.2_PUBLIC_20261016.zip `

Une fois l'avoir unzippé, rendez-vous dans le dossier : 
```bash
cd ~/ghidra_12.2_PUBLIC_20261016/ghidra_12.2_PUBLIC
```

Puis une fois au bon endroit, lancer l'executable 
```bash
./ghidraRun
```
pour lancer Ghidra. 

### 3. Pour les TPs

Clonez le [repository des TPs](https://github.com/elenrvnkr/tp_reverse_engineering).

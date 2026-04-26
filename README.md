# LAB 5 : Reverse Engineering de UnCrackable Level 2

## Objectif du lab

Analyser une application Android qui cache sa logique de verification dans une bibliotheque native (.so), et retrouver le secret cache.

---

## Competences acquises

- Observation du comportement d une application Android
- Decompilation Java avec JADX
- Extraction d une bibliotheque native depuis un APK
- Reverse engineering avec Ghidra
- Reconnaissance d un appel strncmp dans du code natif

---

## Etapes du walkthrough

---

### 1. Observer l application

Installer et lancer l application sur un telephone ou emulateur.

Observation :  
Toute saisie incorrecte affiche "Nope...".  
L application attend donc une chaine precise.

https://github.com/user-attachments/assets/e6b9044e-f57b-4528-9e4a-9be1b75a8583

---

### 2. Decompiler l APK avec JADX

Ouvrir l APK dans JADX-GUI et explorer le code.

Indices :  
- Chercher la classe MainActivity
- Trouver ou la saisie utilisateur est lue
- Repérer l appel a une methode qui verifie la saisie

<img width="1366" height="722" alt="image" src="https://github.com/user-attachments/assets/7b0d6cda-8475-413d-bd7f-40332e14865b" />

<img width="1366" height="460" alt="image" src="https://github.com/user-attachments/assets/d4092644-a905-42f5-b932-b70170cb80ee" />

---

### 3. Analyser la classe qui verifie le secret

Une classe nommee CodeCheck contient la logique.

Indices :  
- Un bloc static charge une bibliotheque avec System.loadLibrary("foo")
- Une methode a() appelle une methode bar() declaree native
- Le mot-cle native signifie que le code est en C/C++ dans un fichier .so


<img width="1366" height="515" alt="image" src="https://github.com/user-attachments/assets/5848acf0-1790-455c-b218-7d012c75c236" />

---

### 4. Extraire la bibliotheque native

L APK est un simple fichier ZIP. On peut l extraire.

Indices :  
- Chercher un dossier lib/ contenant libfoo.so
- Plusieurs architectures possibles (x86, arm, etc.)

 
<img width="1366" height="706" alt="image" src="https://github.com/user-attachments/assets/e1623bab-d756-4599-8666-f38d38f217f1" />


---

### 5. Analyser libfoo.so avec Ghidra

Ouvrir libfoo.so dans Ghidra et lancer l analyse automatique.

Indices :  
- Dans la Symbol Tree, chercher une fonction commençant par Java_
- Le nom complet contient : CodeCheck_bar

<img width="1364" height="728" alt="image" src="https://github.com/user-attachments/assets/5582a94f-4ac1-4e0a-b98e-f3b6eb4b8208" />


---

### 6. Lire le pseudo-code decompile

Ghidra transforme le code assembleur en C lisible.

Indices :  
- Chercher un appel a strncmp (fonction de comparaison de chaines)
- La chaine de reference est copiee juste avant l appel
- La longueur comparee est 0x17 (23 caracteres)

<img width="632" height="200" alt="image" src="https://github.com/user-attachments/assets/5bee5155-dde8-46bf-877c-4307aecd430f" />

---

### 7. Trouver la chaine secrete

La chaine comparee est visible dans le code decompile ou dans la section .rodata.


<img width="485" height="28" alt="image" src="https://github.com/user-attachments/assets/47aec355-9048-49b9-8d10-9436921f2f77" />

---

## Secret final

**Thanks for all the fish**

Saisir cette chaine dans l application -> message "Success!"

https://github.com/user-attachments/assets/c2fd7125-d7fe-4c12-97cb-1ee89ac78106

---





## Conclusion

Ce lab montre comment :

- une application peut cacher sa logique dans du code natif
- un outil comme Ghidra permet de reconstruire ce code
- la comparaison strncmp trahit l existence d un secret
- le secret peut etre extrait sans executer l application

## Auteur
**H-oubane**

# Rapport simple — UnCrackable Level 3

## 1. Objectif du lab

L’objectif de ce lab est d’analyser, modifier et recompiler l’application Android **UnCrackable Level 3** afin de contourner les protections de l’application et trouver le secret correct.

Ce lab permet de pratiquer :

* l’analyse statique avec Jadx ;
* la décompilation avec apktool ;
* le patch Smali ;
* la signature d’un APK modifié ;
* l’installation de l’APK patché ;
* la validation du secret dans l’application.

---

## 2. Installation et test de l’APK original

L’APK original `UnCrackable-Level3.apk` a été installé avec ADB.

Commande utilisée :

```bash
adb install -r .\UnCrackable-Level3.apk
```

L’installation s’est terminée avec succès.

<img width="780" height="191" alt="image" src="https://github.com/user-attachments/assets/431f219d-d895-459a-acc1-8bc9b8127892" />


Après lancement de l’application, un message de protection apparaît :

```text
Rooting or tampering detected.
This is unacceptable. The app is now going to exit.
```

Cela montre que l’application détecte un environnement rooté ou modifié.

<img width="416" height="587" alt="image" src="https://github.com/user-attachments/assets/6fdb76a7-1e1a-4fda-91a6-e35e201fcf1a" />


---

## 3. Analyse statique avec Jadx

L’APK a été ouvert avec **Jadx-GUI** afin d’analyser le code Java décompilé.

Dans la classe :

```text
sg.vantagepoint.uncrackable3.MainActivity
```

on observe plusieurs éléments importants :

* la méthode `showDialog()` qui affiche le message d’erreur ;
* la méthode `verifyLibs()` qui vérifie l’intégrité ;
* la variable `tampered` utilisée pour détecter une modification ;
* le chargement de la librairie native `libfoo.so`.

<img width="773" height="552" alt="image" src="https://github.com/user-attachments/assets/3f60dca8-e73b-4bbd-9774-48cfad801d17" />


---

## 4. Vérification d’intégrité et librairie native

Dans `MainActivity`, la méthode `verifyLibs()` vérifie les checksums CRC des librairies natives et du fichier `classes.dex`.

Si une modification est détectée, la variable suivante est modifiée :

```java
tampered = 31337;
```

On observe aussi le chargement de la librairie native :

```java
System.loadLibrary("foo");
```

Cela montre que la logique sensible de l’application est partiellement placée dans le code natif.
<img width="742" height="302" alt="image" src="https://github.com/user-attachments/assets/3b0ed852-74e9-4752-8ff2-98458dcd00ec" />


---

## 5. Décompilation de l’APK avec apktool

Pour modifier l’application, l’APK a été décompilé avec apktool.

Commande utilisée :

```bash
apktool d .\UnCrackable-Level3.apk -o .\uncrackable3
```

Le dossier généré contient plusieurs éléments importants :

```text
lib
res
smali
AndroidManifest.xml
apktool.yml
```

Le dossier `smali` contient le code Smali de l’application, et le dossier `lib` contient les librairies natives `libfoo.so`.

<img width="776" height="377" alt="image" src="https://github.com/user-attachments/assets/f468c690-2b07-46a2-945f-60816234545c" />


---

## 6. Patch Smali de la méthode showDialog

Le fichier suivant a été ouvert :

```text
uncrackable3/smali/sg/vantagepoint/uncrackable3/MainActivity.smali
```

La méthode `showDialog()` affichait le popup de détection root/tampering.

Avant modification, cette méthode créait un `AlertDialog` et affichait le message d’erreur.

<img width="778" height="503" alt="image" src="https://github.com/user-attachments/assets/e0ec0ed5-334a-4456-8d2d-772d7fb391dc" />


La méthode a ensuite été patchée pour ne plus rien faire :

```smali
.method private showDialog(Ljava/lang/String;)V
    .locals 0

    return-void
.end method
```

Ce patch permet d’empêcher l’application de quitter lorsqu’un environnement rooté ou modifié est détecté.

<img width="747" height="252" alt="image" src="https://github.com/user-attachments/assets/1ef98661-1fa9-4b6c-ace7-1d2027a7d9c3" />

---

## 7. Recompilation de l’APK patché

Après modification du Smali, l’application a été recompilée avec apktool.

Commande utilisée :

```bash
apktool b .\uncrackable3 -o .\UnCrackable-Level3-patched-unsigned.apk
```

La recompilation s’est terminée avec succès et a généré un nouvel APK non signé.

<img width="778" height="303" alt="image" src="https://github.com/user-attachments/assets/c99014b7-e954-4d05-bc52-9d2d939443c5" />

---

## 8. Signature et installation de l’APK patché

L’APK patché a été signé avec `apksigner`.

La vérification de signature montre que l’APK est valide :

```text
Verifies
Verified using v2 scheme: true
Verified using v3 scheme: true
Number of signers: 1
```

<img width="778" height="382" alt="image" src="https://github.com/user-attachments/assets/2475dd08-5714-4cad-97ce-f9e40f929de0" />


L’ancienne version de l’application a été désinstallée :

```bash
adb uninstall owasp.mstg.uncrackable3
```

Puis la version patchée a été installée :

```bash
adb install .\UnCrackable-Level3-patched-signed.apk
```

L’installation s’est terminée avec succès.

<img width="785" height="351" alt="image" src="https://github.com/user-attachments/assets/d5e3251d-d136-4e90-b09d-55e80e1374e8" />

---

## 9. Test de l’application patchée

Après installation de l’APK patché, l’application s’ouvre correctement.

Le popup :

```text
Rooting or tampering detected.
```

n’apparaît plus.

L’écran principal affiche maintenant le champ :

```text
Enter the Secret String
```

et le bouton :

```text
VERIFY
```

[Insérer ici Capture 11 — Application ouverte sans popup]

---

## 10. Saisie du secret

Le secret trouvé est :

```text
making owasp great again
```

Cette chaîne a été saisie dans le champ de l’application.

<img width="492" height="591" alt="image" src="https://github.com/user-attachments/assets/20266178-5660-4726-92d5-38ed7a3ee092" />

---

## 11. Validation du secret

Après avoir cliqué sur le bouton **VERIFY**, l’application affiche le message :

```text
Success!
This is the correct secret.
```

Cela confirme que le secret est correct.

<img width="402" height="596" alt="image" src="https://github.com/user-attachments/assets/d0a0f0fe-065f-4cf3-b7cd-ecb765d75f77" />

---

## 12. Résultat final

Le secret correct est :

```text
making owasp great again
```

---

## 13. Conclusion

Ce lab a permis d’analyser et de modifier une application Android protégée.
L’analyse avec Jadx a montré que l’application utilise plusieurs protections, notamment la détection root, la vérification d’intégrité et une librairie native.

Grâce à apktool, le code Smali a été modifié pour neutraliser la méthode `showDialog()`. Après recompilation, signature et installation de l’APK patché, l’application s’est ouverte sans message de blocage.

Enfin, le secret `making owasp great again` a été saisi dans l’application, ce qui a permis d’obtenir le message de succès.

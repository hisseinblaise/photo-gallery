# Premiers pas avec Ionic : créer une application mobile simple

## Étape 1 : Installer le JDK Java

Android nécessite Java.

Pour les SDK les plus récents, Java 17 fonctionne correctement.

sudo apt update

sudo apt install openjdk-17-jdk -y

Vérification :

java -version

---

## Étape 2 : Installer les outils de ligne de commande du SDK Android

Accédez aux outils de ligne de commande Android et téléchargez le fichier .zip Linux.

Extraire :

mkdir -p $HOME/Android/cmdline-tools

unzip commandlinetools-linux-*.zip -d $HOME/Android/cmdline-tools

mv $HOME/Android/cmdline-tools/cmdline-tools $HOME/Android/cmdline-tools/latest

---

## Étape 3 : Configurer les variables d’environnement

Modifier votre fichier ~/.bashrc ou ~/.zshrc :

export ANDROID_HOME=$HOME/Android

export PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH

Recharger :

source ~/.bashrc

---

## Étape 4 : Installer les packages SDK

Utiliser sdkmanager pour installer les outils requis :

sdkmanager --install "platform-tools" "build-tools;34.0.0" "platforms;android-34"

---

## etape 5 : la suppression des dossiers

Avant d'installer gradle ou de faire ionic build, il faut d'abord supprimer les dossiers www, Android et ios.

## Étape 6 : Installer Gradle

Vous pouvez installer Gradle globalement ou laisser Capacitor utiliser le wrapper. Pour une installation globale :

sudo apt install gradle -y

Vérification :

gradle -v
*---

## Étape 7 : Préparer le projet Ionic

Dans votre projet Ionic :

### Générer les ressources web

ionic build

### Ajouter la plateforme Android

ionic cap add android

### Synchroniser les modifications

ionic cap copy

---

## Étape 8 : Générer l'APK sans Android Studio

Accédez au dossier du projet Android :

cd android

./gradlew assembleDebug

Votre APK se trouvera dans :

android/app/build/outputs/apk/debug/app-debug.apk

Pour générer une version (pour Google Play) :

./gradlew assembleRelease

---
## Étape 9 : Exécuter sur un appareil (facultatif)

Activez le débogage USB sur votre téléphone, puis connectez-le en USB :

adb devices # assurez-vous que votre téléphone s'affiche

adb install -r app-debug.apk # adb install -r ./app/build/outputs/apk/debug/app-debug.apk

---

## etape 10 differentes pages de l'application

J'ai utilisé Adobe illustrator pour realiser la maquette.


<img width="1080" height="610" alt="image" src="https://github.com/user-attachments/assets/58ee8eb8-0b8d-4b2c-9238-ff3cbc9976ab" />


---
## etape 11 Perspectives 


Il y'a des amélioration à effectier que bientôt, je vais le faire inchallah.


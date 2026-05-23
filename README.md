# LAB 8 - Threads, AsyncTask et Handler

Application Android native développée en Java permettant de démontrer l’exécution de traitements longs sans bloquer l’interface utilisateur (UI Thread).

Cette application illustre l’utilisation de :

- Thread avec Runnable
- AsyncTask
- Handler
- post() et postDelayed()
- mise à jour sécurisée de l’interface graphique

---

# Objectif du laboratoire

Comprendre comment :

- exécuter des tâches longues en arrière-plan ;
- garder l’interface utilisateur fluide ;
- communiquer entre un thread secondaire et le thread principal ;
- mettre à jour les composants UI sans provoquer d’erreurs Android.

---

# Fonctionnalités

## Exécution avec Thread + Runnable
- Lance une tâche simulée dans un thread secondaire
- Met à jour la barre de progression progressivement

## Exécution avec AsyncTask
- Exécution d’un traitement en arrière-plan
- Utilisation de :
  - onPreExecute()
  - doInBackground()
  - onProgressUpdate()
  - onPostExecute()

## Handler
- Communication entre thread secondaire et UI Thread
- Mise à jour sécurisée des composants graphiques

## Vérification de réactivité UI
- Bouton Toast immédiat
- Permet de vérifier que l’application ne se bloque pas

## Barre de progression
- ProgressBar mise à jour dynamiquement
- Affichage du pourcentage d’avancement

---

# Technologies utilisées

- Java
- Android Studio
- XML
- Thread
- Runnable
- AsyncTask
- Handler
- Material Design

---

# Architecture du projet

```text
Lab8Threads/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/lab8threads/
│   │   │   │   ├── MainActivity.java
│   │   │   │   ├── MyAsyncTask.java
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_main.xml
│   │   │   │   ├── values/
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   ├── themes.xml

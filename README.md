# Lab 10 - Navigation Drawer Demo Android

# Navigation Drawer Demo

## Présentation

Ce projet est une application Android simple réalisée avec Android Studio.  
L’objectif est de créer une application contenant un menu latéral appelé Navigation Drawer, permettant d’afficher plusieurs fragments.

L’application contient trois écrans principaux :

- Un fragment avec un fond bleu.
- Un fragment avec un fond rose.
- Un fragment de type liste contenant les éléments Item 1 jusqu’à Item 10.

Le projet a été testé sur un émulateur Pixel 5 dans Android Studio.

## Technologies utilisées

- Android Studio
- Java
- XML
- Navigation Drawer
- Fragment
- ListFragment
- Vector Asset
- Pixel 5 Emulator

## Structure du projet

```
AndroidNavigationDrawer/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/example/navigationdrawer/
│           │       ├── MainActivity.java
│           │       ├── BlankFragment.java
│           │       ├── BlankFragment2.java
│           │       └── FragmentList.java
│           │
│           └── res/
│               ├── layout/
│               │   ├── activity_main.xml
│               │   ├── content_main.xml
│               │   ├── fragment_blank.xml
│               │   └── fragment_blank2.xml
│               │
│               ├── menu/
│               │   └── activity_main_drawer.xml
│               │
│               └── drawable/
│                   ├── ic_home_xml.xml
│                   ├── ic_dashboard_xml.xml
│                   └── ic_list_xml.xml
```


## Captures d’écran

### 1. Création du projet Android

Cette capture montre la sélection du modèle Navigation Drawer Activity dans Android Studio.

<img width="800" height="598" alt="image" src="https://github.com/user-attachments/assets/6fe9cc51-ca5a-495c-86e2-edee7298afbc" />


### 2. Création des icônes avec Vector Asset

Cette image montre la fenêtre Configure Vector Asset utilisée pour choisir et créer les icônes du menu.

<img width="806" height="596" alt="image" src="https://github.com/user-attachments/assets/da2210e9-4f1e-4469-b58f-29fa654904fd" />


### 3. Création d’un fragment

Cette capture montre le chemin utilisé pour créer un fragment Blank.

<img width="988" height="602" alt="image" src="https://github.com/user-attachments/assets/1f41005f-c176-468d-83ba-2dfff1e2d5db" />


### 4. Configuration du fragment

Cette image présente la configuration du fragment avec son nom, son layout XML et le langage Java.

<img width="743" height="595" alt="image" src="https://github.com/user-attachments/assets/b4b9ad26-b895-47a1-98c7-e2d52866844d" />


### 5. Affichage du premier fragment

Le premier fragment affiche un écran bleu avec le texte Hello blank fragment.

<img width="313" height="499" alt="image" src="https://github.com/user-attachments/assets/7997844d-66df-4f75-a230-76685f45e8ce" />


### 6. Affichage du deuxième fragment

Le deuxième fragment affiche un écran rose avec le même menu supérieur et le bouton flottant.

<img width="270" height="502" alt="image" src="https://github.com/user-attachments/assets/66fcebf1-cfc3-4b34-a793-b6829ef6294a" />


### 7. Affichage du ListFragment

Le troisième fragment affiche une liste simple contenant les éléments Item 1 jusqu’à Item 10.

<img width="261" height="492" alt="image" src="https://github.com/user-attachments/assets/b23abb0a-a128-4fc8-9cd3-675fa1902937" />


## Fonctionnement de l’application

Le menu latéral contient trois éléments.  
Chaque élément permet d’afficher un fragment différent dans la zone principale de l’application.

Le conteneur utilisé pour afficher les fragments est un FrameLayout.

Quand l’utilisateur clique sur un élément du menu, l’application remplace le fragment actuel par le fragment choisi.

Exemple de fonctionnement :

getSupportFragmentManager()
        .beginTransaction()
        .replace(R.id.content, selectedFragment)
        .commit();

## Écrans disponibles

| Élément du menu | Fragment affiché | Description |
|---|---|---|
| Fragment 1 | BlankFragment | Écran avec fond bleu |
| Fragment 2 | BlankFragment2 | Écran avec fond rose |
| Fragment List | FragmentList | Liste avec Item 1 jusqu’à Item 10 |

## Résultat final

À la fin du projet, l’application permet de :

- Ouvrir un menu latéral.
- Naviguer entre plusieurs fragments.
- Afficher un écran bleu.
- Afficher un écran rose.
- Afficher une liste de 10 éléments.
- Tester l’application sur un émulateur Pixel 5.

## Conclusion

Ce projet permet de comprendre le principe du Navigation Drawer dans Android.  
Il montre aussi comment utiliser les fragments pour organiser plusieurs écrans dans une même application mobile.

---
title: "Parcourir l'arborescence de fichiers"
description: "Apprendre à utiliser un terminal sous Linux pour interagir avec les fichiers et les dossiers"
show_toc: true
---

## Introduction

![Photo d'une console Debian en perspective](images/console-linux-terminal.jpg)

## 🎯 Objectifs

- ✅ Comprendre ce qu'est un terminal
- ✅ Utiliser des commandes de base telles que "pwd, cd, ls, man, ..."

## 📖 Définition

La ligne de commande Linux est une interface texte pour un ordinateur.

Souvent appelée shell, terminal, console, invite ou divers autres noms, elle peut donner l'impression d'être complexe et déroutante à utiliser de prime abord.

Tu te retrouves devant un écran noir avec un petit curseur qui clignote et si tu es habitué à utiliser une interface graphique ça peut faire peur :).

Mais ne t'inquiète pas, on va apprendre à ne plus avoir peur en effectuant quelques actions simples et malgré tout indispensables.

## 📖 Un peu d'histoire

Le premier OS à avoir marqué de son empreinte l'histoire de l'informatique est apparu en **1969** sous le nom d'UNIX.

Il a été conçu pour fonctionner comme un système multi-utilisateurs sur des ordinateurs centraux, les utilisateurs s'y connectant à distance via des **terminaux** individuels.

Ces terminaux étaient assez basiques par rapport aux normes modernes : juste un clavier et un écran, sans pouvoir exécuter des programmes localement.

L'idée de leur usage étant simple : envoyer simplement des frappes clavier au serveur et afficher toutes les données reçues à l'écran. En gros : envoyer du texte / recevoir du texte.

Comparé à tout ce qui est graphique, le texte est très peu gourmand en ressources. Sur des machines des années 1970, exécutant des centaines de terminaux avec des performances largement en dessous de ce que nous pouvons avoir de nos jours et sur des connexions réseau extrêmement lentes (selon les normes actuelles), les utilisateurs étaient malgré ces aspects en mesure d'interagir avec les programmes rapidement et efficacement.

Les commandes ont également été très concises pour réduire le nombre de frappes nécessaires, accélérant ainsi encore plus l'utilisation du terminal. Cette rapidité et cette efficacité sont l'une des raisons pour lesquelles cette interface texte est encore largement utilisée aujourd'hui.

**Terminal**

La page Wikipedia sur le terminal (informatique) permet d'en apprendre un peu plus sur cette notion ancienne mais ayant encore un impact fort sur l'informatique d'aujourd'hui.

[https://fr.wikipedia.org/wiki/Terminal_(informatique)](https://fr.wikipedia.org/wiki/Terminal_(informatique))
{:.alert-info}

## 📖 Comment accéder à un terminal depuis un ordinateur sous Linux

Sur un système Linux, soit tu arrives directement sur la ligne de commande soit tu as une interface graphique (kde, gnome, xfce, ..) sur laquelle tu dois forcément avoir un terminal installé par défaut.

Celui-ci peut porter différents noms et pour cette ressource on va utiliser une machine sous Ubuntu où le terminal s'appelle.. roulement de tambour 🥁... : `Terminal` !

Tu peux le trouver facilement en faisant une recherche via le menu des applications.

![](images/recherche-application-terminal.jpeg)

On clique dessus et voici ce qui doit s'afficher :

![](images/fenetre-terminal-ubuntu.jpeg)

Simple non ? :)

Passons à la suite.

## 💻 Premières commandes

Maintenant que nous avons notre terminal ouvert, on va pouvoir lancer une première commande.

Comme tu as pu voir sur la capture précédente, il y a des informations comme le nom utilisateur et le nom de l'hôte.  
Mais où se trouve-t-on dans l'arborescence ? Quel est le répertoire courant ?

Pour cela, on va lancer la commande suivante :

```sh
pwd
```

Cela doit nous renvoyer :

![](images/commande-pwd.jpeg)

On se trouve donc dans ce qu'on appelle la *home* de notre utilisateur : son répertoire de travail personnel, celui dans lequel il a tous les droits (création, modification, suppression).

`/home/<user>` se trouve être, dans la majorité des cas, le répertoire par défaut lorsqu'un compte `<user>` est créé mais cela peut être personnalisé et placé en dehors du répertoire `/home`. L'usage qui est fait depuis quelques années veut ce comportement par défaut mais ce n'est pas une convention ou une norme !

Maintenant que l'on sait où l'on se trouve, on va se déplacer. Cela peut être réalisé avec la commande `cd` (change directory).

On va par exemple se déplacer à la racine de notre système, le répertoire qui contient tous les autres, plus communément appelé `/` :

```sh
cd /
```

Sur Linux, `/` sert de séparateur pour les répertoires, à l'instar de Windows qui utilise `\`.
{:.alert-info}

On va maintenant lister l'ensemble des fichiers et répertoires présents dans le répertoire courant à l'aide de la commande `ls`, qui signifie listing :

```sh
ls
```

En faisant comme suit, si tu as bien suivi la précédente commande, tu devrais avoir le listing des répertoires et/ou fichiers contenus à la racine. Si ce n'est pas le cas, tu peux aussi explicitement indiquer là où tu veux que le listing soit fait :

```sh
ls /
```

Que ce soit cette méthode ou la précédente, tu devrais avoir sensiblement comme ma capture ci-dessous :

![](images/commande-ls-racine.jpeg)

Cela te permet d'avoir un aperçu plus ou moins lisible des répertoires et fichiers qui se trouvent à la racine de ton système.

Autre aspect intéressant des commandes du type `ls`, c'est qu'elles acceptent des options pour, par exemple, augmenter le confort de lisibilité. On va donc utiliser des options pour rendre le listing des répertoires et fichiers un peu plus détaillé et malgré tout plus lisible :

```sh
ls -ahl
```

Ce qui va te renvoyer à peu près ceci :

![](images/commande-ls-ahl.jpeg)

Tu vois que le niveau de détail est un peu plus poussé, notamment on y voit les droits, le propriétaire, la taille et surtout le listing n'est plus en ligne mais en colonne.

Pour comprendre la signification des options que tu viens de saisir dans ton terminal, il existe une commande permettant d'afficher les options. Celle-ci est appelée `man`, pour "manuel". Voyons ce que cela donne pour notre commande `ls` :

```sh
man ls
```

Tu devrais voir ceci (image tronquée) :

![](images/commande-man-ls.jpeg)

Quelques explications sur la commande `ls -ahl` :

- `-a` ou `--all` : signifie qu'on veut voir apparaître également les fichiers "cachés" (dont le nom commence par un .)
- `-h` ou `--human-readable` : permet d'afficher les tailles des fichiers en octets (ou multiples : ko, mo, go...) plutôt qu'en nombre de blocs
- `-l` : affichage en mode "liste" (ce que j'ai appelé en colonne)

Il existe une version en ligne du contenu renvoyé par la commande `man` que je t'invite à consulter si tu ne trouves pas cela très pratique depuis ton terminal : [Linux manual page](https://man7.org/linux/man-pages/index.html).
{:.alert-info}

On va retourner dans le répertoire par défaut de notre utilisateur :

```sh
cd ~
```

Et là tu dois te dire "mais il ne met pas /home/`<user>` .. il a mis un tilde ?". En effet, c'est un raccourci ! Le caractère "~" représente le répertoire "home" de l'utilisateur connecté.

Une fois dans ce répertoire, nous allons créer un fichier vide de contenu. Pour ça, il existe une commande qui se nomme `touch` :

```sh
touch fichier_vide.txt
```

Cela crée donc un fichier vierge de contenu, appartenant à ton compte utilisateur courant.

On va lui injecter du contenu :

```sh
echo "contenu" > fichier_vide.txt
```

Si tu veux t'assurer que ton fichier_vide.txt a bien du contenu dorénavant, il existe une commande pour ça :

```sh
cat fichier_vide.txt
```

Voici le résultat :

![](images/commande-cat.jpeg)

La commande `cat` est l'une des commandes Linux de base qui te sera fortement utile.

Elle tire son nom du mot concaténer (concatenate en anglais) et te permet de créer, de fusionner ou d'imprimer du contenu à l'écran ou vers un autre fichier.

Et tu vas me dire : "mais mon fichier n'est plus vide maintenant ? alors qu'il se nomme toujours fichier_vide.txt !!!".

Pas de problème, on va le renommer avec une commande peu banale pour ce type d'opération puisqu'il s'agit de `mv` qui signifie "move". Cette commande, en plus de te permettre de déplacer un fichier d'un répertoire à un autre, permet également de renommer un fichier :

```sh
mv fichier_vide.txt fichier_plein.txt
```

---

## ☝️ Résumé

Le terminal Linux est un moyen rapide d'interagir avec les fichiers et les dossiers.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "La commande `cd` sert à ?", "options": ["lancer la lecture d'un cd audio", "changer de disque de stockage", "changer de répertoire"], "correct": 2}, {"question": "Quelle commande te permet d'afficher le listing d'un répertoire ?", "options": ["rm -rf /", "list", "ls"], "correct": 2}, {"question": "Comment faire pour retrouver les informations de paramètres d'une commande sous Linux ?", "options": ["`commande` /help", "`commande` ?", "man `commande`"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

Si tu as bien compris le principe des commandes que l'on a vues ici, principalement `cd`, `ls` et `cat`, tu peux maintenant installer un petit jeu en suivant le processus suivant :

1. Télécharge le script [install.sh](https://github.com/WildCodeSchool/ASD_Resources/raw/main/Quests_resources/install.sh) dans un répertoire de travail de ton système ou ta VM Ubuntu (peu importe la version, idéalement la dernière en date)
2. Ouvre ton terminal dans le répertoire où se trouve le script et autorise son exécution avec la commande suivante :

   ```sh
   chmod +x install.sh
   ```

   Une bonne pratique serait de vérifier que le script ne contient aucun code malveillant avant de l'exécuter.  
   Il s'agit ici d'un script bash et tu peux en profiter pour le parcourir afin de poursuivre dès maintenant ta découverte des possibilités de ce shell.
   {:.alert-warning}

3. Lance le script d'installation et suis les instructions à l'écran :

   ```sh
   ./install.sh
   ```

### 🧐 Critères de réussite

- Les commandes que tu as utilisées dans le terminal t'ont permis de trouver le trésor

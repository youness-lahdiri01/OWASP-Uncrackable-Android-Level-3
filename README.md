# Cracker OWASP Uncrackable Android Level 3

## Description
Ce laboratoire a pour objectif d’analyser et comprendre les mécanismes de protection avancés d’une application Android sécurisée (OWASP Uncrackable Level 3), incluant les protections natives, anti-debug, anti-tampering et vérification d’intégrité.

L’objectif est d’apprendre les techniques d’analyse statique et dynamique utilisées en sécurité mobile.

---

## Objectifs d’apprentissage
À la fin de ce lab, vous serez capable de :

- Décompiler et analyser une APK Android
- Comprendre et modifier du code Java et Smali
- Analyser une bibliothèque native `.so`
- Identifier les mécanismes anti-debug et anti-tamper
- Comprendre une logique de vérification de mot de passe côté natif
- Utiliser des outils d’analyse comme Jadx, apktool et Ghidra

---

## Prérequis

- Android Studio installé
- Jadx-GUI
- apktool
- Ghidra
- Un appareil Android ou émulateur
- Connaissances de base en Java et architecture Android

---

## Étape 1 : Analyse statique avec Jadx-GUI

- Ouvrir l’APK dans Jadx-GUI
- Explorer les classes Java principales
- Identifier la logique de vérification côté application
- Repérer les fonctions liées à la sécurité (root check, tampering check)

---

## Étape 2 : Décompilation avec apktool

- Décompiler l’APK pour obtenir les fichiers Smali
- Analyser la structure du projet
- Localiser les contrôles de sécurité dans le code Smali
- Préparer l’application pour modification

---

## Étape 3 : Patch Smali

- Identifier les conditions de détection de modification ou root
- Modifier la logique conditionnelle dans les fichiers Smali
- Neutraliser les vérifications de sécurité (tamper detection / root detection)
- Recompiler et signer l’APK modifiée

---

## Étape 4 : Analyse de la librairie native avec Ghidra

- Charger `libuncrackable3.so` dans Ghidra
- Analyser les fonctions natives principales
- Identifier les protections anti-debug et anti-Frida
- Comprendre les appels JNI entre Java et natif

---

## Étape 5 : Analyse de la logique native

- Étudier la fonction de vérification du mot de passe
- Comprendre l’utilisation d’opérations XOR et transformations byte par byte
- Identifier les entrées utilisateur et leur traitement natif
- Suivre le flux complet de validation jusqu’au résultat final

---

## Résultat attendu

À la fin du laboratoire, l’application ne doit plus bloquer l’accès et vous devez être capable de comprendre comment le mot de passe est validé au niveau natif.

---

## Conclusion

Ce lab permet de comprendre en profondeur :

- Les limites de la sécurité côté client Android
- L’importance des vérifications natives
- Les techniques courantes de protection et leur contournement en environnement de test

Ce type d’analyse est essentiel pour les audits de sécurité mobile et le reverse engineering éthique.

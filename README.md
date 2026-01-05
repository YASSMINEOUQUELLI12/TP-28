# 🧪 TP 28 — SonarQube (Local)  
## Analyse d’un projet Java Maven, Quality Gate & Issues

Ce TP a pour objectif d’apprendre à utiliser **SonarQube en local** pour analyser un projet **Java Maven**, comprendre les **Quality Gates**, et interpréter les **issues** détectées (bugs, vulnérabilités, code smells, duplications, etc.).

---

## 🎯 Objectifs pédagogiques

À la fin du TP, vous serez capable de :

- Installer et lancer **SonarQube en local**
- Lier un projet Java Maven avec SonarQube
- Exécuter une analyse statique de code
- Lire et interpréter :
  - Quality Gate
  - Bugs & Vulnerabilities
  - Code Smells
  - Duplications
  - Coverage (si tests)
- Corriger des issues et relancer une analyse

---

## 🛠️ Prérequis

### Outils nécessaires

- Java 11+  
- Maven 3.x  
- SonarQube Community Edition (téléchargée localement)  
- Un projet Java Maven simple (Spring Boot ou console)

---
<img width="1920" height="1069" alt="image" src="https://github.com/user-attachments/assets/cb305c73-fdd0-4093-8e5d-e9ce1cc8f9f6" />

## 🚀 Étape 1 — Démarrer SonarQube en local

Télécharger SonarQube Community depuis le site officiel, puis extraire l’archive.

Dans le dossier `bin/` correspondant à votre OS :

```bash
./sonar.sh start        # Linux / Mac
StartSonar.bat          # Windows

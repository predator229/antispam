<p align="center">
  <img src=".github/assets/banner.png" alt="antispam : détection de SMS frauduleux" width="100%">
</p>

<p align="center">
  <b>Français</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-a97ff2?style=flat-square&logo=python&logoColor=white&labelColor=140f24" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-for%C3%AAt%20al%C3%A9atoire-22d3ee?style=flat-square&logo=scikitlearn&logoColor=white&labelColor=140f24" alt="scikit-learn">
  <img src="https://img.shields.io/badge/NLTK-TF--IDF-f4f4f5?style=flat-square&labelColor=140f24" alt="NLTK">
  <img src="https://img.shields.io/badge/projet-de%20master-a97ff2?style=flat-square&labelColor=140f24" alt="Projet de master">
</p>

<h3 align="center">Un SMS suspect ? On le colle, la machine dit s'il est légitime, publicitaire ou piégé.</h3>

---

## L'histoire

Le *smishing*, c'est l'hameçonnage par SMS : un faux colis, une fausse banque, un lien qui vole des identifiants. Pendant son master en sécurité informatique, Damien a construit un outil qui reçoit un message, le traduit en anglais, le nettoie, puis le classe en trois familles : **ham** (message légitime), **spam** (publicité) ou **smishing** (tentative d'hameçonnage). La réponse arrive avec des statistiques et des nuages de mots qui comparent le message au jeu d'entraînement.

## Aperçu

<p align="center"><img src=".github/assets/speed-check.jpg" alt="L'écran Speed Check" width="90%"></p>

<sub>L'interface servie en local, sans le serveur d'analyse.</sub>

## Comment ça marche

```mermaid
flowchart TD
    U["Page web<br/>index.html"] -->|"POST JSON<br/>type speed-check"| S["Serveur HTTP<br/>port 12345"]
    S --> Q{"Ticket libre ?"}
    Q -->|non| W["Réponse : patienter,<br/>temps d'attente estimé"]
    Q -->|oui| T["Traduction<br/>en anglais"]
    T --> P["Nettoyage NLTK<br/>lemmes, mots vides"]
    P --> M1["Modèle texte<br/>TF-IDF + forêt aléatoire"]
    P --> M2["Modèle statistique<br/>caractères, mots, phrases"]
    M1 --> R["Moyenne arrondie<br/>ham · spam · smishing"]
    M2 --> R
    R --> V["Résultat + nuages de mots<br/>+ histogrammes"]
    V --> U
```

- **Deux avis valent mieux qu'un.** Un premier modèle lit le texte (TF-IDF sur 3 000 termes), un second ne regarde que la forme (nombre de caractères, de mots, de phrases). Leurs prédictions sont moyennées puis arrondies vers une des trois familles.
- **Taille d'arbre choisie automatiquement.** Au démarrage, plusieurs tailles de forêt sont testées et celle qui fait le moins d'erreurs sur un jeu de validation est retenue.
- **File d'attente.** Le serveur distribue au plus 10 tickets et limite les analyses simultanées ; au-delà, il répond avec un temps d'attente estimé.
- **Rapport PDF.** La page peut exporter le résultat en PDF (jsPDF, html2canvas).

## État du projet

Seul le mode **Speed Check** (un message) est branché de bout en bout. Les onglets *History*, *Profil Analise* et *Full discursion check* existent dans l'interface et dans le format des requêtes, mais leur traitement côté serveur n'a pas été écrit.

## Lancer

Le jeu de données n'est pas versionné : il faut un fichier `sms_datasets/sms_dataset.csv` avec les colonnes `label` (`ham`, `spam`, `smishing`) et `message`.

```bash
pip install numpy pandas seaborn matplotlib nltk wordcloud scikit-learn googletrans
mkdir -p visualizations          # évite la génération des graphiques du jeu de données au premier lancement
python server_and_analyser.py    # écoute sur le port 12345 de la machine
```

Puis ouvrir `index.html` dans un navigateur, sur la même machine ou le même réseau.

## Structure

```
server_and_analyser.py   préparation du jeu, entraînement, serveur HTTP
index.html               interface (onglets, envoi, affichage, export PDF)
style.css, assets/       styles et fonds
```

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Conçu et développé par <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Bénin</sub>
</p>

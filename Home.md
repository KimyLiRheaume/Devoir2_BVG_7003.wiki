# Bienvenue sur le wiki Devoir2_BVG_7003 !

## Projet de Pipeline GBS

### Introduction
Bienvenue dans le projet de pipeline GBS ! Ce projet est conçu pour traiter des données génomiques en utilisant une série d'outils bioinformatiques. Le pipeline gère des tâches telles que la démultiplexage, le contrôle de qualité, le découpage, l'alignement et l'appel de variantes.

### Table des matières
- Introduction
- Installation
- Structure du pipeline
- Contribution
- Licence

### Installation
Pour configurer le pipeline, suivez ces étapes :

1. Clonez le dépôt :
   ```bash
   git clone https://github.com/KimyLiRheaume
   cd Devoir2_BVG_7003
Installez les dépendances requises :

sudo apt-get install bwa samtools bcftools fastqc cutadapt
Assurez-vous d'avoir les scripts et outils nécessaires dans les répertoires corrects.

Structure du pipeline
Le pipeline est organisé dans les répertoires suivants :

├── Data/                   # Fichiers d'entrée (FASTQ, codes-barres, génome de référence)
├── Résultats/              # Résultats générés par le pipeline
├── Script/                 # Script principal du pipeline
├── Logs/                   # Fichiers journaux pour chaque étape
└── README.md               # Documentation du pipeline
***


# Étapes détaillées
* Démultiplexage : Utilise sabre pour séparer les lectures en fonction des codes-barres.
* Contrôle de qualité : Exécute FastQC avant et après le découpage.
* Découpage : Utilise cutadapt pour découper les adaptateurs et les bases de faible qualité.
* Alignement : Aligne les lectures sur le génome de référence en utilisant bwa.
* Appel de variantes : Appelle les variantes en utilisant samtools et bcftools.
* Contribution

Afin de faciliter l'utilisation du pipeline, vous pouvez utilisez un serveurs informatiques tel que Manitou (Institut de Biologie Intégrative et des Systèmes) pour les travaux bio-informatiques particulièrement gourmands en mémoire et en temps. 

***
_Nous accueillons les contributions ! Pour contribuer :_

1. Forkez le dépôt.
1. Créez une nouvelle branche :
1. git checkout -b feature-branch
1. Apportez vos modifications.
1. Validez vos modifications :
1. git commit -am 'Ajouter une nouvelle fonctionnalité'
1. Poussez vers la branche :
1. git push origin feature-branch
1. Créez une nouvelle Pull Request.



N'hésitez pas à personnaliser ce modèle pour mieux correspondre aux spécificités de votre projet. Si vous avez besoin de sections plus détaillées ou d'informations supplémentaires, faites-le moi savoir !


Cela devrait être prêt à être utilisé dans votre wiki GitHub. Si vous avez besoin d'autres ajustements, n'hésitez pas à me le dire !
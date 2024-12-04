Voici la documentation complète avec les dépendances ajoutées au début du wiki, suivie de toutes les étapes et informations pertinentes pour chaque phase du pipeline.

---

# **Pipeline Universel pour l'Appel de Variants**

## **Introduction**  
Ce pipeline automatisé permet de traiter des données de séquençage brut jusqu’à l’obtention de fichiers de variants appelés. Il comprend plusieurs étapes, chacune ayant pour but de transformer et analyser les données brutes pour produire un fichier de variants fiable. Chaque étape est documentée avec des descriptions détaillées des actions effectuées, des erreurs possibles et des solutions pour le dépannage.

## **Dépendances**  
Avant de commencer à exécuter ce pipeline, vous devez vous assurer que les outils suivants sont installés et accessibles :

- **SABRE** : Utilisé pour le démultiplexage des séquences à l’aide des codes-barres.
- **FastQC** : Utilisé pour la vérification de la qualité des données brutes avant et après le trimming.
- **Cutadapt** : Utilisé pour enlever les adaptateurs et séquences indésirables des lectures.
- **BWA (Burrows-Wheeler Aligner)** : Utilisé pour l’alignement des séquences sur le génome de référence.
- **Samtools** : Utilisé pour convertir et manipuler les fichiers SAM et BAM, ainsi que pour l’indexation.
- **BCFtools** : Utilisé pour appeler des variants (SNPs, indels) à partir des fichiers BAM.

**Modules nécessaires :**  
Les modules suivants doivent être chargés dans votre environnement :

```bash
module load sabre
module load fastqc
module load cutadapt
module load bwa
module load samtools
module load bcftools
```

Ces outils doivent être installés et configurés dans votre environnement de travail, sinon le pipeline échouera.

---

## **1. Chargement des modules nécessaires**
### **Description**  
Charge les outils nécessaires au traitement des données : Sabre, FastQC, Cutadapt, BWA, Samtools, et BCFtools.

### **Code**

```bash
module load sabre
module load fastqc
module load cutadapt
module load bwa
module load samtools
module load bcftools
```

### **Actions**  
1. Charge les modules à partir de l’environnement système.
2. Assure la disponibilité des outils pour les étapes suivantes.

### **Erreurs possibles et solutions**  
1. **Module introuvable**  
   - Cause : Module non installé ou configuration incorrecte.  
   - Solution : Vérifiez la configuration des modules et installez les outils manquants.

---

## **2. Préparation des répertoires et vérification des fichiers**
### **Description**  
Configure les répertoires nécessaires et vérifie la disponibilité des fichiers d'entrée. 

### **Code**

```bash
SCRIPT_DIR=$(cd "$(dirname "$0")" && pwd)
DATA_DIR="$SCRIPT_DIR/../Data"
LOG_DIR="$SCRIPT_DIR/../Logs"
mkdir -p "$LOG_DIR"

if [ ! -d "$DATA_DIR" ]; then
    echo "ERREUR: Répertoire de données introuvable: $DATA_DIR" | tee -a "$LOG_DIR/errors.log"
    exit 1
fi
```

### **Actions**  
1. Définit les chemins des répertoires et fichiers.  
2. Crée un répertoire `Logs` pour enregistrer les erreurs et journaux.  
3. Vérifie si le répertoire `Data` existe.

### **Erreurs possibles et solutions**  
1. **Répertoire manquant**  
   - Cause : Répertoire `Data` inexistant ou mal nommé.  
   - Solution : Créez manuellement le répertoire ou corrigez son emplacement.

---

## **3. Localisation des fichiers requis**
### **Description**  
Identifie les fichiers nécessaires au pipeline : FASTQ, barcodes, et génome de référence.

### **Code**

```bash
INPUT_FASTQ=$(find "$DATA_DIR" -type f -name "*.fq.gz" | head -n 1)
BARCODE_FILE=$(find "$DATA_DIR" -type f -name "*.txt" | head -n 1)
REF_GENOME=$(find "$DATA_DIR" -type f -name "*.fa.gz" | head -n 1)

if [ -z "$INPUT_FASTQ" ]; then
    echo "ERREUR: Aucun fichier FASTQ (*.fq.gz) trouvé dans $DATA_DIR." | tee -a "$LOG_DIR/errors.log"
    exit 1
fi
if [ -z "$BARCODE_FILE" ]; then
    echo "ERREUR: Aucun fichier de barcodes (*.txt) trouvé dans $DATA_DIR." | tee -a "$LOG_DIR/errors.log"
    exit 1
fi
if [ -z "$REF_GENOME" ]; then
    echo "ERREUR: Aucun fichier de génome de référence (*.fa.gz) trouvé dans $DATA_DIR." | tee -a "$LOG_DIR/errors.log"
    exit 1
fi
```

### **Actions**  
1. Utilise `find` pour localiser les fichiers requis dans le répertoire `Data`.  
2. Vérifie la présence des fichiers et arrête le script si un fichier est manquant.

### **Erreurs possibles et solutions**  
1. **Fichier introuvable**  
   - Cause : Fichiers absents ou mal nommés.  
   - Solution : Vérifiez les noms et la structure du répertoire.

---

## **4. Décompresser et indexer le génome de référence**
### **Description**  
Décompresse le fichier de génome de référence (si nécessaire) et l’indexe pour les alignements.

### **Code**

```bash
if [[ "$REF_GENOME" == *.gz ]]; then
    log_and_check "gunzip -c $REF_GENOME | bgzip > ${REF_GENOME%.gz}.bgz" \
        "Échec de la décompression du génome de référence"
    REF_GENOME="${REF_GENOME%.gz}.bgz"
fi

if [ ! -f "$REF_GENOME.bwt" ]; then
    log_and_check "bwa index $REF_GENOME" "Échec de l'indexation du génome de référence."
fi
```

### **Actions**  
1. Décompresse le génome de référence avec `gunzip`.  
2. Utilise `bwa index` pour créer les fichiers nécessaires à l’alignement.

### **Erreurs possibles et solutions**  
1. **Échec de la décompression**  
   - Cause : Fichier corrompu.  
   - Solution : Téléchargez de nouveau le fichier.  
2. **Échec de l’indexation**  
   - Cause : Génome de référence incorrect ou endommagé.  
   - Solution : Vérifiez l’intégrité du fichier.

---

## **5. Démultiplexage avec Sabre**
### **Description**  
Démultiplexage des séquences en utilisant un fichier de codes-barres. Cette étape sépare les lectures en fonction des codes-barres présents dans le fichier de barcodes.

### **Code**

```bash
log_and_check "sabre se -f $INPUT_FASTQ -b $BARCODE_FILE -u $BASE_DIR/unknown.fastq" \
    "Échec du démultiplexage avec sabre"
```

### **Actions**  
1. Exécute `sabre se` pour séparer les lectures basées sur les barcodes.  
2. Crée un fichier pour les lectures qui ne correspondent à aucun barcode.

### **Erreurs possibles et solutions**  
1. **Échec du démultiplexage**  
   - Cause : Barcode mal formaté ou données corrompues.  
   - Solution : Vérifiez la structure du fichier de barcodes et l'intégrité des données.

---

## **6. Analyse FastQC avant et après trimming**
### **Description**  
FastQC analyse la qualité des lectures brutes avant et après l'étape de trimming. Il produit des rapports sur la qualité, les adaptateurs, la distribution de la longueur des lectures, etc.

### **Code**

```bash
log_and_check "fastqc -o $BASE_DIR/fastqc_pre_trim $INPUT_FASTQ" \
    "Échec de l'analyse FastQC avant trimming"

log_and_check "fastqc -o $BASE_DIR/fastqc_post_trim $TRIMMED_FASTQ" \
    "Échec de l'analyse FastQC après trimming"
```

### **Actions**  
1. Exécute `fastqc` pour analyser la qualité des séquences avant et après trimming.

### **Erreurs possibles et solutions**  
1. **Problèmes de qualité de lecture**  
   - Cause : Mauvaise qualité des séquences.  
   - Solution : Vérifiez la qualité des lectures dans les rapports FastQC.

---

## **7. Trimming avec Cutadapt**
### **Description**  
Enlève les adaptateurs et les séquences indésirables des lectures.

### **Code**

```bash
TRIMMED_FASTQ="$BASE_DIR/trimmed_reads/$(basename "$INPUT_FASTQ" .fq.gz)_trimmed.fq.gz"
log_and_check "cutadapt -a AGATCGGAA -m 50 -o $TRIMMED_FASTQ $INPUT_FASTQ" \
    "Échec du trimming avec Cutadapt"
```

### **Actions**  
1. Utilise `cutadapt` pour enlever les adaptateurs et couper les lectures en fonction de la longueur spécifiée.

### **Erreurs possibles et solutions**  
1. **Échec de Cutadapt**  
   - Cause

 : Adaptateur incorrect ou mauvais format de données.  
   - Solution : Vérifiez la séquence d'adaptateur et le format des fichiers.

---

## **8. Alignement des lectures avec BWA**
### **Description**  
Aligne les lectures trimées sur le génome de référence à l'aide de l'outil BWA.

### **Code**

```bash
BAM_FILE="$BASE_DIR/aligned/$(basename "$TRIMMED_FASTQ" .fq.gz).bam"
log_and_check "bwa mem $REF_GENOME $TRIMMED_FASTQ | samtools view -Sb - > $BAM_FILE" \
    "Échec de l'alignement avec BWA"
```

### **Actions**  
1. Utilise `bwa mem` pour aligner les lectures sur le génome de référence.
2. Convertit la sortie en format BAM avec `samtools view`.

### **Erreurs possibles et solutions**  
1. **Échec de l'alignement**  
   - Cause : Problème avec le génome de référence ou format de fichier incorrect.  
   - Solution : Vérifiez la qualité du génome de référence et la sortie de `bwa mem`.

---

## **9. Conversion et tri des fichiers BAM avec Samtools**
### **Description**  
Trie et indexe le fichier BAM pour préparer l’appel de variants.

### **Code**

```bash
SORTED_BAM="$BASE_DIR/sorted_bams/$(basename "$BAM_FILE" .bam)_sorted.bam"
log_and_check "samtools sort -o $SORTED_BAM $BAM_FILE" \
    "Échec du tri du fichier BAM avec Samtools"

log_and_check "samtools index $SORTED_BAM" \
    "Échec de l'indexation du fichier BAM"
```

### **Actions**  
1. Trie le fichier BAM avec `samtools sort`.  
2. Crée un index pour le fichier BAM avec `samtools index`.

### **Erreurs possibles et solutions**  
1. **Problèmes de tri ou d'indexation**  
   - Cause : Fichier BAM corrompu ou de mauvaise qualité.  
   - Solution : Vérifiez la sortie de `samtools`.

---

## **10. Appel de variants avec BCFtools**
### **Description**  
Identifie les variants (SNPs, indels) à partir des fichiers BAM triés et indexés.

### **Code**

```bash
VARIANTS_VCF="$BASE_DIR/results/variants.vcf"
log_and_check "bcftools mpileup -Ou -f $REF_GENOME $SORTED_BAM | bcftools call -mv -Ov -o $VARIANTS_VCF" \
    "Échec de l'appel de variants avec BCFtools"
```

### **Actions**  
1. Exécute `bcftools mpileup` pour générer les informations sur les variants à partir des fichiers BAM.  
2. Appelle les variants avec `bcftools call` et les écrit dans un fichier VCF.

### **Erreurs possibles et solutions**  
1. **Problèmes avec les données de séquençage**  
   - Cause : Couverture ou qualité de lecture insuffisante.  
   - Solution : Examinez les rapports FastQC et ajustez la qualité des données.

---

## **11. Conclusion**
Ce pipeline génère un fichier VCF contenant les variants appelés après avoir traité les fichiers FASTQ bruts. Les fichiers intermédiaires sont organisés dans des répertoires dédiés, et les journaux sont enregistrés dans le répertoire `Logs` pour une traçabilité complète.

Si vous rencontrez des erreurs pendant l'exécution du pipeline, consultez les journaux pour diagnostiquer les problèmes. 

---

Souhaitez-vous que je génère un fichier PDF ou Markdown pour cette documentation complète ?
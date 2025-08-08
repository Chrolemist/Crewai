# CrewAI GPU Environment Setup Guide

En komplett guide för att sätta upp en optimal CrewAI-miljö med GPU-stöd i WSL2/Ubuntu.

## 📋 Innehåll
- [Förutsättningar](#förutsättningar)
- [Steg 1: Installera WSL2 och Ubuntu](#steg-1-installera-wsl2-och-ubuntu)
- [Steg 2: Installera Miniforge/Mamba](#steg-2-installera-miniforgemamba)
- [Steg 3: Skapa CrewAI-miljön](#steg-3-skapa-crewai-miljön)
- [Steg 4: Verifiera installationen](#steg-4-verifiera-installationen)
- [Användarguide](#användarguide)
- [Felsökning](#felsökning)

## 🔧 Förutsättningar

### Windows-systemkrav:
- **Windows 10 version 2004+** eller **Windows 11**
- **NVIDIA GPU** med uppdaterade drivrutiner
- **Virtualization** aktiverat i BIOS
- **Administrator-rättigheter**

### Installerade komponenter som behövs:
- NVIDIA GPU-drivrutiner (senaste versionen)
- Windows Terminal (rekommenderas)

## 🐧 Steg 1: Installera WSL2 och Ubuntu

### 1.1 Aktivera WSL
Öppna **PowerShell som Administrator** och kör:

```powershell
# Aktivera WSL och Virtual Machine Platform
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

# Starta om datorn
Restart-Computer
```

### 1.2 Sätt WSL2 som standard
Efter omstart, öppna PowerShell igen:

```powershell
# Sätt WSL2 som standardversion
wsl --set-default-version 2

# Installera Ubuntu (senaste LTS-versionen)
wsl --install -d Ubuntu

# Alternativt, installera från Microsoft Store:
# Sök efter "Ubuntu" i Microsoft Store och installera
```

### 1.3 Första Ubuntu-uppsättning
1. Starta Ubuntu från Start-menyn
2. Skapa användarkonto och lösenord
3. Uppdatera systemet:

```bash
sudo apt update && sudo apt upgrade -y
```

### 1.4 Verifiera WSL2-installation
I Windows PowerShell:

```powershell
# Kontrollera WSL-status
wsl --status
wsl --list --verbose
```

Du borde se:
- Standarddistribution: Ubuntu
- Standardversion: 2

## 🐍 Steg 2: Installera Miniforge/Mamba

### 2.1 Öppna WSL/Ubuntu
```powershell
# Från Windows PowerShell
wsl
```

### 2.2 Ladda ner och installera Miniforge
```bash
# Ladda ner Miniforge
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh

# Installera i tyst läge
bash Miniforge3-Linux-x86_64.sh -b

# Initialisera conda/mamba
~/miniforge3/bin/conda init

# Ladda om bash-konfiguration
source ~/.bashrc

# Ta bort installationsfilen (sparar diskutrymme)
rm Miniforge3-Linux-x86_64.sh
```

### 2.3 Verifiera Mamba-installation
```bash
# Kontrollera att mamba fungerar
mamba --version
conda --version

# Du borde se (base) i din prompt
```

## 🚀 Steg 3: Skapa CrewAI-miljön

### 3.1 Navigera till projektmappen
```bash
# Gå till din Windows-mapp (tillgänglig via /mnt/c/)
cd /mnt/c/Crewai
```

### 3.2 Skapa environment.yaml
Skapa filen `environment.yaml` med följande innehåll:

\`\`\`yaml
# Filnamn: environment.yaml
# SLUTGILTIG VERSION v7 (Conda-First-strategin)
name: crewai-gpu-linux
channels:
  - pytorch
  - conda-forge
  - nvidia
  - defaults
dependencies:
  # Grundläggande miljö
  - python=3.11
  - pip

  # Tunga paket och allt som finns på Conda
  - tensorflow=2.17.*
  - faiss-gpu
  - protobuf<5.0 # Kompatibilitet med TensorFlow och grpcio-tools
  - numpy
  - pandas
  - scikit-learn
  - matplotlib
  - seaborn
  - scipy
  - optuna
  - python-dotenv # Finns på conda-forge
  - beautifulsoup4 # Finns på conda-forge
  - psycopg2 # Finns på conda-forge
  - pymysql # Finns på conda-forge
  - qdrant-client # Finns på conda-forge
  - weaviate-client # Finns på conda-forge
  - pypdf # Finns på conda-forge
  - langchain # Finns på conda-forge
  - langchain-community # Finns på conda-forge
  - langchain-openai # Finns på conda-forge
  - langchain-text-splitters # Finns på conda-forge
  - llama-index # Finns på conda-forge
  - networkx # Finns på conda-forge

  # Pip används för paket som inte finns på Conda
  - pip:
      - protobuf<5.0
      - "crewai[tools]"  # CrewAI finns bara på PyPI
      # Installerar GraphRAG direkt från källan
      - git+https://github.com/microsoft/graphrag
      - "playwright[chromium]"
\`\`\`

### 3.3 Installera miljön med Mamba
```bash
# Skapa miljön (detta tar 10-30 minuter)
mamba env create -f environment.yaml

# Aktivera miljön
mamba activate crewai-gpu-linux
```

**Tips:** Installation kan ta lång tid. Det är normalt att den "hänger sig" under pip-installationen.

### 3.4 Installera Playwright-webbläsare
```bash
# Efter att miljön är aktiverad
playwright install chromium
```

## ✅ Steg 4: Verifiera installationen

### 4.1 Testa Python och paket
```bash
# Kontrollera Python-version
python --version  # Borde visa Python 3.11.x

# Testa TensorFlow GPU-stöd
python -c "import tensorflow as tf; print('GPU tillgänglig:', tf.config.list_physical_devices('GPU'))"

# Testa CrewAI
python -c "import crewai; print('CrewAI version:', crewai.__version__)"

# Testa andra viktiga paket
python -c "import langchain; print('LangChain fungerar')"
python -c "import faiss; print('FAISS-GPU fungerar')"
```

### 4.2 Förväntade resultat
- **Python 3.11.x** installerat
- **GPU tillgänglig: [PhysicalDevice(...GPU...)]** (om du har NVIDIA GPU)
- **CrewAI version: X.X.X** visas
- Inga import-fel för andra paket

## 📖 Användarguide

### Aktivera miljön
```bash
# Från Windows PowerShell
wsl

# I WSL/Ubuntu
mamba activate crewai-gpu-linux
```

### Starta projekt
```bash
# Navigera till projektmappen
cd /mnt/c/Crewai

# Aktivera miljön
mamba activate crewai-gpu-linux

# Starta din kod
python din_crewai_script.py
```

### Lägg till fler paket
```bash
# Via conda/mamba (föredraget)
mamba install paketnamn

# Via pip (om paketet inte finns på conda)
pip install paketnamn
```

## 🔧 Felsökning

### Problem: "conda: command not found" i WSL
**Lösning:**
```bash
source ~/.bashrc
# eller
~/miniforge3/bin/conda init
source ~/.bashrc
```

### Problem: GPU inte tillgänglig i TensorFlow
**Kontrollera:**
1. NVIDIA-drivrutiner uppdaterade i Windows
2. Kör i WSL2 (inte WSL1)
3. TensorFlow installerat via conda (inte pip)

### Problem: Protobuf-versionskonflikt
**Lösning:** Environment.yaml har redan `protobuf<5.0` för kompatibilitet.

### Problem: Pip-installation hänger sig
**Möjliga lösningar:**
1. Vänta (kan ta 20-30 minuter)
2. Kontrollera internetanslutning
3. Starta om installation

### Problem: CrewAI-import-fel
**Kontrollera:**
```bash
# Verifiera att miljön är aktiverad
echo $CONDA_DEFAULT_ENV  # Borde visa: crewai-gpu-linux

# Reinstallera CrewAI om nödvändigt
pip install --upgrade crewai[tools]
```

## 📝 Miljövariabler

Lägg till dina API-nycklar i `.env`-fil:

```bash
# Skapa .env-fil i projektmappen
cat > .env << EOF
GEMINI_API_KEY=din-gemini-api-nyckel
SERPER_API_KEY=din-serper-api-nyckel
OPENAI_API_KEY=din-openai-api-nyckel
EOF
```

## 🎯 Vad ingår i miljön

### AI & Machine Learning
- **TensorFlow 2.17** med GPU-stöd
- **CrewAI** med alla verktyg
- **LangChain-ekosystemet** (community, OpenAI, text-splitters)
- **LlamaIndex** för dokumentindexering

### Vector Databases
- **FAISS-GPU** för snabb vektorsökning
- **Qdrant-client** för Qdrant-databas
- **Weaviate-client** för Weaviate-databas

### Data Science
- **NumPy, Pandas, Scikit-learn**
- **Matplotlib, Seaborn** för visualisering
- **Optuna** för hyperparameter-optimering

### Web & Database
- **Playwright** för web automation
- **BeautifulSoup4** för HTML-parsing
- **PostgreSQL** och **MySQL** klienter
- **PyPDF** för PDF-hantering

### Specialverktyg
- **GraphRAG** från Microsoft
- **NetworkX** för nätverksanalys
- **Python-dotenv** för miljövariabler

## 🚀 Nästa steg

Nu är din miljö redo! Du kan:

1. **Skapa CrewAI-agenter** med GPU-accelererad AI
2. **Bygga RAG-system** med vector databases
3. **Automatisera webuppgifter** med Playwright
4. **Analysera stora dataset** med GPU-stöd

**Lycka till med dina AI-projekt!** 🤖✨

---

*Skapad: $(date +"%Y-%m-%d")*  
*Miljö: crewai-gpu-linux*  
*Python: 3.11*  
*Platform: WSL2/Ubuntu*

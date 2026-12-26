<div align="center">

# 📸 ChurchPhoto Pro — AI Culling & Deterministic DSLR Studio

**Motor determinístico de colorimetria óptica, curadoria com IA (Gemini) e estúdio web DSLR para fotografia de eventos com iluminação cênica**  
*AI-assisted photo culling & deterministic DSLR colorimetry engine (FastAPI, OpenCV, Gemini Structured Outputs & Live Web Studio)*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Web_Studio-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=0B1020&labelColor=0B1020)](https://zaczusantos-ops.github.io/enhacepics/)
[![Python FastAPI](https://img.shields.io/badge/Backend-FastAPI_%7C_OpenCV-818CF8?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=0B1020)](#português)
[![Gemini API](https://img.shields.io/badge/AI-Gemini_Structured_Outputs-F59E0B?style=for-the-badge&logo=googlegemini&logoColor=white&labelColor=0B1020)](#english)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js_%7C_Canvas_Studio-38BDF8?style=for-the-badge&logo=nextdotjs&logoColor=white&labelColor=0B1020)](#english)

[🇧🇷 Português](#português) · [🇺🇸 English](#english) · [🚀 Abrir Web Studio](https://zaczusantos-ops.github.io/enhacepics/)

</div>

---

## Português

O **ChurchPhoto Pro** é uma plataforma híbrida de visão computacional e pós-processamento fotográfico criada para lidar com um dos cenários mais desafiadores da colorimetria digital: **eventos e cultos com iluminação cênica LED intensa (PAR LED azul, ciano, magenta e vermelho) em ambientes de baixa luminosidade**.

Em vez de aplicar filtros generativos que distorcem rostos, o sistema combina **raciocínio analítico da Google Gemini API (Structured Outputs com Pydantic)** com um **pipeline matemático determinístico** em OpenCV/NumPy/SciPy (além de um **Estúdio Web interativo no GitHub Pages**).

### ✨ Principais Recursos

1. **Estúdio Web Interativo (GitHub Pages):**
   - Interface responsiva (tema escuro/claro) com processamento em **HTML5 Canvas**, comparador **Antes / Depois**, exportação em lote via **JSZip** e sincronização opcional com **Supabase**.
   - **Funil de Curadoria Inteligente (3 Estágios):** Deduplicação de fotos em sequência (*burst*), ranking técnico de nitidez/olhos abertos e sugestão de recorte inteligente (*Smart Crop*).
   - **Equipes & Presets Compartilhados:** Biblioteca de presets reutilizáveis para equipes de mídia.
2. **Engine Determinística de Colorimetria & Óptica (`backend/app/engine/`):**
   - **Balanço de Branco Físico (`color_curves.py`):** Calibração Kelvin ($2500\text{K}$ a $9000\text{K}$), tint e curvas de tom/faixa dinâmica (recuperação de realces em telões LED e elevação suave de sombras).
   - **Supressão de LEDs Cênicos (`stage_lighting.py`):** Atenuação seletiva de canais de croma saturados por canhões PAR LED azuis, cianos e magentas.
   - **Proteção Estrita de Tons de Pele (`skin_tones.py`):** Segmentação nos espaços de cor **HSV / YCrCb / Lab** preservando melanina e fidelidade facial.
   - **Óptica, Bokeh e Nitidez (`depth_bokeh.py`, `optical_corrections.py`, `denoise_sharpen.py`):** Simulação de profundidade de campo, correções ópticas, filtro bilateral para ruído alto-ISO e *Unsharp Masking* adaptativo.
   - **Leitura de Formatos DSLR RAW (`raw_loader.py`):** Suporte a JPEG, PNG, TIFF e arquivos RAW (`.CR2`, `.NEF`, `.ARW`, `.DNG`).
3. **Análise Estruturada via Gemini (`backend/app/services/gemini_analyzer.py`):**
   - Retorno JSON estritamente tipado (`response_schema` + Pydantic) recomendando parâmetros determinísticos de exposição, temperatura, atenuação de LED e proteção de pele.

### 📁 Arquitetura do Repositório

```text
enhacepics/
├── index.html & app.js          # Estúdio Web responsivo (GitHub Pages)
├── backend/
│   ├── app/
│   │   ├── main.py              # API FastAPI (Auth JWT, Teams, Culling, DSLR)
│   │   ├── config.py            # Configurações & modelos Gemini
│   │   ├── engine/              # Pipeline determinístico (OpenCV / NumPy / SciPy)
│   │   │   ├── processor.py
│   │   │   ├── color_curves.py
│   │   │   ├── stage_lighting.py
│   │   │   ├── skin_tones.py
│   │   │   ├── depth_bokeh.py
│   │   │   ├── optical_corrections.py
│   │   │   ├── denoise_sharpen.py
│   │   │   └── raw_loader.py
│   │   ├── schemas/             # Schemas Pydantic (colorimetry, auth, enterprise)
│   │   └── services/            # Gemini analyzer, culling funnel, auth & DB
│   ├── static/index.html        # Interface estática servida pelo backend
│   ├── requirements.txt
│   └── tests/                   # Testes unitários (engine, schema, auth, enterprise)
├── frontend/                    # Frontend modular Next.js 14 / React 18 / TypeScript
├── Dockerfile & render.yaml     # Deploy containerizado / Render
└── .env.example                 # Variáveis de ambiente (GEMINI_API_KEY)
```

### 🚀 Como Executar

- **Online (Estúdio Web):** Acesse **[zaczusantos-ops.github.io/enhacepics](https://zaczusantos-ops.github.io/enhacepics/)**.
- **Backend FastAPI Local:**
  ```bash
  pip install -r backend/requirements.txt
  cp .env.example .env   # Opcional: adicione sua GEMINI_API_KEY
  python -m uvicorn backend.app.main:app --port 8000 --reload
  # API & Swagger Docs: http://localhost:8000/docs
  ```
- **Testes Unitários:**
  ```bash
  python -m backend.tests.test_engine
  python -m backend.tests.test_gemini_schema
  ```

---

## English

**ChurchPhoto Pro** is a hybrid computer-vision and photographic post-processing platform engineered for one of the hardest scenarios in digital colorimetry: **low-light stage-lit events and worship services flooded by narrow-band PAR LED stage lighting (blue, cyan, magenta, and red casts)**.

Rather than applying generative filters that alter faces or identities, it pairs **Google Gemini API Structured Outputs (Pydantic schemas)** with a **deterministic mathematical image-processing engine** in Python (OpenCV, NumPy, SciPy, Pillow) plus a **live browser-based Web Studio**.

### ✨ Key Capabilities

- **Live Browser Studio (GitHub Pages):** Dark/light responsive studio (`index.html` + `app.js`) with HTML5 Canvas processing, Before/After comparison slider, batch ZIP export (`JSZip`), optional Supabase cloud sync, team presets, and a **3-Stage AI Culling Funnel** (burst deduplication, technical quality ranking, smart crop).
- **Deterministic Colorimetry & Optical Engine (`backend/app/engine/`):**
  - **Physical White Balance & Tone Curves:** Planckian Kelvin ($2500\text{K}\text{–}9000\text{K}$) & tint calibration, LED screen highlight recovery, and shadow lift.
  - **Stage LED Chroma Suppression:** Selective chromatic attenuation targeting oversaturated blue/cyan/red-magenta PAR LED casts.
  - **Skin-Tone Preservation:** HSV / YCrCb / Lab color-space segmentation keeping natural skin tones intact.
  - **Optical & Denoise Pipeline:** Depth bokeh simulation, optical corrections, bilateral high-ISO denoising, adaptive unsharp masking, and DSLR RAW ingestion (`.CR2`, `.NEF`, `.ARW`, `.DNG`).
- **Full-Stack Deployment Ready:** FastAPI backend with JWT auth & team workspaces (`backend/`), modular Next.js 14 + TypeScript frontend (`frontend/`), plus `Dockerfile` and `render.yaml`.

### 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Web Studio** | HTML5 Canvas, Tailwind CSS, Vanilla JS, JSZip, Supabase JS SDK v2 |
| **Backend & CV Engine** | Python 3.11+, FastAPI, Uvicorn, OpenCV, NumPy, SciPy, Pillow, Pydantic, PyJWT |
| **AI Analysis** | Google Gemini API (`google-genai`) with Structured JSON Outputs |
| **Modular Frontend** | Next.js 14, React 18, TypeScript, Tailwind CSS, Lucide Icons |

### 🚀 Quick Start

```bash
# Backend API (FastAPI)
pip install -r backend/requirements.txt
cp .env.example .env
python -m uvicorn backend.app.main:app --port 8000 --reload

# Run unit tests
python -m backend.tests.test_engine
python -m backend.tests.test_gemini_schema
```

---

<div align="center">
  <sub>Part of the <a href="https://zaczusantos-ops.github.io">zaczusantos-ops Scientific & Olympiad Portfolio</a> · <a href="https://github.com/zaczusantos-ops">@zaczusantos-ops</a></sub>
</div>

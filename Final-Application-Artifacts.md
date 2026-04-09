# Final Application Artifacts

> This page contains the final deliverables for the AI Interior Designer capstone project.

---

## 🏆 Final MVP Demo



**What the demo shows:**
- Room photo upload via drag-and-drop
- AI generation with real-time progress bar (step-by-step)
- 8 design style previews with loading indicators
- Full-size modal view of each style
- Side-by-side original vs generated comparison
- Zoom & Pan on generated image
- One-click image download

---

## 📖 Application Manuals

### Installation Manual

#### Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.10+ |
| pip | Latest |
| Google Account (for Colab) | — |
| Node.js (optional, for dev tools) | 18+ |
| ngrok account | Free tier works |

#### Step 1 — Clone the Repository

```bash
git clone https://github.com/Ai-interiar748/Ai_interior_Project.git
cd Ai_interior_Project
```

#### Step 2 — Install Python Dependencies

```bash
pip install flask flask-cors
pip install torch torchvision diffusers transformers
pip install opencv-python Pillow
pip install ultralytics  # YOLOv8
```

#### Step 3 — Set Up the Google Colab AI Notebook

1. Open [Google Colab](https://colab.research.google.com)
2. Upload the file `backend/colab_ai_pipeline.ipynb` from the repo
3. Set runtime to **GPU** (Runtime → Change runtime type → T4 GPU)
4. Run all cells in order — this loads Stable Diffusion v1.5 and ControlNet

#### Step 4 — Start the ngrok Tunnel

1. In the Colab notebook, the last cell starts Flask and ngrok
2. Copy the ngrok public URL printed in the output (e.g., `https://xxxx.ngrok.io`)

#### Step 5 — Configure the Frontend

1. Open `frontend/config.js`
2. Update the API base URL to your ngrok URL:
```javascript
const API_BASE = "https://xxxx.ngrok.io";
```

#### Step 6 — Open the Application

Open `frontend/index.html` directly in your browser, or serve it with a local server:

```bash
cd frontend
python -m http.server 8080
# Then open http://localhost:8080
```

---

### API Documentation

Base URL: `https://your-ngrok-url.ngrok.io`

---

#### `POST /generate-design`

Generates a redesigned room image using Stable Diffusion + ControlNet.

**Request Body (JSON):**
```json
{
  "image": "<base64-encoded-image-string>",
  "style": "minimalist"
}
```

**Supported styles:** `minimalist`, `scandinavian`, `industrial`, `modern-luxury`, `cyberpunk`, `japanese-zen`, `mid-century-modern`, `bohemian`

**Response (JSON):**
```json
{
  "status": "success",
  "generated_image": "<base64-encoded-result-image>",
  "style_applied": "minimalist",
  "processing_time_seconds": 18.4
}
```

**Error Response:**
```json
{
  "status": "error",
  "message": "Image processing failed: <details>"
}
```

---

#### `POST /generate-all-styles`

Generates previews for all 8 design styles in one request.

**Request Body (JSON):**
```json
{
  "image": "<base64-encoded-image-string>"
}
```

**Response (JSON):**
```json
{
  "status": "success",
  "previews": {
    "minimalist": "<base64-image>",
    "scandinavian": "<base64-image>",
    "industrial": "<base64-image>",
    "modern-luxury": "<base64-image>",
    "cyberpunk": "<base64-image>",
    "japanese-zen": "<base64-image>",
    "mid-century-modern": "<base64-image>",
    "bohemian": "<base64-image>"
  }
}
```

---

#### `GET /health`

Health check endpoint to verify the server is running.

**Response:**
```json
{
  "status": "ok",
  "model_loaded": true
}
```

---

## 📄 AI Interior Designer Technical Paper

> *(Upload your technical paper PDF to Google Drive or the repository and link it here)*

**Technical Paper:** [AI Interior Designer — Technical Paper (PDF)](#)

The paper covers system architecture, AI model selection rationale, ControlNet integration, YOLOv8 and SAM usage for room understanding, frontend design decisions, sprint-by-sprint development history, and future work.

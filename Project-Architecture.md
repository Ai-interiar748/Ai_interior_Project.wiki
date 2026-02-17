# Project Architecture

## 🏗️ System Design Overview

The AI Interior Designer follows a **3-tier architecture** with clear separation of concerns:
```
┌──────────────────────────────────────────────────────┐
│                    FRONTEND LAYER                    │
│            (HTML/CSS/JavaScript + GSAP)              │
│                                                      │
│  • Drag-and-drop upload interface                    │
│  • Style selection (8 design options)                │
│  • Before/After image comparison                     │
│  • Download functionality                            │
└───────────────────────┬──────────────────────────────┘
                        │ HTTP Request
                        ▼
┌──────────────────────────────────────────────────────┐
│                   BACKEND LAYER                      │
│                  (Flask REST API)                    │
│                                                      │
│  • Image upload handling                             │
│  • Request validation                                │
│  • API communication with AI engine                  │
│  • Response formatting                               │
└───────────────────────┬──────────────────────────────┘
                        │ API Call (ngrok tunnel)
                        ▼
┌──────────────────────────────────────────────────────┐
│                    AI ENGINE LAYER                   │
│           (Google Colab Pro - GPU Powered)           │
│                                                      │
│  • Canny Edge Detection (ControlNet)                 │
│  • Stable Diffusion v1.5 Generation                  │
│  • Style-specific prompt templates                   │
│  • Image post-processing                             │
└──────────────────────────────────────────────────────┘
```

---

## 🔄 Request Flow

### 1️⃣ User Uploads Image
```
User selects room photo → Frontend validates file → Sends to Flask backend
```

### 2️⃣ Backend Processing
```
Flask receives image → Saves locally → Forwards to Colab API via ngrok
```

### 3️⃣ AI Generation
```
Colab receives request → Applies Canny edge detection → ControlNet preserves structure → Stable Diffusion applies style → Returns generated image
```

### 4️⃣ Response Delivery
```
Backend receives AI output → Sends to frontend → Displays before/after comparison
```

---

## 📁 Directory Structure
```
ai-interior-designer/
│
├── frontend/
│   ├── index.html              # Main UI page
│   ├── css/
│   │   └── style.css           # Custom styling + animations
│   ├── js/
│   │   ├── app.js              # Main application logic
│   │   ├── particles.js        # Background animation
│   │   └── gsap.min.js         # UI transitions
│   └── assets/
│       └── images/             # UI icons and placeholders
│
├── backend/
│   ├── app.py                  # Flask API server
│   ├── requirements.txt        # Python dependencies
│   ├── uploads/                # Temporary image storage
│   └── outputs/                # Generated images
│
├── colab/
│   └── ai_engine.ipynb         # Stable Diffusion + ControlNet notebook
│
├── docs/
│   ├── API_DOCUMENTATION.md
│   └── SETUP_GUIDE.md
│
└── README.md
```

---

## 🔌 API Endpoints

### Backend (Flask)

| Endpoint | Method | Description | Parameters |
|----------|--------|-------------|------------|
| `/upload` | POST | Upload room image | `file`: Image file |
| `/styles` | GET | Get available design styles | None |
| `/generate` | POST | Generate redesigned room | `image_id`, `style` |

### AI Engine (Colab)

| Endpoint | Method | Description | Parameters |
|----------|--------|-------------|------------|
| `/process` | POST | Generate styled room | `image_data`, `style`, `prompt` |

---

## 🧩 Component Details

### Frontend Components
- **Upload Module**: Drag-and-drop + file picker
- **Style Selector**: 8 clickable design style cards
- **Comparison Viewer**: Before/after slider
- **Download Manager**: Save generated images

### Backend Components
- **Upload Handler**: File validation and storage
- **API Gateway**: Routes requests to Colab
- **Response Manager**: Formats and delivers results

### AI Engine Components
- **Preprocessor**: Canny edge detection
- **ControlNet**: Structure preservation layer
- **Stable Diffusion**: Style generation model
- **Post-processor**: Image enhancement and formatting

---

## 🔒 Security Considerations

- ✅ File type validation (only PNG, JPG, JPEG allowed)
- ✅ File size limits (max 10MB)
- ✅ CORS properly configured
- ✅ Temporary file cleanup after processing
- ✅ No sensitive data stored on server

---

## ⚡ Performance Optimizations

- Model caching in Google Drive (faster load times)
- Image compression before upload
- Asynchronous API calls
- GPU acceleration in Colab (T4/A100)
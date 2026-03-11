🎨 Project Design

The system follows a 3-layer architecture:

1️⃣ Frontend Layer
User interacts with the web interface to upload room images and select design styles.

2️⃣ Backend Layer
Flask API processes requests, manages image pipelines, and communicates with AI models.

3️⃣ AI Processing Layer
AI models analyze room structure and generate redesigned images.

Workflow

User Upload Image
⬇
React Frontend
⬇
Flask API Backend
⬇
AI Model Server (Google Colab)
⬇
Stable Diffusion + ControlNet + YOLOv8
⬇
Generated Interior Design Image
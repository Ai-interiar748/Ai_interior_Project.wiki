flowchart TD

User[User]

Frontend[React Frontend]

Backend[Flask API Server]

AI[AI Processing Server]

SD[Stable Diffusion]
CN[ControlNet]
YOLO[YOLOv8]
SAM[Segment Anything Model]

User --> Frontend
Frontend --> Backend
Backend --> AI

AI --> SD
AI --> CN
AI --> YOLO
AI --> SAM
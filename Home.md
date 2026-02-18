# AI Interior Designer - Project Wiki

<img width="1024" height="1024" alt="Gemini_Generated_Image_dzvgybdzvgybdzvg" src="https://github.com/user-attachments/assets/cd38c7da-f572-4137-9540-f9be93266eb3" />


## 📋 Project Overview

The **AI Interior Designer** is a web-based application that allows users to upload room photos and instantly generate redesigned versions in multiple interior design styles using advanced AI technology.

### Key Features
- 🎨 **8 Design Styles**: Minimalist, Scandinavian, Industrial, Modern Luxury, Cyberpunk, Japanese Zen, Mid-Century Modern, Bohemian
- 🏗️ **Structure Preservation**: Uses ControlNet + Canny Edge Detection to maintain room layout
- ⚡ **Real-time Generation**: Powered by Stable Diffusion v1.5 on Google Colab Pro GPU
- 🖼️ **Before/After Comparison**: Interactive slider to compare original and redesigned rooms
- 📱 **Responsive UI**: Modern, animated interface with drag-and-drop upload

---

## 🎓 Course Information

- **Course**: CS691 - Spring 2023
- **Project Type**: Full Stack AI Application
- **Team Size**: 4 Members (Solo for initial sprint)

---

## 🏗️ System Architecture
```
┌─────────────────┐
│   Frontend      │  HTML/CSS/JS + GSAP + Particles.js
│   (User UI)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Backend API    │  Flask + Flask-CORS
│  (Flask Server) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   AI Engine     │  Stable Diffusion v1.5 + ControlNet
│ (Google Colab)  │  PyTorch + Diffusers + OpenCV
└─────────────────┘
```

---

## 🚀 Quick Links

- [Team Members & Roles](Team-Members)
- [Project Architecture](Project-Architecture)
- [Sprint 0 Burndown Chart](Sprint-0-Burndown-Chart)
- [Installation Guide](Installation-Guide)
- [Deliverables](Deliverables)
- [Working Agreement](Working-Agreement)

---

## 📊 Current Status

| Sprint | Status | Tasks Completed | Progress |
|--------|--------|-----------------|----------|
| Sprint 0 | ✅ Complete | 11/11 | 100% |
| Sprint 1 | 🔄 In Progress | TBD | TBD |

---

## 🛠️ Tech Stack

**Frontend**: HTML5, CSS3, JavaScript, GSAP, Particles.js  
**Backend**: Python 3.10, Flask, Flask-CORS  
**AI/ML**: Stable Diffusion v1.5, ControlNet, PyTorch, Diffusers, OpenCV  
**Infrastructure**: Google Colab Pro (GPU), GitHub, VS Code  

---

## 📞 Contact

For questions or collaboration, reach out to the team lead: **Jaydip** (to be updated with team emails)

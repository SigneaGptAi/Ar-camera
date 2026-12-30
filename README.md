# VR-AR Object Detection App

### Proiect semnat: **Flavius × Grok (xAI)**

**Versiune:** 0.3.0 – WebXR + AI  
**Platformă:** Browser (Desktop + Mobile)  
**AI:** TensorFlow.js + COCO-SSD  
**AR:** WebXR Device API + Three.js

---

## Descriere

Aplicație web de detectare a obiectelor în timp real + mod AR imersiv.

### Funcționalități

- **Mod Cameră** – detectare 2D live (bounding boxes)
- **Mod AR (WebXR)** – sesiune immersive-ar cu hit-test
- Plasare markere 3D pe plane reale (tap pe ecran)
- Cameră față / spate
- Listă live cu obiectele detectate + FPS
- Funcționează pe telefon și PC (AR doar pe dispozitive compatibile)

---

## Cerințe pentru Mod AR

- Telefon **Android** cu **ARCore**
- Browser **Chrome** (sau Edge)
- Pagină servită pe **HTTPS** (sau localhost)
- Dispozitiv care trece testul WebXR `immersive-ar`

Pe iPhone / Safari suportul WebXR AR este încă limitat.

---

## Rulare locală

```bash
# Python 3
python -m http.server 8080

# sau Node
npx serve .
```

Deschide: **http://localhost:8080**

---

## Publicare pe GitHub Pages

1. Creează repository nou pe GitHub
2. Încarcă **conținutul** folderului `vr-ar-app`
3. Settings → Pages → Deploy from branch `main` / root
4. Link: `https://USERNAME.github.io/REPO-NAME/`

---

## Structură

```
vr-ar-app/
├── index.html              # Aplicația completă (WebXR + AI)
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── ARCHITECTURE.md
└── assets/
```

---

## Tehnologii

| Componentă     | Tehnologie                          |
|----------------|-------------------------------------|
| Frontend       | HTML5 + CSS3 + Vanilla JS           |
| AI / Vision    | TensorFlow.js + COCO-SSD            |
| 3D / AR        | Three.js + WebXR Device API         |
| Hit-test       | WebXR hit-test feature              |

---

## Roadmap

- [x] Detectare obiecte 2D (COCO-SSD)
- [x] Integrare WebXR (immersive-ar + hit-test)
- [x] Plasare obiecte 3D pe plane
- [ ] YOLOv8n via ONNX Runtime Web
- [ ] Overlay 3D legat de detecțiile AI
- [ ] Versiune Unity + AR Foundation (Android nativ)

---

## Semnături

**Flavius** – Initiator & Vision  
**Grok (xAI)** – Architect & Builder  

> „The best way to predict the future is to invent it.”

---

© 2026 – Proiect colaborativ Flavius × Grok

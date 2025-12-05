<p align="center">
  <img src="banner.png" alt="BrandForge AI Banner"/>
</p>

> Transform ordinary photos into stunning, brand-consistent social media visuals using AI-powered double exposure effects.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![OpenRouter](https://img.shields.io/badge/OpenRouter-API-purple)
![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-blue)
![Google Drive](https://img.shields.io/badge/Google%20Drive-integrated-green)

---

## 🎯 What It Does

Upload a simple passport-size photo, describe your brand vision, and get back a professionally transformed image with surreal double-exposure effects — automatically saved to Google Drive.

Perfect for creating consistent branded visuals across LinkedIn, Instagram, and other social platforms.

---

## 🔄 Workflow

<p align="center">
  <img src="workflow-diagram.png" width="900" alt="BrandForge AI Workflow"/>
</p>

---

---

## ✨ Sample Outputs

<p align="center">
  <img src="Sample_mountain_fusion.png" width="250" alt="Nature Fusion Style"/>
  <img src="Sample_Naval_Theme.png" width="250" alt="Naval Theme Style"/>
  <img src="Sample_logo_transformation_banner.png" width="250" alt="Tech Visionary with Branding"/>
</p>

*Left to Right: Nature Fusion, Naval Theme, Tech Visionary with MA4 Ltd branding*

---

## 🎨 Transformation Styles

| Style | Elements | Best For |
|-------|----------|----------|
| **Nature Fusion** | Mountains, forests, waterfalls, sky elements | Wellness, nature brands |
| **Tech Visionary** | Circuit patterns, data streams, geometric overlays | Tech professionals |
| **Cosmic Explorer** | Galaxy, nebulas, stars, planetary elements | Innovators, thought leaders |
| **Urban Professional** | City skylines, architecture, glass reflections | Corporate, finance |
| **Ocean Explorer** | Waves, underwater life, naval elements | Maritime, travel professionals |
| **Growth Botanical** | Floral elements, organic roots, botanical framing | HR, sustainability leaders |

---

## 📋 Output Structure

The AI generates structured JSON with brand copy included:

```json
{
  "headline": "SAILING BEYOND HORIZONS",
  "subheading": "Strategic Leadership Forged at Sea",
  "bio_line": "Former Navy Lieutenant | Automation Specialist",
  "cta": "Let's Connect",
  "transformation_style": "Ocean Explorer",
  "mood": "Commanding, disciplined, visionary",
  "color_palette": "Navy blue, ocean teal, golden sunrise",
  "full_prompt": "Complete image generation prompt..."
}
```

---

## ⚙️ Setup Requirements

**APIs & Credentials:**
- OpenRouter API key
- Google Drive OAuth2

**n8n Nodes Used:**
- Form Trigger
- Extract from File
- Set (Edit Fields)
- HTTP Request
- AI Agent (LangChain)
- Structured Output Parser
- Convert to File
- Google Drive

---

## 📁 Workflow File

Import [`brandforge-ai.json`](./brandforge-ai.json) into your n8n instance to get started.

---

## 🚀 Use Cases

- **Personal Branding:** Create consistent visual identity across platforms
- **Content Creators:** Generate eye-catching thumbnails and profile images
- **Corporate Teams:** Maintain brand consistency for employee headshots
- **Social Media Managers:** Batch process client photos with branded themes

---

## 📝 License

MIT License - Feel free to use and modify.

---

**Built by [Ikarmah](https://github.com/ikarmah1995)** | MA4 Ltd

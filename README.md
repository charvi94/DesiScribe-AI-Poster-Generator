# Desi Scribe — AI-Powered Advertisement & Poster Generation Platform

Desi Scribe is an end-to-end AI-powered marketing automation platform that transforms product images and business requirements into customized advertisements and marketing posters.

The application integrates vision-language models, large language models (LLMs), generative image models, and REST APIs into a unified workflow, enabling businesses to automate creative content generation.

## Business Problem

Creating professional marketing content requires significant time, design expertise, and resources, particularly for small businesses.

Desi Scribe simplifies this process by automating product image analysis, business branding, slogan generation, and poster creation through AI-powered workflows.

## Live Demo

- Application: https://postergeneration.netlify.app/
- GitHub: https://github.com/charvi94/desiscribe

---

## Sample Generated Advertisement

<p align="center">
  <img src="sharma-sarees.webp" alt="AI-generated marketing poster" width="350"/>
</p>

<p align="center">
  <em>Sample advertisement generated using Desi Scribe.</em>
</p>

---

## Key Features

- AI-powered product image analysis using BLIP
- Automated product description generation
- Intelligent business name suggestions
- LLM-powered advertising slogan generation
- Context-aware marketing content generation
- AI-generated marketing posters using FLUX
- Multilingual slogan generation
- Custom business logo integration
- Multiple advertisement styles:
  - Catchy
  - Professional
  - Luxury
  - Humorous
- Social media-ready poster formats:
  - Square (1:1)
  - Story (9:16)
- Interactive frontend with backend API integration

---

## System Architecture

```mermaid
flowchart TD
    A[User Inputs and Product Image] --> B[Flask REST API]
    B --> C[BLIP Image Captioning]
    C --> D[Product Context Extraction]
    D --> E[Qwen LLM]
    E --> F[Business Name and Slogan Generation]
    F --> G[Context-Aware Prompt Construction]
    G --> H[FLUX Image Generation]
    H --> I[Pillow Image Processing and Branding]
    I --> J[Customized Marketing Poster]
    J --> K[Frontend Display and Download]
```

---

## AI Workflow

### 1. Product Image Understanding

BLIP analyzes the uploaded product image and generates a descriptive caption to extract relevant visual context.

### 2. LLM Integration

Qwen processes product descriptions and business requirements to generate relevant business names and advertising slogans.

### 3. Prompt Construction

The generated product context, branding preferences, advertisement style, and user requirements are combined into structured prompts for image generation.

### 4. Generative AI

FLUX generates marketing visuals based on the constructed prompts.

### 5. Post-Processing

Pillow supports image processing and branding operations, including optional business logo placement.

### 6. Final Output

The generated marketing poster is returned to the frontend through REST APIs.

---

## Tech Stack

| Component | Technologies |
|---|---|
| Programming | Python, JavaScript |
| Backend | Flask, Flask-CORS, REST APIs |
| AI Integration | Hugging Face Inference API |
| Vision Model | BLIP Image Captioning |
| Large Language Model | Qwen 2.5 72B Instruct |
| Image Generation | FLUX.1 Schnell |
| ML Libraries | Transformers, PyTorch |
| Image Processing | Pillow |
| Frontend | HTML, CSS, JavaScript |
| Authentication Infrastructure | Firebase |
| Deployment | Render, Netlify |
| Version Control | Git, GitHub |

---

## Project Structure

```text
desiscribe/
│
├── frontend/
│   ├── assets/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   ├── auth.js
│   └── firebase.js
│
├── app.py
├── font.ttf
├── requirements.txt
├── Procfile
├── .gitignore
└── README.md
```

---

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend health check |
| POST | `/analyze-image` | Product image analysis and business suggestions |
| POST | `/generate-slogan` | AI-powered slogan generation |
| POST | `/generate-poster` | Customized marketing poster generation |

### Backend Health Check

```http
GET /
```

Example response:

```json
{
  "status": "active",
  "message": "Desi-Scribe Backend is Live!"
}
```

### Analyze Product Image

```http
POST /analyze-image
```

Processes an uploaded product image and returns:

- Product description
- Suggested business name
- Advertisement tone

### Generate Slogan

```http
POST /generate-slogan
```

Generates advertising slogans based on the product context and user preferences.

### Generate Poster

```http
POST /generate-poster
```

Generates a customized marketing poster incorporating:

- Product context
- Business branding
- Advertising slogan
- Selected marketing style
- Optional business logo

---

## Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/charvi94/desiscribe.git
cd desiscribe
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Environment

Windows:

```powershell
venv\Scripts\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Configure the following environment variables:

```env
HF_TOKEN=your_huggingface_token
GEMINI_API_KEY=your_gemini_api_key
```

Use a local `.env` file if your environment supports
loading it, or configure the variables directly.

Never commit API keys, access tokens, or `.env` files
to version control.

---

## Run Locally

```bash
python app.py
```

Backend URL:

```text
http://localhost:5001
```

Open or serve the frontend from the `frontend/`
directory and ensure that its API configuration
points to the running Flask backend.

---

## Deployment

### Backend — Render

Build command:

```bash
pip install -r requirements.txt
```

Start command:

```bash
gunicorn app:app
```

Configure API credentials securely through the Render
environment variable settings.

### Frontend — Netlify

Deploy the frontend directory and configure the
application to communicate with the deployed Flask
REST API.

---

## Business Applications

Desi Scribe can support:

- Marketing content automation
- Small business branding
- E-commerce product advertisements
- Social media campaign creation
- Multilingual promotional content
- Automated creative workflows

The platform demonstrates how multiple AI models
can be integrated into a practical application
addressing real business requirements.

---

## Validation and Reliability

Recommended validation checks include:

- Supported image formats and file sizes
- Missing or invalid user inputs
- AI-generated response quality
- API failures and inference timeouts
- Prompt relevance and generated image consistency
- Logo placement and output dimensions

AI-generated advertisements should be reviewed
before publication to ensure factual accuracy,
appropriate branding, and relevance.

---

## Challenges and Technical Decisions

- Integrating multiple AI models into a unified
  application workflow.
- Maintaining context between image analysis,
  text generation, and image generation.
- Managing external API communication and model
  inference dependencies.
- Translating business requirements into
  structured AI prompts.
- Connecting backend processing with an interactive
  frontend.

---

## Limitations and Future Improvements

- Human-in-the-loop approval for generated
  marketing content.
- Agentic AI orchestration for autonomous campaign
  generation.
- RAG-based retrieval of business branding
  guidelines and product context.
- Advanced guardrails and structured AI outputs.
- Automated testing and AI output evaluation.
- Improved authentication and access control.
- Campaign management and analytics dashboard.
- API retry mechanisms and inference optimization.

---

## Author

**Charvi Anand**

B.Tech — Electronics and Communication Engineering  
Jaypee Institute of Information Technology, Noida

- GitHub: https://github.com/charvi94
- LinkedIn: https://www.linkedin.com/in/charvi-anand-03b04a282/

---

Developed for educational and demonstration purposes
using AI integration, generative AI, backend engineering,
and workflow automation.

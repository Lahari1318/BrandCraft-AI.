# BrandCraft AI

### AI-Powered Branding and Content Generation Platform

BrandCraft AI is a web-based application that helps businesses, entrepreneurs, content creators, and small shop owners generate creative branding and marketing content using artificial intelligence.

The platform simplifies branding by providing AI-assisted ideas, marketing content, and customizable YouTube thumbnail designs.
## Live Demo

[Launch BrandCraft AI](https://brandcraft-ai-gnkj.onrender.com/app/)

## Features

- **Brand Name Generator:** Generates creative brand names based on industry, target audience, and brand personality.
- **Tagline Generator:** Creates catchy slogans based on brand identity.
- **YouTube Thumbnail Generator:** Creates customizable 1280 × 720 SVG thumbnails with multiple layouts.
- **Social Media Caption Generator:** Generates promotional captions, calls to action, and hashtags.
- **Content Writing:** Assists with blogs, advertisements, and product descriptions.
- **Full Brand Strategy:** Suggests brand positioning, color palettes, target audiences, and marketing strategies.
- **AI Chat Assistant:** Supports branding questions and follow-up conversations.

## Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Server | Uvicorn |
| AI Integration | Groq API |
| AI Model | GPT-OSS-20B |
| Thumbnail Design | SVG |
| Version Control | GitHub |
| Deployment | Render |

## Screenshots

### Homepage

![Homepage](HomePage.png)

### Brand Name Generator

![Brand Name Generator](BrandNames.png)

### Tagline Generator – Input

![Tagline Prompt](Tagline%20prompt.png)

### Tagline Generator – Output

![Generated Tagline](Tagline.png)

### YouTube Thumbnail Generator

![YouTube Thumbnail](YouTube%20Thumbnail.png)

## Project Structure

```
BrandCraft-AI/
├── backend/
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── .gitignore
└── README.md
```

## How It Works

1. Users select a branding or content generation feature.
2. The frontend collects user inputs and sends requests to the FastAPI backend.
3. The backend processes the requests using the Groq API for text generation.
4. Generated branding content is displayed through the frontend.
5. Users can create and customize SVG-based YouTube thumbnails.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Lahari1318/BrandCraft-AI..git
cd BrandCraft-AI.
```

Alternatively, download the repository as a ZIP and extract it.

### 2. Install backend dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file inside the backend folder.

```env
GROQ_API_KEY=your_groq_api_key_here
```

Never upload actual API keys to GitHub.

### 4. Start the backend

```bash
python -m uvicorn main:app --reload
```

The backend runs at http://127.0.0.1:8000.

### 5. Start the frontend

Open another terminal from the project root.

```bash
cd frontend
python -m http.server 5500
```

Open http://127.0.0.1:5500/index.html in your browser.

## Example Use Cases

- **Kirana Shop:** Generate shop names and promotional taglines.
- **Bakery:** Create social media captions for cakes and pastries.
- **Clothing Brand:** Generate brand names and marketing strategies.
- **YouTube Creator:** Design customizable video thumbnails.
- **Small Business:** Create advertisements, descriptions, and branding ideas.

## Future Enhancements

- AI-generated thumbnail images.
- PNG and JPG thumbnail export.
- User authentication.
- Saved branding projects and chat history.
- Cloud deployment.

## Project Status

## Project Status

Successfully deployed on Render.

Developed as part of a hackathon project, BrandCraft AI
is an AI-powered branding and content generation
platform accessible through a live web application.

## Note

The YouTube thumbnail generator currently uses SVG-based designs rather than AI-generated photographs. The Groq API is used for text generation.

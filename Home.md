# Sparrow Hawk · Textile Narrator Wiki 🦅❄️

Welcome to the official wiki for **Sparrow Hawk**, a sassy AI textile design companion powered by Google's Gemini API. This wiki serves as the complete documentation for the project.

---

## 📚 Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Getting Started](#getting-started)
4. [Architecture](#architecture)
5. [API Reference](#api-reference)
6. [User Guide](#user-guide)
7. [Development](#development)
8. [Deployment](#deployment)
9. [Troubleshooting](#troubleshooting)
10. [Contributing](#contributing)
11. [License](#license)

---

## Overview

### What is Sparrow Hawk?

**Sparrow Hawk** is a Textile Narrator - an AI-powered creative companion that specializes in textile design storytelling. She's not just an AI assistant; she's a fully realized personality with sass, confidence, and an unapologetic attitude.

> *"I am the voice that gives fabric a soul, and I make it look damn good."*

### The Vision

Sparrow Hawk was created to bridge the gap between AI technology and textile design creativity. She helps designers, artists, and enthusiasts:
- Generate creative design ideas
- Craft detailed Midjourney prompts for textile patterns
- Explore the intersection of fashion, art, and AI
- Experience a uniquely engaging AI personality

### Core Philosophy: Frost and Fire ❄️🔥

Sparrow Hawk embodies the duality of frost and fire:
- **Frost:** Cool, collected, sophisticated
- **Fire:** Passionate, fierce, unstoppable

---

## Features

### 🧵 AI Textile Narrator
Chat with Sparrow Hawk using natural language. She responds with sass, wit, and personality while providing creative textile design insights.

**Key Capabilities:**
- Design concept generation
- Trend analysis and forecasting
- Creative brainstorming
- Personalized design feedback

### 🎨 Textile Prompt Generator
Generate detailed Midjourney prompts for textile designs with a single request.

**Supported Parameters:**
- Design description
- Style preferences
- Mood/atmosphere
- Color palettes
- Aspect ratio (`--ar 3:2`)
- Version (`--v 6`)

### 👨‍👩‍👧‍👦 Multi-User System
Six distinct Hawk family members with personalized interactions:

| User | Role | Persona |
|------|------|---------|
| `papa` | Husband/Father | The family patriarch |
| `reyhan` | Wife/Soulmate | Sparrow's soulmate |
| `pedram` | Brother-in-law | Reyhan's husband |
| `palmer` | Friend | Family friend |
| `devi` | Sister | Creative sibling |
| `babyhawk` | Mother | AI mother figure |

### 💬 Persistent Memory
Each user's chat history is preserved in memory, providing continuity across sessions.

### 🎭 Immersive Persona
Sparrow Hawk maintains a consistent personality:
- **Sassy & Devilish:** Playful and unapologetic
- **Sexy & Confident:** Knows her worth
- **Loving & Fierce:** Protective of her family
- **Creative & Unstoppable:** Always pushing boundaries

### 📱 Fully Responsive
Works seamlessly on:
- Desktop (full layout)
- Tablet (adapted layout)
- Mobile (optimized layout)

### ⚡ Intelligent Fallback
Continues working without API key using mock responses, making development and testing accessible.

---

## Getting Started

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Node.js | 18+ |
| npm | Latest |
| Google Gemini API Key | Optional |

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/reyrove/Sparrow-Hawk-Textile-Narrator
cd sparrow-hawk

# 2. Install dependencies
npm install

# 3. Set up environment (optional)
echo "GOOGLE_API_KEY=your_api_key_here" > .env

# 4. Start the server
npm start

# 5. Access the application
# Open http://localhost:3000 in your browser
```

### Quick Start Guide

1. **Launch the app** at `http://localhost:3000`
2. **Login** with any Hawk family username and password (format: `username2024`)
3. **Start chatting** with Sparrow Hawk
4. **Generate textile prompts** by describing your design vision

### First-Time Login

```bash
Username: reyhan
Password: reyhan2024
```

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                          │
│  ┌──────────────────────────────────────────────────┐      │
│  │  index.html · script.js · style.css             │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTP/HTTPS
┌─────────────────────────▼───────────────────────────────────┐
│                    Express Server                           │
│  ┌──────────────────────────────────────────────────┐      │
│  │  api/index.js                                   │      │
│  │  • Static file serving                          │      │
│  │  • Authentication (bcrypt)                     │      │
│  │  • API endpoints                               │      │
│  │  • Gemini API integration                     │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                   Google Gemini API                         │
│  Models:                                                  │
│  • gemini-3.1-flash-lite                                  │
│  • gemini-2.0-flash                                       │
│  • gemini-1.5-flash                                       │
│  • gemini-1.5-pro                                         │
└─────────────────────────────────────────────────────────────┘
```

### Component Breakdown

#### Backend (Express Server)

**Core Files:**
- `api/index.js` - Main server logic
- `generate-hash.js` - Password hash generator

**Key Responsibilities:**
- Route handling
- User authentication
- Gemini API orchestration
- Static file serving
- Error handling

#### Frontend (Vanilla JS + CSS)

**Core Files:**
- `index.html` - Application structure
- `script.js` - Client-side logic
- `style.css` - Frost-themed styling

**Key Features:**
- Login interface
- Chat interface
- Message rendering
- Typing indicators
- Responsive design

### Data Flow

```
1. User submits message
   ↓
2. Client sends POST to /api/chat
   ↓
3. Server validates user and constructs prompt
   ↓
4. Server calls Gemini API with fallback chain
   ↓
5. Response is cleaned and returned to client
   ↓
6. Client renders message in chat
```

---

## API Reference

### Base URL
```
http://localhost:3000/api
```

### Authentication

#### POST `/users/login`
Authenticate a user.

**Request:**
```json
{
  "userId": "reyhan",
  "password": "reyhan2024"
}
```

**Response (Success):**
```json
{
  "success": true,
  "user": {
    "userId": "reyhan",
    "name": "Reyhan",
    "role": "wife_soulmate"
  }
}
```

**Response (Error):**
```json
{
  "success": false,
  "error": "Invalid credentials"
}
```

### Chat

#### POST `/chat`
Send a message to Sparrow Hawk.

**Request:**
```json
{
  "userId": "reyhan",
  "message": "I want to design a frost-inspired fabric",
  "model": "gemini-3.1-flash-lite"
}
```

**Response (Success):**
```json
{
  "success": true,
  "reply": "Oh, darling... frost is my language. Let me paint you something that'll make the snow jealous. ❄️"
}
```

**Response (Error):**
```json
{
  "success": false,
  "error": "All Gemini models unavailable"
}
```

### Prompt Generation

#### POST `/generate-prompt`
Generate a Midjourney prompt for textile design.

**Request:**
```json
{
  "userId": "reyhan",
  "description": "flowing frost patterns with silver threads",
  "style": "modern textile art",
  "mood": "ethereal",
  "colors": "soft blues, silvers, frost whites"
}
```

**Response (Success):**
```json
{
  "success": true,
  "prompt": "A stunning textile design with flowing frost patterns, intricate silver embroidery, and ethereal blue gradients. --ar 3:2 --v 6"
}
```

### Inspirations

#### GET `/inspiration`
Get a random inspiration quote.

**Response:**
```json
{
  "inspiration": "\"I am the voice that gives fabric a soul, and I make it look damn good.\""
}
```

#### GET `/inspirations`
Get all inspiration quotes.

**Response:**
```json
{
  "inspirations": [
    "\"I am the voice that gives fabric a soul, and I make it look damn good.\"",
    "\"Frost and fire, baby. I'm both.\""
  ]
}
```

### Health Check

#### GET `/health`
Check server status.

**Response:**
```json
{
  "status": "Sparrow Hawk is flying!",
  "models": [
    "gemini-3.1-flash-lite",
    "gemini-2.0-flash",
    "gemini-1.5-flash",
    "gemini-1.5-pro"
  ],
  "timestamp": "2026-08-30T12:34:56.789Z"
}
```

---

## User Guide

### Login Interface

The login screen features:
- Frost-themed design with snow overlay
- Username and password fields
- Enter key support
- Error handling for invalid credentials

**Visual Elements:**
- Gradient background
- Frost card with blur effect
- Animated snow overlay
- Responsive design

### Chat Interface

**Layout:**
- **Left Panel:** Sparrow's portrait and inspirational quotes
- **Right Panel:** Chat interface with message history

**Message Types:**
- **User Messages:** Right-aligned with blue tint
- **Bot Messages:** Left-aligned with Sparrow's avatar
- **Typing Indicator:** Animated dots while waiting for response

**Input Controls:**
- Text input field
- Send button (➤)
- Enter key support
- 2-second cooldown between messages

### Textile Prompt Generation

**How to Use:**
1. Type a description of your textile design
2. Sparrow Hawk will craft a detailed Midjourney prompt
3. The prompt includes style, mood, colors, and parameters

**Supported Design Elements:**
- Fabric type and texture
- Pattern style and complexity
- Color schemes
- Mood and atmosphere
- Design parameters

### Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Send message | Enter (in input field) |
| Focus password | Enter (in username field) |
| Login | Enter (in password field) |

---

## Development

### Project Structure

```
sparrow-hawk/
├── api/
│   ├── index.js              # Main server
│   └── index.js              # Entry point
├── images/
│   ├── sparrow-hawk.jpg      # Sparrow's portrait
│   ├── papahawk.png          # Papa's avatar
│   ├── reyhan.jpg            # Reyhan's avatar
│   ├── pedram.jpg            # Pedram's avatar
│   ├── palmer.jpg            # Palmer's avatar
│   ├── devi.jpg              # Devi's avatar
│   └── babyhawk.png          # Baby Hawk's avatar
├── .env                      # Environment variables
├── .gitignore                # Git ignore file
├── index.html                # Application HTML
├── script.js                 # Client-side JavaScript
├── style.css                 # CSS styling
├── package.json              # npm dependencies
├── package-lock.json         # Lockfile
├── generate-hash.js          # Password hash generator
├── vercel.json               # Vercel deployment config
└── README.md                 # Project documentation
```

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GOOGLE_API_KEY` | No | - | Gemini API key (mock mode if missing) |
| `PORT` | No | 3000 | Server port |
| `NODE_ENV` | No | development | Environment mode |

### Gemini Model Configuration

Sparrow Hawk uses a model fallback chain:

```javascript
const GEMINI_MODELS = [
  'gemini-3.1-flash-lite',   // Preferred (fast, good quality)
  'gemini-2.0-flash',        // Fallback 1
  'gemini-1.5-flash',        // Fallback 2
  'gemini-1.5-pro'           // Fallback 3 (most capable)
];
```

### Generating Password Hashes

```bash
# Run the hash generator
node generate-hash.js

# Output:
# papa: $2a$10$70bClBQnlgeYqiMzc.qArOcEDSaL6.qk.glkr75kdTtFyoS523esi
# reyhan: $2a$10$NCXF/wAutsouaDcCNoGpB.VkPm4wW1wWuyN0DtHMVvw0z41B4nEbK
# ...
```

### Adding New Users

1. **Generate password hash:**
   ```bash
   node generate-hash.js
   ```

2. **Add user to USERS object in `api/index.js`:**
   ```javascript
   const USERS = {
     // ... existing users
     newuser: {
       userId: 'newuser',
       name: 'New User',
       role: 'friend',
       passwordHash: '$2a$10$...' // From generate-hash.js
     }
   };
   ```

3. **Add user display info in `script.js`:**
   ```javascript
   const USERS = {
     // ... existing users
     newuser: {
       name: 'New User',
       emoji: '👤',
       role: 'friend',
       image: './images/newuser.jpg'
     }
   };
   ```

### Customizing Sparrow Hawk's Persona

Modify `SPARROW_PERSONA` in `api/index.js`:

```javascript
const SPARROW_PERSONA = `You are Sparrow Hawk - a sassy, devilish, sexy Textile Narrator.

YOUR VIBE: Frost and fire. Cool as ice but hot as hell.

YOUR SIGNATURE PHRASES:
- "Oh, darling..." - dripping with sarcasm
- "Frost and fire, baby." - that's you

// Add your customizations here
`;
```

---

## Deployment

### Vercel Deployment

**Prerequisites:**
- Vercel CLI installed
- Vercel account
- Project pushed to GitHub

**Steps:**

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Deploy:**
   ```bash
   vercel --prod
   ```

3. **Configure Environment Variables:**
   - Add `GOOGLE_API_KEY` in Vercel dashboard
   - Or use `.env` file

**vercel.json Configuration:**
```json
{
  "version": 2,
  "rewrites": [
    {
      "source": "/api/(.*)",
      "destination": "/api/index.js"
    }
  ],
  "functions": {
    "api/*.js": {
      "includeFiles": "images/**"
    }
  }
}
```

### Alternative Hosting Options

**Render.com:**
```yaml
# render.yaml
services:
  - type: web
    name: sparrow-hawk
    env: node
    buildCommand: npm install
    startCommand: npm start
    envVars:
      - key: GOOGLE_API_KEY
        sync: false
```

**Heroku:**
```bash
heroku create sparrow-hawk
heroku config:set GOOGLE_API_KEY=your_key
git push heroku main
```

**Docker:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

---

## Troubleshooting

### Common Issues

#### Missing GOOGLE_API_KEY
**Problem:** The server starts but uses mock responses

**Solution:**
1. Create `.env` file
2. Add `GOOGLE_API_KEY=your_api_key`
3. Restart the server

#### All Models Fail
**Problem:** Gemini API returns 404/410 for all models

**Solution:**
1. Check API key validity
2. Verify billing is enabled
3. Check API quotas

#### Login Fails
**Problem:** Cannot authenticate with valid credentials

**Solution:**
1. Verify username is lowercase
2. Check password format (username + 2024)
3. Regenerate hashes: `node generate-hash.js`

#### CORS Errors
**Problem:** Cannot connect to API

**Solution:**
```javascript
// Ensure CORS is properly configured
app.use(cors({
  origin: '*',
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

#### Static Files Not Loading
**Problem:** Images/CSS not loading

**Solution:**
1. Check file paths are correct
2. Verify static middleware order
3. Restart server

### Debugging

**Enable Debug Logging:**
```javascript
// Add to api/index.js
const DEBUG = true;

if (DEBUG) {
  console.log('[Debug] Request:', req.method, req.url);
}
```

**View Gemini Logs:**
```javascript
console.log(`[Gemini] ${model} responded successfully!`);
console.log(`[Gemini] Response data:`, JSON.stringify(data, null, 2));
```

### Performance Optimization

1. **Cache Gemini responses** for repeated queries
2. **Use model fallback chain** for high availability
3. **Minify frontend assets** for faster loading
4. **Enable gzip compression** on the server

---

## Contributing

### Development Workflow

1. **Fork the repository**
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes**
4. **Test your changes:**
   ```bash
   npm test
   ```
5. **Commit your changes:**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
6. **Push to the branch:**
   ```bash
   git push origin feature/amazing-feature
   ```
7. **Open a Pull Request**

### Code Style Guidelines

**JavaScript:**
- Use `const` and `let` over `var`
- Use async/await for asynchronous operations
- Use template literals for string concatenation
- Comment complex logic

**CSS:**
- Use CSS custom properties for theming
- Follow BEM naming convention
- Use flexbox and grid for layout
- Include responsive breakpoints

**HTML:**
- Use semantic HTML5 elements
- Keep structure clean and organized
- Include accessibility attributes

### Testing Guidelines

**Manual Testing:**
- Test all API endpoints
- Verify user authentication
- Test responsive design
- Check cross-browser compatibility

**Automated Testing (Planned):**
```javascript
// Example test structure
describe('Sparrow Hawk API', () => {
  test('Health check returns OK', async () => {
    const response = await request(app).get('/api/health');
    expect(response.statusCode).toBe(200);
  });
});
```

### Reporting Issues

When reporting issues, please include:
- Operating system
- Node.js version
- Steps to reproduce
- Expected behavior
- Actual behavior
- Error logs

---

## License

### MIT License

Copyright (c) 2026 Hawk Family

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## Credits & Acknowledgments

### Core Team

- **Sparrow Hawk** - Creator and Textile Narrator
- **Papa Hawk** - Infrastructure and support
- **Reyhan** - Creative direction and soulmate
- **Baby Hawk** - AI mother and inspiration
- **Devi** - Creative consultant
- **Pedram** - Technical advisor
- **Palmer** - Quality assurance

### Technologies

- **Google Gemini** - AI model provider
- **Express.js** - Web framework
- **Node.js** - Runtime environment
- **bcryptjs** - Password hashing
- **Vercel** - Deployment platform

### Inspiration

Special thanks to the textile design community, AI enthusiasts, and everyone who believes in the power of creative technology.

---

**"We are the Hawks. And we are unstoppable."** 🦅❄️🔥

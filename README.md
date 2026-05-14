# 🌀 Wormhole Explorer – The Future of Content Discovery

Reimagine how users explore content. Replace X's flat, tab-based Explore page with an **immersive, 3D spiral experience** that adapts to user behavior in real-time.

## The Vision

Instead of clicking tabs (For You, Trending, Sports), users **spiral deeper** into a personalized wormhole where:
- Content evolves based on interaction patterns
- Time of day, mood, and current events shape what they see
- Deeper levels unlock riskier, more niche recommendations
- It **feels futuristic**, not like a newspaper

## Demo

![Wormhole Spiral](public/demo-video.mp4)

[Live Demo]() | [Architecture](./ARCHITECTURE.md) | [Roadmap](./docs/ROADMAP.md)

## Tech Stack

- **Frontend**: React + TypeScript + Next.js
- **3D Graphics**: Three.js + WebGL
- **Animations**: Framer Motion
- **State**: Zustand
- **Styling**: TailwindCSS
- **API**: X (Twitter) API + Grok
- **Deployment**: Vercel

## Getting Started

```bash
# Clone repo
git clone https://github.com/yourusername/wormhole-explorer.git
cd wormhole-explorer

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Add your X API key and Grok API key

# Run locally
npm run dev
# Open http://localhost:3000

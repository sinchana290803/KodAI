# KodAI Chat

A full-stack AI Chat Application built with Next.js 14 (App Router), TypeScript, Tailwind CSS, and Groq.

## Features

- ChatGPT-like interface with clean, modern UI
- Real-time chat with AI using Groq (Llama 3.1)
- Conversation history maintained in session
- Typing indicator while waiting for responses
- Responsive design (mobile friendly)
- Error handling for API and validation errors

## Setup

1. **Clone and install dependencies**

   ```bash
   npm install
   ```

2. **Configure environment variables**

   Copy the example env file and add your Groq API key:

   ```bash
   # Unix / Mac / Git Bash
   cp .env.example .env.local

   # Windows (PowerShell)
   Copy-Item .env.example .env.local
   ```

   Edit `.env.local` and set your Groq API key:

   ```
   GROQ_API_KEY=gsk_your-actual-key-here
   ```

   Get your API key at [Groq Console](https://console.groq.com/keys).

3. **Run development server**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Deployment (Vercel)

1. Push your code to GitHub and import the project in [Vercel](https://vercel.com).
2. Add the `GROQ_API_KEY` environment variable in your Vercel project settings (Settings → Environment Variables).
3. Deploy. Next.js 14 works out of the box with Vercel.

# ElevenLabs SFX + TTS with Prompt Enhancement (Next.js + Vercel)

Minimal Next.js (App Router) app that:

- Generates Sound Effects and Text-to-Speech with ElevenLabs
- Enhances SFX prompts and TTS text via OpenRouter (Grok‑4)
- Uses serverless API routes (Edge Runtime) so your API keys stay private

## Features

- Text → Sound Effects (duration and prompt influence supported)
- Text → Speech with selectable model, output format, and voice settings
- “Enhance” buttons that rewrite prompts/text for better results (OpenRouter)
- Downloadable audio output
- Dev‑only API key override via `x-dev-key` header (for local testing)

## Requirements (Environment Variables)

Create a `.env.local` file in `next-eleven/` with:

```bash
ELEVENLABS_API_KEY=your_elevenlabs_api_key_here
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

Both are required in production:

- `ELEVENLABS_API_KEY` – used by `/api/sfx` and `/api/tts`
- `OPENROUTER_API_KEY` – used by `/api/enhance`

`.gitignore` is configured to exclude all `.env*` files.

## Quickstart (Local)

1. cd next-eleven
2. npm install
3. Create `.env.local` as above
4. npm run dev
5. Open <http://localhost:3000>

Tip: You can test without local env vars by pasting a temporary key in the UI; it is sent as `x-dev-key` to API routes. Do NOT use this in production.

## Deploy to Vercel

1. Push this folder to a Git repo and import the project in Vercel
2. In Project → Settings → Environment Variables, add:
   - `ELEVENLABS_API_KEY = …`
   - `OPENROUTER_API_KEY = …`
   Set for Production (and Preview/Development if desired)
3. Deploy

## API Routes (Edge Runtime)

- POST `/api/enhance`
  - Body: `{ prompt: string, type?: 'tts' }`
  - Returns: `{ prompt: string }` (enhanced text)
  - Uses OpenRouter model: `x-ai/grok-4`

- POST `/api/sfx`
  - Body: `{ text: string, duration?: number, prompt_influence?: number }`
  - Returns: `audio/mpeg`

- POST `/api/tts`
  - Body: `{ text: string, voice_id: string, model_id?: string, output_format?: string, voice_settings?: {...} }`
  - Returns: `audio/mpeg` (mp3) or `audio/wav` depending on `output_format`

## Notes

- For content > 22s, stitch multiple outputs
- Consider ElevenLabs WebSocket APIs for real‑time TTS
- Keep API keys server‑side. Never expose them in client code
- All routes run on the Edge runtime for low latency


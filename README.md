# IR Academy

IR Academy is a mobile-first study application for Ethiopian students.

## AI Tutor

The AI Tutor UI requires a server endpoint before it can answer questions.

1. Deploy `ai-server.js` as a Cloudflare Worker.
2. Configure these Worker secrets:
   - `ANTHROPIC_API_KEY`
   - `ACCESS_CODE`
   - `APP_ORIGIN` (for example, `https://eesru214-code.github.io`)
3. Open AI Tutor settings in the application.
4. Enter the Worker HTTPS URL and the matching access code.
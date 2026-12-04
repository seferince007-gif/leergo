# LeerGo

**LeerGo — Jouw persoonlijke AI-studieassistent.** Leer slimmer met AI, flashcards en oefentoetsen.

LeerGo is een Nederlandstalig studieplatform voor middelbare scholieren. Je uploadt je eigen schoolmateriaal (PDF, PowerPoint, Word of tekst), LeerGo leest de tekst uit, maakt er flashcards en oefentoetsen van en beoordeelt je open antwoorden op **betekenis** in plaats van op losse woorden. Alle voortgang wordt per account opgeslagen.

## Functies

- **Documenten** — PDF, PPTX, DOCX, TXT en MD uploaden (max. 20 MB), tekst laten uitlezen en controleren.
- **AI-analyse** — begrippen, definities, feiten en onduidelijkheden uit een document halen.
- **Flashcards** — automatisch genereren (4–30 kaarten) of zelf maken, met bronfragment per kaart en spaced repetition (SM-2-variant).
- **Oefentoetsen** — meerkeuze, open, definitie, uitleg en invulvragen met semantische beoordeling en deelpunten (100/75/50/25/0).
- **AI-assistent** — vragen stellen over je eigen documenten, met bronvermelding.
- **Voortgang** — echte cijfers uit je eigen oefensessies en toetsen.
- **Instellingen** — onderwijsniveau (standaard HAVO 3), thema, dagdoel en beoordelingsmodus.

## Techniek

Next.js 16 (App Router, React 19, Server Actions) · TypeScript · Tailwind CSS 4 · Supabase (Auth, Postgres met RLS, Storage) · OpenAI-compatibele AI · Vercel.

## Lokaal starten

```bash
bun install
cp .env.example .env.local
bun run dev        # http://localhost:3000
bun run typecheck  # TypeScript
bun run build      # productiebuild
```

## Omgevingsvariabelen

Zie `.env.example`: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (verplicht) en `AI_PROVIDER`, `AI_BASE_URL`, `AI_MODEL`, `AI_API_KEY` (voor de AI-flows). Zonder AI-sleutel blijven genereren en de assistent uitgeschakeld en worden antwoorden lokaal beoordeeld. Nooit `service_role`-sleutels of echte sleutels committen.

## Supabase instellen

1. Maak een project en zet de URL en anon-sleutel in `.env.local`.
2. Voer `supabase/migrations/*.sql` uit: tabellen, RLS, `handle_new_user`-trigger en de privébucket `documenten` (20 MB).
3. Controleer dat de bucket privé is.

## AI configureren

Server-side, OpenAI-compatibel:

```env
AI_PROVIDER=google
AI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai
AI_MODEL=gemini-2.5-flash
AI_API_KEY=...
```

Gratis limieten en kosten verschillen per provider; LeerGo houdt geen tegoed bij. Er worden alleen relevante tekstfragmenten verstuurd.

## Deployen naar Vercel

1. Push naar GitHub (branch `main`).
2. Importeer de repo in Vercel en zet de omgevingsvariabelen.
3. Deploy en test registreren, inloggen, uploaden, genereren en de assistent.

## Beveiliging

Row Level Security op alle tabellen, een privébucket per gebruiker, bestanden gaan rechtstreeks van de browser naar Supabase Storage, en geheime sleutels blijven server-side.

## Getest

Met Playwright in Chrome tegen een echt Supabase-project: registreren, inloggen, vakken en hoofdstukken, PDF- en PPTX-upload en tekstextractie, AI-analyse, flashcards genereren, leren met herhaling, oefentoetsen genereren en beoordelen, resultaten, assistent, instellingen, voortgang, thema en mobiel (390 px). De AI-flows zijn getest met een lokale OpenAI-compatibele stub; met een echte `AI_API_KEY` werken dezelfde stromen zonder codewijziging.

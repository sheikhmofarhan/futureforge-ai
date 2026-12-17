# Project memory

## Product intent & audience

- **FutureForge** — a career-guidance website aimed at people planning or switching into tech careers.
- Core sections: Careers catalog (salary, demand, growth + detail pages), Career Quiz with suggestions, Skills library, Market Trends dashboard, Roadmaps (beginner→expert), career Compare tool, Resources, plus About/FAQ/Contact pages.
- Content-driven static data (careers, skills, quiz questions, roadmaps, FAQs) stored in local data files; no backend/database currently wired.

## Brand personality & voice

- Helpful, plain-language, encouraging tone suited to career explorers and career-changers.

## Visual design & UX direction

- Dark/light mode toggle implemented.
- Animations via Framer Motion: page transitions, floating cards, animated counters.
- Back-to-top button; smooth navigation between routed pages (React Router).
- Styled with Tailwind CSS; icons from lucide-react.

## Decisions, constraints & rationale

- Stack: Vite + React + TypeScript, React Router, Framer Motion, Tailwind CSS, lucide-react only — no extra UI/icon packages unless required (per `.bolt/prompt`).
- No server persistence; purely client-side browse-and-read experience.
- Framework note: project memory template assumes vite-react, consistent with actual stack.

## Open questions & assumptions

- No auth or secure storage yet; if persistence is added (e.g., saving quiz results, contact submissions), decide between a database backend vs. local-only storage and handle any credentials in secure storage (never in code or memory).
- Quiz results and contact form are currently non-persistent; backend wiring is a proposed but undecided enhancement.
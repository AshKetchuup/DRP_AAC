# alpAACa

An augmentative and alternative communication (AAC) app for non-verbal and
minimally verbal children. Children build sentences by tapping ARASAAC picture
symbols, and the app speaks them aloud.

**Features**
- **Smart suggestions:** the app listens to what an adult says to the child
  (speech-to-text) and suggests likely replies. A small local LLM (Qwen 2.5 via
  Ollama) generates them from the child's likes, dislikes and recent answers.
- **Communication board:** core and fringe vocabulary, a sentence rail, an
  emotions bar, and custom tiles. You can draw a symbol or use a photo.
- **Board import:** loads standard Open Board Format files (`.obf` / `.obz`), so
  existing boards from other AAC tools carry over.
- **Routines:** a visual schedule and a Now/Next view for transitions.
- **Regulation and reflection:** a calming mode, and a debrief mode for talking
  through what happened.
- **Learning:** a fill-in-the-blanks sentence game.
- **Caregiver tools:** several child profiles per account, a dashboard, a
  high-contrast theme, and on-device KPI logging for how often the AI
  suggestions are actually used.

**Stack:** Flutter front end (Android, iOS, web, desktop), FastAPI back end,
MongoDB (Motor + GridFS), Authentik OIDC login, and GitHub Actions CI that builds
the APK and Docker image. There's a demo profile, so you can try it without an
account.

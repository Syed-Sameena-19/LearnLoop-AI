# LearnLoop AI

**An AI tutor that proves learning.** Type any subject you are preparing for, and LearnLoop finds your weak topics, teaches you, and then measures whether you improved.

**Built by:** Syed Sameena for Homingo Hack Days 2026 (Track C3: A tutor for every learner)

## The problem
Students preparing for exams have no personal tutor. They do not know which topics are weak, what to study first, or whether their studying is actually working. Most study apps only keep people busy.

## How it works
1. **Pick any subject** (or paste your syllabus). The AI splits it into core topics.
2. **Take an assessment.** Choose Easy, Medium, Hard, Mixed or Adaptive difficulty, with an optional timed exam mode.
3. **Learn with the AI tutor.** It asks guiding questions, gives hints before answers, and adapts to your mastery. It can reply in your language.
4. **Prove it.** Take a follow-up assessment with fresh questions and see your growth.

## Features
- Mastery heat map, progress chart and growth trajectory across assessments
- Adaptive difficulty based on each topic's mastery, plus accuracy by difficulty
- **Teach it back:** explain a topic in your own words and get an understanding score, gaps and misconceptions
- **Mistake coach:** explains the likely misconception behind each wrong answer
- Exam countdown with an AI study plan, AI flashcards, read-aloud, XP and streaks
- Timed exam mode, light and dark mode, 3 colour themes, sound effects

## How learning is measured
LearnLoop measures the change itself instead of asking you to trust it. A learner takes an initial assessment, studies with the AI tutor, then takes a follow-up assessment with fresh questions. The app shows the overall score change, a mastery heat map per topic across every test, accuracy by difficulty, and Teach-it-back understanding scores.

## Who it is for and how it can grow
Students preparing for school, college and entrance exams, especially those who cannot afford tuition. It can grow into a product for schools and coaching centres, which could see class-wide mastery maps and track real learning gains.

## Tech
A single-page web app (HTML, CSS, JavaScript). AI features (topic planning, question generation, tutoring, grading of explanations, insights) are powered by Claude. Progress is stored in the learner's own browser, and no personal data is collected.

## Files
- `index.html`: the full app (interface and logic)
- `LearnLoop_AI_Pitch_Deck.pdf`: pitch deck

## Limitations (honest notes)
- Questions are AI-generated and can occasionally be wrong or mislabelled in difficulty.
- The learning gains have not yet been tested at scale with real classes, so they are unproven.
- Progress is stored per browser, with no accounts yet.

## Run it
The AI features run through Claude on the platform where the app is hosted, so opening `index.html` directly from a computer shows the interface only. The demo video submitted with this project shows the full working flow.

Built with AI assistance (Claude). I designed the idea and the features.

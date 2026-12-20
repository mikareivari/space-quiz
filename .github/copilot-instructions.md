# Project instructions

- Keep the quiz self-contained in `index.html`: its HTML, CSS, questions, and JavaScript run directly from a `file://` URL without a server or dependencies.
- Open `index.html` in a browser to check changes. Exercise correct and incorrect answers, score and progress updates, the results screen, and replay; check keyboard navigation and both color schemes when relevant.
- Quiz data lives in the `questions` array. Each entry has four `answers`, a zero-based `correct` index, and a `fact` shown after answering. Keep the question count and the progress bar's `aria-valuemax` consistent.
- `renderQuestion()` builds each question, `selectAnswer()` locks answers and updates feedback, score, and completed-question progress, and `showResults()` displays the final score and resets the quiz on replay. The visible question number is one ahead of completed progress until the current question is answered.
- Use the existing theme variables for light and dark colors. Preserve reduced-motion support, visible keyboard focus, the live feedback announcement, and focus transitions between questions and results.

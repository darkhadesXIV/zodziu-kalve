# Žodžių kalvė

A phone-friendly app for learning Lithuanian, built for a speaker of English, Italian and Latin.

- A guided path: one Continue button leads through ten chapters, each a conversation and its lessons (basics, words, lines, practice, then the talk)
- 10 themed lessons (greetings, animals, grimdark war, high fantasy, anime, space and physics, numbers, verbs, the past tense, dative and instrumental)
- 10 family lessons, each teaching the words and lines of one conversation
- Etymology notes linking Lithuanian to Latin, English, Sardinian and Finnish
- Flashcards, quizzes, sentence building, listening and speaking drills, spaced review
- 10 family conversations: meeting the parents, food, work, plans, Christmas Eve, holidays and more. Each shows which lessons prepare you for it, with an easier level (choose by meaning) and a harder one (watch the grammar)
- Teacher mode for a native speaker: correct lines, add words and sentences, accept alternative forms of a sentence, add stress marks, record pronunciation, answer flagged questions, quiz together
- Wrong answers are near misses. The teacher can switch off any that turn out to be right
- Export and import: one backup file with the teacher's work, recordings and learning progress. Importing merges, and the newer edit wins

## Run it

It is a single static page. Open it from GitHub Pages and use "Add to Home screen" in Chrome to install it; it then works offline.

In this standalone copy, progress and teacher recordings are saved on each phone only.

## Files

- `index.html` - the whole app (content, styles, logic)
- `manifest.json`, `sw.js`, `icon-*.png` - installable app and offline support

Lesson item ids come from their position in the lists, so add new words and sentences only at the end of a list.

---
name: plain-writing
description: Rules for all prose in this project — README, CV summary and bullets, project descriptions, page copy, meta descriptions, in English or Russian. Use before you write, rewrite, translate or review any text that a visitor will read. Based on the principles of ASD-STE100 Simplified Technical English, with a check against generic AI-sounding text.
---

# Plain writing

The reader must get facts, fast, and must see that a person chose them.
Generic text comes from missing facts. Find the facts first, then write.

This guide adapts the principles of ASD-STE100. It does not apply the standard in full:
STE is made for technical documentation, and its dictionary of about 900 words is too narrow
for a CV. Do not describe the texts as "STE-compliant".

## Priority

When rules conflict, use this order:

1. True facts. Never invent or estimate a number, date, result or motive.
2. `AGENTS.md` and `cv-content` (data shape, CV bullet rules).
3. This guide.
4. Third-party skills (`tech-resume-optimizer`, `resume-bullet-writer`,
   `github-profile-authority-page`). Take structure from them. Ignore advice to estimate
   metrics or to put a number in every bullet.

## Step 1. Think before you write

Answer these questions for each text. Keep the answers out of the text itself.

- Who reads this, and what do they decide after they read it?
- What is the one thing they must remember?
- Which facts prove it? Name the source of each: the owner, the code, a public page.
- What can be left out? If the reader loses nothing, leave it out.

If the facts are not enough, ask the owner a specific question or leave a `TODO`.
Do not fill the gap with adjectives.

## Step 2. Write

### Words

- Use one word for one thing. If it is a "library" in line 1, it is not a "toolkit" in line 5.
- Use the common word: "use", not "leverage"; "help", not "facilitate"; "start", not "initiate".
- Use exact technical names: "PostgreSQL", "React 19". Do not simplify them.
- Do not stack more than three nouns. "Port monitor for Docker containers",
  not "Docker container port process monitoring tool".
- Replace a quality claim with the fact behind it. "Fast" needs a measurement.
  "Zero dependencies" is a fact already.

### Verbs

- Use the active voice. Name who does the action.
- Use simple tenses: present, past, future.
- Use a verb, not a noun made from a verb: "migrated the app", not "performed a migration".
- Do not end a sentence with an "-ing" comment such as "…, ensuring reliability".
  State the result as a fact, or delete it.

### Sentences and paragraphs

- One idea in each sentence.
- Maximum 25 words in a descriptive sentence, 20 in an instruction.
- Keep articles, subjects and verbs. Do not write in telegraph style.
- One topic in each paragraph, six sentences maximum. Put the main point first.
- Use a list for three or more parallel items. Use prose for reasoning.

### Exceptions

- **CV bullets** omit the subject: "Built…", not "I built…". Maximum 20 words.
- **Headlines, table cells and link descriptions** can be fragments.
- **README** can use "I". It is a personal page. Keep the owner's voice and real details;
  plain does not mean faceless.

## Step 3. Remove generic patterns

One of these can be an accident. Several together make a text look machine-made.

| Pattern | Example | Do this |
| --- | --- | --- |
| Inflated importance | "plays a pivotal role in" | Say what it does |
| Stock vocabulary | delve, seamless, robust, crucial, landscape, elevate, empower | Use a plain word or a fact |
| "Not X, but Y" | "not just a library, but an ecosystem" | State Y only |
| Automatic triplets | "fast, reliable and scalable" | Keep only the items you can prove |
| Avoiding "is" | "serves as", "stands as" | "is" |
| Empty passion | "passionate about clean code" | Show the work |
| Slogan contrast | "By day X. By night Y." | Say both facts directly |
| Dramatic dash | "and kills them — safely" | Period, comma or colon |
| Summary ending | "Overall, …", "In short, …" | Stop at the last fact |
| Decoration | emoji on each heading, bold on each line | Remove it, unless the owner wants it |

Do not replace a banned word with a synonym that says the same nothing. Delete the claim or prove it.

## Russian text

The word limits are for English, so use them as a guide. The principles stay the same.

- Глагол вместо отглагольного существительного: «перенёс», а не «осуществил перенос».
- Без канцелярита: «является», «в рамках», «данный», «осуществлять», «на базе».
- Без штампов: «современные решения», «широкий спектр», «уникальный опыт», «в мире, где…»,
  «это не просто X, а Y».
- Не нанизывать родительные падежи: не больше двух подряд.
- Не калькировать английский. Переводить смысл предложения, а не порядок слов.
- Названия технологий писать латиницей, как в оригинале.

## Examples

The first two use facts from the current README. The third shows a missing fact.

**README intro**

- Before: "Generalist software engineer from Limassol, Cyprus — building products, developer
  tools, and open-source infrastructure. By day I work on fintech web platforms…"
- After: "I am a software engineer in Limassol, Cyprus. I work on fintech web platforms:
  design systems, trading apps and back-office apps. I also write open-source tools in C,
  Rust and TypeScript."

**Project description**

- Before: "Cyberpunk TUI that shows which dev processes and Docker containers hold your
  ports — and kills them safely."
- After: "Terminal app that shows which processes and Docker containers use your ports,
  and stops the ones you choose."

**CV bullet**

- Before: "Responsible for improving performance, ensuring a seamless user experience."
- After: "Reduced page load time from TODO to TODO." Then ask the owner for both numbers.
  If they do not exist, write what was changed and claim no result.

## Step 4. Check

Read the text again as the reader from step 1. Correct each "no".

- [ ] Does each claim have a source?
- [ ] Could this sentence appear unchanged on another engineer's page? If yes, make it specific or delete it.
- [ ] Is each sentence inside the word limit, with one idea?
- [ ] Does each thing have one name in the whole text?
- [ ] Is the text free of the patterns in step 3?
- [ ] Does it sound natural when read aloud? If a rule makes it stiff, rewrite the sentence.

In the reply, list the open `TODO` markers and the claims that the owner must confirm.

## Sources

- [About ASD-STE100](https://asd-ste100.org/about_STE.html)
- [Simplified Technical English, Wikipedia](https://en.wikipedia.org/wiki/Simplified_Technical_English)
- [Signs of AI writing, Wikipedia](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

## Fardan Ahmed Khan

**I turn paperwork into web apps.**

Full-stack software engineer. Order forms, expense claims, leave requests, monthly reports: I build the app behind them, from the database to the page, with React, Next.js and Node.js. BSc Computer Science, 2026. Lahore, Pakistan, open to remote work and relocation.

For a business with paper forms that somebody types in: [From paper form to checked data](https://fardanahmed.github.io/paper-forms-to-data/). How it works, what the software gets wrong and what it costs to run.

### Four things I built

Each one has a demo you can press on [fardanahmed.github.io](https://fardanahmed.github.io/).

**[Clinical-lab portal](https://fardanahmed.github.io/projects/clinical-lab-portal/)**, for Averywell. The code is private. Handwritten order forms become patient records.

- Azure Document Intelligence reads the form, and staff check every field beside the scan before it is saved.
- 26 automated tests. Next.js, Express, PostgreSQL.

**[Four Eyes](https://github.com/fardanahmed/four-eyes)**. Expense claims with approval. Nobody can approve their own claim, the boss included.

- One person sends it in, a second approves it, a third pays it. Every step is on record.
- 30 tests. Django. [Try it](https://fardanahmed.github.io/four-eyes/).

**[Spent Once](https://github.com/fardanahmed/spent-once)**. Leave requests for staff. The days are never booked twice, even when the HR system hangs up halfway.

- When no answer comes, it holds the days and asks again with the same reference. Press send ten times and it is still one booking.
- 41 tests over real HTTP. NestJS. [Try it](https://fardanahmed.github.io/spent-once/).

**[Client-reporting engine](https://fardanahmed.github.io/projects/client-reporting-engine/)**, for a hospitality marketing agency in the USA. The code is private. One monthly report per hotel.

- It joins hotel revenue with six marketing sources. A missing figure is never printed as zero, the report says why it is missing.
- 41 tests, including full reports compared with known-good numbers. TypeScript, Next.js.

### Things I measured

The scripts and all results are in each repository.

- **[tesseract-confidence](https://github.com/fardanahmed/tesseract-confidence)**. When a text reader says it is 95 % sure, how often is it right? 12,800 words, compared with what was on the page. And on faded pages, a small blur took it from 8 % to 99 % of the words.
- **[pdf-form-fields](https://github.com/fardanahmed/pdf-form-fields)**. Seven ways to read a filled-in PDF form. Two got every field. None noticed that a field and the page showed different totals.
- **[day-or-month](https://github.com/fardanahmed/day-or-month)**. 17 programs read 03/04/2026 and every other day of the year. Ten of them got 132 days wrong and gave no error for those.

### More code

**[NexusHQ](https://github.com/fardanahmed/nexushq)** and its [API](https://github.com/fardanahmed/nexushq-backend). My own product: booking pages for tutors who are paid by bank transfer. A test sends six bookings for the same time at once. One gets it, five are refused. [Try it, no sign-up](https://www.nexushq.tech/try/).

**[One Column](https://github.com/fardanahmed/one-column)**. Draws the order in which software reads your resume, and what it gets wrong. Your file stays in the browser. JavaScript, 40 tests. [Try it](https://fardanahmed.github.io/one-column/).

**[Recite Right](https://github.com/fardanahmed/recite-right)**. A quiz feature I added to an open-source starter. Gemini writes the questions, and the code drops any that are malformed.

I use Claude Code every day and put tests around what it writes.

### Contact

[fardanahmed.github.io](https://fardanahmed.github.io/) · fardanijaz@gmail.com · [LinkedIn](https://linkedin.com/in/fardan-ahmed)

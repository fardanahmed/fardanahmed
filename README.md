## Fardan Ahmed Khan

**I build the step where a person checks the machine.**

Full-stack software engineer. TypeScript, Node.js, React and Next.js. BSc Computer Science, 2026. Lahore, Pakistan, open to remote work and relocation.

For a business with paper forms that somebody types in: [From paper form to checked data](https://fardanahmed.github.io/paper-forms-to-data/). How it works, what the software gets wrong and what it costs to run.

### Four things I built

Each one has a demo you can press on [fardanahmed.github.io](https://fardanahmed.github.io/).

**[Clinical-lab portal](https://fardanahmed.github.io/projects/clinical-lab-portal/)**, for Averywell. The code is private. Paper order forms become patient records.

- **Machine:** Azure Document Intelligence reads the handwritten form.
- **Person:** staff check each field beside the scan before the record is saved.
- 26 automated tests. Next.js, Express, PostgreSQL.

**[Four Eyes](https://github.com/fardanahmed/four-eyes)**. Expense approvals where nobody can approve their own claim, the boss included.

- **Machine:** refuses a decision on your own claim, and a payment by whoever approved it.
- **Person:** one sends it in, a second approves, a third pays. Every step is on record.
- 30 tests. Django. [Try it](https://fardanahmed.github.io/four-eyes/).

**[Spent Once](https://github.com/fardanahmed/spent-once)**. Leave days that are never booked twice, even when the HR system hangs up halfway.

- **Machine:** holds the days and asks the HR system again with the same reference.
- **Person:** can press send ten times. It is still one booking.
- 41 tests over real HTTP. NestJS. [Try it](https://fardanahmed.github.io/spent-once/).

**[Client-reporting engine](https://fardanahmed.github.io/projects/client-reporting-engine/)**, for a hospitality marketing agency in the USA. The code is private. One monthly report per hotel.

- **Machine:** joins hotel revenue with six marketing sources.
- **Person:** reads why a figure is missing. It is never printed as zero.
- 41 tests, including full reports compared with known-good numbers. TypeScript, Next.js.

### Something I measured

**[tesseract-confidence](https://github.com/fardanahmed/tesseract-confidence)**. Tesseract gives every word it reads a number from 0 to 100. I made 32 pages, let it read them and compared 12,800 words with what was really there. A code that was read right never got above 93. The script and all the results are in the repository.

### More code

**[NexusHQ](https://github.com/fardanahmed/nexushq)** and its [API](https://github.com/fardanahmed/nexushq-backend). My own product: booking pages for tutors who are paid by bank transfer. A test sends six bookings for the same time at once. One gets it, five are refused. [Try it, no sign-up](https://www.nexushq.tech/try/).

**[One Column](https://github.com/fardanahmed/one-column)**. Draws the order in which software reads your resume, and what it gets wrong. Your file stays in the browser. JavaScript, 24 tests. [Try it](https://fardanahmed.github.io/one-column/).

**[Recite Right](https://github.com/fardanahmed/recite-right)**. A quiz feature I added to an open-source starter. Gemini writes the questions, and the code drops any that are malformed.

I use Claude Code every day and put tests around what it writes.

### Contact

[fardanahmed.github.io](https://fardanahmed.github.io/) · fardanijaz@gmail.com · [LinkedIn](https://linkedin.com/in/fardan-ahmed)

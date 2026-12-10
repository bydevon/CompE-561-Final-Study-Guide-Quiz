# Final Exam Practice Quiz

This project is a self-contained study website for the final exam. It combines two quiz banks into one HTML application and does not require a framework, package installation, database, or internet connection.

## What it covers

### Quiz 1

Quiz 1 contains 200 distinct questions covering the first group of topics from the study guide.

- REST principles and HTTP methods, headers, redirects, and status codes
- SQL and relational databases
- FastAPI, SQLModel, and SQLite
- Python project and package management with `uv`
- JavaScript and browser APIs
- HTML and accessibility
- CSS layout and selectors
- Mixed application review

The original Quiz 1 Markdown bank contains 1,000 numbered entries. Those entries represent 200 distinct questions with five choice-order variations each.

### Quiz 2

Quiz 2 contains 200 distinct questions covering the remaining study-guide topics.

- Bun runtime and tooling
- Tailwind CSS utilities
- TypeScript
- React
- Next.js App Router
- TanStack Query v5
- shadcn/ui and component accessibility
- Git, GitHub, and Husky

Each Quiz 2 topic contains 25 questions.

## How the website works

1. Open `Final_Exam_Practice.html`.
2. Choose either Quiz 1 or Quiz 2.
3. Select a topic or choose all topics.
4. Select the number of questions.
5. Answer each multiple-choice question.
6. Read the explanation shown after submitting an answer.
7. Finish the session to see the score and review missed questions.
8. Use **Retry missed questions** to practice the questions answered incorrectly.
9. Use the **Dark mode / Light mode** button in the header to change the appearance. The selected theme is remembered by that browser.

Questions and choices are shuffled each time a session begins. A mixed-topic session distributes questions across the available topics before shuffling the final order.

## Quiz controls and results

### Current score

The score at the top-right shows correct answers out of answered questions. For example, `Score 7/10` means seven of the ten answered questions are correct.

### Timer

The timer appears beside the score and shows the elapsed time for the current quiz. It starts when the quiz begins, updates every second, resets for each new session, and stops when the quiz is completed or finished early. The final time taken is shown on the results screen.

### Finish early

The **Finish early** button stays on the far right of the question controls. It ends the session immediately. Questions that were not answered are counted as unanswered rather than incorrect.

### Results and most-missed section

The results screen shows the score, percentage, unanswered-question count, time taken, and explanations for missed questions. It also identifies the section with the most missed questions. If sections are tied, all tied sections are listed. If no questions were missed, the most-missed panel is hidden.

The **Retry missed questions** button starts a new session containing only the questions answered incorrectly. It is hidden when every answered question was correct.

### Dark mode

Use the **Dark mode / Light mode** button in the header to switch themes. The selected theme is remembered in that browser using `localStorage`.

## Running it

### Simplest method

Double-click `Final_Exam_Practice.html`. It should open in a modern browser such as Chrome, Edge, or Firefox.

### Using a local web server

From the project directory, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/Final_Exam_Practice.html](http://localhost:8000/Final_Exam_Practice.html) in a browser. Stop the server with `Ctrl+C`.

## Hosting it for phone access

The easiest option is to upload `Final_Exam_Practice.html` to a static hosting service such as GitHub Pages:

1. Create a GitHub repository.
2. Upload `Final_Exam_Practice.html`.
3. Open the repository's **Settings** page and select **Pages**.
4. Choose the main branch and root folder as the deployment source.
5. Save the setting and open the generated Pages URL on the phone.

Because the website is self-contained, only the HTML file is required for online hosting. For temporary testing, a phone can also access a local server running on the same Wi-Fi network as the computer, provided the computer firewall allows the connection.

## Files

| File | Purpose |
| --- | --- |
| `Final_Exam_Practice.html` | Combined Quiz 1 and Quiz 2 website. It contains the question data and application code in one file. |
| `FINAL_EXAM_1000_QUESTIONS.md` | Quiz 1 Markdown question bank with 1,000 numbered entries. |
| `Quiz_2_Bank.md` | Quiz 2 Markdown question bank with 200 distinct questions. |
| `Final_Exam_Quiz_2.html` | Standalone Quiz 2 website created before the banks were combined. |
| `FINAL_EXAM_STUDY_GUIDE.md` | Source study guide used to create the question banks. |

## Optional Markdown import

When Quiz 1 is selected, the setup screen includes an optional Markdown import control. This allows the website to load a compatible question bank from a local `.md` or `.txt` file.

The built-in question banks are already included, so importing a file is not required for normal use.

## Creating a custom question bank

The website can import a compatible Markdown question bank through the **Use a Markdown question bank for this session** control. The import control is available when setting up Quiz 1. Save the file with a `.md` or `.txt` extension, then select it in the setup screen.

Each question must belong to a section and must contain four choices, an answer key, and an explanation. Use this format:

```markdown
## SQL and databases

### 1. Which SQL clause filters individual rows?

Which SQL clause filters individual rows before grouping?

- A. WHERE
- B. HAVING
- C. ORDER BY
- D. GROUP BY

**Answer:** A. WHERE

**Why:** WHERE filters individual rows before GROUP BY and aggregate processing.
```

Formatting rules:

- Start every section with `## ` followed by the section name.
- Start every question with `### ` followed by a number and a period, such as `### 1. ...`.
- Put the complete question text on the next non-empty line after the question heading.
- Provide exactly four choices in this order: `- A.`, `- B.`, `- C.`, and `- D.`.
- Put the answer on its own line using `**Answer:** A. ` followed by the exact correct choice text.
- Put the explanation on its own line using `**Why:** ` followed by the explanation.
- Keep all four choice texts different.
- Make sure the answer letter and answer text agree exactly. For example, if the correct choice is B, write `**Answer:** B. ...` and use the exact text from choice B.
- Use plain text for the question and choices. Markdown formatting inside the question bank may not import as intended.

The importer checks the format and reports the question heading when it finds an error. Repeated question text is treated as the same question; repeated versions must have the same correct answer and the same set of choices.

### Custom-bank example with multiple sections

```markdown
## JavaScript

### 1. What does Array.isArray([]) return?

What does Array.isArray([]) return?

- A. true
- B. false
- C. []
- D. undefined

**Answer:** A. true

**Why:** Array.isArray checks whether a value is an array and returns the boolean true for an array.

## HTML

### 2. Which element creates a hyperlink?

Which HTML element creates a hyperlink?

- A. `<p>`
- B. `<a>`
- C. `<link>`
- D. `<href>`

**Answer:** B. `<a>`

**Why:** The anchor element creates a hyperlink when it has an appropriate href attribute.
```

The title, introduction, references, and other text before the first `##` section are ignored by the importer. After importing, the custom bank replaces the built-in Quiz 1 bank for that browser session only; the original built-in banks are not changed.

## Technical details

- The website uses plain HTML, CSS, and JavaScript.
- The question data is embedded in `Final_Exam_Practice.html` as JSON.
- No external libraries or network requests are required.
- The browser handles question selection, answer checking, score calculation, explanations, and retry sessions.
- The browser handles timing, live score updates, missed-question grouping, and retry sessions.
- A dark-mode toggle changes the site theme and stores the preference in browser `localStorage`.
- Answers are selected by clicking the choice buttons.
- The website does not save scores, timers, or quiz history after the page is closed.

## Verification

The combined website was checked to confirm that:

- Both quiz buttons load the correct 200-question bank.
- Each quiz has eight topics with 25 questions per topic.
- Every question has four distinct choices and one matching answer key.
- Choices can be shuffled without changing the correct answer.
- Scores, early completion, missed-question review, and retry sessions work.
- The live score and timer reset correctly for new sessions.
- Most-missed sections and tied sections are calculated from the questions missed in the session.
- Quiz 1 Markdown import recognizes the original 1,000-entry bank and reduces it to 200 distinct questions.

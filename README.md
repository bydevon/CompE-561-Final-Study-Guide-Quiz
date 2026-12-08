# CompE-561-Final-Study-Guide-Quiz

# Computer Engineering 561 Windows Database and Website Programming final study guide questions
- 200 Questions
- Quiz Style
- The bank covers material from sections 1–7 of the guide, plus mixed review. Bun, Tailwind utilities, and sections 8–13 (TypeScript, React, Next.js, TanStack Query, shadcn/ui, and Git/GitHub including Husky) are outside its coverage.

Final Exam Practice Quiz
This project is a self-contained study website for the final exam. It combines two quiz banks into one HTML application and does not require a framework, package installation, database, or internet connection.
What it covers
Quiz 1
Quiz 1 contains 200 distinct questions covering the first group of topics from the study guide.
- REST principles and HTTP methods, headers, redirects, and status codes
- SQL and relational databases
- FastAPI, SQLModel, and SQLite
- Python project and package management with uv
- JavaScript and browser APIs
- HTML and accessibility
- CSS layout and selectors
- Mixed application review
The original Quiz 1 Markdown bank contains 1,000 numbered entries. Those entries represent 200 distinct questions with five choice-order variations each.
Quiz 2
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
How the website works
1. Open Final_Exam_Practice.html.
2. Choose either Quiz 1 or Quiz 2.
3. Select a topic or choose all topics.
4. Select the number of questions.
5. Answer each multiple-choice question.
6. Read the explanation shown after submitting an answer.
7. Finish the session to see the score and review missed questions.
8. Use Retry missed questions to practice the questions answered incorrectly.
Questions and choices are shuffled each time a session begins. A mixed-topic session distributes questions across the available topics before shuffling the final order.
Running it
Simplest method
Double-click Final_Exam_Practice.html. It should open in a modern browser such as Chrome, Edge, or Firefox.
Using a local web server
From the project directory, run:
python -m http.server 8000
Then open http://localhost:8000/Final_Exam_Practice.html in a browser. Stop the server with Ctrl+C.
Files
File	Purpose
Final_Exam_Practice.html	Combined Quiz 1 and Quiz 2 website. It contains the question data and application code in one file.
FINAL_EXAM_1000_QUESTIONS.md	Quiz 1 Markdown question bank with 1,000 numbered entries.
Quiz_2_Bank.md	Quiz 2 Markdown question bank with 200 distinct questions.
Final_Exam_Quiz_2.html	Standalone Quiz 2 website created before the banks were combined.
FINAL_EXAM_STUDY_GUIDE.md	Source study guide used to create the question banks.


Optional Markdown import
When Quiz 1 is selected, the setup screen includes an optional Markdown import control. This allows the website to load a compatible question bank from a local .md or .txt file.

The built-in question banks are already included, so importing a file is not required for normal use.
Technical details
- The website uses plain HTML, CSS, and JavaScript.
- The question data is embedded in Final_Exam_Practice.html as JSON.
- No external libraries or network requests are required.
- The browser handles question selection, answer checking, score calculation, explanations, and retry sessions.
- The website does not save scores after the page is closed.

# References

- REST constraints · HTTP semantics · PATCH · 429

- SQLite keys · SELECT · Aggregates · Foreign keys

- FastAPI query parameters · Response models · SQLModel updates

- uv command reference · Locking and syncing

- ECMAScript · DOM events · HTML · WAI image guidance

- CSS positioned layout · Flexbox

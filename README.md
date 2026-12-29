# quiz-cli

## Project Description

`quiz-cli` is an interactive terminal quiz covering JavaScript, Node.js, and general programming. Choose a category and question count, answer multiple-choice questions, and review your results.

## Key Features

- Select a quiz category and the number of questions.
- Answer shuffled questions with numbered choices.
- See progress, answer feedback, and explanations.
- View your final score and review incorrect answers.
- Choose whether to play another round.

The question data includes three categories—JavaScript Basics, Node.js Fundamentals, and General Programming—with five questions in each category.

## Technologies Used

- JavaScript ES modules
- Node.js
- JSON for quiz data
- Node.js built-in modules, including `readline`, filesystem, URL, and path utilities
- ANSI terminal colors

No third-party package dependencies are listed.

## Project Structure

```text
.
├── data/
│   └── questions.json   # Quiz categories, questions, choices, answers, and explanations
├── src/
│   ├── colors.js        # ANSI terminal-color helpers
│   ├── input.js         # Promise-based terminal input helpers
│   └── quiz.js          # Quiz flow, scoring, feedback, and results
├── index.js             # Application entry point
└── package.json         # Project metadata and npm scripts
```

## Prerequisites

- Node.js **18.0.0 or later**
- npm, to run the scripts defined in `package.json`

## Installation Instructions

Clone the repository and enter the project directory:

```bash
git clone https://github.com/NISCHAY3/test-app.git
cd test-app
```

The project lists no third-party dependencies, so a dependency installation step is not required.

## How to Run the Project

Start the quiz with npm:

```bash
npm start
```

This runs `node index.js`. You can also start the application directly:

```bash
node index.js
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the quiz application. |
| `npm test` | Runs Node’s built-in test runner with `node --test`. No test files were present in the repository listing, so an established test suite is not confirmed. |

## Usage Instructions

1. Start the application using `npm start` or `node index.js`.
2. Follow the terminal prompts to select a category and question count.
3. Choose an answer using its numbered option.
4. Read the feedback and explanation shown after answering.
5. Review your score and any incorrect answers at the end.
6. Choose whether to replay when prompted.
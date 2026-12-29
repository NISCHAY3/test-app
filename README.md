# quiz-cli

An interactive command-line quiz game for practicing JavaScript, Node.js, and general programming knowledge.

## Project Description

`quiz-cli` is a terminal-based quiz application built with JavaScript and Node.js. It loads question data from `data/questions.json`, lets you choose a category and quiz length, and guides you through a quiz with feedback and results.

## Key Features

- Choose from JavaScript Basics, Node.js Fundamentals, and General Programming.
- Select the number of questions for a quiz.
- Answer questions presented in randomized order.
- See feedback and explanations for answers.
- Track quiz progress and view a final score summary.
- Review incorrect answers.
- Choose whether to play again.

## Technologies Used

- JavaScript ES modules
- Node.js built-in APIs:
  - `readline` for terminal prompts
  - Filesystem promises for loading quiz data
  - URL and path utilities
- ANSI terminal colors and text styles provided by the project

No third-party dependencies are declared in `package.json`.

## Project Structure

```text
.
├── data/
│   └── questions.json   # Quiz questions, options, answer indexes, and explanations
├── src/
│   ├── colors.js        # ANSI terminal color and text-style helpers
│   ├── input.js         # Terminal prompts and input handling
│   └── quiz.js          # Quiz flow, scoring, feedback, and results
├── index.js             # CLI entry point
└── package.json         # Project metadata and npm scripts
```

## Prerequisites

- Node.js `>=18.0.0`
- npm, for running the scripts defined in `package.json`

## Installation Instructions

Clone the repository and move into its directory:

```bash
git clone https://github.com/NISCHAY3/test-app.git
cd test-app
```

The project declares no third-party dependencies, so no dependency installation is specified.

## How to Run the Project

Start the quiz from the repository directory:

```bash
npm start
```

Follow the terminal prompts to select a category and question count, answer the questions, and view your results.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Runs the application with `node index.js`. |
| `npm test` | Runs Node’s built-in test runner with `node --test`. No test files were present in the repository listing, so test coverage could not be verified. |

## Usage Instructions

1. Run `npm start`.
2. Choose a quiz category from the available categories.
3. Select the number of questions.
4. Answer each question using the terminal prompts.
5. Review the feedback, explanations, score summary, and any incorrect answers.
6. Respond to the replay prompt if you want to start another quiz.

Quiz content is stored in `data/questions.json`. Each question includes answer options and an answer index; the listed questions also include explanations.

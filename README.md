# quiz-cli

## Project Description

`quiz-cli` is an interactive command-line quiz game covering programming topics. Choose a category and question count, answer shuffled multiple-choice questions, and review your results.

## Key Features

- Select from three quiz categories.
- Choose how many questions to answer.
- Get immediate answer feedback and explanations.
- Track quiz progress and score.
- See a final score and performance message.
- Review incorrect answers.
- Replay the quiz.

## Technologies Used

- JavaScript with ES modules
- Node.js built-in modules:
  - `node:fs/promises`
  - `node:path`
  - `node:url`
  - `node:readline`
- JSON question data
- ANSI escape codes for terminal colors

The project declares no external package dependencies.

## Project Structure

```text
.
├── index.js              # Application entry point and quiz setup
├── package.json          # Project metadata, scripts, and Node.js requirement
├── data/
│   └── questions.json    # Quiz categories, questions, answers, and explanations
└── src/
    ├── colors.js         # ANSI terminal color helpers
    ├── input.js          # Command-line prompts and selection helpers
    └── quiz.js           # Quiz flow, scoring, and answer review
```

## Prerequisites

- Node.js **18 or later**
- npm, included with Node.js

## Installation Instructions

Clone the repository and enter the project directory:

```bash
git clone https://github.com/NISCHAY3/test-app.git
cd test-app
```

No external packages are declared, so installing dependencies is not required.

## How to Run the Project

Start the quiz with:

```bash
npm start
```

Follow the prompts in the terminal to select a category and question count, then answer the questions.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Runs the application with `node index.js`. |
| `npm test` | Runs Node.js’s built-in test runner with `node --test`. |

No test files were listed in the repository information.

## Usage Instructions

1. Run `npm start`.
2. Choose a quiz category from the interactive options.
3. Select the number of questions.
4. Answer each multiple-choice question when prompted.
5. Review feedback and explanations as the quiz progresses.
6. View your final score and any incorrect answers.
7. Choose whether to replay when prompted.

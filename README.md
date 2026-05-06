# IT23819856 - IT3040 – Assignment 1 (Option 1)

## Project Title
Automated Testing for Chat Sinhala Transliteration System

---

## Student Information

- Student Name: Rathnayaka P S 
- Registration Number: IT23819856
- Module: IT3040 – ITPM
- Assignment: Assignment 1 – Option 1

---

## Project Description

This project contains Playwright automation scripts developed to test the accuracy of the Chat Sinhala transliteration system available at:

https://www.pixelssuite.com/chat-translator

The automation validates whether Singlish inputs are correctly converted into Sinhala outputs.

---

## Repository Link

Paste your GitHub repository link here after uploading:

```text
https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME
```

---

## Project Structure

```text
IT3040_Assignment_1/

│
├── tests/
│   └── transliteration.spec.js
│
├── playwright.config.js
├── package.json
├── README.md
├── Assignment_1_Test_Cases.xlsx
└── node_modules/ (excluded)
```

---

## Technologies Used

- Playwright
- JavaScript
- Node.js
- Excel

---

## Installation Steps

### 1. Open terminal inside project folder

### 2. Install dependencies

```bash
npm install
```

### 3. Install Playwright browsers

```bash
npx playwright install
```

---

## Run the Automation

```bash
npx playwright test
```

---

## Generate Playwright Report

```bash
npx playwright show-report
```

---

## Test Case Information

- Total Test Cases: 50
- Positive Test Cases: 25
- Negative Test Cases: 25

---

## Covered Scenarios

- Question forms
- Requests
- Greetings
- Romanization variants
- Mixed English + Singlish inputs
- URLs and email addresses
- Emojis
- Dates and time formats
- Currency values
- Platform names
- Digital terms

---

## Notes

- Repository is public for evaluation purposes.
- node_modules folder is excluded using .gitignore.
- Actual outputs and pass/fail results are stored in the Excel file.

---

## Final Status

✔ README completed  
✔ Automation scripts added  
✔ Excel test cases completed  
✔ Repository ready for submission
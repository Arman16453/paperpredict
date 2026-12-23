# Paper Prediction & Analysis Website

A web application that analyses previous question papers and generates a
**new predicted practice paper** based on patterns found in the uploaded
papers and the provided syllabus.

> **Important:** The generated paper is an evidence-based practice
> prediction, not a guarantee of questions that will appear in an actual
> examination.

## 1. Project Overview

Students often have multiple previous-year question papers but find it
difficult to identify repeated topics, important units, question
patterns, and marks distribution.

This website will allow a student to upload previous question papers,
analyse them, view visual reports, and generate a fresh predicted paper
using the analysis.

### Main workflow

1.  Student creates an account and logs in.
2.  Student creates or selects a subject.
3.  Student uploads previous-year question papers (PDF).
4.  Student optionally uploads or enters the official syllabus and exam
    pattern.
5.  The system extracts questions and analyses the papers.
6.  The dashboard displays topic frequency, unit-wise weightage,
    question types, and marks distribution.
7.  Student selects the exam pattern and paper settings.
8.  The system generates a new predicted question paper.
9.  Student previews and downloads the generated paper as a PDF.

## 2. Main Features

### A. User Authentication

-   Register and log in.
-   Secure password hashing.
-   Keep each student's subjects, uploaded papers, and generated papers
    separate.

### B. Previous Paper Upload

-   Upload PDF question papers.
-   Store paper name, subject, year, semester, and total marks.
-   Validate file type and file size.
-   Allow students to view or delete their uploaded papers.

### C. Paper Analysis

The system should analyse:

-   Frequently repeated questions.
-   Repeated topics and concepts.
-   Unit-wise question distribution.
-   Marks distribution.
-   Short-answer and long-answer question patterns.
-   Question types, such as definitions, explanations, numericals, and
    programming questions.
-   Topics that appear regularly and topics that have appeared less
    often.

Where possible, the system should identify similar questions even when
their wording is different.

### D. Analysis Dashboard and Visualisation

Display analysis using charts and tables:

  -----------------------------------------------------------------------
  Visualisation                       What it shows
  ----------------------------------- -----------------------------------
  Bar chart                           Number of questions from each unit

  Pie chart                           Unit-wise marks percentage

  Line chart                          Topic appearance across exam years

  Frequency table                     Most repeated topics and questions

  Marks chart                         Distribution of 2, 4, 6, or other
                                      mark questions

  Topic heatmap                       Topics with high, medium, or low
                                      historical frequency
  -----------------------------------------------------------------------

Each chart should show the source papers or years used in the analysis.

### E. Predicted Paper Generator

Generate a fresh practice paper using:

-   Uploaded previous-year papers.
-   Extracted topics and question patterns.
-   Official syllabus, if provided.
-   Unit-wise weightage.
-   Total marks and exam duration.
-   Required number of questions.
-   Question difficulty distribution.
-   Required question types.

The generated paper should: - Follow the selected exam pattern. - Cover
the syllabus across units. - Avoid unnecessary duplicate questions. -
Include a mix of historically frequent and less-tested syllabus
topics. - Show the unit and topic associated with each question. -
Include marks for every question. - Clearly label the output as a
predicted practice paper.

### F. Export

-   Download the predicted paper as PDF.
-   Optionally download the analysis report.
-   Keep previously generated papers in the student's account.

## 3. Recommended Technology Stack

  -----------------------------------------------------------------------
  Layer                   Technology              Purpose
  ----------------------- ----------------------- -----------------------
  Frontend                React + Vite            Website interface

  Styling                 CSS / Tailwind CSS      Responsive design

  Charts                  Recharts                Analysis visualisations

  Backend                 Node.js + Express.js    APIs and application
                                                  logic

  Database                MongoDB                 Users, papers,
                                                  questions, and reports

  PDF extraction          `pdf-parse` or a        Read text from uploaded
                          suitable PDF extraction PDFs
                          library                 

  PDF generation          `pdfkit` or `puppeteer` Create downloadable
                                                  papers

  Authentication          JWT + bcrypt            Login and password
                                                  security

  Optional analysis       Python                  Advanced text
  service                                         processing and
                                                  similarity analysis
  -----------------------------------------------------------------------

**Recommended development approach:** Build the first version with
React, Express, and MongoDB. Start with rule-based analysis and
prediction. Add advanced NLP or machine-learning features only after the
basic upload, extraction, analysis, and generation workflow works
correctly.

## 4. System Architecture

``` text
                  STUDENT
                     |
                     v
             REACT FRONTEND
                     |
          Upload / Dashboard / Settings
                     |
                     v
             EXPRESS REST API
                     |
          +----------+----------+
          |          |          |
          v          v          v
       MongoDB    PDF Parser   Paper Generator
          |          |          |
          |          v          |
          |     Extracted Text  |
          |          |          |
          |          v          |
          |      ANALYSIS       |
          |   Topic Frequency   |
          |   Marks / Units     |
          |   Question Types    |
          |          |          |
          +----------+----------+
                     |
                     v
             ANALYSIS RESULTS
                     |
              +------+------+
              |             |
              v             v
          DASHBOARD     PREDICTED PAPER
              |             |
              v             v
           CHARTS        PDF EXPORT
```

## 5. Suggested Project Folder Structure

``` text
paper-prediction-website/
|
|-- client/
|   |-- public/
|   |-- src/
|       |-- assets/
|       |-- components/
|       |-- pages/
|       |   |-- Login.jsx
|       |   |-- Register.jsx
|       |   |-- Dashboard.jsx
|       |   |-- UploadPapers.jsx
|       |   |-- PaperAnalysis.jsx
|       |   |-- GeneratePaper.jsx
|       |   |-- ViewPaper.jsx
|       |-- services/
|       |-- App.jsx
|       |-- main.jsx
|
|-- server/
|   |-- config/
|   |-- controllers/
|   |-- middleware/
|   |-- models/
|   |-- routes/
|   |-- services/
|   |   |-- pdfExtractor.js
|   |   |-- questionParser.js
|   |   |-- paperAnalyzer.js
|   |   |-- paperGenerator.js
|   |   |-- pdfGenerator.js
|   |-- uploads/
|   |-- server.js
|
|-- .env.example
|-- .gitignore
|-- README.md
```

## 6. Core Application Modules

### Module 1: PDF Text Extraction

Extract text from uploaded PDFs. Store the extracted content for
processing.

**Important:** Some PDFs are scanned images rather than text-based PDFs.
For those files, add OCR (Optical Character Recognition) support. Show
an error or request a clearer file when text extraction fails.

### Module 2: Question Detection

Identify question boundaries and extract useful information:

``` text
Question:
Question number:
Question text:
Marks:
Unit:
Topic:
Question type:
Source paper:
Exam year:
```

Question parsing should be checked by the user because PDF layouts can
differ. Provide an edit/review screen before treating extracted
questions as verified data.

### Module 3: Paper Analysis

Calculate topic frequency and marks distribution from the extracted
questions.

Example:

  Topic                  Times appeared   Total marks Frequency
  -------------------- ---------------- ------------- -----------
  Normalisation                       5            20 High
  SQL Joins                           4            16 High
  Transactions                        2             8 Medium
  Relational Algebra                  1             4 Low

These values are illustrative only. Actual results must be calculated
from uploaded papers.

### Module 4: Prediction Logic

For the first version, use a transparent scoring method rather than
claiming that the system can know future exam questions.

Example scoring factors:

-   Historical frequency of a topic.
-   Recency of appearance.
-   Marks historically assigned.
-   Coverage of the official syllabus.
-   Unit-wise weightage.
-   Question difficulty and question type.

A possible topic score is:

``` text
Topic Score =
    (Frequency Score * 0.35) +
    (Recency Score * 0.15) +
    (Marks Weight Score * 0.20) +
    (Syllabus Coverage Score * 0.30)
```

The weights are initial design choices and should be configurable and
tested. A high score means a topic is prioritised for practice; it does
not mean the topic is certain to appear.

The generator should select questions while respecting the total marks,
unit coverage, question count, and difficulty requirements. It should
also check for duplicate or near-duplicate questions.

### Module 5: Predicted Paper Generation

Example output format:

``` text
                 PREDICTED PRACTICE PAPER
Subject: Database Management System
Total Marks: 50
Duration: 2 Hours

Instructions:
1. Answer questions as instructed.
2. Marks are shown against each question.

Q1. Answer the following.                         (10 Marks)
a) Define database normalisation.                  (2)
b) Explain primary key and foreign key.             (2)
c) Explain different types of SQL joins.            (6)

Q2. Answer the following.                         (10 Marks)
a) Explain ACID properties.                         (4)
b) Explain conflict serializability.                (6)
```

This is only a layout example, not a real prediction.

## 7. Suggested Database Collections

### Users

``` js
{
  name: String,
  email: String,
  passwordHash: String,
  createdAt: Date
}
```

### Subjects

``` js
{
  userId: ObjectId,
  subjectName: String,
  syllabus: String,
  totalMarks: Number,
  examDuration: String
}
```

### Papers

``` js
{
  userId: ObjectId,
  subjectId: ObjectId,
  fileName: String,
  examYear: Number,
  filePath: String,
  extractedText: String,
  processingStatus: String,
  uploadedAt: Date
}
```

### Questions

``` js
{
  subjectId: ObjectId,
  paperId: ObjectId,
  questionText: String,
  unit: String,
  topic: String,
  marks: Number,
  questionType: String,
  difficulty: String,
  verified: Boolean
}
```

### GeneratedPapers

``` js
{
  userId: ObjectId,
  subjectId: ObjectId,
  title: String,
  totalMarks: Number,
  duration: String,
  questions: Array,
  generatedAt: Date
}
```

## 8. Suggested API Endpoints

  Method   Endpoint                          Purpose
  -------- --------------------------------- ----------------------------
  POST     `/api/auth/register`              Register user
  POST     `/api/auth/login`                 Login
  POST     `/api/subjects`                   Create subject
  GET      `/api/subjects`                   Get user's subjects
  POST     `/api/papers/upload`              Upload a PDF
  GET      `/api/papers/:subjectId`          List subject papers
  DELETE   `/api/papers/:paperId`            Delete a paper
  POST     `/api/analysis/:subjectId`        Run paper analysis
  GET      `/api/analysis/:subjectId`        Get analysis results
  POST     `/api/predictions/generate`       Generate a predicted paper
  GET      `/api/predictions/:paperId`       View generated paper
  GET      `/api/predictions/:paperId/pdf`   Download generated PDF

All subject and paper endpoints must verify that the logged-in user owns
the requested data.

## 9. Website Pages

1.  **Home Page** -- Project introduction and feature overview.
2.  **Register / Login** -- User authentication.
3.  **Dashboard** -- Subject summary and recent activity.
4.  **Subject Management** -- Add subjects and syllabus details.
5.  **Upload Papers** -- Upload previous-year PDF files.
6.  **Paper Analysis** -- Charts, repeated questions, and topic reports.
7.  **Generate Paper** -- Select marks, duration, units, and difficulty.
8.  **Predicted Paper Preview** -- Review and edit generated questions.
9.  **Download History** -- Previously generated papers.

## 10. Development Roadmap

### Phase 1 -- Frontend

-   Create the React + Vite project.
-   Design the home page and dashboard.
-   Create upload, analysis, and generation pages.
-   Add sample data to test charts and layouts.

### Phase 2 -- Backend

-   Set up Express and MongoDB.
-   Create authentication APIs.
-   Create subject and paper APIs.
-   Add secure PDF upload.

### Phase 3 -- PDF Processing

-   Extract text from PDFs.
-   Detect questions and marks.
-   Add question review and correction.
-   Save verified questions to MongoDB.

### Phase 4 -- Analysis and Visualisation

-   Calculate topic frequency.
-   Calculate unit-wise marks.
-   Identify repeated and similar questions.
-   Display charts and tables.

### Phase 5 -- Predicted Paper Generator

-   Add exam pattern settings.
-   Implement topic scoring.
-   Select questions according to marks and syllabus coverage.
-   Add duplicate checks and paper preview.

### Phase 6 -- Export and Testing

-   Generate PDF files.
-   Test with different paper formats.
-   Test scanned PDFs and extraction failures.
-   Test user access controls and invalid uploads.
-   Compare analysis results with manually checked papers.

## 11. Installation and Setup

### Requirements

-   Node.js (LTS version)
-   MongoDB local installation or MongoDB Atlas
-   VS Code
-   Git

### Create the frontend

``` bash
npm create vite@latest client
```

Select: - Framework: React - Variant: JavaScript

Then:

``` bash
cd client
npm install
npm install axios react-router-dom recharts
npm run dev
```

### Create the backend

``` bash
mkdir server
cd server
npm init -y
npm install express mongoose cors dotenv bcrypt jsonwebtoken multer pdf-parse
npm install nodemon --save-dev
```

Create a `.env` file in the server folder:

``` env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
```

Never upload `.env` or real secrets to GitHub. Add `.env` and uploaded
private PDFs to `.gitignore`.

## 12. Security and Reliability

-   Hash passwords using bcrypt.
-   Validate file type, size, and content.
-   Do not trust filenames or extracted PDF text.
-   Restrict access to each user's uploaded and generated files.
-   Store secrets in environment variables.
-   Avoid exposing private uploaded papers through public static URLs.
-   Add upload limits and error handling.
-   Keep a record of which source papers were used for each analysis.
-   Allow users to correct extracted questions before analysis.
-   Explain that prediction results are estimates based on historical
    data.

## 13. Future Improvements

-   OCR for scanned question papers.
-   AI-based question similarity detection.
-   Automatic syllabus-to-question mapping.
-   Multiple university and examination formats.
-   Support for Gujarati, Hindi, and English papers.
-   Answer generation and solution explanations.
-   Difficulty-level analysis.
-   Personalised revision recommendations.
-   Model evaluation using older papers as test data.

## 14. Final Project Goal

The final website should turn previous-year question papers into useful
study insights and a new predicted practice paper.

**Upload Papers → Extract Questions → Analyse Patterns → Visualise
Results → Generate Predicted Paper → Download PDF**

The quality of the prediction depends on the number, quality, and
relevance of the uploaded papers, the accuracy of question extraction,
and the exam pattern supplied by the student.

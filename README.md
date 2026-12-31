# Tarangini Softworks – HR Policy Assistant

An AI-powered HR Policy Assistant that helps employees find accurate answers from the Tarangini Softworks employee handbook. It retrieves relevant policy information, provides the corresponding handbook section, and avoids answering questions that are not covered by the handbook.

## Project Overview

HR teams frequently receive repetitive questions about leave policies, work-from-home rules, employee benefits, travel allowances and IT policies.

This project provides a conversational interface where employees can ask questions in natural language and receive answers grounded in the employee handbook.

The assistant is designed around three principles:

- **Accuracy:** Answers are based on the employee handbook rather than general knowledge.
- **Traceability:** Each supported answer includes its corresponding handbook section.
- **Reliability:** When the handbook does not contain the requested information, the assistant directs employees to contact HR instead of guessing.

## Features

- Natural-language question answering.
- Handbook-based information retrieval.
- Section references for answers.
- Fallback response for unsupported questions.
- Support for differently phrased policy questions.
- Handling of policy exceptions and updated policies.
- Interactive Streamlit user interface.
- Popular questions and topic-based exploration.
- Conversational history and follow-up questions.
- Automated testing using Pytest.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive user interface |
| Pytest | Automated testing |
| Regular Expressions | Handbook parsing and text processing |
| Keyword Retrieval | Relevant policy section identification |
| LLM integration | Context-based answer generation |
| Git and GitHub | Version control and project hosting |

## Project Structure

```text
AZ4C-CAMPUS-L4-hr-assistant-starter/
│
├── assistant/
│   ├── __init__.py
│   ├── qa.py
│   └── llm.py
│
├── data/
│   ├── handbook.md
│   ├── sample_qa.json
│   └── ...
│
├── tests/
│   ├── test_answers.py
│   ├── test_calculations.py
│   ├── test_parser.py
│   ├── test_remaining.py
│   └── test_sample.py
│
├── app.py
├── requirements.txt
├── README.md
└── RESEARCH.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd AZ4C-CAMPUS-L4-hr-assistant-starter
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Generate the employee handbook

Use the email address associated with your AZ4C assignment invitation.

```bash
python data/generate.py --me your.email@example.com
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

## How It Works

The assistant follows a handbook-based question-answering workflow:

1. **User Input:** An employee enters a question or selects a suggested topic.
2. **Handbook Processing:** The system loads and processes the employee handbook, identifying its numbered sections.
3. **Information Retrieval:** Relevant sections are identified using keyword-based retrieval and relevance scoring.
4. **Answer Generation:** Retrieved policy information is used to produce an answer, with deterministic handling for specific policy calculations and exceptions.
5. **Source Identification:** The corresponding handbook section is returned with the answer.
6. **Fallback Handling:** If the handbook does not support an answer, the assistant responds:

   *"The handbook does not cover this. Please ask HR."*

### Example

**Question:** How many casual leave days do employees get?

**Answer:** Employees get 6 days of casual leave in a leave year.

**Source:** Section 4.1 – Casual Leave.

## Testing

The project includes automated tests covering:

- Handbook parsing.
- Question-answer accuracy.
- Correct section identification.
- Policy calculations.
- Special cases and exceptions.
- Unsupported questions.

Run the test suite using:

```bash
python -m pytest tests -v
```

### Test Results

- Total tests passed: **54**
- Failed tests: **0**
- Pass rate: **100%**
- Execution time: 25 minutes 18 seconds.

## Challenges and Solutions

**1. Retrieving the correct handbook section**

Similar policy topics can appear in multiple sections. Relevance scoring and section-based parsing were used to improve retrieval.

**2. Handling outdated policies**

Superseded policies can conflict with current handbook content. The retrieval logic was designed to avoid treating outdated appendix information as current policy.

**3. Handling numerical calculations**

Some answers require calculations rather than simply returning a sentence. Deterministic rules were implemented for applicable policy calculations.

**4. Preventing unsupported answers**

The assistant uses a fallback response when sufficient supporting handbook information cannot be identified, reducing the risk of generating misleading HR information.

## Limitations and Future Improvements

With additional development time, the project could be improved through:

- Semantic search using embedding models.
- Hybrid retrieval combining BM25 and vector search.
- Improved confidence-based answer validation.
- Better handling of complex multi-part questions.
- Conversation-aware follow-up retrieval.
- Evaluation using additional unseen handbooks.
- More comprehensive monitoring of incorrect or unsupported answers.

## AI Tools and Contribution Disclosure

AI tools, including ChatGPT, were used as development assistance during the project for understanding the assignment requirements, discussing retrieval approaches, debugging, code improvement, test development and Streamlit interface development.

The implementation was tested against the project test suite, and the developer reviewed and worked through the implementation and its functionality.

## Acknowledgements

Developed as part of the AZ4C Campus Drive – Level 4 Assignment.

**Project:** Tarangini Softworks HR Policy Assistant

**Built with Python and Streamlit.**
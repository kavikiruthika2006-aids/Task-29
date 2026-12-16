# Task 29 – Debugging a Production-Like Incident

## Project Overview

This project demonstrates how to investigate, debug, and resolve a production-like application failure using AI-assisted debugging techniques.

A simulated **Student Payment Management API** is developed using Python, Flask, SQLite, Python Logging, and Pytest.

The project intentionally introduces a bug in the payment calculation module. Synthetic application logs are generated to investigate the failure, identify the root cause, implement a fix, and verify the solution through regression testing.

**Project Type:** AI-Assisted Software Development  
**Task:** 29 – Debugging a Production-Like Incident  
**Status:** Completed after verification  
**Technologies:** Python, Flask, SQLite, Pytest

---

## Technologies Used

- **Python** – Backend development.
- **Flask** – REST API development.
- **SQLite** – Database management.
- **Python Logging** – Application and error logging.
- **Pytest** – Automated testing.
- **AI Assistance** – Log analysis, debugging suggestions, and root cause investigation.

---

## Application Features

The Student Payment Management API provides the following features:

1. Create student payment records.
2. View individual payment details.
3. Calculate outstanding student balances.
4. Display complete payment history.
5. Validate payment amounts and student IDs.
6. Prevent duplicate payment processing.
7. Handle database errors safely.

---

## Simulated Incident

### Incident Description

A payment was successfully recorded in the SQLite database, but the outstanding balance was calculated incorrectly.

This caused a mismatch between the recorded payment amount and the displayed student balance.

**Expected Behaviour:**
- Payment should be recorded once.
- Outstanding balance should decrease by the exact payment amount.
- Payment history should display accurate records.

**Actual Behaviour:**
- Payment was recorded successfully.
- The outstanding balance was calculated incorrectly due to a deliberately introduced calculation bug.

This incident uses only synthetic data and a simulated application environment. No real production systems or payment information are involved.

---

## Debugging and Investigation Process

The incident was investigated using the following steps:

1. Reproduced the application failure.
2. Generated synthetic application logs.
3. Collected error messages and relevant source code.
4. Provided the logs and expected versus actual behaviour to AI.
5. Collected possible root cause suggestions.
6. Inspected the payment calculation logic manually.
7. Reproduced the issue to verify the actual root cause.
8. Rejected unverified AI suggestions.
9. Implemented the corrected payment calculation.
10. Executed regression tests to verify the fix.

---

## Root Cause

The confirmed root cause was a faulty payment calculation in the payment service module.

The application did not correctly calculate the remaining balance after recording a payment.

The issue was resolved by correcting the calculation logic, adding payment validation, and preventing duplicate payment processing.

---

## Project Structure

```text
Task_29_Debugging_A_Production_Like_Incident/
│
├── README.md
├── learning_notes.md
├── ai_usage.md
│
├── app/
│   ├── main.py
│   ├── payment_service.py
│   └── database.py
│
├── tests/
│   ├── test_payment.py
│   └── test_regression.py
│
├── logs/
│   ├── simulated_incident.log
│   └── corrected_application.log
│
└── docs/
    ├── incident_description.md
    ├── investigation_notes.md
    ├── ai_debugging_analysis.md
    ├── root_cause_analysis.md
    ├── post_incident_report.md
    └── prevention_plan.md
```

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project

```bash
cd Task_29_Debugging_A_Production_Like_Incident
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install flask pytest
```

### 5. Run the Application

```bash
python app/main.py
```

The Flask application will start on its configured local development address.

---

## How to Reproduce the Incident

1. Run the intentionally faulty payment calculation version.
2. Create a synthetic student payment.
3. Check the outstanding balance.
4. Compare the actual balance with the expected balance.
5. Examine `logs/simulated_incident.log`.
6. Review the investigation documentation.

Refer to `docs/incident_description.md` for the reproduction scenario.

---

## Testing Instructions

Run the complete automated test suite:

```bash
pytest -v
```

### Regression Test Cases

| Test Case | Expected Result |
|---|---|
| Successful payment | Payment recorded successfully |
| Incorrect payment amount | Validation error |
| Duplicate payment request | Duplicate prevented |
| Outstanding balance | Correct balance returned |
| Payment history | Accurate payment records |
| Invalid student ID | Appropriate error |
| Database errors | Safe error handling |

---

## Prevention Measures

The following measures are recommended to prevent similar failures:

- Implement strict input validation.
- Use database transactions.
- Apply appropriate database constraints.
- Introduce automated regression testing.
- Maintain structured application logs.
- Implement monitoring and alerting.
- Use idempotency mechanisms for payment operations.
- Require human review before accepting AI-generated code.

---

## Documentation

Detailed project documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| `incident_description.md` | Simulated application failure |
| `investigation_notes.md` | Actual debugging steps |
| `ai_debugging_analysis.md` | AI-generated debugging suggestions |
| `root_cause_analysis.md` | Verified root cause |
| `post_incident_report.md` | Complete post-incident report |
| `prevention_plan.md` | Future prevention strategies |

---

## What I Learned

Through this project, I learned:

- How to recreate production-like software failures.
- How to analyze application logs.
- How to use AI for debugging assistance.
- How to independently verify AI-generated suggestions.
- How to identify root causes in application code.
- How to implement fixes and input validation.
- How to write automated regression tests.
- How to prepare a professional post-incident report.

---

## AI Usage Disclosure

AI was used as a debugging assistant to:

- Analyze synthetic application logs.
- Suggest possible root causes.
- Review relevant source code.
- Recommend debugging approaches.
- Suggest regression test scenarios.
- Assist with technical documentation.

**Important:** AI-generated suggestions were not accepted automatically. The root cause was independently verified by inspecting the source code and reproducing the issue. Generated code and recommendations require human review before acceptance.

---

## Conclusion

This project demonstrates an AI-assisted debugging workflow, from reproducing a simulated application failure to identifying the verified root cause, implementing a fix, and performing regression testing.

It highlights the importance of combining AI assistance with manual verification, proper logging, database reliability, and automated testing in software development.

**Task 29 – Debugging a Production-Like Incident | AI-Assisted Software Development**

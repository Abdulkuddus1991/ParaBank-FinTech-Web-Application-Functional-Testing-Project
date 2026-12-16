

## 📌 Project Name
**ParaBank Demo Banking Application — Manual Functional Testing**

## 💻 Test Environment
- **Application Under Test:** ParaBank (parabank.parasoft.com)
- **Browser:** Google Chrome
- **Operating System:** Windows 11
- **Test Type:** Manual Functional Testing
- **Test Period:** 10 December 2026 — 14 December 2026

## 📖 About the Project
This is my personal QA portfolio project. I selected ParaBank, a well‑known demo banking web application, to practice and demonstrate my application testing skills. I analyzed the core banking business logic, designed positive, negative, and boundary‑value test cases, manually executed all test scenarios, discovered real defects, and prepared complete test summary documentation.

## 🎯 Main Goal of This Project
The main goal is to show that I can perform functional testing for banking applications by **understanding the underlying business rules first**, instead of only clicking through the user interface. In real banking systems, data accuracy, transaction integrity, and proper validation are extremely critical, because every action directly relates to money. Even though ParaBank is only a demo site, I have tried to apply real‑world banking testing principles throughout this entire project.

## 🔁 Core Business Flow
**Registration → Login → Open New Account → Accounts Overview → Transfer Funds → Bill Payment → Request Loan**

1. **Registration:** A new user creates their customer profile to gain system access
2. **Login:** The registered user authenticates to enter the account services dashboard
3. **Open New Account:** The user creates one or more bank accounts and funds them
4. **Accounts Overview:** The user can view all their accounts, balances, and transaction history
5. **Transfer Funds:** The user can move money between their own internal accounts
6. **Bill Payment:** The user can pay bills to predefined payees from their available balance
7. **Request Loan:** The user can submit a loan application by paying a down payment, and upon approval, a separate loan account is created

## 🧠 Core Banking Business Logic Analyzed
Before writing any test cases, I identified these fundamental business rules that any proper banking application must follow:
1. **Transaction Amount Rule:** All money transfers, bill payments, and loan down payments must be greater than zero. Zero or negative amounts should never be accepted.
2. **Balance Integrity Rule:** When money is deducted from one account, the exact same amount must be added to the receiving account. Both balances must update at the same time, and money must never simply disappear.
3. **Available Funds Rule:** A user cannot spend, transfer, or pay more money than their current available account balance.
4. **Traceability Rule:** Every single financial transaction must create a permanent, dated, searchable record that can be viewed later in transaction history.
5. **Separate Account Rule:** When a loan is approved, a completely separate loan account must be created, different from the user's regular savings or checking account.
6. **Input Completion Rule:** All required payment and application fields must be fully completed before the system can accept the submission.

## 🧪 Tested Modules & Scenarios
1. **User Registration** — Creating new customer accounts
2. **Open New Account** — Opening different types of bank accounts and funding them
3. **Transfer Funds** — Sending money between internal customer accounts
4. **Bill Payment** — Paying bills to defined payees
5. **Request Loan** — Submitting loan applications, down payment processing, and new loan account creation

## 📊 Test Execution Summary
- **Total Planned Test Cases:** 51
- **Executed Test Cases:** 51
- **Passed:** 49
- **Failed / Defects Found:** 2
- **Blocked:**

## 📝 Test Case Template
<img width="914" height="363" alt="Screenshot 2026-12-16 160859" src="https://github.com/user-attachments/assets/924c7bca-5dab-4476-b53a-264a6ac504bd" />


## 🐛 Defects Discovered
1. **BUG‑001:** Transfer Funds module accepts zero‑amount money transfer, which violates the core transaction amount business rule and should be strictly rejected by the system  
   **Bug Report:** [Transfer Zero amount Accepted #1](https://github.com/Abdulkuddus1991/ParaBank-FinTech-Web-Application-Functional-Testing-Project/issues/1)

2. **BUG‑002:** Bill payment can be submitted with incomplete payee information, violating the input completion business rule



# 📁 Project Files

- 📊 [SauceDemo Manual Test Cases (Excel)](https://github.com/Abdulkuddus1991/Functional-Testing-project-SuaceDemo-E-Commerce-Web-Application/blob/main/saucedemo-manual-testing-project.xlsx)

 ## 📂 Project Folder Structure 
```
parabank-functional-testing/
├── README.md
├── test-cases/
├── business-logic-notes/
├── bug-reports/
└── test-summary/
```

## 📝 Important Note
> ParaBank is only a simplified demo application, so it does not implement every single real‑world banking validation or security feature. Where these features were missing on the demo site, I have still documented what the proper business logic and test scenarios would be for a production‑level banking application.

## 👨‍💻 Tester
**Abdul Kuddus**
ISTQB‑Certified Software Tester | SQA Professional
```

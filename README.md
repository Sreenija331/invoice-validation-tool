# The Invoice That Almost Got Paid – Sreenija Sriram

## The problem, in my words

City council accounts teams receive hundreds of supplier invoices as PDFs and scans. Manually entering invoice information can lead to mistakes, incorrect calculations, and duplicate payments.

I developed an Invoice Validation Tool to extract invoice information, validate totals, identify possible duplicate invoices, and help clerks decide whether an invoice is safe to approve or needs human review.

The goal is to reduce manual effort, improve accuracy, and prevent duplicate payments.

## Questions I asked (and the answers), and questions I'd still ask

### Questions I considered and the answers

1. Who has the authority to approve invoices: a clerk or a manager?

The system provides validation results and recommendations, while the clerk makes the final approval decision.

2. Should duplicate invoices be identified using invoice numbers alone?

I assumed duplicate detection should consider the normalized vendor name, invoice number, and total amount.

3. Does the system need to support scanned handwritten invoices?

The initial implementation supports clean, digitally generated PDFs. Scanned handwritten invoices would require OCR integration.

4. How should incorrect invoice calculations be handled?

Invoices with mismatched subtotal, tax, and total amounts are flagged for human review instead of being automatically approved.

### Questions I'd still ask

Is there a payment threshold for automatic approval?

What OCR accuracy is expected for low-quality scanned invoices?

Does the existing payment system support CSV or another import format?

Should duplicate detection also consider invoice dates and similar invoice numbers?

What approval permissions should different accounts clerks and managers have?
These questions would help clarify the council's actual business requirements and guide future improvements.

## Assumptions I made

Duplicate invoices are identified using the same Vendor + Invoice Number + Total.

VAT is assumed to be 20% for the sample UK-style invoices.

Currency is GBP (£) for the sample invoices.

The clerk makes the final approval decision. The system provides validation results and recommendations.

The initial implementation supports clean, digitally generated PDFs. Scanned handwritten invoices require OCR support.

Invoice details and approval decisions are stored in MySQL for future reference and audit purposes.

## What I built and how to run it

### Technology stack

Frontend: HTML, CSS and JavaScript

Backend: Java Spring Boot

Database: MySQL (invoicedb)

ORM: Spring Data JPA / Hibernate

Build Tool: Maven

### Database tables

invoices

line_items

audit_log

### Features implemented

PDF invoice upload.

Invoice field extraction using PDF text extraction and Java regular expressions.

Vendor name, invoice number, invoice date and due date extraction.

Line item and total validation.

Duplicate detection using normalized vendor names and invoice numbers.

Approve and Send for Review functionality.

Duplicate approval protection.

Audit logging of successful decisions.

Invoice history retrieved from MySQL.

### Prerequisites

Java JDK

Maven

MySQL Server

Web browser

Spring Tool Suite

### How to Run the application 

1. Create the MySQL database using database.sql.
2. Configure database credentials in application.properties.
3. Start the Spring Boot application using Spring Tool Suite.
4. Open the frontend using the configured application URL.
5. Upload an invoice PDF and check the extracted results.

## How I checked it works

I tested the application using five sample invoice scenarios.

### Test scenarios

I tested the application using the following five scenarios:

 Test Case                 Test Scenario                                                  Expected Result 

 1                     Upload a valid invoice – ABC Supplies, INV-1001                     SAFE 
    2                     Upload the same invoice again                                     DUPLICATE 
    3                     Upload an invoice with mismatched subtotal, tax and total        NEEDS_REVIEW
    4                     Upload an invoice with vendor name variations                      DUPLICATE       
                           (lowercase and punctuation)
    5                     Upload an invoice with missing quantity                           NEEDS_REVIEW 

### How I verified

Uploaded each sample PDF through the frontend.

Checked extracted invoice information and validation results.

Verified invoice records using MySQL queries.

Checked line item records in MySQL.

Verified approval and review decisions in audit_log.

Tested that duplicate invoices cannot be approved.

### Bugs found and fixed

1. Vendor normalization

Different capitalization and punctuation in vendor names caused duplicate detection problems.

Fix: Converted vendor names to lowercase and removed punctuation and extra spaces before comparison.

2. Missing quantity

An invoice with a missing quantity could result in an empty line-item list.

Fix: Added validation to flag such invoices for human review.

## How I used AI tools

I used Meta AI and ChatGPT as development assistants throughout this project to improve my understanding, speed up development, and troubleshoot technical issues.

### Areas where I used AI assistance

Java Development: Getting guidance on implementing Spring Boot controllers, services, entity classes and repository operations.

PDF Extraction: Understanding Java regular expressions and extracting structured invoice information from PDF text.

Duplicate Detection: Debugging duplicate invoice identification and implementing vendor name normalization to handle differences in capitalization, punctuation and spacing.

SQL and Database: Writing and understanding SQL queries, database operations and audit log functionality.

Debugging and Testing: Identifying errors, understanding their causes and improving the application based on test results.

### My responsibility and verification

I reviewed the suggested code, understood the implementation and made necessary modifications.

I tested the application using five sample invoice scenarios, verified extracted information through the frontend, and checked invoice records, line items and audit logs directly in MySQL.

AI tools assisted with development, but I was responsible for the implementation, testing, debugging and final verification of the application.

## What I'd do next with more time

Integrate OCR for scanned invoices.

Integrate an AI-based invoice extraction service.

Add user authentication and role-based access.

Add CSV export for payment system integration.

Deploy the application using free hosting.

## Demo:  https://drive.google.com/file/d/1xuPGV_8i9qZcNygzTCLxYh9jk7Shc-S5/view?usp=sharing


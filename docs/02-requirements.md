# KiranaMate – Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements of KiranaMate. It serves as a reference for designing, developing, testing, and validating the application.

### 1.2 Scope

KiranaMate is a voice-first retail management application that helps kirana store owners manage billing, inventory, customers, credit transactions, and sales information.

## 2. Functional Requirements

Functional requirements describe the operations and services the application must provide.

### FR-01: Product Management

- The system shall allow users to add new products.
- The system shall allow users to view, update, and delete products.
- Each product shall contain a name, category, price, unit, available stock, and low-stock threshold.
- The system shall validate product information before saving it.

### FR-02: Voice-Based Billing

- The system shall accept billing instructions through voice input.
- The system shall convert recognized speech into text.
- The system shall identify product names and requested quantities.
- The system shall display the generated bill for user verification.
- The user shall be able to correct or remove items before confirming the bill.
- The system shall provide manual billing as a fallback when voice recognition is unavailable.

### FR-03: Sales Management

- The system shall generate a sale from a confirmed bill.
- The system shall calculate the total amount based on sale items.
- The system shall record the amount paid and the outstanding amount.
- The system shall maintain a sales transaction history.
- The system shall support walk-in customers and registered customers.

### FR-04: Customer Management

- The system shall allow users to register customers.
- The system shall store customer details such as name and phone number.
- The system shall allow users to view and update customer information.
- The system shall display customer transaction history.

### FR-05: Udhaar and Payment Management

- The system shall record credit transactions against customers.
- The system shall support full and partial payments.
- The system shall calculate the outstanding customer balance.
- The system shall maintain a history of credit and payment transactions.

### FR-06: Inventory Management

- The system shall automatically reduce stock when a sale is confirmed.
- The system shall allow users to record newly purchased stock.
- The system shall allow manual stock adjustments.
- The system shall maintain stock transaction history.
- The system shall notify users when product stock reaches its low-stock threshold.

### FR-07: Sales Dashboard

- The system shall display total sales for the current day.
- The system shall display the number of bills generated.
- The system shall display total outstanding customer credit.
- The system shall identify low-stock products.
- The system shall provide basic sales insights.

## 3. Non-Functional Requirements

Non-functional requirements define the quality attributes and constraints of the system.

### NFR-01: Usability

- The application shall provide a simple and easy-to-understand interface.
- Common billing operations should require minimal user interaction.
- The application shall support both voice and manual input.

### NFR-02: Performance

- The application should respond to normal user operations within a reasonable time.
- Database queries should be designed efficiently.
- Billing calculations should be completed without unnecessary delays.

### NFR-03: Reliability and Data Integrity

- Confirmed sales shall be stored consistently.
- Stock updates and payment records associated with a sale shall be handled as one transaction.
- The system shall prevent invalid quantities and negative payment amounts.
- Failed operations shall not leave partially updated business records.

### NFR-04: Security

- The system shall validate user input.
- Database credentials shall not be hardcoded in source code.
- Sensitive configuration shall be managed through environment variables.
- Access control can be introduced as the application evolves.

### NFR-05: Maintainability

- The backend shall follow a modular architecture.
- Business logic shall be separated from API and database access layers.
- The application shall use meaningful naming conventions and consistent coding practices.
- Important business operations shall have automated tests.

### NFR-06: Compatibility

- The application shall support modern web browsers.
- The application shall provide manual input when browser speech recognition is unsupported or unavailable.

## 4. Constraints and Assumptions

- Voice recognition depends on browser and device support.
- Voice input may require an internet connection depending on the browser implementation.
- The initial version targets a single kirana store.
- MySQL will be used for persistent data storage.
- The initial application will be developed as a modular monolith.

## 5. Future Enhancements

- Multiple-store management.
- Advanced sales analytics and reports.
- Barcode scanning.
- Payment gateway integration.
- Automated supplier management.
- Multilingual voice interaction.
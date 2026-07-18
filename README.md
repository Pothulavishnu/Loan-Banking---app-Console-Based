1. Project Name
Loan Management System (Mini POC using Java OOP)

2. Folder Structure

Oopsinheritance

│── Loan.java              (Interface)
│── LoanImpl.java          (Implementation Class)
│── PersonalLoan.java      (Child Class)
│── HomeLoan.java          (Child Class)
3. Purpose of Project
This application validates customer details and checks whether the customer is eligible for

Personal Loan

Home Loan

based on

Phone Number

Aadhaar Number

PAN Number

Salary

CIBIL Score

Age

Then it calculates the Rate of Interest (ROI).

4. OOP Concepts Used
1. Interface

Loan.java
Interface contains only method declarations.

Java

public interface Loan{

    String getAddressDetails();

    boolean isPhoneValid();

    boolean isAadharValid();

    boolean isPANValid();

    double getCustomerSalary();

    int getCibilScore();

    int getAgeInfo();

    double getROI();
}
Explain in Interview
Interface is a blueprint of a class.

It contains only abstract methods.

It provides 100% abstraction.

Every implementation class must provide the method implementation.

2. Inheritance

LoanImpl
      ↑
-------------
↑           ↑
HomeLoan  PersonalLoan
Interview explanation

HomeLoan and PersonalLoan inherit LoanImpl.

Therefore both classes reuse all common methods.

Example

Java

HomeLoan extends LoanImpl
and

Java

PersonalLoan extends LoanImpl
This avoids duplicate code.

3. Polymorphism
Loan interface methods are implemented inside LoanImpl.

Example


Loan
↓

getROI()

↓

LoanImpl

↓

PersonalLoan uses it

↓

HomeLoan uses it
One method used by multiple classes.

4. Encapsulation
Scanner object


static Scanner sc = new Scanner(System.in);
All input operations are inside one class.

Other classes simply call


hl.getCustomerSalary();
instead of writing Scanner repeatedly.

5. Abstraction
User doesn't know how validation happens.

He only calls


isPhoneValid()
Internally


phone.matches(...)
works.

Hidden implementation.

5. Regex Validation
Phone

[6-9][0-9]{9}
Means

first digit 6-9

remaining 9 digits

Total 10 digits

Aadhaar

[0-9]{12}
Exactly 12 numbers

PAN

[A-Z]{5}[0-9]{4}[A-Z]
Example


ABCDE1234F
6. Business Logic
Personal Loan

Eligible if

Age


22-62
Salary


>=50000
CIBIL


450-900
Home Loan

Age


18-75
Salary


>=30000
CIBIL


300-900
7. Rate of Interest
Base ROI


9.5%
Then

Depending on CIBIL

Personal Loan

Poor


+3.5
Fair


+2.5
Good


+1.5
Excellent


+1.0
Home Loan

Poor


+1.5
Fair


+1.0
Good


+0.5
Excellent


-2.0
8. Program Flow

Start

↓

Enter Phone

↓

Validate

↓

Enter Aadhaar

↓

Validate

↓

Enter PAN

↓

Validate

↓

Salary

↓

CIBIL

↓

Age

↓

Eligible?

↓

YES

↓

Calculate ROI

↓

Enter Address

↓

Display Address

↓

End
9. Concepts Used
✔ Interface

✔ Inheritance

✔ Method Reuse

✔ Regex

✔ Scanner

✔ String

✔ if-else

✔ Logical Operators

✔ Method Calling

✔ Return Type

✔ Variables

✔ OOP

10. Improvements (Good to Mention in Interview)
You can say:

This is a basic Proof of Concept. In a real project I would improve it by:

Implementing LoanImpl as implements Loan (currently it doesn't implement the interface).

Using method overriding so each loan type provides its own getROI().

Creating a common parent class for shared eligibility logic.

Separating validation, business logic, and user input into different classes.

Adding exception handling (try-catch) for invalid input.

Storing customer data in a database (MySQL) using JDBC.

Logging application events.

Writing unit tests.

These points show that you understand how to evolve a simple POC into a production-ready application.

11. README.md for GitHub
Markdown

# Loan Management System

## Description

This project is a Java console application developed using Object-Oriented Programming concepts.

The application validates customer details and checks eligibility for Personal Loan and Home Loan based on predefined business rules.

---

## Features

- Phone Number Validation
- Aadhaar Validation
- PAN Validation
- Customer Salary Verification
- CIBIL Score Verification
- Age Validation
- Loan Eligibility Check
- Rate of Interest Calculation
- Address Collection

---

## Technologies Used

- Java
- Eclipse IDE
- OOP Concepts
- Regular Expressions (Regex)

---

## OOP Concepts Used

- Interface
- Inheritance
- Abstraction
- Encapsulation
- Polymorphism
- Method Reuse

---

## Project Structure

Loan.java

LoanImpl.java

PersonalLoan.java

HomeLoan.java

---

## Business Rules

### Personal Loan

- Age: 22–62 years
- Salary: ₹50,000 or above
- CIBIL Score: 450–900

### Home Loan

- Age: 18–75 years
- Salary: ₹30,000 or above
- CIBIL Score: 300–900

---

## Validation

Phone Number

- Must start with 6–9
- Total 10 digits

Aadhaar

- Exactly 12 digits

PAN

- Format: ABCDE1234F

---

## Future Enhancements

- JDBC and MySQL Integration
- Exception Handling
- Spring Boot REST APIs
- Hibernate/JPA
- GUI/Web Interface
12. Common Interview Questions & Answers
Q1. Why did you use an interface?
Answer: To define a common contract for all loan-related operations. Any future loan type (e.g., Vehicle Loan or Education Loan) can follow the same set of methods.

Q2. Why inheritance?
Answer: PersonalLoan and HomeLoan share common functionality like validation and input handling. Inheritance avoids code duplication and improves reusability.

Q3. Why regex?
Answer: Regex provides a simple and reliable way to validate structured inputs such as phone numbers, Aadhaar numbers, and PAN numbers.

Q4. How is abstraction achieved?
Answer: Users call methods like isPhoneValid(), but the internal validation logic using regex is hidden from them.

Q5. How can this project be improved?
Answer: By properly implementing the interface, overriding methods where behavior differs, adding exception handling, connecting to a database with JDBC, and exposing the functionality through REST APIs using Spring Boot.

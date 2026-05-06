# 2BL23CS161Compoundinterestcalculator


# Compound Interest Calculator

## Problem Title
Compound Interest Calculator

## Concept Practiced
doGet() / doPost()

## Description
This is a Java Servlet web application that calculates Compound Interest and Maturity Amount.

The user enters:
- Principal Amount
- Rate of Interest
- Time in Years
- Compounding Frequency

The servlet calculates the Compound Interest using the formula and displays the result.

## Formula Used

A = P × (1 + R / N / 100) ^ (N × T)

CI = A - P

Where:
- P = Principal Amount
- R = Rate of Interest
- T = Time in years
- N = Frequency value
- A = Maturity Amount
- CI = Compound Interest

## Frequency Values
- Yearly = 1
- Half-Yearly = 2
- Quarterly = 4

## Folder Structure

CompoundInterestCalculator/
├── src/
│   └── main/
│       ├── java/
│       │   └── CompoundInterestServlet.java
│       └── webapp/
│           ├── index.html
│           └── WEB-INF/
│               └── web.xml
└── README.md

## Requirements
- JDK 17 or above
- Apache Tomcat 10
- VS Code or Eclipse
- Browser

## How to Run

1. Install JDK 17.
2. Install Apache Tomcat 10.
3. Create the project folder structure.
4. Add `index.html` inside `src/main/webapp`.
5

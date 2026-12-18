# Football School Management System

> 🇧🇷 [Leia em português](README.md)

A **Java 21 + Swing** desktop application for youth football schools to manage students, classes, attendance, performance reviews, announcements and monthly fees. It was built over a full Software Engineering semester: requirements, modeling, development with design patterns, automated tests, TDD and maintenance.

🎬 **[Demo video](https://drive.google.com/file/d/1ID43jVZuVDwP_R85njV5CMKJZdJn8X-H/view?usp=sharing)**

## Features

- **Admin:** registers students, guardians and coaches; manages payment plans; tracks invoices and overdue payments.
- **Coach:** takes attendance, records technical/tactical/behavioral reviews, posts announcements.
- **Guardian:** sees the student's progress, the notice board and the payment status.

## Architecture

MVC with a repository layer (`domain`, `repository`, `service`, `view`, `test`).

- **Repository pattern** (my part): services depend only on repository interfaces injected through the constructor. Current implementations are in-memory, so moving to a database does not touch the business logic, and services are easy to test with controlled data.
- **Observer:** `FinanceiroService` notifies the UI when a payment is recorded.
- **Singleton:** the in-memory repositories and `AuthService` have a single shared instance.

## Software engineering practice

9 user stories with acceptance criteria and a traceability matrix (revised from V1 to V2), sequence diagrams and screen prototypes, a quality plan, Given/When/Then test scenarios, JUnit 5 unit and integration tests, three features built with TDD, and a maintenance round that fixed four bugs and refactored the code.

## Running

JDK 21 + an IDE with JUnit 5 (built in Eclipse). Import `Codigo` as an existing Java project and run `com.escolinha.view.MainFrame`. Run `com.escolinha.test` as a JUnit test suite.

## Team

Bruno Correa Borges Silva ([@BrunoCorrea39](https://github.com/BrunoCorrea39)), João Lucas ([@JoaoLucasDrummond](https://github.com/JoaoLucasDrummond)) and Guilherme Alves Silva ([@4lvves](https://github.com/4lvves)) — Software Engineering course, UTFPR Apucarana, 2025/2.

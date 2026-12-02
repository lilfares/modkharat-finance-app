# Modkharat | Personal finance in Arabic and English

Modkharat helps a user record expenses, track budgets and decide whether a savings goal fits their spending. Two Information Systems students developed the application at King Abdulaziz University. A survey of **221 respondents** informed the team's requirements.

**My contribution.** I documented user stories, worked on the interface design and shared mobile application development with my teammate. The architecture and features described below represent the team's work. — Fares Hamza Alshehri

## From an expense to a category

The Expo and React Native client accepts expense inputs including receipts, voice and transaction messages. The Express backend calls Gemini to extract structured fields and suggest a category from an allowed list. It maps the returned category name to a database record. An unavailable category can remain unset.

## From a goal to a savings plan

The planner builds a spending context and distinguishes fixed essentials, flexible essentials and discretionary categories. Example plans in Arabic and English prompts illustrate the expected output. Claude is one supported planning engine. Code validates suggested cuts against eligible categories and the user's reduction limit, with a rule-based fallback. This is few-shot prompting during inference. The project makes no claim about training Claude or Gemini.

## Architecture

```mermaid
flowchart LR
  App["React Native · Expo · TypeScript"] --> API["Express REST API"]
  API --> Auth["Supabase Auth"]
  API --> DB[("PostgreSQL: transactions, budgets, goals, categories")]
  API --> Import["Receipt, voice and SMS import"]
  Import --> Gemini["Gemini: extract fields and suggest category"]
  API --> Plan["Planner: spending history and constraints"]
  Plan --> Claude["Claude: evaluate goal and propose adjustments"]
  Plan --> Rules["Validation and rules fallback"]
```

The API checks bearer tokens with Supabase and supplies the authenticated user ID to request handlers. Migrations cover transaction records, recurring expenses, budget categories and planner preferences. The mobile interface supports Arabic and English.

## Scope of this portfolio

This repository contains an independently written case study. Shared application code, credentials, individual survey records and financial examples from the original working archive are private. The survey count measures research participation. Live adoption, model accuracy and financial outcomes were outside the reviewed evidence.

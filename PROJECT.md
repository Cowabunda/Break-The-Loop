# Break the Loop

**An adaptive smoking-cessation support platform.** Graduation project, Software Engineering.

A web and mobile platform that helps users identify patterns in their smoking habits and receive relevant, personalized coping suggestions when cravings occur.

**Development plan:** Semester 1: web platform. Semester 2: mobile and adaptive features.

> Source: the initial proposal submitted to the project supervisor. Feature priorities, implementation details, and evaluation scope will be refined after supervisor discussion. Update this file as decisions change.

## 1. Overview

Break the Loop focuses on the situations and routines that trigger cigarette cravings. It is more than a smoke-free-day counter: users record smoking events, cravings, and possible triggers. The system uses these logs to highlight recurring patterns and suggest practical coping strategies.

It is a behavioral-support tool, **not** a medical diagnostic system or a replacement for professional care.

## 2. Problem

People often smoke in response to recurring cues such as stress, boredom, social situations, or after-meal routines. Generic trackers show progress but don't help users understand the circumstances that come before smoking. Combining habit tracking with trigger awareness and feedback-informed suggestions makes that information actionable.

## 3. Solution

The platform collects structured, user-entered data about smoking and cravings, summarizes patterns, and presents coping suggestions matched to those patterns.

Example: if a user often reports cravings after meals, the app suggests planning a short walk or another alternative activity at that time. Users mark whether a suggestion was useful, and the system uses that to refine which suggestions it prioritizes.

## 4. Objectives

- Build a usable web application for recording smoking behavior and cravings.
- Provide a dashboard for trends, smoke-free progress, and estimated cigarette-related spending.
- Identify recurring user-reported triggers using transparent, explainable logic.
- Implement a recommendation component that suggests coping strategies and records user feedback.
- Extend the platform to mobile in semester 2, reusing the backend where practical.
- Evaluate usability, data-flow correctness, and perceived relevance of recommendations.

## 5. Features

### Semester 1 — Web application

- User profile and smoking baseline (e.g. cigarettes per day, approximate cost per pack).
- Smoking and craving logs: time, intensity, and user-selected trigger categories.
- Dashboard with trends, progress indicators, and estimated spending.
- Basic trigger-pattern summaries and a rules-based coping-suggestion engine.
- Feedback on suggestions to support later personalization.

### Semester 2 — Mobile and enhancements

- Mobile interface connected to the same backend and account data.
- Quick-access craving-support flow with short, optional coping exercises.
- User-configurable reminders and contextual notifications.
- Improved recommendation ranking based on logged patterns and feedback.
- Optional exploration of machine learning, only if suitable data and evaluation methods exist.

## 6. Technical Approach (proposed, not final)

Progress from a small working web prototype to a full-stack application:

- **Initial interface:** HTML, CSS, JavaScript.
- **Backend:** Node.js + Express.
- **Database:** relational, e.g. PostgreSQL.
- **Mobile:** possibly React Native, reusing JavaScript knowledge and the existing API.

The final stack will be confirmed after reviewing requirements and the semester 1 scope.

The initial recommendation engine uses **transparent rules** based on user-entered logs. This is feasible for a solo developer and easier to test and explain than an unsupported claim of advanced AI. Advanced personalization or ML is explored only if there is enough appropriate data.

## 7. Evaluation

- Functional tests.
- Usability feedback from a small group of testers.
- Whether recommendations are understandable and relevant to users.

Possible measures: completion of core tasks, user-reported usefulness, engagement with logging and coping features. Claims about actual cessation outcomes would require a separate, properly designed study.

## 8. Scope, Ethics, and Limitations

- Informational and behavioral support only. No diagnosis, no treatment, no guarantee of quitting.
- Smoking and craving logs are sensitive: minimize collected data, protect accounts and stored data, and make clear how data is used.
- User testing and personal data collection follow university guidance and require appropriate consent.

## 9. Expected Outcome

A functioning web platform with documented architecture, database-backed logging, visual progress summaries, trigger analysis, and an explainable recommendation component, followed by a mobile extension with enhanced personalization. Demonstrates full-stack engineering, data modeling, user-centered design, testing, and iterative development.

## 10. Roadmap

| Stage | Planned work | Deliverable |
|---|---|---|
| Discovery and design | Confirm requirements, user flows, and data model | Proposal and system design |
| Web foundation | Build pages, forms, and browser-side interactions | Working front-end prototype |
| Full-stack version | Add API, database, logs, analytics, rules-based suggestions | Semester 1 web application |
| Mobile extension | Mobile interface, notifications, improved personalization | Semester 2 mobile version |
| Testing and report | Functional tests, usability feedback, document limitations | Evaluation and final documentation |

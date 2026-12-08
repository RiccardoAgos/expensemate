# ExpenseMate

A personal finance app for **iOS and Android**, designed and developed by **Riccardo Agostini** from product idea to store release.

Organise trips, projects and everyday spending into periods, each with its own budget, categories and expense history. ExpenseMate does not require linking a bank account or payment card.

[App Store](https://apps.apple.com/app/id6792808041) · [Google Play](https://play.google.com/store/apps/details?id=com.riccardoagostini.expensemate) · [Personal website](https://riccardoagos.github.io/)

## Product highlights

- Plan periods, track budgets and record expenses by category.
- Review spending history and compare periods.
- Use the AI assistant through text or voice, in Italian or English.
- Handle multi-step requests, missing information and confirmations within a conversation.

<p>
  <img src="images/home.jpg" alt="ExpenseMate budget dashboard" width="260" />
  <img src="images/assistant-chat.jpg" alt="Creating a period and adding an expense through the AI assistant" width="260" />
</p>

## Engineering

| Area | Technologies |
| --- | --- |
| Mobile | React Native, Expo, TypeScript, Expo Router |
| Backend | Node.js, AWS Lambda, API Gateway |
| Authentication and data | Amazon Cognito, DynamoDB |
| AI | OpenAI Agents SDK, tool calling, speech-to-text and text-to-speech |
| Subscriptions | RevenueCat |
| Testing | Jest and React Native Testing Library; backend workflow checks |

The mobile app calls authenticated APIs through API Gateway. Cognito handles user identity, Lambda executes backend operations and DynamoDB stores application data. The assistant runs on the backend, uses specialist agents and application tools, and asks for missing information before completing operations. Application code controls workflow execution and confirmations; financial analysis uses deterministic calculations from API data.

I built the mobile interface, backend integration and AI workflows, and managed testing and store delivery. The project includes automated checks for data handling, voice interaction, quotas and assistant workflows.

## About this repository

This is a **public project showcase**, not the application source repository. App and backend source code remain private. Screenshots are product presentation examples; no user database, credentials or deployment configuration is included.

For runnable public code, see my [Telegram Event Assistant](https://github.com/RiccardoAgos/telegram-event-assistant) and [Telegram Scheduler Bot](https://github.com/RiccardoAgos/telegram-scheduler-bot).

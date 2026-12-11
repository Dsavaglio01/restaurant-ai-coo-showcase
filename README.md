# Restaurant AI COO — Operational Intelligence Platform

An AI-powered operational intelligence platform designed to help multi-location restaurant operators understand business performance, identify operational issues and make data-informed decisions.

## Project Overview

**Role:** Founder & Software Engineer

**Status:** Functional MVP

**Development time:** Approximately four weeks

The platform originated from conversations with a multi-location restaurant operator, whose feedback identified an opportunity to improve operational visibility through automated analytics and conversational AI.

Rather than relying on a language model to perform financial calculations, the platform combines a deterministic analytics engine with LLM orchestration to generate evidence-grounded operational insights.

## Engineering Highlights

- Developed a functional full-stack MVP within four weeks.
- Engineered a deterministic Python analytics engine for restaurant financial and operational analysis.
- Implemented an LLM orchestration layer using the OpenAI Responses API and custom tool calling.
- Developed interactive dashboards, conversational analytics and automated operational summaries.
- Implemented 385 automated pytest tests covering analytics logic, financial calculations and AI tool execution.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Analytics engine and backend logic |
| FastAPI | Backend API development |
| React | Interactive frontend |
| TypeScript | Frontend application logic |
| Tailwind CSS | User interface styling |
| OpenAI Responses API | LLM orchestration and tool calling |
| JSON | MVP data persistence |
| pytest | Automated testing |
| Git | Version control |

## Core Functionality

### Operational Dashboard

Provides restaurant operators with a consolidated view of financial and operational performance.

### Deterministic Analytics Engine

Performs structured calculations and analysis, including:

- Financial performance metrics
- Cross-location comparisons
- Sales channel analysis
- Daypart analysis
- Operational performance summaries

### Conversational AI

Enables operators to ask natural-language questions about restaurant performance.

The language model identifies relevant analytical tools, requests additional evidence when necessary and interprets the results returned by the deterministic analytics engine.

### Multi-Location Analysis

Supports comparative analysis across restaurant locations, helping operators identify differences in performance and investigate potential operational issues.

### Operational Reporting

Provides plain-language performance summaries and morning and evening operational alerts.

## Architectural Approach

The system separates numerical computation from language model reasoning.

The deterministic analytics engine is responsible for calculating financial metrics and retrieving structured evidence. The LLM is responsible for selecting analytical tools, interpreting their outputs and communicating findings in natural language.

This separation is designed to improve numerical reliability, testability and transparency while retaining the flexibility of conversational AI.

## System Architecture

```mermaid 
flowchart TD
    U["Restaurant Operator"]

    subgraph Frontend["Frontend — React / TypeScript"]
        D["Operational Dashboard"]
        C["Conversational AI"]
        R["Reports and Alerts"]
    end

    subgraph Backend["Backend — Python / FastAPI"]
        API["REST API"]
        O["LLM Orchestration"]
        T["Custom Analytics Tools"]

        subgraph Engine["Deterministic Analytics Engine"]
            F["Financial Metrics"]
            L["Location Comparisons"]
            S["Sales Channel Analysis"]
            P["Daypart Analysis"]
        end
    end

    AI["OpenAI Responses API"]
    DATA["Restaurant Data — JSON / Synthetic"]

    U --> D & C & R
    D & C & R <--> API
    API <--> O
    O <--> AI
    O <--> T
    API --> Engine
    T --> Engine
    Engine <--> DATA

    classDef frontend fill:#172554,stroke:#60a5fa,color:#ffffff
    classDef backend fill:#312e81,stroke:#818cf8,color:#ffffff
    classDef analytics fill:#064e3b,stroke:#34d399,color:#ffffff
    classDef external fill:#422006,stroke:#f59e0b,color:#ffffff

    class D,C,R frontend
    class API,O,T backend
    class F,L,S,P,DATA analytics
    class AI external
```

## Automated Testing

The project includes 385 automated pytest tests covering the deterministic analytics engine and AI tool execution.

Testing is a core component of the architecture because inaccurate financial calculations could undermine the reliability of operational recommendations.

## Project Status

The platform is a functional MVP developed using synthetic restaurant data.

Live point-of-sale integrations and production deployment have not yet been implemented.

## Source Code Availability

This repository serves as a public technical showcase of the platform's architecture, engineering decisions and implemented functionality.

The original application source code remains private.

## Author

Dominic Savaglio — Founder & Software Engineer

[LinkedIn](https://www.linkedin.com/in/dominic-savaglio-2704aa1a9/) | [Portfolio](https://dsavaglio01.github.io/)

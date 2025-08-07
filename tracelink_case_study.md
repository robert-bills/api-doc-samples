# Case Study: APT-SCWM API Quickstart & Developer Onboarding

## Overview

During my time at TraceLink, I was tasked with improving the developer experience for our Agile Process Teams (APT) APIs, specifically the APT-SCWM module. My goal was to enhance the API documentation with real-world examples, interactive code samples, and testable payloads that accelerated developer onboarding.

## Responsibilities & Contributions

I designed and authored:
- A full Python-based interactive quickstart
- A detailed request formatting guide with payload breakdowns
- A supporting `utils.py` module to help devs generate, modify, and send requests without needing a full SDK
- Structured documentation pages that link together cleanly from setup to advanced usage

## Collaboration  

Authentication documentation was written by Kourtney Meiss, whose contributions ensured secure, accurate onboarding for developers.

## My Approach

I wanted to recreate the onboarding process as faithfully as I could, so I used the notes I made during my own product onboarding as a reference. This helped me anticipate questions commonly asked by developers experienced with APIs but new to AsyncAPI or TraceLink’s products.

I created an interactive walkthrough developers could follow directly from a Python terminal, with zero additional tooling required. Each step introduced a new concept (e.g., header construction, payload nesting, response parsing), building confidence through immediate feedback.

The request documentation was built around:
- **Clarity of purpose**
- **Field-level explanation**
- **Examples aligned to real-world use cases**

To support faster prototyping, I wrote the `utils.py` module to help generate common request structures, submit mock or real API calls, and visualize output for debugging.

While I used Python for my code-based samples, the API is language-agnostic and can be accessed from any platform that supports HTTPS requests.

## Outcome

The new onboarding assets were integrated into the TraceLink developer portal and internal tools. They remain part of the public-facing [TraceLink/code-samples](https://github.com/tracelink/code-samples) repository, where my contributions are visible via commit history. These materials continue to provide developers with a smoother onboarding experience and remain part of the team’s go-to technical enablement resources.

## Public Reference

📎 [TraceLink/code-samples GitHub Repository](https://github.com/tracelink/code-samples)

🧾 My contributions include:
- [`APT-SCWM Quickstart`](https://github.com/tracelink/code-samples/blob/main/python/quickstart.md)
- [`utils.py`](https://github.com/tracelink/code-samples/blob/main/python/utils.py)
- Request formatting and supporting onboarding material

# Building a Spring Boot REST Application with AI Structured Output and Prompt Engineering

> **Submitted by:** Bagdan Sialitski (`71669`)  
> **Course:** Team Project – Faculty of Computer Engineering (Vistula University)  
> **Track:** Basic Track (Theoretical Technical Presentation — 40+ minutes, no runnable application required)  
> **Combined Topics:** **A11** – Spring Boot: Building a Complete REST Application + **A21** – [AI] Structured Output and Prompt Engineering

---

## Authors and contributions

| Role | Full Name | Student ID | GitHub Username | Primary Ownership & Contributions |
| :--- | :--- | :---: | :--- | :--- |
| **Student 1** | Mykyta Yevchuk | `73369` | [@vistula-team-project-73369](https://github.com/vistula-team-project-73369) | **Topic A11 Lead (Spring Boot REST):** Layered REST architecture (`Controller -> Service -> Repository`), HTTP resource & status-code modeling, immutable Java Record DTOs, Jakarta Bean Validation (`@Valid`), centralized `@RestControllerAdvice` / RFC 9457 `ProblemDetail` error handling, Spring layers architecture diagram, end-to-end architecture & resilience patterns (Virtual Threads, timeouts, circuit breakers, dual validation), backend operational pitfalls, backend Q&A, and 18 slides of narration (3,007 words, 49.8%). |
| **Student 2** | Bagdan Sialitski | `71669` | [@vistula-team-project-71669](https://github.com/vistula-team-project-71669) | **Topic A21 Lead (AI Structured Output & Prompt Engineering):** Prompt anatomy (System/User/Assistant roles, temperature & `max_tokens`), core prompt patterns (Zero-Shot, Few-Shot, Structured Chain-of-Thought, XML delimiters, prompt versioning), JSON Schema contracts, structured output mechanisms comparison diagram, Constrained Decoding (CFG/FSM logit masking), Spring AI `ChatClient` & `BeanOutputConverter`, framework & LLM hosting comparisons (Quarkus/FastAPI, Cloud vs Ollama), AI security pitfalls (OWASP LLM Top 10), testing/observability, AI Q&A, and 18 slides of narration (3,036 words, 50.2%). |

---

## Links

- **GitHub Repository URL:** <https://github.com/vistula-team-project-73369/presentation-springbootrest-structured-output>
- **YouTube Recording URL:** <https://youtu.be/lfyfxqeIO4Q>
- **Direct PowerPoint Slides:** <https://github.com/vistula-team-project-73369/presentation-springbootrest-structured-output/blob/main/springbootrest_structured-output.pptx>

---

## Learning objectives

After watching this presentation and reviewing the slides and diagrams, viewers will be able to:

1. **Design contract-first Spring Boot REST APIs (Topic A11):** Structure clean layered applications (`Controller -> Service -> Repository`), model plural noun URIs and idempotent HTTP semantics, isolate JPA entities behind immutable Java Record DTOs, validate requests declaratively with Jakarta Bean Validation (`@Valid`), and return standardized RFC 9457 `ProblemDetail` responses via `@RestControllerAdvice`.
2. **Engineer reliable prompts and structured AI outputs (Topic A21):** Separate instruction policy from untrusted user input using System/User roles and XML delimiters, apply few-shot and key-ordered Structured Chain-of-Thought patterns, author strict JSON Schema contracts, explain how Constrained Decoding (FSM logit masking) outperforms prompt-only JSON and tool calling for REST backends, and bind schemas to Java Records using Spring AI `BeanOutputConverter`.
3. **Architect resilient end-to-end Spring Boot + LLM pipelines:** Trace a full synchronous REST-to-LLM request lifecycle incorporating dual-layer validation (constrained syntax + Java business invariants), bounded retry loops with error hints, Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`), explicit HTTP timeouts, Resilience4j circuit breakers, and deterministic manual-review fallbacks.
4. **Evaluate real-world trade-offs and avoid production anti-patterns:** Compare Spring Boot against Quarkus and Python FastAPI, weigh hosted cloud LLM APIs against self-hosted Ollama models (GDPR, cost, accuracy), mitigate OWASP LLM Top 10 and thread-starvation pitfalls, and separate deterministic mocked CI builds from offline golden-dataset prompt evaluations.



---

## Contents and timestamps

### Module Overview

| Module | Topics Covered | Slides |
| :--- | :--- | :---: |
| **Module 1** | Introduction, Core Problem & Learning Objectives | 1–4 |
| **Module 2A** | Topic A11 — Spring Boot REST Fundamentals, DTOs, Validation & Errors | 5–13 |
| **Module 2B** | Topic A21 — Prompt Engineering, JSON Schema, Constrained Decoding & Spring AI | 14–22 |
| **Module 3** | Combined End-to-End Architecture, Alternatives, Common Mistakes & Testing | 23–31 |
| **Module 4** | Production Checklist, Key Takeaways, Q&A Talking Points & Official References | 32–36 |

### Detailed Slide-by-Slide Timestamps

| Timestamp | Slide | Speaker | Topic / Slide Title |
| :---: | :---: | :---: | :--- |
| `00:00` | 1 | A | Title Slide — Building a Spring Boot REST Application with AI Structured Output and Prompt Engineering |
| `01:30` | 2 | A | The Core Problem: Deterministic APIs Meet Probabilistic AI |
| `03:27` | 3 | B | Why Combine A11 and A21? A Unified Architectural Vision |
| `04:53` | 4 | B | Presentation Roadmap & Learning Objectives |
| `06:16` | 5 | A | Module 2A Divider — Spring Boot: Building a Complete REST Application (A11) |
| `07:14` | 6 | A | Spring Boot Auto-Configuration & REST Foundations |
| `09:19` | 7 | A | Layered REST Architecture: Clean Separation of Concerns |
| `11:35` | 8 | A | REST Resource Modeling & HTTP Method Semantics |
| `13:35` | 9 | A | HTTP Status Codes as a Machine-Readable Contract |
| `15:31` | 10 | A | Controller Layer: Thin & Declarative Request Mapping |
| `17:25` | 11 | A | Java Records as Immutable API Contracts (DTOs) |
| `19:22` | 12 | A | Declarative Input Validation with Jakarta Bean Validation |
| `21:16` | 13 | A | Centralized Error Handling with RFC 9457 Problem Details |
| `23:14` | 14 | B | Module 2B Divider — AI Structured Output & Prompt Engineering (A21) |
| `23:59` | 15 | B | Anatomy of an LLM Prompt: Roles & Decoding Controls |
| `25:17` | 16 | B | Core Prompt Engineering Patterns for Classification & Extraction |
| `26:32` | 17 | B | Delimiters, Templates & Prompt-as-Code Maintainability |
| `27:42` | 18 | B | Why Free-Form LLM Text Breaks Production REST Backends |
| `28:56` | 19 | B | JSON Schema as the Machine-Readable Output Contract |
| `30:14` | 20 | B | Comparing Structured Output Mechanisms |
| `31:39` | 21 | B | Under the Hood: How Constrained Decoding Guarantees Valid JSON |
| `33:03` | 22 | B | Spring AI Integration: ChatClient & BeanOutputConverter |
| `34:26` | 23 | A | Module 3 Divider — Combined End-to-End Architecture, Alternatives & Common Mistakes |
| `35:33` | 24 | A | End-to-End Request Flow Architecture |
| `37:50` | 25 | A | Dual-Layer Validation, Bounded Retries & Graceful Fallbacks |
| `39:41` | 26 | A | Designing Resilient AI Service Boundaries in Spring Boot |
| `41:25` | 27 | B | Framework Alternatives: Spring Boot vs Quarkus vs FastAPI |
| `42:47` | 28 | B | Model Hosting Alternatives: Cloud LLM APIs vs Local Models (Ollama) |
| `44:03` | 29 | B | Common Mistakes (Part 1): AI Contract & Security Pitfalls |
| `45:22` | 30 | A | Common Mistakes (Part 2): Backend & Operational Pitfalls |
| `47:20` | 31 | B | Observability, Offline Evaluation & Deterministic Testing |
| `48:36` | 32 | A | Architectural Checklist: Production Readiness (A11 + A21) |
| `50:29` | 33 | B | Key Takeaways: Synthesizing Spring Boot REST & Structured AI |
| `51:42` | 34 | A | Anticipated Q&A Talking Points: Spring Boot & Resilience |
| `53:23` | 35 | B | Anticipated Q&A Talking Points: AI & Prompt Engineering |
| `54:45` | 36 | B | Official References & Authoritative Documentation |

---

## Repository Structure

```text
presentation-springbootrest-structured-output/
├── README.md                             # Course documentation, authors/IDs, links, timestamps & references
└── springbootrest_structured-output.pptx # Editable 36-slide 16:9 presentation with full speaker notes
```

---

## References

### Topic A11 — Spring Boot, REST & HTTP Standards
1. **Spring Boot Official Reference Documentation:** <https://docs.spring.io/spring-boot/reference/>
2. **Spring Framework Web MVC & Error Responses (`ProblemDetail`):** <https://docs.spring.io/spring-framework/reference/web/webmvc.html>
3. **Jakarta Bean Validation 3.0 Specification:** <https://jakarta.ee/specifications/bean-validation/3.0/>
4. **IETF RFC 9110 — HTTP Semantics:** <https://www.rfc-editor.org/rfc/rfc9110.html>
5. **IETF RFC 9457 — Problem Details for HTTP APIs:** <https://www.rfc-editor.org/rfc/rfc9457.html>
6. **Resilience4j Official Documentation (Circuit Breaker & Retry Patterns):** <https://resilience4j.readme.io/docs>

### Topic A21 — Spring AI, Structured Outputs, Prompt Engineering & Security
7. **Spring AI Official Reference — Structured Output Converter (`BeanOutputConverter`):** <https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html>
8. **Spring AI Official Reference — ChatClient API & Prompt Templates:** <https://docs.spring.io/spring-ai/reference/api/chatclient.html>
9. **OpenAI API Documentation — Structured Outputs & JSON Schema:** <https://platform.openai.com/docs/guides/structured-outputs>
10. **JSON Schema Specification (Draft 2020-12):** <https://json-schema.org/specification>
11. **OWASP Top 10 for Large Language Model Applications:** <https://genai.owasp.org/llm-top-10/>
12. **Ollama Documentation — Structured Outputs:** <https://ollama.com/blog/structured-outputs>

### Visual Asset Attribution & Licensing
- All three technical diagrams embedded inside `springbootrest_structured-output.pptx` (Slides 7, 20, and 24) are **100% original works** created by the authors. No copyrighted third-party images were reused.

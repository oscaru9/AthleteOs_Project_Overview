# AthleteOS

A private, offline-first strength training, nutrition, and recovery telemetry application built with React, TypeScript, Express, Firebase, and selective server-side Gemini AI integration.

---

## 1. Project Overview

**AthleteOS** is a web-based Progressive Web App (PWA) designed for strength athletes who want structured progressive overload guidance, daily compliance tracking, and performance analytics without social feeds, subscriptions walls, or cloud-only lock-in.

The application pairs a deterministic local-first sports-science core (1RM modeling, progressive overload rules, PR detection, daily compliance scoring, and historical analytics) with an Express backend that mediates optional, strictly quota-controlled multimodal Gemini AI workflows.

---

## 2. Problem Statement

Many commercial fitness trackers suffer from three practical limitations:

1. **Reactive calorie inflation:** Eating goals often drift upward automatically based on estimated step burn, undermining controlled hypertrophy or fat-loss phases.
2. **Social noise and cloud dependency:** Core gym logging frequently requires continuous connectivity or exposes user activity to social timelines, while locking historical progression behind paywalls.
3. **Weak separation between rules and generative AI:** Simple arithmetic (load progression, 1RM estimation) is sometimes handed to LLMs inconsistently, while genuinely unstructured tasks (parsing coach PDFs/DOCX files or estimating macros from meal photos) still require manual data entry.

AthleteOS addresses these issues by keeping core training, nutrition, and analytics deterministic and functional offline in the browser, while reserving generative AI for unstructured ingestion and natural-language interpretation behind an authenticated server boundary.

---

## 3. Key Features

### Daily 4-Ring Compliance Dashboard ("Perfect Day")
- Tracks four independent daily pillars: **Strength** (session logged), **Cardio** (steps converted to active calories + active workout burn), **Fuel** (calories within a fixed ±100 kcal target window, decoupled from step count), and **Recovery** (sleep duration vs. target hours).
- Highlights a "Perfect Day" state only when all four rings meet their criteria.

### Deterministic Workout Logger & Weekly Split Manager
- Includes 50 predefined exercises across 7 muscle group filters plus custom exercise creation and 5 preset weekly splits (PPL, Upper/Lower, Arnold, Bro Split, Full Body).
- Tracks weight, reps, and Reps In Reserve (RIR 0–5), automatically computes Brzycki 1RM, RIR-adjusted 1RM, set volume, and real-time 1RM/Volume personal records.
- Integrated timestamp-accurate rest timer (Web Audio alert, vibration, and optional browser notifications) that stays synchronized across background tab switches.

### Nutrition Journal & Diet Plan Importer
- Supports manual logging, preset athletic meals, itemized macro breakdowns, and fixed target windows (`±100 kcal`) with default 30% / 45% / 25% protein/carb/fat macro splits when no custom diet plan is loaded.
- Imports structured meal slots from `.pdf`, `.docx`, images, or pasted text via server-side parsing and provides a meal-swap assistant grounded in remaining daily calories and macros.
- Automatically falls back to a clearly labeled local heuristic estimator when offline.

### Strength & Body-Composition Analytics
- Multi-timeframe filtering (`1d`, `1w`, `1m`, `2m`, `6m`, `all`) with period-over-period comparisons (prior window or early-vs-recent half split).
- Custom SVG visualizations for Adjusted vs. Raw 1RM, tonnage per session, proximity-to-failure intensity (%), and body weight vs. caloric intake correlation.
- Built-in Analytics Performance Coach chat grounded strictly in a sanitized snapshot of the user's visible KPIs and history.

### Offline-First Privacy, Local Security & Cloud Sync
- Local persistence in browser `localStorage` with JSON workspace export/import and optional WebAuthn biometric passkey + salted SHA-256 PIN lock (with 5-attempt / 30-second lockout and recovery flows).
- Optional Google Sign-In via Firebase Authentication for bidirectional workspace synchronization with Cloud Firestore.
- Installable PWA with Workbox precaching and offline status detection, plus full multi-language UI support (`en`, `es`, `fr`, `de`, `pt`, `ja`) and global `lbs`/`kg` unit conversion.

---

## 4. Mathematical & Algorithmic Approach

All training recommendations, strength metrics, and compliance scores are computed deterministically on the client without relying on an LLM:

- **Brzycki 1RM & RIR Adjustment:** Raw 1RM is estimated using the Brzycki equation ($\text{1RM} = W / (1.0278 - 0.0278 \cdot R)$, with repetition clamping above 15 reps). Effective repetitions ($R + \text{RIR}$, with $\text{RIR} \in [0, 5]$) produce an **Adjusted 1RM** to account for proximity to muscular failure.
- **Rule-Based Progressive Overload Engine:** Evaluates the athlete's most recent prior session for the selected exercise, exercise category (`Compound` vs. `Isolation`), training phase (`Bulking`, `Cutting`, `Maintenance`), and `Deload` / low-energy status:
  - *Deload:* Drops top-set load by 20% (rounded to 5 lb gym increments) and trims set volume.
  - *Compound lifts:* Increases load (+5 lbs, or +10 lbs during Bulking when $\text{RIR} \ge 3$) when reserve exceeds 2 RIR; preserves load during Cutting; targets +1 repetition otherwise.
  - *Isolation lifts:* Progresses repetitions (+2 reps) and sets (up to 4 sets when $\text{RIR} \ge 2$) until reaching 15+ reps with reserve, then steps up weight and resets reps to 10.
- **Daily Compliance & Energy Conversion:** Step counts convert to active calories at $0.04\ \text{kcal/step}$, summed with active workout calories. Nutritional adherence uses a fixed target window (`[target - 100, target + 100]`).
- **Statistical Timeframe Aggregation:** Computes per-session peak Adjusted 1RM, total volume, average RIR, and a bounded proximity-to-failure intensity index (`60%–100%` mapped linearly from RIR 5 to 0), comparing equal-length prior windows or session-count halves for the all-time view.

---

## 5. Strategic Use of Generative AI

Generative AI (via the `@google/genai` SDK on the Node.js/Express backend) is applied strictly where deterministic logic is insufficient:

| Feature | Engine | Offline Behavior |
| :--- | :--- | :--- |
| 1RM, Progressive Overload, PRs, 4-Ring Scoring, Analytics Charts | **100% Deterministic (Client)** | Full native support |
| Meal Macro Estimation (Text & Photo) | **Server-side Gemini** | Heuristic keyword fallback (`isHeuristicFallback: true`) |
| Workout & Diet Document Parsing (PDF/DOCX/Image/Text) | **Server-side Gemini** | Local regex/section parser fallback |
| Nutrition Meal-Swap & Analytics Coach Chats | **Server-side Gemini** | Scaled local meal-swap fallback / clear offline notice |

Every AI endpoint uses structured JSON schemas, explicit output token caps (`1024` or `4096` tokens), bounded context truncation/sanitization, and a capped model fallback list that aborts immediately on non-transient HTTP errors (`400`, `401`, `403`, `404`, `422`).

---
## 6. System Architecture

```mermaid
flowchart LR
    U["Athlete / PWA Browser"] --> UI["React 19 + TypeScript UI"]
    UI --> DET["Deterministic Engines<br/>Brzycki 1RM, Coach Rules,<br/>4-Ring, SVG Analytics"]
    UI --> LS[("localStorage DB")]
    UI -->|Firebase Auth + Owner-Only Rules| FS[("Cloud Firestore")]
    UI -->|HTTPS + Bearer ID Token| API["Express Backend Server"]
    API --> SEC["Auth Guard, UID Allowlist & Rate/Quota Control"]
    SEC --> VAL["Payload, MIME Magic-Byte & Zip-Bomb Validators"]
    VAL --> GEM["Google Gemini API"]
```

---




## 7. AI-Assisted Development Methodology

AthleteOS was developed through an iterative **AI-assisted development workflow**, combining human problem-solving, mathematical reasoning, functional design, and AI-generated software implementation.

The development process involved:

- Translating real-world fitness and nutrition needs into functional requirements.
- Designing mathematical models and deterministic decision-making rules in collaboration with AI.
- Evaluating proposed solutions against practical requirements, including offline availability, responsiveness, and resource consumption.
- Using AI to generate, modify, and document the software implementation.
- Identifying unexpected behavior, refining requirements, and defining validation criteria.

The majority of the source code was generated by AI. My primary focus was problem definition, functional design, mathematical reasoning, and iterative evaluation of the proposed solutions.

---

## 8. Security & Testing

A dedicated AI-assisted security review was conducted to identify potential risks associated with authentication, cloud synchronization, API consumption, and unauthorized access.

The resulting improvements include:

- Server-side authentication and authorization.
- Individual and global AI usage limits.
- Protection against unauthorized subscription privilege changes.
- Input validation and file-processing safeguards.
- Separation of public frontend assets from private server resources.
- Improved error handling and sensitive information protection.

### Verification Results

| Validation | Reported result |
|---|---|
| Automated tests | 23 passed |
| TypeScript type checking | Passed |
| Production build | Successful |
| Firestore rules linting | Passed |
| Headless browser verification | Passed |
| Live production verification | Pending |

Automated testing covers deterministic algorithms, offline storage, security controls, and API behavior using mocked external services. Browser testing also covers navigation, local data entry, and persistence after reloading.

These results were reported by the AI-assisted development environment. Full production validation remains pending.

---

## 9. Personal Contributions

My contributions focused on the conceptual, mathematical, and functional aspects of the project:

- **Problem identification:** Conceived a centralized fitness and nutrition platform addressing the fragmentation of personal training and health information.

- **Offline-first design:** Established offline availability as a core product requirement to ensure uninterrupted use during workouts.

- **Mathematical modeling:** Collaborated on the adaptation of the Brzycki equation using Repetitions in Reserve (RIR) and the development of phase-aware progressive overload rules.

- **Algorithmic decision-making:** Collaborated on separating deterministic calculations from generative AI tasks to improve responsiveness and reduce unnecessary API consumption.

- **Data aggregation:** Proposed summarizing historical performance data before submitting it to generative AI for analysis.

- **Performance visualization:** Designed a four-ring daily compliance interface covering strength, cardiovascular activity, nutrition, and recovery.

- **Iterative product evaluation:** Identified unexpected behavior, refined functional requirements, and defined acceptance criteria for AI-generated implementations.

- **Security awareness:** Initiated an AI-assisted security review and established requirements for access control, resource protection, and regression testing.

---

## 10. Current Status & Limitations

AthleteOS is a functional personal-use prototype under iterative development, rather than a production-ready commercial application.

- Core tracking, deterministic recommendations, and offline workflows are implemented.
- Generative AI capabilities are temporarily disabled while security verification remains pending.
- Health and recovery metrics currently rely on manual input and simulated data rather than native wearable integrations.
- Subscription tiers are simulated for development purposes, with no payment processing integration.
- AI usage counters rely on local server storage and are not designed for distributed deployment.
- Live authentication, cloud synchronization, and generative AI workflows require further end-to-end production validation.

---

## 11. Future Improvements

Potential future development directions include:

1. Evaluating the progression algorithm using longitudinal training data.
2. Expanding automated and end-to-end testing.
3. Improving multi-device synchronization and conflict resolution.
4. Integrating native health and wearable data sources.
5. Implementing scalable resource management if the application transitions beyond personal use.



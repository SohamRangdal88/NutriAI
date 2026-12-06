<div align="center">

#  NutriAI
### A Hybrid Algorithmic–Generative Framework for Personalised, Culturally-Grounded Indian Meal Planning

**Technical Report & System Documentation · v2.0 "Clinical Protocol"**

[![Live](https://img.shields.io/badge/Live-nutriai--psi.vercel.app-black?logo=vercel)](https://nutriai-psi.vercel.app/)
![Next.js](https://img.shields.io/badge/Next.js-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

*<Author Name(s)> · <Institution / Organisation> · December 2026*

</div>

---

## Abstract

Most diet and calorie-tracking applications are built around Western food databases, portion conventions and eating patterns. For Indian users this creates a persistent **cultural–nutritional mismatch**. Dishes such as *dal, roti, poha, idli, sabzi* and regional thalis are poorly represented. Dietary constraints such as vegetarianism, Jain diets, eggetarianism and religious fasting are rarely modelled. Recommendations often assume foods that are expensive or hard to find in India.

This report presents **NutriAI**, a web system that generates **personalised 7-day Indian meal protocols** in seconds. NutriAI uses a **hybrid architecture**. A deterministic **metabolic engine** computes energy and macronutrient targets from established equations (Mifflin–St Jeor BMR, activity-scaled TDEE, goal-adjusted energy balance and ICMR-NIN–informed protein targets). A **generative AI layer** then composes culturally appropriate, regionally varied, budget-aware meal plans within those numerical constraints. A **validation layer** checks the plan against the targets and repairs it if needed.

We formalise meal planning as a **constrained optimisation problem** in the tradition of the Stigler diet problem, argue why a pure LLM approach and a pure linear-programming approach each fall short, and document the system through context diagrams, multi-level data flow diagrams (DFD L0–L2), workflow, sequence and state models. We also propose an evaluation framework that covers numerical accuracy, constraint satisfaction, cultural acceptability, cost and usability.

**Keywords:** Personalised Nutrition, Meal Planning, Large Language Models, Constrained Optimisation, Indian Diet, BMR, TDEE, Macronutrients, Digital Health

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Background & Related Work](#2-background--related-work)
3. [Problem Formulation](#3-problem-formulation)
4. [Theoretical Foundations](#4-theoretical-foundations)
5. [System Design & Architecture](#5-system-design--architecture)
6. [Data Flow Analysis](#6-data-flow-analysis)
7. [Workflow & Process Models](#7-workflow--process-models)
8. [AI Pipeline & Algorithms](#8-ai-pipeline--algorithms)
9. [Indian Food Knowledge Model](#9-indian-food-knowledge-model)
10. [Data Model](#10-data-model)
11. [Implementation](#11-implementation)
12. [Evaluation Methodology](#12-evaluation-methodology)
13. [Discussion](#13-discussion)
14. [Ethical & Clinical Considerations](#14-ethical--clinical-considerations)
15. [Limitations & Future Work](#15-limitations--future-work)
16. [Conclusion](#16-conclusion)
17. [Setup & Reproducibility](#17-setup--reproducibility)
18. [References](#18-references)

---

## 1. Introduction

### 1.1 Motivation

India faces a **double burden of malnutrition**: undernutrition and micronutrient deficiency on one side, and rising overweight, obesity, type-2 diabetes and cardiometabolic disease on the other. Diet is a primary, modifiable factor in both. Yet personalised dietary guidance remains largely inaccessible:

- **Professional dietitians** are expensive and unevenly distributed.
- **Global nutrition apps** rely on Western food databases; logging "2 rotis with aloo-gobi and a katori of dal" is tedious or impossible.
- **Generic diet charts** ignore regional cuisine, religious and ethical food rules, household cooking patterns and budget.

### 1.2 Research Questions

| ID | Question |
|---|---|
| **RQ1** | Can a deterministic metabolic engine combined with an LLM produce meal plans that meet individual energy and macronutrient targets within acceptable tolerance? |
| **RQ2** | Can the generative layer respect hard dietary constraints (vegetarian, Jain, allergies, fasting) with near-zero violations? |
| **RQ3** | Are AI-generated plans perceived as culturally authentic, regionally appropriate and practical to cook by Indian users? |
| **RQ4** | Can plans be kept within a user-specified daily food budget without compromising nutritional adequacy? |

### 1.3 Contributions

1. A **formal model** of Indian meal planning as multi-objective constrained optimisation over nutrition, culture, preference and cost.
2. A **hybrid neuro-symbolic architecture**: deterministic equations for *what the body needs*, generative AI for *what the person will actually eat*.
3. An **Indian food knowledge model** covering regional cuisines, dietary systems, household portion units and meal structure.
4. **Complete system documentation** through context, DFD L0–L2, workflow, sequence, state and deployment models.
5. A **multi-dimensional evaluation framework** for AI meal-planning systems.

---

## 2. Background & Related Work

### 2.1 Energy Expenditure Estimation
Basal metabolic rate (BMR) is the energy needed at rest. Among predictive equations, **Mifflin–St Jeor** [1] has been found to be among the most accurate for healthy adults in comparative reviews [2]. Total daily energy expenditure (TDEE) is estimated by multiplying BMR by a **physical activity level (PAL)** factor.

### 2.2 Indian Dietary Standards
The **ICMR–National Institute of Nutrition (NIN)** publishes Nutrient Requirements and Recommended Dietary Allowances for Indians [3] and the *Dietary Guidelines for Indians* [4]. The **Indian Food Composition Tables (IFCT 2017)** [5] provide nutrient values for Indian foods and are the authoritative reference for Indian ingredients.

### 2.3 Asian-Specific Anthropometric Thresholds
A WHO expert consultation [6] noted that Asian populations carry higher cardiometabolic risk at lower BMI, and Indian consensus guidelines [7] adopted lower cut-offs: **overweight ≥ 23 kg/m²** and **obesity ≥ 25 kg/m²**. NutriAI uses these Asian-Indian thresholds rather than the global 25/30 thresholds.

### 2.4 The Diet Problem
Stigler's diet problem [8] posed the question: what is the cheapest combination of foods that meets nutritional requirements? It became a foundational application of **linear programming** [9]. Pure LP solutions, however, are often nutritionally adequate but **culturally implausible**, for example unusual quantities of a single cheap staple.

### 2.5 LLMs for Nutrition
Large language models [10] encode broad culinary knowledge and can generate fluent, culturally rich meal suggestions. On their own, though, they are **unreliable at arithmetic** and can produce nutrient estimates that drift from the targets. This motivates NutriAI's hybrid design: equations compute targets, the LLM proposes dishes, and validation enforces numerical consistency.

### 2.6 Research Gap

```mermaid
quadrantChart
    title Positioning of Meal-Planning Approaches
    x-axis Low Cultural Fit --> High Cultural Fit
    y-axis Low Numerical Rigour --> High Numerical Rigour
    quadrant-1 Target zone
    quadrant-2 Rigorous but impractical
    quadrant-3 Generic & imprecise
    quadrant-4 Authentic but imprecise
    LP diet solvers: [0.2, 0.9]
    Global calorie apps: [0.3, 0.65]
    Static diet charts: [0.4, 0.3]
    Pure LLM chat: [0.75, 0.35]
    NutriAI hybrid: [0.85, 0.85]
```

*(Positions are qualitative and illustrative, not measured.)*

---

## 3. Problem Formulation

### 3.1 User Profile

$$
u = (s,\ a,\ W,\ H,\ \text{PAL},\ g,\ \mathcal{D},\ \mathcal{R},\ B,\ \mathcal{C})
$$

| Symbol | Meaning |
|---|---|
| $s$ | Biological sex |
| $a$ | Age (years) |
| $W, H$ | Weight (kg), height (cm) |
| $\text{PAL}$ | Physical activity level |
| $g$ | Goal: lose / maintain / gain / muscle |
| $\mathcal{D}$ | Dietary system: veg, non-veg, egg, vegan, Jain |
| $\mathcal{R}$ | Restrictions: allergies, dislikes, medical flags |
| $B$ | Daily food budget (₹) |
| $\mathcal{C}$ | Cuisine preference: North, South, East, West, mixed |

### 3.2 Meal Plan

A plan $X$ spans 7 days $d$ and meal slots $k \in \{\text{breakfast},\ \text{mid-morning},\ \text{lunch},\ \text{snack},\ \text{dinner}\}$:

$$
X = \{\, x_{d,k} \,\}, \quad x_{d,k} = \{(f_i,\ q_i)\}
$$

where each meal is a set of foods $f_i$ with quantities $q_i$.

### 3.3 Optimisation Objective

$$
\begin{aligned}
X^* = \arg\max_{X}\;& \lambda_1\, \text{Pref}(X, u) + \lambda_2\, \text{Variety}(X) - \lambda_3\, \text{Cost}(X) \\[4pt]
\text{subject to}\;\; & \left| E_d(X) - E^* \right| \le \epsilon_E\, E^* && \forall d \quad \text{(energy)} \\
& \left| N_{j,d}(X) - N_j^* \right| \le \epsilon_j\, N_j^* && \forall j \in \{\text{P, C, F}\} \quad \text{(macros)} \\
& f \notin \mathcal{F}_{\text{forbidden}}(\mathcal{D}, \mathcal{R}) && \forall f \in X \quad \text{(hard rules)} \\
& \text{Cost}_d(X) \le B && \forall d \quad \text{(budget)}
\end{aligned}
$$

- **Hard constraints** (dietary system, allergies) must hold exactly.
- **Soft constraints** (energy and macros) must fall within tolerance $\epsilon$ (e.g. ±10%).
- **Objective terms** (preference, variety, cost) are what the LLM's culinary knowledge approximates.

### 3.4 Why Hybrid?

| Approach | Numerical accuracy | Cultural plausibility | Explainability |
|---|---|---|---|
| Pure LP solver | ✅ High | ❌ Low | Medium |
| Pure LLM | ❌ Unreliable | ✅ High | Low |
| **NutriAI hybrid** | ✅ Enforced by engine + validator | ✅ LLM-generated | ✅ Targets are transparent equations |

---

## 4. Theoretical Foundations

### 4.1 Basal Metabolic Rate — Mifflin–St Jeor [1]

$$
\text{BMR}_{\text{male}} = 10W + 6.25H - 5a + 5
$$

$$
\text{BMR}_{\text{female}} = 10W + 6.25H - 5a - 161
$$

($W$ in kg, $H$ in cm, $a$ in years, BMR in kcal/day)

### 4.2 Total Daily Energy Expenditure

$$
\text{TDEE} = \text{BMR} \times \text{PAL}
$$

| Activity level | PAL | Typical Indian context |
|---|---|---|
| Sedentary | 1.2 | Desk job, minimal exercise |
| Lightly active | 1.375 | Light exercise 1–3 days/week |
| Moderately active | 1.55 | Exercise 3–5 days/week |
| Very active | 1.725 | Daily intense exercise / physical work |
| Extremely active | 1.9 | Heavy manual labour, athletes |

### 4.3 Goal-Adjusted Energy Target

$$
E^* = \text{TDEE} + \Delta_g
$$

| Goal | $\Delta_g$ | Rationale |
|---|---|---|
| Fat loss | −300 to −500 kcal | Moderate deficit, sustainable |
| Maintenance | 0 | Energy balance |
| Lean gain | +250 to +400 kcal | Surplus for muscle synthesis |

A safety floor applies: $E^* \ge \max(\text{BMR},\ E_{\min})$, so the system never prescribes intake below basal needs.

> The common heuristic that ~7,700 kcal ≈ 1 kg of body fat is used only to communicate *approximate* timelines. Real weight change is non-linear because of metabolic adaptation.

### 4.4 Macronutrient Partitioning

Energy is converted to grams using **Atwater factors**:

$$
E = 4P + 4C + 9F \qquad (P, C, F \text{ in grams})
$$

**Protein first** (anchored to body weight):

$$
P^* = \rho_g \cdot W
$$

| Goal | $\rho_g$ (g/kg/day) |
|---|---|
| General adult (ICMR-NIN RDA baseline [3]) | 0.83 |
| Fat loss (preserve lean mass) | 1.2 – 1.6 |
| Muscle gain | 1.6 – 2.0 |

**Fat** as a share of energy:

$$
F^* = \frac{\phi \cdot E^*}{9}, \quad \phi \in [0.20,\ 0.30]
$$

**Carbohydrate** fills the remainder:

$$
C^* = \frac{E^* - 4P^* - 9F^*}{4}
$$

This reflects the typical Indian diet: cereal-based, carbohydrate-dominant and often protein-insufficient. Anchoring protein first corrects the most common gap.

### 4.5 Body Mass Index with Asian-Indian Cut-offs [6][7]

$$
\text{BMI} = \frac{W}{(H/100)^2}
$$

| Category | Global WHO | **Asian-Indian (used by NutriAI)** |
|---|---|---|
| Underweight | < 18.5 | < 18.5 |
| Normal | 18.5 – 24.9 | **18.5 – 22.9** |
| Overweight | 25 – 29.9 | **23 – 24.9** |
| Obese | ≥ 30 | **≥ 25** |

### 4.6 Meal-Level Energy Distribution

Daily energy is split across Indian meal patterns:

$$
E_{d,k} = w_k \cdot E^*, \qquad \sum_k w_k = 1
$$

| Meal slot | $w_k$ | Example |
|---|---|---|
| Breakfast | 0.25 | Poha with peanuts, idli–sambar, besan chilla |
| Mid-morning | 0.10 | Fruit, buttermilk (chaas), sprouts |
| Lunch | 0.30 | Roti/rice + dal + sabzi + curd + salad |
| Evening snack | 0.10 | Roasted chana, makhana, tea |
| Dinner | 0.25 | Lighter thali, khichdi, paneer/chicken + roti |

### 4.7 Diet Optimisation as Linear Programming [8][9]

The classical relaxation:

$$
\min_{q \ge 0} \; \sum_i c_i q_i \quad \text{s.t.} \quad L_j \le \sum_i a_{ij} q_i \le U_j \;\; \forall j
$$

where $c_i$ is the cost of food $i$, $a_{ij}$ its content of nutrient $j$, and $[L_j, U_j]$ the bounds. NutriAI does **not** solve this LP directly, because LP output lacks cultural structure. Instead it keeps the **same constraints** and lets the LLM search the culturally plausible region of the solution space, with the validator enforcing $L_j \le N_j \le U_j$.

### 4.8 Constrained Generation View

The LLM generates the plan autoregressively:

$$
P_\theta(X \mid u, T^*) = \prod_{t} P_\theta(x_t \mid x_{<t},\ u,\ T^*)
$$

where $T^* = (E^*, P^*, C^*, F^*)$ are the engine's targets, injected into the prompt. Because $\theta$ is fixed, constraint satisfaction comes from (a) **prompt conditioning** on $T^*$ and hard rules, and (b) **post-hoc validation and repair**, which restricts accepted outputs to the feasible set $\mathcal{X}_{\text{feasible}}$.

---

## 5. System Design & Architecture

### 5.1 System Context Diagram

```mermaid
flowchart TB
    USER(["🧑 User"])
    ADMIN(["🛠️ Administrator"])
    SYS[["NUTRIAI SYSTEM"]]
    LLM[("🤖 LLM API")]
    AUTH[("🔐 Auth Provider")]
    DB[("🗄️ Database")]
    FOOD[("🍛 Indian Food Knowledge<br/>IFCT-based")]

    USER -- "profile, goals, preferences, budget" --> SYS
    SYS -- "7-day protocol, targets, grocery list" --> USER
    ADMIN -- "food data, config" --> SYS
    SYS <--> LLM
    SYS <--> AUTH
    SYS <--> DB
    SYS <--> FOOD
```

### 5.2 Neuro-Symbolic Layered Architecture

```mermaid
flowchart TB
    subgraph L1["① Presentation Layer"]
        UI1[Landing & Demo]
        UI2[Onboarding Wizard]
        UI3[Protocol Dashboard]
        UI4[Day / Meal Detail View]
    end

    subgraph L2["② Application Layer · Serverless API"]
        A1[Auth Middleware]
        A2[Profile Service]
        A3[Protocol Orchestrator]
        A4[Plan Storage Service]
    end

    subgraph L3["③ Symbolic Engine · Deterministic"]
        S1[BMR / TDEE Calculator]
        S2[Goal Adjuster]
        S3[Macro Partitioner]
        S4[Meal Distributor]
        S5[Constraint Compiler]
    end

    subgraph L4["④ Generative Layer · LLM"]
        G1[Prompt Composer]
        G2[Plan Generator]
    end

    subgraph L5["⑤ Validation Layer"]
        V1[Schema Validator]
        V2[Nutrient Reconciler]
        V3[Hard-Rule Checker]
        V4[Repair Loop]
    end

    subgraph L6["⑥ Data Layer"]
        D1[(Users & Profiles)]
        D2[(Protocols)]
        D3[(Food Knowledge)]
    end

    L1 --> L2
    A3 --> S1 --> S2 --> S3 --> S4 --> S5
    S5 --> G1 --> G2
    G2 --> V1 --> V2 --> V3
    V3 -- fail --> V4 --> G2
    V3 -- pass --> A3
    A2 --> D1
    A4 --> D2
    S5 --> D3
```

| Layer | Nature | Responsibility |
|---|---|---|
| Symbolic Engine | Deterministic, auditable | *What the body needs* |
| Generative Layer | Probabilistic, creative | *What the person will eat* |
| Validation Layer | Deterministic | *Does the plan actually meet the needs?* |

### 5.3 Deployment Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|git push| GH[GitHub]
    GH -->|webhook| VB[Vercel Build]
    VB --> CDN[Vercel Edge / CDN]
    VB --> FN[Serverless Functions]
    CDN -->|static UI| U[User Browser]
    U -->|API| FN
    FN --> LLMAPI[LLM Provider]
    FN --> DBS[(Managed DB)]
    FN --> AUTHP[Auth Provider]
```

---

## 6. Data Flow Analysis

Notation follows Yourdon–DeMarco [11]: external entities (rectangles), processes (circles), data stores (cylinders), labelled flows (arrows).

### 6.1 DFD Level 0 — Context

```mermaid
flowchart LR
    U[User] -- "anthropometrics, goal, diet type, budget, cuisine" --> P0(("0.0<br/>NutriAI<br/>System"))
    P0 -- "targets, 7-day protocol, grocery list" --> U
    P0 -- "constrained prompt" --> L[LLM Service]
    L -- "candidate meal plan" --> P0
```

### 6.2 DFD Level 1 — Major Processes

```mermaid
flowchart TB
    U[User]
    L[LLM Service]

    P1(("1.0<br/>Authenticate"))
    P2(("2.0<br/>Capture<br/>Profile"))
    P3(("3.0<br/>Compute<br/>Targets"))
    P4(("4.0<br/>Generate<br/>Protocol"))
    P5(("5.0<br/>Validate &<br/>Reconcile"))
    P6(("6.0<br/>Present &<br/>Track"))

    D1[("D1 Users")]
    D2[("D2 Profiles")]
    D3[("D3 Protocols")]
    D4[("D4 Food Knowledge")]

    U -- credentials --> P1
    P1 <--> D1
    U -- "profile inputs" --> P2
    P2 -- profile --> D2
    D2 -- profile --> P3
    P3 -- "E*, P*, C*, F*, meal split" --> P4
    D2 -- "diet rules, cuisine, budget" --> P4
    D4 -- "dish & nutrient data" --> P4
    P4 -- prompt --> L
    L -- "candidate plan" --> P4
    P4 -- "candidate plan" --> P5
    D4 -- "reference nutrients" --> P5
    P5 -- "repair request" --> P4
    P5 -- "validated protocol" --> D3
    D3 -- protocol --> P6
    P6 -- "dashboard, meals, grocery list" --> U
    U -- "feedback, swaps, logs" --> P6
    P6 -- updates --> D3
```

### 6.3 DFD Level 2 — Process 3.0 (Compute Targets)

```mermaid
flowchart LR
    IN[/"s, a, W, H, PAL, goal"/]
    P31(("3.1<br/>BMR<br/>Mifflin–St Jeor"))
    P32(("3.2<br/>TDEE<br/>= BMR × PAL"))
    P33(("3.3<br/>Goal<br/>Adjustment"))
    P34(("3.4<br/>Safety<br/>Floor"))
    P35(("3.5<br/>Macro<br/>Partition"))
    P36(("3.6<br/>Meal<br/>Distribution"))
    P37(("3.7<br/>BMI<br/>Asian cut-offs"))
    OUT[/"Targets T*"/]

    IN --> P31 --> P32 --> P33 --> P34 --> P35 --> P36 --> OUT
    IN --> P37 --> OUT
```

### 6.4 DFD Level 2 — Process 4.0 + 5.0 (Generate & Validate)

```mermaid
flowchart TB
    T[/"Targets T*"/]
    R[/"Diet rules, cuisine, budget"/]

    P41(("4.1<br/>Compile<br/>Constraints"))
    P42(("4.2<br/>Compose<br/>Prompt"))
    P43(("4.3<br/>LLM<br/>Generation"))
    P51(("5.1<br/>Schema<br/>Check"))
    P52(("5.2<br/>Nutrient<br/>Reconciliation"))
    P53(("5.3<br/>Hard-Rule<br/>Check"))
    P54(("5.4<br/>Targeted<br/>Repair"))
    P55(("5.5<br/>Grocery<br/>Aggregation"))
    D4[("D4 Food Knowledge")]
    OUT[/"Validated 7-day protocol"/]

    T --> P41
    R --> P41
    P41 --> P42 --> P43 --> P51
    P51 -- invalid --> P54
    P51 -- valid --> P52
    D4 --> P52
    P52 -- "out of tolerance" --> P54
    P52 -- ok --> P53
    P53 -- violation --> P54
    P54 -- "repair prompt for failed days only" --> P43
    P53 -- ok --> P55 --> OUT
```

### 6.5 Data Dictionary

| Data Flow | Composition | Type |
|---|---|---|
| `profile` | `{ sex, age, weightKg, heightCm, activity, goal }` | JSON |
| `preferences` | `{ dietType, cuisine[], allergies[], dislikes[], budgetPerDay }` | JSON |
| `targets` | `{ bmr, tdee, kcal, proteinG, carbsG, fatG, bmi, bmiCategory, mealSplit }` | JSON |
| `candidate_plan` | `days[7] → meals[] → items[{ dish, qty, unit, kcal, P, C, F }]` | JSON |
| `validated_protocol` | `candidate_plan` + `dailyTotals` + `deviations` + `groceryList` | JSON |
| `feedback` | `{ day, meal, action: swap/like/skip, reason }` | JSON |

---

## 7. Workflow & Process Models

### 7.1 End-to-End Workflow (Swimlane)

```mermaid
flowchart LR
    subgraph USER["🧑 User"]
        U1([Start]) --> U2[Sign up / Log in]
        U2 --> U3[Enter age, sex, height, weight]
        U3 --> U4[Select activity & goal]
        U4 --> U5[Choose diet type, cuisine, budget]
        U5 --> U6[Tap 'Generate Protocol']
        U9[View 7-day plan] --> U10{Happy?}
        U10 -- No --> U11[Swap meal / regenerate day]
        U10 -- Yes --> U12[Follow plan & track]
        U12 --> U13([End])
    end

    subgraph ENGINE["⚙️ Symbolic Engine"]
        E1[BMR → TDEE → E*]
        E2[Macro & meal split]
        E3[Compile constraints]
    end

    subgraph AI["🤖 Generative + Validation"]
        G1[Generate plan]
        G2[Validate & repair]
    end

    U6 --> E1 --> E2 --> E3 --> G1 --> G2 --> U9
    U11 --> G1
```

### 7.2 Onboarding Decision Flow

```mermaid
flowchart TD
    S([Onboarding]) --> A{Age 18–65?}
    A -- No --> W1[Show advisory: consult professional<br/>limited / no plan]
    A -- Yes --> B{Pregnant, lactating,<br/>or medical condition?}
    B -- Yes --> W2[Flag + clinical disclaimer<br/>recommend dietitian]
    B -- No --> C[Compute BMI]
    C --> D{BMI category}
    D -- Underweight --> G1[Suggest gain / maintain]
    D -- Normal --> G2[Allow any goal]
    D -- Overweight/Obese --> G3[Suggest fat loss]
    G1 --> E[User confirms goal]
    G2 --> E
    G3 --> E
    E --> F([Proceed to preferences])
```

### 7.3 Sequence Diagram — Protocol Generation

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as Frontend
    participant API as API Layer
    participant ENG as Metabolic Engine
    participant LLM as LLM Service
    participant VAL as Validator
    participant DB as Database

    U->>FE: Submit profile & preferences
    FE->>API: POST /api/protocol
    API->>DB: Save profile
    API->>ENG: computeTargets(profile)
    ENG-->>API: T* = {kcal, P, C, F, split, BMI}
    API->>API: compileConstraints(T*, dietType, budget, cuisine)
    API->>LLM: Constrained prompt
    LLM-->>API: Candidate 7-day plan (JSON)
    API->>VAL: validate(plan, T*)

    loop For each failing day (max 2 repairs)
        VAL-->>API: Deviations / violations
        API->>LLM: Targeted repair prompt
        LLM-->>API: Revised day
        API->>VAL: re-validate
    end

    VAL-->>API: Valid ✓
    API->>API: Aggregate grocery list
    API->>DB: Save protocol
    API-->>FE: Protocol + targets
    FE-->>U: Render dashboard
```

### 7.4 State Diagram — Protocol Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ProfileIncomplete
    ProfileIncomplete --> ProfileReady: all inputs valid
    ProfileReady --> TargetsComputed: engine run
    TargetsComputed --> Generating: generate
    Generating --> Validating: candidate received
    Validating --> Repairing: deviation or violation
    Repairing --> Validating: revised
    Validating --> Active: all checks pass
    Validating --> Failed: repair limit reached
    Failed --> Generating: retry
    Active --> Active: meal swap
    Active --> Expired: 7 days elapsed
    Active --> TargetsComputed: profile updated
    Expired --> Generating: new week
    Expired --> [*]
```

### 7.5 Meal-Swap Flow

```mermaid
flowchart TD
    A([User taps 'Swap' on a meal]) --> B[Read meal's kcal & macro budget]
    B --> C[Prompt LLM for alternative<br/>same slot, same constraints]
    C --> D{Within ±10% kcal<br/>and hard rules OK?}
    D -- No --> C
    D -- Yes --> E[Replace meal]
    E --> F[Recompute day totals & grocery list]
    F --> G([Updated plan])
```

---

## 8. AI Pipeline & Algorithms

### 8.1 Pipeline Overview

```mermaid
flowchart LR
    subgraph S1["Stage 1 · Symbolic"]
        P[Profile] --> T[Targets T*]
    end
    subgraph S2["Stage 2 · Constraint Compilation"]
        T --> C[Constraint set]
        PR[Preferences] --> C
    end
    subgraph S3["Stage 3 · Generation"]
        C --> G[LLM]
        G --> X[Candidate plan]
    end
    subgraph S4["Stage 4 · Validation"]
        X --> V{Checks}
        V -- fail --> G
        V -- pass --> O[Protocol]
    end
```

### 8.2 Algorithm 1 — Compute Targets

```text
Algorithm 1: ComputeTargets
──────────────────────────────────────────────────────────────
Input : sex s, age a, weight W, height H, PAL, goal g
Output: T* = (E*, P*, C*, F*, mealSplit, BMI)

1:  BMR ← 10W + 6.25H − 5a + (s = male ? 5 : −161)
2:  TDEE ← BMR × PAL
3:  Δ ← { lose: −500, maintain: 0, gain: +300 }[g]
4:  E* ← max(TDEE + Δ, BMR, E_min)            ▹ safety floor
5:  P* ← ρ[g] × W                              ▹ protein first
6:  F* ← (0.25 × E*) / 9
7:  C* ← (E* − 4P* − 9F*) / 4
8:  BMI ← W / (H/100)²
9:  category ← AsianCutoffs(BMI)               ▹ 23 / 25 thresholds
10: split ← { B: .25, MM: .10, L: .30, S: .10, D: .25 }
11: return (E*, P*, C*, F*, split, BMI, category)
```

### 8.3 Algorithm 2 — Generate & Validate Protocol

```text
Algorithm 2: GenerateProtocol
──────────────────────────────────────────────────────────────
Input : targets T*, preferences u, tolerance ε = 0.10
Output: validated 7-day protocol X

1:  Φ ← CompileConstraints(T*, u.dietType, u.allergies, u.budget, u.cuisine)
2:  π ← ComposePrompt(Φ, SCHEMA)
3:  X ← LLM(π)
4:  for r ← 0 to MAX_REPAIRS do
5:      if not ValidSchema(X) then X ← LLM(Repair(π, X)); continue
6:      F ← ∅                                   ▹ failing days
7:      for each day d in X do
8:          N_d ← Reconcile(d, FoodKB)          ▹ recompute nutrients
9:          if |N_d.kcal − E*| > ε·E* or MacroDev(N_d, T*) > ε
10:             or ViolatesHardRules(d, Φ) or Cost(d) > u.budget then
11:             F ← F ∪ {d}
12:     if F = ∅ then
13:         X.grocery ← Aggregate(X)
14:         return X
15:     X ← ReplaceDays(X, LLM(RepairDays(π, F, deviations)))
16: return X with warnings                     ▹ graceful degradation
```

**Design note: targeted repair.** Only failing days are regenerated, not the whole week. This lowers latency and token cost and keeps the days the user has already seen stable.

### 8.4 Prompt Architecture

```mermaid
flowchart TB
    R1["Role<br/>Indian clinical nutritionist & home cook"] --> F
    R2["Numerical Targets T*<br/>kcal + P/C/F per day & per meal"] --> F
    R3["Hard Rules<br/>diet type, allergies, Jain, fasting"] --> F
    R4["Cultural Context<br/>cuisine, regional staples, seasonality"] --> F
    R5["Budget<br/>₹ per day, prefer local/seasonal"] --> F
    R6["Output Schema<br/>strict JSON"] --> F
    F[["Composed Prompt π"]] --> LLM[LLM]
```

**System prompt (excerpt):**

```text
You are an expert Indian clinical nutritionist and home cook.
Create a 7-day meal plan using common, home-cookable Indian dishes.
STRICT RULES:
- Daily energy must be {kcal} ± 10%; protein ≥ {protein} g.
- Diet type: {dietType}. Never include: {forbidden}.
- Prefer {cuisine} cuisine; vary dishes across days; avoid repeating a main dish more than twice a week.
- Use household measures (katori, roti, glass, tbsp) AND grams.
- Keep daily ingredient cost under ₹{budget}; prefer seasonal, local staples.
Return ONLY valid JSON matching the schema.
```

**Output schema (abridged, values illustrative):**

```json
{
  "days": [
    {
      "day": 1,
      "meals": [
        {
          "slot": "breakfast",
          "items": [
            { "dish": "Vegetable Poha with peanuts", "qty": 1.5, "unit": "katori", "grams": 180,
              "kcal": 310, "protein": 8, "carbs": 48, "fat": 9 }
          ]
        },
        {
          "slot": "lunch",
          "items": [
            { "dish": "Phulka", "qty": 2, "unit": "piece", "grams": 60, "kcal": 180, "protein": 6, "carbs": 36, "fat": 1 },
            { "dish": "Moong dal", "qty": 1, "unit": "katori", "grams": 150, "kcal": 150, "protein": 9, "carbs": 20, "fat": 4 },
            { "dish": "Bhindi sabzi", "qty": 1, "unit": "katori", "grams": 120, "kcal": 110, "protein": 3, "carbs": 10, "fat": 7 },
            { "dish": "Curd", "qty": 1, "unit": "katori", "grams": 100, "kcal": 60, "protein": 3, "carbs": 5, "fat": 3 }
          ]
        }
      ],
      "totals": { "kcal": 0, "protein": 0, "carbs": 0, "fat": 0, "costINR": 0 }
    }
  ],
  "groceryList": [ { "item": "Moong dal", "qty": "500 g" } ],
  "notes": "string"
}
```

*Nutrient values above are illustrative placeholders for the schema; real values come from the reconciliation step against the food knowledge base.*

---

## 9. Indian Food Knowledge Model

### 9.1 Dietary Systems as Constraint Sets

```mermaid
flowchart TB
    ALL[All foods] --> NV[Non-vegetarian<br/>all permitted]
    ALL --> EG[Eggetarian<br/>− meat, fish]
    EG --> VEG[Vegetarian<br/>− eggs]
    VEG --> VG[Vegan<br/>− dairy, honey]
    VEG --> JN[Jain<br/>− root vegetables, onion, garlic]
    VEG --> FS[Vrat / Fasting<br/>− grains, pulses · + sabudana, kuttu, singhara, rajgira]
```

Each diet type maps to a **forbidden set** $\mathcal{F}_{\text{forbidden}}$, enforced as a hard constraint (Section 3.3).

### 9.2 Regional Cuisine Model

| Region | Staples | Typical breakfast | Typical main |
|---|---|---|---|
| North | Wheat, dairy, rajma, chole | Paratha + curd, besan chilla | Roti, dal makhani, sabzi |
| South | Rice, lentils, coconut | Idli, dosa, upma, pongal | Rice, sambar, rasam, poriyal |
| West | Jowar, bajra, peanuts, besan | Poha, thepla, dhokla | Bhakri, varan, usal, amti |
| East | Rice, fish, mustard, greens | Chira, luchi (occasional) | Rice, dal, machher jhol, shaak |

### 9.3 The Indian Thali as a Nutritional Unit

```mermaid
flowchart LR
    TH[["Balanced Thali"]] --> CE[Cereal<br/>roti / rice / millet<br/>→ energy, carbs]
    TH --> PU[Pulse / Protein<br/>dal / paneer / egg / chicken<br/>→ protein]
    TH --> VE[Vegetables<br/>sabzi + salad<br/>→ fibre, micronutrients]
    TH --> DA[Dairy<br/>curd / buttermilk<br/>→ protein, calcium]
    TH --> FA[Fat<br/>ghee / oil<br/>→ energy, satiety]
```

NutriAI uses the thali structure as a **compositional template**: each lunch or dinner is checked for the presence of cereal, protein, vegetable and (where permitted) dairy components. This reflects the plate-based approach of the ICMR-NIN *Dietary Guidelines for Indians* [4].

### 9.4 Household Portion Units

| Unit | Approx. quantity | Used for |
|---|---|---|
| Katori (small bowl) | ~150 ml | Dal, sabzi, curd, poha |
| Roti / phulka | ~30 g atta each | Breads |
| Glass | ~200–250 ml | Milk, chaas |
| Tablespoon | ~15 ml | Oil, ghee, chutney |

*Exact gram conversions vary by recipe and household; the system displays both household units and grams.*

### 9.5 Common Nutritional Gaps Addressed

| Gap in typical Indian diets | NutriAI strategy |
|---|---|
| Low protein | Protein-first targets; dal + curd + paneer/egg/sprouts at most meals |
| High refined carbs | Millets (jowar, bajra, ragi), whole wheat, brown/hand-pounded rice |
| Low vegetables & fibre | Mandatory sabzi + salad in thali template |
| Excess oil / fried snacks | Fat capped at 20–30% of energy; roasted snacks (chana, makhana) |

---

## 10. Data Model

```mermaid
erDiagram
    USER ||--|| PROFILE : has
    USER ||--o{ PROTOCOL : owns
    PROTOCOL ||--|{ DAY_PLAN : contains
    DAY_PLAN ||--|{ MEAL : contains
    MEAL ||--|{ MEAL_ITEM : contains
    MEAL_ITEM }o--|| FOOD : references
    PROTOCOL ||--o| GENERATION_LOG : "produced by"

    USER {
        string id PK
        string email
        datetime created_at
    }
    PROFILE {
        string user_id FK
        enum sex
        int age
        float weight_kg
        float height_cm
        enum activity_level
        enum goal
        enum diet_type
        string[] cuisines
        string[] allergies
        int budget_per_day
    }
    PROTOCOL {
        string id PK
        string user_id FK
        int target_kcal
        int target_protein_g
        int target_carbs_g
        int target_fat_g
        float bmi
        date start_date
        enum status "active|expired"
    }
    DAY_PLAN {
        string id PK
        string protocol_id FK
        int day_number
        int total_kcal
        int cost_inr
    }
    MEAL {
        string id PK
        string day_id FK
        enum slot
    }
    MEAL_ITEM {
        string id PK
        string meal_id FK
        string food_id FK
        float qty
        string unit
        float grams
    }
    FOOD {
        string id PK
        string name
        string region
        string[] diet_tags
        float kcal_per_100g
        float protein_per_100g
        float carbs_per_100g
        float fat_per_100g
        float cost_per_100g
    }
    GENERATION_LOG {
        string id PK
        string protocol_id FK
        string model
        int latency_ms
        int tokens
        int repairs
        float mean_kcal_deviation
    }
```

---

## 11. Implementation

### 11.1 Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | Next.js, React, TypeScript | SSR, type safety, fast UI |
| Styling | Tailwind CSS (dark theme `#0f0f13`) | Consistent, responsive design |
| Backend | Next.js API routes (serverless) | Auto-scaling, no server ops |
| Metabolic engine | Pure TypeScript module | Deterministic, unit-testable |
| AI model | `<Gemini / GPT / Claude / Groq — to confirm>` | JSON output, Indian culinary knowledge |
| Auth | `<Supabase / Firebase / NextAuth / Clerk — to confirm>` | Secure login |
| Database | `<to confirm>` | Profiles, protocols |
| Validation | `zod` | Runtime schema enforcement |
| Hosting | Vercel | CI/CD, edge CDN |

### 11.2 Project Structure

```
nutriai/
├── app/
│   ├── page.tsx                    # Landing ("Generate Protocol", "View Demo")
│   ├── (auth)/login, signup/
│   ├── onboarding/                 # Process 2.0
│   ├── dashboard/                  # Process 6.0
│   └── api/
│       ├── protocol/route.ts       # Processes 3.0 → 5.0
│       ├── swap/route.ts           # Meal swap flow
│       └── profile/route.ts
├── lib/
│   ├── engine/
│   │   ├── bmr.ts                  # Eq. 4.1
│   │   ├── tdee.ts                 # Eq. 4.2–4.3
│   │   ├── macros.ts               # Eq. 4.4
│   │   └── bmi.ts                  # Eq. 4.5
│   ├── ai/
│   │   ├── constraints.ts          # Stage 2
│   │   ├── prompts.ts
│   │   └── generate.ts             # Stage 3
│   ├── validate/
│   │   ├── schema.ts
│   │   ├── reconcile.ts            # Stage 4
│   │   └── rules.ts
│   └── food/                       # Indian food knowledge (IFCT-based)
└── README.md
```

### 11.3 Metabolic Engine (excerpt)

```ts
export type Sex = "male" | "female";
export type Goal = "lose" | "maintain" | "gain";

const PAL = { sedentary: 1.2, light: 1.375, moderate: 1.55, active: 1.725, athlete: 1.9 } as const;
const DELTA: Record<Goal, number> = { lose: -500, maintain: 0, gain: 300 };
const PROTEIN_PER_KG: Record<Goal, number> = { lose: 1.4, maintain: 1.0, gain: 1.8 };

export function computeTargets(p: {
  sex: Sex; age: number; weightKg: number; heightCm: number;
  activity: keyof typeof PAL; goal: Goal;
}) {
  const bmr = 10 * p.weightKg + 6.25 * p.heightCm - 5 * p.age + (p.sex === "male" ? 5 : -161);
  const tdee = bmr * PAL[p.activity];
  const kcal = Math.round(Math.max(tdee + DELTA[p.goal], bmr, 1200));

  const protein = Math.round(PROTEIN_PER_KG[p.goal] * p.weightKg);
  const fat = Math.round((0.25 * kcal) / 9);
  const carbs = Math.round((kcal - 4 * protein - 9 * fat) / 4);

  const bmi = +(p.weightKg / (p.heightCm / 100) ** 2).toFixed(1);
  const bmiCategory = bmi < 18.5 ? "Underweight" : bmi < 23 ? "Normal" : bmi < 25 ? "Overweight" : "Obese";

  return { bmr: Math.round(bmr), tdee: Math.round(tdee), kcal, protein, carbs, fat, bmi, bmiCategory };
}
```

### 11.4 API Reference

| Method | Endpoint | Input | Output | DFD |
|---|---|---|---|---|
| POST | `/api/profile` | profile + preferences | `{ ok }` | 2.0 |
| POST | `/api/protocol` | `{ userId }` or inline profile | targets + 7-day protocol | 3.0–5.0 |
| POST | `/api/swap` | `{ protocolId, day, slot }` | replacement meal | 6.0 |
| GET | `/api/protocol/:id` | — | stored protocol | 6.0 |

---

## 12. Evaluation Methodology

### 12.1 Framework

```mermaid
flowchart TB
    E[["Evaluation"]] --> A[Numerical Accuracy · RQ1]
    E --> B[Constraint Satisfaction · RQ2]
    E --> C[Cultural Acceptability · RQ3]
    E --> D[Cost Feasibility · RQ4]
    E --> F[System Performance]

    A --> A1[Mean absolute % deviation in kcal & macros vs T*]
    B --> B1[Hard-rule violation rate]
    C --> C1[Dietitian & user Likert ratings · authenticity, practicality]
    D --> D1[% days within budget]
    F --> F1[p50/p95 latency · repairs per plan · cost per plan]
```

### 12.2 Metrics

| Dimension | Metric | Definition |
|---|---|---|
| Engine correctness | Unit-test pass rate | Engine output vs. hand-computed reference cases |
| Energy accuracy | MAPE | $\frac{1}{7}\sum_d \frac{\lvert E_d - E^* \rvert}{E^*} \times 100$ |
| Macro accuracy | Per-macro MAPE | Same, for P, C, F |
| Feasibility | Tolerance pass rate | % days with all nutrients within ±ε |
| Safety | Violation rate | % plans containing ≥ 1 forbidden item |
| Variety | Unique-dish ratio | Distinct main dishes ÷ total main dishes per week |
| Cultural fit | Expert rating | Dietitian 1–5 rating for authenticity and practicality |
| Cost | Budget adherence | % days with $\text{Cost}_d \le B$ |
| Usability | SUS | System Usability Scale (0–100) [12] |
| Performance | Latency, repairs | p50/p95 generation time; mean repair iterations |

### 12.3 Protocol

1. **Synthetic profiles:** $N$ profiles stratified across sex, age band, BMI category, goal, diet type and region.
2. **Engine verification:** compare engine outputs with manually computed reference values.
3. **Plan generation:** generate one protocol per profile; reconcile nutrients against IFCT-based values.
4. **Expert review:** registered dietitians rate a random sample, blinded to profile goal; report Cohen's κ.
5. **User study:** participants use NutriAI for one week; collect SUS, adherence and qualitative feedback.

### 12.4 Results

> Fill in after running experiments. Do not report numbers that have not been measured.

| Metric | Value |
|---|---|
| Energy MAPE | — |
| Protein MAPE | — |
| Tolerance pass rate (±10%) | — |
| Hard-rule violation rate | — |
| Mean repairs per plan | — |
| Unique-dish ratio | — |
| Dietitian rating (1–5) | — |
| Budget adherence | — |
| SUS | — |
| p50 / p95 latency | — / — |

---

## 13. Discussion

- **Separation of "need" and "choice".** Energy and macronutrient needs are well described by established equations, so delegating them to an LLM adds error without adding value. What equations *cannot* capture (taste, culture, regional familiarity, what a household actually cooks) is exactly where LLMs are strong. The hybrid design gives each part the job it is good at.
- **Validation as the trust layer.** Without reconciliation, an LLM may report plausible-looking but inaccurate nutrient totals. Recomputing nutrients from a reference food database and repairing only failing days makes the output numerically trustworthy.
- **Indian-specific defaults matter.** Asian BMI cut-offs, protein-first partitioning, thali-based composition and katori-based portions are small design choices that significantly increase relevance for Indian users.
- **Budget as a first-class constraint.** Favouring seasonal produce, dals and millets makes healthy eating economically realistic.

---

## 14. Ethical & Clinical Considerations

> ⚠️ **Medical disclaimer.** NutriAI provides general wellness and nutrition guidance. It is **not** a medical device and does not diagnose, treat or replace advice from a qualified doctor or registered dietitian. The terms "clinical protocol" and "clinical-grade" describe the system's structured, evidence-informed methodology. They do not imply clinical validation or regulatory approval.

| Concern | Mitigation |
|---|---|
| **Users with medical conditions** (diabetes, kidney disease, pregnancy, eating disorders) | Onboarding screening; disclaimers; recommendation to consult a professional; no aggressive deficits |
| **Unsafe calorie targets** | Hard floor at max(BMR, minimum kcal); capped deficit |
| **Minors** | Plans restricted to adults; advisory shown otherwise |
| **Hallucinated nutrient values** | Reconciliation against reference food data |
| **Allergy safety** | Allergens as hard constraints, re-checked by validator |
| **Privacy** | Health data minimised, encrypted in transit, never sold; deletion on request |
| **Body-image harm** | Neutral language; no shaming; focus on health rather than appearance |

---

## 15. Limitations & Future Work

**Limitations**
- Predictive BMR equations are population averages; individual metabolism varies.
- Nutrient values for home-cooked dishes vary with recipe, oil and portion.
- Micronutrients (iron, B12, vitamin D, calcium) are not yet fully modelled.
- Depends on third-party LLM availability and cost.

**Roadmap**

```mermaid
timeline
    title NutriAI Research Roadmap
    Phase 1 : Full IFCT 2017 integration : Micronutrient tracking (iron, B12, calcium)
    Phase 2 : Food photo logging (vision model) : Adherence tracking
    Phase 3 : Condition-aware modes (diabetes-friendly, PCOS) with clinician review
    Phase 4 : Adaptive TDEE from weight trends : Regional language UI
    Phase 5 : LP-seeded generation for tighter budget optimisation
```

---

## 16. Conclusion

NutriAI shows that combining deterministic nutrition science with generative AI yields meal plans that are both **numerically sound** and **culturally real**. By computing targets with established equations, encoding Indian dietary systems and regional cuisines as explicit constraints, and enforcing accuracy through validation and targeted repair, NutriAI turns personalised nutrition from a costly, Western-centric service into an accessible tool built around how Indians actually eat.

---

## 17. Setup & Reproducibility

```bash
git clone https://github.com/<username>/nutriai.git
cd nutriai
npm install
cp .env.example .env.local
npm run dev
```

```env
AI_API_KEY=                    # LLM provider key (server-side only)
DATABASE_URL=                  # or provider-specific keys
AUTH_SECRET=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**Deployment:** push to GitHub → import into Vercel → set environment variables → deploy. Every push to `main` redeploys automatically.

---

## 18. References

[1] M. D. Mifflin, S. T. St Jeor, L. A. Hill, B. J. Scott, S. A. Daugherty, Y. O. Koh, "A new predictive equation for resting energy expenditure in healthy individuals," *American Journal of Clinical Nutrition*, 51(2), 1990.

[2] D. Frankenfield, L. Roth-Yousey, C. Compher, "Comparison of predictive equations for resting metabolic rate in healthy nonobese and obese adults: a systematic review," *Journal of the American Dietetic Association*, 105(5), 2005.

[3] ICMR–National Institute of Nutrition, *Nutrient Requirements for Indians: Recommended Dietary Allowances and Estimated Average Requirements*, Hyderabad, 2020.

[4] ICMR–National Institute of Nutrition, *Dietary Guidelines for Indians*, Hyderabad, 2024.

[5] T. Longvah, R. Ananthan, K. Bhaskarachary, K. Venkaiah, *Indian Food Composition Tables (IFCT 2017)*, National Institute of Nutrition, ICMR, 2017.

[6] WHO Expert Consultation, "Appropriate body-mass index for Asian populations and its implications for policy and intervention strategies," *The Lancet*, 363(9403), 2004.

[7] A. Misra et al., "Consensus statement for diagnosis of obesity, abdominal obesity and the metabolic syndrome for Asian Indians and recommendations for physical activity, medical and surgical management," *Journal of the Association of Physicians of India*, 57, 2009.

[8] G. J. Stigler, "The Cost of Subsistence," *Journal of Farm Economics*, 27(2), 1945.

[9] G. B. Dantzig, *Linear Programming and Extensions*, Princeton University Press, 1963.

[10] T. Brown et al., "Language Models are Few-Shot Learners," *NeurIPS*, 2020.

[11] T. DeMarco, *Structured Analysis and System Specification*, Yourdon Press, 1979.

[12] J. Brooke, "SUS: A 'Quick and Dirty' Usability Scale," in *Usability Evaluation in Industry*, Taylor & Francis, 1996.

---

<div align="center">

**NutriAI** · Nutrition science, made for Indian kitchens 🇮🇳

© 2026 <Author Name> · MIT License

</div>

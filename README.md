# Physics Eras — Your Study Tour

> **A music-era-inspired journey through physics, scientific discovery, and the women who helped shape our understanding of the universe.**
>
> Physics is for everyone. The history of physics is richer when we tell the whole story.

<p align="center">
  <a href="https://eraslab-fhowhcga.manus.space/">Open the Physics Eras demo</a>
  ·
  <a href="https://github.com/lucylow/taylor-swift-physics-eras">View the GitHub repository</a>
</p>

---

## Table of contents

1. [Project overview](#page-01--project-overview)
2. [Repository and implementation status](#page-02--repository-and-implementation-status)
3. [The problem this project addresses](#page-03--the-problem-this-project-addresses)
4. [Why representation in physics matters](#page-04--why-representation-in-physics-matters)
5. [Mission, theory of change, and impact model](#page-05--mission-theory-of-change-and-impact-model)
6. [The Physics Eras learning journey](#page-06--the-physics-eras-learning-journey)
7. [Women in physics: role-model learning system](#page-07--women-in-physics-role-model-learning-system)
8. [Curriculum and lesson content model](#page-08--curriculum-and-lesson-content-model)
9. [Learner experience and interaction flow](#page-09--learner-experience-and-interaction-flow)
10. [Reference technical architecture](#page-10--reference-technical-architecture)
11. [Application state and learning-data architecture](#page-11--application-state-and-learning-data-architecture)
12. [Physics simulations and numerical correctness](#page-12--physics-simulations-and-numerical-correctness)
13. [Assessment, feedback, and confidence-building](#page-13--assessment-feedback-and-confidence-building)
14. [Accessibility and inclusive experience design](#page-14--accessibility-and-inclusive-experience-design)
15. [Representation, editorial standards, and content governance](#page-15--representation-editorial-standards-and-content-governance)
16. [Privacy, safety, and responsible technology](#page-16--privacy-safety-and-responsible-technology)
17. [Educator, mentor, and community workflows](#page-17--educator-mentor-and-community-workflows)
18. [Measurement and evaluation framework](#page-18--measurement-and-evaluation-framework)
19. [Quality assurance, local setup, and deployment](#page-19--quality-assurance-local-setup-and-deployment)
20. [Roadmap, contribution guide, and references](#page-20--roadmap-contribution-guide-and-references)

---

# Page 01 — Project overview

## What is Physics Eras?

**Physics Eras** is an educational concept and interactive study tour designed to make physics feel welcoming, visual, relevant, and achievable. It connects physics topics to a recognizable era-based journey while bringing the work of women physicists, astronomers, mathematicians, engineers, and other scientific pioneers into the learning experience.

The project starts with a simple idea: students are more likely to explore a subject when they can connect it to something that already sparks their curiosity. A music-era-inspired structure can provide a memorable route through difficult concepts. The science remains rigorous; the theme is the invitation, not a replacement for the curriculum.

### Core objectives

- **Make physics approachable:** introduce concepts through everyday observations, visual explanations, guided questions, and interactive examples.
- **Make women visible in the history of physics:** connect scientific concepts to the people whose work helped establish them.
- **Build confidence through practice:** let learners experiment, make mistakes, receive useful feedback, and try again without shame.
- **Connect classroom physics to real life:** show how mechanics, waves, optics, electricity, thermodynamics, astronomy, and modern physics explain the world around us.
- **Support teachers and mentors:** provide a modular learning structure that can be used for individual study, clubs, workshops, and classroom enrichment.

### The central design principle

> **Belonging is part of the learning environment.** A learner should not have to prove that they belong in physics before the product treats them like a physicist.

The app should communicate that curiosity, experimentation, mathematical reasoning, creativity, and persistence are scientific skills—not traits reserved for a particular gender or background.

### Project links

- **Live preview:** https://eraslab-fhowhcga.manus.space/
- **Source repository:** https://github.com/lucylow/taylor-swift-physics-eras
- **Project archive in the repository:** `eraslab.zip`

### Who is it for?

The primary audience is girls and young women exploring physics, especially learners who have not yet imagined themselves in a physics classroom, laboratory, observatory, engineering team, or research career. The experience should also be welcoming to all learners, educators, parents, mentors, and science-club organizers.

---

# Page 02 — Repository and implementation status

## What is currently published

The public GitHub repository is the home for the project and links to the Manus-hosted preview. In the repository snapshot inspected for this documentation, the visible top-level files were:

| Artifact | Purpose | Documentation note |
|---|---|---|
| `README.md` | Repository landing page | Previously contained only the project title. |
| `eraslab.zip` | Application project archive | The published archive is approximately 329 KB. |
| Manus preview | Browser-based demonstration | Public preview is linked from the repository. |

The public repository page did not expose the archive's internal source tree to the inspection environment. For that reason, this README deliberately documents the product goals, learning design, reference architecture, data contracts, quality expectations, and recommended implementation practices without inventing a programming language, framework, backend, database, or build command.

**Maintainer action before release:** extract `eraslab.zip`, inspect its manifests and configuration files, and update the setup and deployment instructions below to match the actual implementation. The commands in this README are conditional examples, not a claim that a particular toolchain is already in use.

## Product boundary

This project has three related but distinct layers:

1. **Published experience:** the currently hosted preview and the interface a visitor can explore.
2. **Application implementation:** the code and assets contained in the project archive.
3. **Educational and inclusion framework:** the curriculum, role-model profiles, accessibility standards, evaluation approach, and future capabilities described in this document.

A feature described as a design requirement or roadmap item is not automatically an implemented feature. Before advertising a capability as available, confirm that it exists in the source, works in the deployed preview, and has been tested.

## Suggested feature-maturity labels

Use these labels in issues and release notes:

- `Implemented`: exists in the application and passes relevant tests.
- `In progress`: implementation has started but is incomplete.
- `Designed`: documented and ready for implementation.
- `Research required`: needs scientific, educational, legal, or accessibility review.
- `Future`: a possible enhancement, not committed functionality.

This maturity model keeps the project transparent for students, educators, contributors, and potential partners.

---

# Page 03 — The problem this project addresses

## Physics is often presented as a collection of equations before it is presented as a human activity

A learner can encounter physics as a list of formulas, a sequence of high-pressure tests, or a subject associated with a narrow set of historical figures. That presentation can hide the process that makes science interesting: asking questions, making observations, building models, testing predictions, revising explanations, and learning from other people.

Physics Eras aims to make that process visible. It gives concepts an accessible entry point, but it does not remove the mathematics or scientific reasoning. Learners should move from an engaging question to a model, from the model to a calculation or experiment, and from the result to an explanation in their own words.

## Barriers the learning design should address

The platform should be designed with awareness of several barriers that can affect participation:

- **Representation gaps:** students may encounter few women scientists in examples, textbooks, public-facing media, or classroom discussions.
- **Stereotype pressure:** learners can receive signals—direct or indirect—about who is expected to be naturally good at physics.
- **Low confidence after mistakes:** a difficult first attempt can be interpreted as evidence of inability instead of a normal part of learning.
- **Limited access to experimentation:** not every learner has laboratory equipment, a specialist teacher, or a science club nearby.
- **Fragmented pathways:** students may not know how an interest in physics connects to university study, apprenticeships, research, industry, or public-sector careers.
- **Accessibility barriers:** small text, low contrast, motion-heavy interfaces, inaccessible charts, and time-limited tasks can exclude learners.

These issues are not solved by a website alone. Product design can contribute by making scientific work visible, offering repeated low-stakes practice, highlighting varied pathways, and helping educators create supportive learning communities.

## Product non-goals

Physics Eras is not intended to:

- claim that one app can eliminate gender inequality in science;
- suggest that girls need a different or easier form of physics;
- replace qualified teachers, laboratory safety procedures, or formal assessment;
- reduce women scientists to inspirational biographies without teaching their actual contributions;
- imply that every girl likes pop music or that a learner must be a Taylor Swift fan to enjoy physics;
- rank learners by intelligence, talent, or their perceived potential to become scientists.

The tone should be encouraging without being patronizing. The scientific standard should remain high for every learner.

---

# Page 04 — Why representation in physics matters

## The participation gap is real, but the numbers describe different populations

Several organizations document persistent gender gaps in science and physics. These measures should be read with their dates, geography, and populations attached—not combined into one misleading statistic.

| Evidence | Reported finding | What it measures |
|---|---|---|
| UNESCO Institute for Statistics, October 2026 | Women represented **31.4% of researchers worldwide in 2023**. | Researchers across all fields and reporting countries. |
| American Institute of Physics, August 2026 | Women earned **27% of U.S. physics bachelor's degrees in the 2024–25 academic year**, the highest proportion recorded in that series. | Physics bachelor's degree recipients at U.S. institutions. |
| American Physical Society, October 2024 statement | APS called for improved recruitment, retention, treatment, and institutional culture so people of all genders can fully participate in physics. | A professional-society position on participation and working conditions. |

These figures have different denominators and should not be treated as directly comparable. They do, however, show why a project focused on visibility, confidence, access, and sustained participation is worthwhile.

### Why the project highlights women physicists

A student learning about a scientific principle should be able to encounter both the principle and the people who helped develop the relevant field. Role models should not appear only in a special celebratory month or as a sidebar detached from the lesson. Their work belongs in the science narrative itself.

For example:

- When learning about symmetry and conservation laws, learners can meet mathematician **Emmy Noether** and understand why her theorem is foundational to modern theoretical physics.
- When learning about nuclear physics, they can explore **Lise Meitner's** contribution to the physical interpretation of nuclear fission.
- When studying experimental evidence, they can learn about **Chien-Shiung Wu's** parity-violation experiment.
- When exploring radioactivity, they can examine **Marie Skłodowska-Curie's** research and its scientific context.
- When studying astrophysics, they can meet **Jocelyn Bell Burnell** and explore the discovery of pulsars.

### A role-model principle

The goal is not to tell learners, "You can do this because a famous woman did it." The stronger message is:

> Women have always contributed to the development of physics. Their work is part of the scientific record, and today's learners can contribute to what comes next.

**Sources:** [UNESCO Institute for Statistics — Measuring Gender Equality in Science (2026)](https://www.uis.unesco.org/en/news/measuring-gender-equality-science-why-better-data-matter) · [AIP — Physics Bachelor's Degree Recipients (2026)](https://www.aip.org/statistics/physics-bachelors-degree-recipients-recent-trends-educational-characteristics-and-influences) · [APS — Status of Women in Physics (2024)](https://www.aps.org/about/governance/statements/status-women-physics-ethics)

---

# Page 05 — Mission, theory of change, and impact model

## Mission

To make physics more approachable and more representative by combining engaging concept exploration with visible histories of women in science and practical pathways into the physics community.

## Theory of change

The project assumes that a welcoming learning experience can contribute to curiosity, competence, and a stronger sense of belonging. It does not assume that representation alone causes long-term participation. Learners also need supportive teachers, safe institutions, access to resources, and fair opportunities.

```mermaid
flowchart TD
    A[Accessible, engaging physics entry points] --> B[Curiosity and willingness to explore]
    C[Women scientists integrated into lessons] --> D[Broader picture of who creates physics]
    E[Low-stakes practice and useful feedback] --> F[Concept understanding and self-efficacy]
    G[Career and community pathways] --> H[Knowledge of next steps and support]
    B --> I[Repeated learning and experimentation]
    D --> I
    F --> I
    H --> J[Connection to teachers, mentors, clubs, and opportunities]
    I --> K[Stronger confidence and sustained interest]
    J --> K
    K --> L[Potential progression into further physics learning]
```

## Intended learning outcomes

After completing a learning module, a learner should be able to:

1. explain the target physics concept in plain language;
2. identify the variables and units used in a relevant model;
3. make a prediction before changing a simulation or solving a problem;
4. interpret a graph, diagram, or experimental result;
5. connect a scientific contribution to the person, evidence, and historical context behind it;
6. describe at least one further learning or career pathway related to the topic.

## Product principles

| Principle | Product expression |
|---|---|
| Scientific integrity | Correct equations, units, sources, and model limitations. |
| Representation | Women scientists integrated into concept learning. |
| Agency | Learners choose, predict, experiment, and explain. |
| Growth mindset | Feedback describes strategies and next steps, not fixed ability. |
| Accessibility | Keyboard access, readable content, reduced motion, and alternatives to visual-only explanations. |
| Inclusion | No assumption that all learners share the same interests, background, or identity. |
| Transparency | Clearly label prototype content, approximations, and roadmap features. |

---

# Page 06 — The Physics Eras learning journey

## A memorable route through scientific ideas

The era metaphor is a navigation and storytelling device. It should help learners remember the journey without suggesting that physics concepts belong to a particular artist, album, or song. The map below is a **suggested curriculum structure**; align the final sequence and lesson names with the modules present in the application.

| Learning chapter | Suggested physics focus | Example learner question |
|---|---|---|
| Debut — The observation era | Measurement, units, scientific questions | How do we turn an observation into something measurable? |
| Fearless — Motion in action | Position, velocity, acceleration, Newton's laws | How can we predict the motion of an object? |
| Speak Now — The wave era | Frequency, wavelength, amplitude, sound | Why do two sounds have different pitches? |
| Red — Energy in motion | Work, energy transfer, power, conservation | Where does the energy go when an object slows down? |
| 1989 — Light and the visible world | Reflection, refraction, lenses, spectrum | How can light reveal information about an object? |
| Reputation — Electric systems | Charge, current, voltage, resistance, magnetism | What makes a circuit work? |
| Lover — Heat and matter | Temperature, thermal energy, specific heat, phase changes | Why do materials warm and cool at different rates? |
| folklore — Gravity and the cosmos | Orbits, gravitational fields, stars, galaxies | How can gravity shape the motion of planets and stars? |
| evermore — Materials and the small scale | Atoms, solids, material properties, condensed matter | Why do different materials behave differently? |
| Midnights — Modern physics | Relativity, photons, quantum ideas, uncertainty | Where do classical models stop being sufficient? |
| The final chapter — Research studio | Scientific method, evidence, modelling, communication | How can I ask and investigate my own physics question? |

## Recommended lesson rhythm

Each chapter should use a repeatable pattern so learners know what to expect:

1. **Hook:** a question, observation, or short real-world scenario.
2. **Discover:** a visual explanation and a small set of key terms.
3. **Meet a scientist:** a sourced profile tied directly to the topic.
4. **Experiment:** change a parameter, make a prediction, and observe the result.
5. **Calculate:** solve a problem using quantities and units.
6. **Explain:** describe what happened in the learner's own words.
7. **Reflect:** identify what became clearer and what to explore next.

## Avoiding theme lock-in

A theme should be an invitation, not a gate. Provide a neutral navigation mode using the same scientific lessons and learning outcomes. A learner who does not recognize the references—or simply prefers a conventional science interface—must have equal access to the full experience.

Use original visual assets. Do not use unlicensed album covers, promotional photography, logos, lyrics, song recordings, or artist likenesses. The project is an independent educational experience and should not imply official affiliation or endorsement.

---

# Page 07 — Women in physics: role-model learning system

## Profiles should teach scientific contributions, not just celebrate famous names

A role-model profile is most effective when it connects a person's work to a physics idea the learner is actively studying. Each profile should explain the scientific question, the person's contribution, the evidence or method involved, the historical context, and the ways the work is understood today.

### Suggested starter profile catalogue

| Scientist | Field / role | Learning connection | Editorial emphasis |
|---|---|---|---|
| Marie Skłodowska-Curie | Physicist and chemist | Radioactivity and atomic physics | Explain her experimental research and the development of the study of radioactivity. |
| Emmy Noether | Mathematician | Symmetry and conservation laws | Explain Noether's theorem and why it links mathematical symmetry to conserved quantities. |
| Lise Meitner | Physicist | Nuclear physics and fission | Credit her theoretical interpretation of nuclear fission and her collaboration with Otto Frisch; distinguish the experimental discovery from its physical explanation. |
| Chien-Shiung Wu | Experimental physicist | Parity and experimental design | Explain the cobalt-60 experiment and why it challenged an accepted symmetry assumption. |
| Jocelyn Bell Burnell | Astrophysicist | Pulsars and radio astronomy | Explain the observational work that led to the first discovery of radio pulsars and the context of scientific recognition. |
| Vera Rubin | Astronomer | Galaxy rotation and dark matter evidence | Show how galaxy rotation measurements contributed to the case for unseen matter. |
| Donna Strickland | Physicist | Laser physics and optics | Explain chirped pulse amplification and its importance for high-intensity ultrashort laser pulses. |
| Mildred Dresselhaus | Physicist | Carbon materials and condensed matter | Connect material structure to electronic, thermal, and nanoscale properties. |
| Lene Hau | Physicist | Atomic physics and light | Introduce experiments involving ultracold atoms and the slowing of light pulses. |
| Hertha Ayrton | Engineer and physicist | Electric arcs and fluid-like patterns | Explore her work on electric arcs and ripple marks, with period context. |

This is a starter list, not a complete history. Expand it across geography, race, disability, language, research area, career pathway, and historical period. Be precise about professional labels: not every mathematician, astronomer, or engineer should automatically be described as a physicist.

## Profile content contract

A profile should include:

- a preferred name and verified biographical dates, where appropriate;
- the person's field and role, with precise terminology;
- a concise explanation of the scientific contribution;
- a `physicsConceptIds` link to the relevant lesson(s);
- a primary or authoritative source and additional reading;
- context about collaborators and teams, where relevant;
- notes about uncertainty, contested attribution, or historical injustice when supported by sources;
- accessibility text for every portrait, diagram, or archival image;
- a last-reviewed date and named editorial reviewer.

## Profile validation checklist

- [ ] The contribution is tied to an identifiable scientific result or body of work.
- [ ] Dates, names, institutions, and attributions have been checked.
- [ ] Collaborators and teams are not erased.
- [ ] The profile does not reduce the subject to a struggle narrative.
- [ ] The writing distinguishes documented facts from interpretation.
- [ ] Image rights and attribution have been checked.
- [ ] The profile connects to a learning objective, not only a celebration card.

---

# Page 08 — Curriculum and lesson content model

## A lesson is a structured learning object

To keep lessons consistent and make the platform easier to extend, store content in a predictable schema. The following TypeScript-like contract is a **reference model**. Adapt it to the language, data store, and conventions used by the actual application archive.

```ts
export type PhysicsDomain =
  | "measurement"
  | "mechanics"
  | "waves"
  | "energy"
  | "optics"
  | "electricity"
  | "magnetism"
  | "thermal"
  | "gravity"
  | "materials"
  | "modern-physics"
  | "research-methods";

export interface Lesson {
  id: string;
  title: string;
  eraId: string;
  domain: PhysicsDomain;
  level: "introductory" | "developing" | "advanced";
  estimatedMinutes: number;
  prerequisites: string[];
  learningObjectives: string[];
  keyVocabulary: Array<{
    term: string;
    definition: string;
    pronunciation?: string;
  }>;
  conceptExplanation: string;
  equations: Array<{
    expression: string;
    variables: Record<string, string>;
    units: Record<string, string>;
    assumptions: string[];
  }>;
  workedExample?: {
    problem: string;
    steps: string[];
    answer: string;
    unitCheck: string;
  };
  activity?: {
    kind: "prediction" | "simulation" | "graph" | "experiment" | "reflection";
    configuration: Record<string, unknown>;
  };
  scientistProfileIds: string[];
  questions: AssessmentQuestion[];
  accessibilityNotes: string[];
  references: ContentReference[];
  contentVersion: number;
  reviewStatus: "draft" | "scientific-review" | "approved" | "retired";
}
```

## Assessment-question contract

```ts
export interface AssessmentQuestion {
  id: string;
  type: "multiple-choice" | "numeric" | "short-explanation" | "prediction";
  prompt: string;
  options?: Array<{ id: string; text: string }>;
  correctOptionId?: string;
  expectedValue?: number;
  tolerance?: number;
  expectedUnit?: string;
  explanation: string;
  hint?: string;
  learningObjectiveId: string;
}

export interface ContentReference {
  id: string;
  title: string;
  publisher: string;
  url: string;
  accessedAt: string;
  sourceType: "primary" | "institutional" | "peer-reviewed" | "educational";
}
```

## Content quality rules

1. Every lesson has at least one assessable learning objective.
2. Every equation defines its variables, units, and assumptions.
3. Every numerical problem includes a unit check.
4. Every scientist profile has reviewable sources.
5. Every interactive activity explains which concept it demonstrates.
6. Every visualization has a text explanation or equivalent non-visual route.
7. Every content item carries a version so corrections can be audited.

## Content lifecycle

```mermaid
flowchart LR
    A[Draft lesson] --> B[Physics subject review]
    B --> C[Education and age-level review]
    C --> D[Accessibility review]
    D --> E[Source and image-rights review]
    E --> F[Approved content version]
    F --> G[Publish to lesson catalogue]
    G --> H[Feedback and scheduled review]
    H --> B
```

A lesson should not be published merely because its text is complete. Scientific correctness, instructional clarity, and accessibility are separate review requirements.

---

# Page 09 — Learner experience and interaction flow

## The learner should always know what to do next—and why

A good interface reduces uncertainty without removing learner agency. Avoid an experience that consists only of cards to click through. Each lesson should ask learners to think, predict, test, interpret, and explain.

```mermaid
flowchart TD
    A[Welcome / choose learning mode] --> B[Select an era or topic]
    B --> C[Preview objectives and prerequisites]
    C --> D[Explore the concept]
    D --> E[Meet a scientist connected to the topic]
    E --> F[Make a prediction]
    F --> G[Run an interactive activity]
    G --> H[Compare result with prediction]
    H --> I[Try a calculation or explanation]
    I --> J{Understanding demonstrated?}
    J -->|Not yet| K[Hint, worked example, or alternate explanation]
    K --> G
    J -->|Yes| L[Reflection and next step]
    L --> M[Save progress locally or continue]
```

## Interface areas

The product can be organized around the following conceptual areas. Confirm the actual route names and screen structure against the application source before using these as implementation labels.

- **Study Tour:** the main path through physics chapters.
- **Lesson Space:** concept explanations, equations, examples, and activities.
- **Scientist Spotlight:** sourced profiles connected to the active concept.
- **Experiment Lab:** interactive models and learner-controlled variables.
- **Progress Journal:** completed objectives, reflections, and suggested next steps.
- **Educator Resources:** optional lesson plans, discussion prompts, and group activities.

## Interaction requirements

- Show the current lesson and the learning objective.
- Keep navigation consistent across chapters.
- Make the difference between an example, a simulation, and a real experiment explicit.
- Let learners pause and return without losing progress.
- Do not use countdowns or punitive streaks as the default motivation strategy.
- Give learners a way to review prerequisite concepts without restarting the full journey.
- Offer a neutral theme that preserves the same curriculum and interactions.

## Empty, loading, and error states

A robust learning interface should design these states intentionally:

| State | Required behaviour |
|---|---|
| No progress yet | Explain how to begin; do not show an empty dashboard without guidance. |
| Lesson unavailable | Explain that content is unavailable and provide a safe way back. |
| Simulation loading | Keep the objective and controls understandable; announce completion to assistive technology. |
| Simulation error | Preserve lesson text and offer a non-interactive worked example. |
| Offline | Clearly identify which features remain available and whether progress is saved locally. |
| Content updated | Explain whether a lesson changed and preserve learner progress where possible. |

---

# Page 10 — Reference technical architecture

## Logical architecture

The public repository archive should determine the actual framework and deployment configuration. Until that is verified, this diagram describes a framework-independent target architecture rather than the application's confirmed implementation.

```mermaid
flowchart TB
    U[Student / Educator] --> UI[Presentation layer]
    UI --> NAV[Navigation and lesson routing]
    UI --> LESSON[Lesson experience]
    UI --> LAB[Interactive experiment layer]
    UI --> PROFILE[Scientist profile layer]
    NAV --> CONTENT[Versioned content catalogue]
    LESSON --> CONTENT
    PROFILE --> CONTENT
    LAB --> ENGINE[Physics model / simulation engine]
    LESSON --> ASSESS[Assessment and feedback service]
    ASSESS --> PROGRESS[Progress state manager]
    NAV --> PROGRESS
    PROGRESS --> STORE[Local-first persistence adapter]
    PROGRESS -. opt-in, aggregate only .-> ANALYTICS[Privacy-preserving measurement]
    CONTENT --> REVIEW[Editorial review workflow]
    REVIEW --> CONTENT
```

## Component responsibilities

| Component | Responsibility | Boundary |
|---|---|---|
| Presentation layer | Layout, navigation, text, controls, and visual states | Must not contain scientific calculations as duplicated UI logic. |
| Lesson experience | Renders objectives, explanations, equations, and activities | Consumes structured and reviewed content. |
| Physics model | Computes simulation results from explicit parameters | Must document units, assumptions, and numerical limitations. |
| Assessment service | Checks answers and generates explanatory feedback | Feedback should be tied to learning objectives. |
| Content catalogue | Provides versioned lessons and scientist profiles | Content has sources, review state, and accessibility metadata. |
| Progress manager | Tracks local completion and learner choices | Avoid collecting unnecessary personal information. |
| Persistence adapter | Saves and restores state | Keep storage details behind a small interface. |
| Analytics adapter | Measures product quality and learning outcomes | Optional, minimized, and transparent. |

## Architecture principles

**Separation of concerns:** presentation, content, simulation, assessment, persistence, and analytics should be independently testable.

**Content before hard-coded screens:** scientific lesson text and profile information should be data-driven where practical, so corrections do not require rewriting the entire interface.

**Local-first by default:** a learner should be able to explore the core learning experience without creating an account. If a future release adds cloud synchronization, make it an explicit opt-in with a clear privacy explanation.

**Graceful degradation:** if an interactive model fails, the learner should still have access to the explanation, a diagram, a worked example, and a way to continue.

**No hidden AI authority:** if AI tools are ever added, they should not invent scientific facts, citations, or biographies. Treat generated explanations as drafts that require verification.

---

# Page 11 — Application state and learning-data architecture

## Keep learning state small, explicit, and recoverable

Progress tracking should support continuity without turning the app into a surveillance system. A learner can benefit from knowing which objectives they have practised and which lessons they might revisit. The product does not need to know a learner's legal name, school, gender identity, or precise location to provide that experience.

### Suggested domain model

```mermaid
erDiagram
    LEARNER_STATE ||--o{ LESSON_PROGRESS : records
    LESSON ||--o{ LESSON_PROGRESS : has
    LESSON ||--o{ ASSESSMENT_ITEM : contains
    LESSON }o--o{ SCIENTIST_PROFILE : connects
    LESSON }o--o{ PHYSICS_CONCEPT : teaches
    LESSON_PROGRESS ||--o{ ANSWER_ATTEMPT : includes
    LEARNER_STATE {
      string localId
      string schemaVersion
      datetime updatedAt
      string preferredMode
    }
    LESSON_PROGRESS {
      string lessonId
      string status
      string contentVersion
      datetime lastVisitedAt
    }
    LESSON {
      string id
      string domain
      string level
      int contentVersion
    }
    ASSESSMENT_ITEM {
      string id
      string type
      string objectiveId
    }
    ANSWER_ATTEMPT {
      string questionId
      string outcome
      datetime attemptedAt
    }
    SCIENTIST_PROFILE {
      string id
      string field
      string reviewStatus
    }
    PHYSICS_CONCEPT {
      string id
      string label
    }
```

## Example progress record

```json
{
  "schemaVersion": 1,
  "preferredMode": "themed",
  "lessons": {
    "motion-basics": {
      "status": "in-progress",
      "contentVersion": 1,
      "objectivesPractised": ["define-velocity"],
      "lastVisitedAt": "2026-12-22T18:30:00Z"
    }
  }
}
```

This is an illustrative data contract, not a sample of real user data. Use a generated local identifier only if one is necessary for storage. Do not infer sensitive personal characteristics from lesson choices or interaction behaviour.

## Persistence requirements

- Version persisted data and provide migration functions when the schema changes.
- Handle invalid or partially written data without crashing the learning experience.
- Provide a clear reset-progress action with a confirmation step.
- Avoid storing free-text reflections unless the learner explicitly chooses to save them.
- Do not place personal data or access tokens in browser-visible logs.
- If synchronization is introduced, define conflict behaviour and deletion semantics before release.

## Example persistence interface

```ts
export interface ProgressStore {
  load(): Promise<LearningProgress>;
  save(progress: LearningProgress): Promise<void>;
  reset(): Promise<void>;
}
```

The UI should depend on this interface rather than a specific browser storage implementation. That makes it easier to test, migrate, or replace the storage layer.

---

# Page 12 — Physics simulations and numerical correctness

## Interactive models should make the physics clearer, not merely make the screen move

A simulation is a simplified model of a physical system. It is not the physical system itself. Every experiment should identify the variables being changed, the variables being held constant, the equations used, and the limits of the model.

### Example: constant-acceleration motion

For one-dimensional motion with constant acceleration:

\[
 v = u + at
\]

\[
 x = x_0 + ut + \frac{1}{2}at^2
\]

Where:

- \(u\) is initial velocity in metres per second (m/s);
- \(v\) is velocity after time \(t\), in m/s;
- \(a\) is constant acceleration in metres per second squared (m/s²);
- \(x_0\) is initial position in metres (m);
- \(x\) is position after time \(t\), in metres;
- \(t\) is elapsed time in seconds (s).

The learner should be able to change initial velocity or acceleration, predict the effect, and compare the result with a graph of position or velocity over time.

### Simulation pipeline

```mermaid
flowchart LR
    A[Choose a model] --> B[Set parameters and units]
    B --> C[Validate input ranges]
    C --> D[Initialize model state]
    D --> E[Compute next time step]
    E --> F[Update graph and visualization]
    F --> G{Continue?}
    G -->|Yes| E
    G -->|No| H[Summarize result and assumptions]
```

## Numerical and scientific requirements

1. **Use consistent SI units** internally unless a lesson explicitly teaches unit conversion.
2. **Validate parameters** and define meaningful ranges; do not allow invalid inputs to produce `NaN`, infinity, or a misleading graph.
3. **Use a deterministic update rule** for repeatable educational examples.
4. **Separate model calculations from rendering.** A UI animation frame must not change the underlying physics result.
5. **Choose the numerical method to fit the model.** Constant-acceleration motion can be calculated analytically; coupled or time-dependent systems may require numerical integration.
6. **Document assumptions.** For example, an introductory projectile model may ignore air resistance and assume constant gravitational acceleration.
7. **Label approximations.** A simplified quantum or orbital visualization must not be presented as a literal picture of the physical system.
8. **Test limiting cases.** Zero acceleration, zero initial velocity, negative direction, and boundary values should produce expected results.

## Example: Hooke's law

For an ideal spring within its linear-elastic range:

\[
 F = -kx
\]

Here, \(F\) is the restoring force in newtons, \(k\) is the spring constant in N/m, and \(x\) is displacement from equilibrium in metres. The negative sign indicates that the restoring force points opposite to displacement.

An effective learning activity could let students vary spring stiffness and displacement, predict the force, and inspect a force-versus-displacement graph. The interface should explicitly state that real materials can depart from the ideal model.

## Visualization quality

- Include axis labels, units, legends, and a short interpretation.
- Do not use colour as the only way to distinguish curves or states.
- Provide a table of values or text summary for learners who cannot interpret a visual graph.
- Allow pause, replay, and reset.
- Keep controls keyboard-operable and expose meaningful labels to assistive technology.

---

# Page 13 — Assessment, feedback, and confidence-building

## Assessment should reveal thinking, not label ability

The platform should use short, low-stakes checks that help learners identify what they understand and what to practise next. A wrong answer is information about the current model in the learner's mind; it is not evidence that the learner is not a physics person.

### Recommended assessment mix

| Assessment | What it reveals | Example |
|---|---|---|
| Prediction | Learner's initial model | What happens to acceleration if the net force doubles and mass stays constant? |
| Multiple choice with explanation | Conceptual distinction | Which graph represents constant velocity? Why? |
| Numerical calculation | Equation use and unit handling | Calculate the final velocity after a stated time. |
| Graph interpretation | Ability to connect quantities | What does the slope of a position-time graph represent? |
| Short explanation | Reasoning in the learner's own words | Explain why the spring force changes direction when displacement changes sign. |
| Reflection | Confidence and remaining questions | What would you change in your experiment next time? |

## Feedback pattern

Use a consistent response structure:

1. **Acknowledge the attempt:** identify the part of the reasoning that is useful.
2. **Name the misconception or missing step:** be specific and neutral.
3. **Offer a hint:** provide one next step instead of immediately revealing everything.
4. **Show a worked example:** make the reasoning inspectable.
5. **Invite another attempt:** let the learner test the revised model.

### Example feedback

Instead of: "Wrong. Try again."

Use: "You correctly identified force as the cause of the change in motion. Now check whether the question asks for velocity or acceleration. Which quantity is represented by the slope of this graph?"

## Progress language

Prefer:

- "Practised" over "mastered forever";
- "Ready for another example" over "genius level";
- "Review this idea" over "failed";
- "You used a useful strategy" over "You are naturally talented".

Do not create public leaderboards based on speed, streak pressure, or raw scores. Competition can be optional, but it should never become the only way to recognize progress.

## Assessment validity

Every question should map to a stated objective and have a reviewed answer key. Numerical tolerance should account for rounding without accepting dimensionally incorrect answers. Provide hints and alternate explanations for important concepts. Periodically review questions for ambiguity, cultural assumptions, and reading-level barriers unrelated to the physics being assessed.

---

# Page 14 — Accessibility and inclusive experience design

## Accessibility is a core product requirement

The learning experience should follow WCAG 2.2 AA as a target for web content, with manual testing in addition to automated checks. Accessibility is not a final visual polish step: it affects the lesson structure, charts, simulation controls, navigation, media, and assessment design.

### Interface checklist

- [ ] All interactive controls are reachable and usable by keyboard.
- [ ] Focus order is logical and visible.
- [ ] Text and interface elements meet appropriate contrast requirements.
- [ ] Text can be resized without loss of content or functionality.
- [ ] Layout works at narrow viewport widths and browser zoom.
- [ ] Headings and landmarks form a meaningful document structure.
- [ ] Every informative image has useful alternative text.
- [ ] Decorative images are ignored by assistive technology.
- [ ] Captions or transcripts are available for meaningful audio/video content.
- [ ] Motion can be reduced or disabled.
- [ ] No essential lesson instruction depends only on colour, sound, or animation.
- [ ] Form inputs have visible labels and understandable error messages.
- [ ] Charts include text descriptions, tables, or data summaries.
- [ ] Timed tasks can be paused or completed without unnecessary time pressure.

## Inclusive content design

- Use examples that reflect varied interests and everyday experiences.
- Avoid implying that there is one correct personality type for a scientist.
- Do not assume learners have access to expensive devices, lab equipment, or fast connectivity.
- Offer a low-bandwidth path for core text and diagrams.
- Explain specialist vocabulary without treating learners as less capable.
- Use names and pronouns respectfully in profile content.
- Make the theme optional and the science equally rich in every mode.

## Reduce cognitive load

- Introduce one new concept at a time.
- Keep instructions close to the control or activity they describe.
- Distinguish the equation, variable definitions, worked example, and learner task visually.
- Avoid unnecessary decorative animation during calculations.
- Use consistent units and notation throughout a lesson.
- Make prerequisites visible without blocking exploration.

## Accessibility test matrix

| Test mode | What to verify |
|---|---|
| Keyboard only | Navigation, controls, focus, dialogs, and reset actions. |
| Screen reader | Headings, buttons, labels, form errors, charts, and dynamic feedback. |
| Zoom and reflow | Content at high zoom and small viewport widths. |
| Reduced motion | Animations and transitions respect system preferences. |
| Colour-vision simulation | Important states remain distinguishable without hue alone. |
| Low bandwidth | Main learning content remains usable if optional assets fail. |

---

# Page 15 — Representation, editorial standards, and content governance

## Representation must be accurate, contextual, and ongoing

The project should not replace one narrow story of physics with a different narrow story. It should broaden the story while preserving rigorous attribution and historical context.

### Editorial guidelines

**Accuracy first.** Verify names, dates, discoveries, institutions, collaborations, and quotations against authoritative sources. A profile should not simplify a complicated history into a single-person invention story.

**Contribution over tokenism.** Connect each scientist's work to a concept, method, instrument, observation, or result that the learner can understand.

**Context without reduction.** Discuss discrimination, exclusion, and barriers when relevant and documented, but do not define a scientist solely by hardship.

**Intersectional coverage.** Expand the catalogue to represent women across race, geography, language, disability, class, historical period, and scientific discipline. Avoid treating one scientist as representative of all women.

**Living and historical scientists.** Use current, verified institutional biographies for living scientists. Be especially careful with personal details and avoid publishing private or unnecessary information.

**Credit teams.** Scientific breakthroughs often involve collaborators, laboratories, students, technicians, and institutions. Identify contributions precisely.

## Suggested editorial workflow

```mermaid
flowchart TD
    A[Contributor proposes a profile or lesson] --> B[Source collection]
    B --> C[Subject-matter review]
    C --> D[Historical and attribution review]
    D --> E[Plain-language and pedagogy review]
    E --> F[Accessibility review]
    F --> G[Copyright and image-rights review]
    G --> H[Approved release]
    H --> I[Scheduled review / correction channel]
    I --> B
```

## Correction policy

Provide a visible way to report factual errors, broken references, inaccessible content, or harmful wording. A correction should record:

- the affected lesson or profile identifier;
- the reported issue;
- supporting sources or evidence;
- the review decision;
- the updated content version and date.

Do not silently rewrite contested scientific or historical attribution without preserving an editorial record. If a correction affects a learner's answer or a lesson's assessment, update the question and answer key together.

## Brand and intellectual-property boundaries

Physics Eras is an independent educational project. The Taylor Swift / Eras-inspired framing is a creative navigation metaphor, not an official collaboration. Do not use copyrighted lyrics, recordings, album art, logos, official promotional photography, or an artist's likeness without the necessary permission or licence. Referencing an era title in explanatory text does not make the app official or endorsed. Use original artwork and a distinct project identity.

---

# Page 16 — Privacy, safety, and responsible technology

## A learning tool for young people should collect as little data as possible

The safest default is to make core lessons available without registration. The project should not collect sensitive identity information merely to personalize a physics lesson.

### Data-minimization principles

- Do not require a full name, date of birth, school, gender identity, or precise location for basic access.
- Store lesson progress locally by default where practical.
- Do not sell learner data or use it for advertising profiles.
- Do not introduce behavioural tracking without a documented purpose, clear notice, and appropriate consent.
- If analytics are enabled, aggregate events and avoid capturing free-text answers or personal information.
- Provide a clear data-retention and deletion policy before adding account-based services.

## Threat and risk review

| Risk | Mitigation |
|---|---|
| Accidental collection of personal data | Minimize forms and inspect logs, analytics, and persistence. |
| Exposure of credentials | Keep secrets out of source control and client bundles; rotate any exposed credentials. |
| Unsafe or misleading AI-generated answers | Do not treat generated content as authoritative; use reviewed content and citations. |
| External links to unsuitable resources | Curate destinations and review links periodically. |
| Inaccessible error states | Test failures and recovery with assistive technology. |
| Harmful or exclusionary wording | Use editorial review and a correction pathway. |
| Data loss | Version stored progress and test recovery behaviour. |

## If AI features are added later

AI is not required for the core learning value. If a future version uses an AI tutor or question generator:

1. Limit answers to the lesson's reviewed knowledge base where possible.
2. Show sources for factual claims and never fabricate citations.
3. State uncertainty and encourage checking worked examples.
4. Do not generate unreviewed biographies or historical claims about scientists.
5. Avoid collecting names, contact details, personal stories, or other sensitive data in prompts.
6. Give students an easy way to report a harmful or incorrect response.
7. Keep teacher oversight available for classroom use.
8. Evaluate the system for correctness, accessibility, bias, privacy, and age appropriateness before launch.

## Safety statement

The app is an educational supplement. It does not replace laboratory supervision, equipment instructions, institutional safety rules, or a teacher's guidance. Any activity involving physical materials must be reviewed for age appropriateness and safety before it is published.

---

# Page 17 — Educator, mentor, and community workflows

## The product should connect learners to people, not just screens

An engaging digital lesson is a starting point. Teachers, mentors, university students, professional physicists, science clubs, and community organizations can help learners turn curiosity into sustained participation.

### Classroom use

A teacher can select a lesson, introduce the guiding question, ask students to make individual predictions, and then use the interactive model for a group discussion. The lesson should include an offline alternative so a classroom is not dependent on every student having a device.

### Physics club or workshop use

A facilitator can run a short sequence:

1. Introduce a scientist and the question their work addressed.
2. Invite the group to predict the result of a simple model.
3. Run the model together and compare explanations.
4. Ask small groups to modify a parameter or propose a test.
5. End with a reflection on where the concept appears in real research or careers.

### Mentorship pathway

The platform can eventually provide carefully curated links to public programs, university outreach, scholarship directories, science fairs, mentorship organizations, and professional societies. Each external opportunity must be checked for eligibility, geography, age range, cost, application status, and date before being described as available.

### Community participation principles

- Make participation opt-in.
- Do not expose minors' personal contact details or private profiles.
- Use moderated, age-appropriate spaces if community discussion is introduced.
- Give volunteers clear conduct and safeguarding expectations.
- Recognize a wide range of roles: researchers, technicians, educators, data scientists, engineers, instrument builders, and science communicators.

## Potential educator resources

These are recommended extensions, not confirmed current features:

- lesson plans with learning objectives and estimated duration;
- discussion prompts that connect biography to physics concepts;
- downloadable accessible worksheets;
- experiment cards with equipment and safety notes;
- group activities for mixed-confidence classrooms;
- a glossary and equation reference;
- a guide to inviting women scientists and university students as guest speakers.

---

# Page 18 — Measurement and evaluation framework

## Measure learning and belonging—not just clicks

A high number of page views does not show that a learner understands physics or feels more welcome in the subject. Evaluation should combine product usability, concept learning, accessibility, and carefully designed feedback from learners and educators.

### Suggested measurement framework

| Dimension | Example measure | Collection approach |
|---|---|---|
| Engagement | Lesson starts and voluntary returns | Aggregate, privacy-conscious event counts. |
| Learning | Change between a short concept pre-check and post-check | Anonymous or locally processed assessment. |
| Scientific reasoning | Ability to explain a prediction using a model | Rubric-based educator review or learner reflection. |
| Confidence | Change in self-reported comfort attempting a physics problem | Optional, age-appropriate survey. |
| Representation | Recall of a scientist's contribution and connection to a topic | Short concept-linked question, not a trivia leaderboard. |
| Accessibility | Completion of key tasks using different access methods | Structured usability testing. |
| Educator value | Perceived usefulness and classroom fit | Teacher interviews or feedback forms. |
| Reliability | Error rate and recovery success | Technical monitoring without learner profiling. |

## Evaluation questions

- Can a learner explain the physics concept after using the lesson?
- Can they identify the scientist's actual contribution rather than only recall a name?
- Does the activity encourage prediction and reasoning, or does it reward random clicking?
- Can learners with different access needs complete the same learning objective?
- Does the theme help some learners engage while remaining optional for others?
- Do teachers find the content scientifically reliable and practical to use?
- Do learners report that the experience is welcoming without feeling stereotyped or patronized?

## Responsible interpretation

A short-term confidence survey cannot prove long-term retention in physics. A small demo sample cannot establish population-level impact. Avoid publishing causal claims unless the evaluation design supports them. Report sample size, dates, method, and limitations. Never infer a learner's gender or other sensitive identity from behaviour.

## Example event taxonomy

If opt-in aggregate analytics are introduced, keep event names minimal and avoid personal payloads:

```text
lesson_viewed
lesson_started
activity_started
activity_completed
assessment_submitted
lesson_completed
accessibility_mode_changed
content_error_reported
```

Do not transmit the learner's free-text explanation, exact answer history, full browsing history, or sensitive attributes as analytics properties. Prefer aggregated counts over individual-level tracking.

---

# Page 19 — Quality assurance, local setup, and deployment

## Quality is scientific, educational, technical, and inclusive

The app should be reviewed across four dimensions:

1. **Scientific quality:** correct concepts, calculations, units, sources, and model limitations.
2. **Educational quality:** understandable explanations, aligned assessment, meaningful feedback, and appropriate sequencing.
3. **Technical quality:** stable navigation, resilient state handling, performance, and maintainable code.
4. **Inclusion quality:** accessible interactions, representative content, privacy, and non-stereotyped language.

## Extracting the published project archive

The repository currently publishes `eraslab.zip`. After cloning or downloading the repository, inspect and extract the archive:

```bash
# From the repository root
unzip -l eraslab.zip
mkdir -p eraslab-project
unzip eraslab.zip -d eraslab-project
cd eraslab-project

# Inspect the project files before selecting a toolchain
find . -maxdepth 2 -type f | sort | head -200
```

Then identify the actual stack from the files present:

| File or manifest | What it may indicate |
|---|---|
| `package.json` | JavaScript / TypeScript package scripts and dependencies. |
| `pnpm-lock.yaml` | pnpm lockfile. |
| `yarn.lock` | Yarn lockfile. |
| `package-lock.json` | npm lockfile. |
| `vite.config.*` | Vite build configuration. |
| `next.config.*` | Next.js configuration. |
| `src/` or `app/` | Application source structure, depending on framework. |
| `README`, `.env.example`, deployment config | Project-specific setup and environment requirements. |

Do not assume the presence of any of these files. Use the manifest and lockfile that actually exist.

### Conditional JavaScript setup examples

Only use the matching command after confirming the project uses that package manager and its scripts:

```bash
# npm project with package-lock.json
npm ci
npm run

# pnpm project with pnpm-lock.yaml
pnpm install --frozen-lockfile
pnpm run

# Yarn project with yarn.lock
 yarn install --immutable
 yarn run
```

After inspecting the available scripts, run the project's documented development, test, and build commands. Do not invent a `dev`, `build`, or `test` script if it is not present in the manifest.

## Recommended test plan

| Test layer | What to test |
|---|---|
| Unit | Physics formulas, unit conversions, validation, scoring, and state transitions. |
| Component | Inputs, controls, navigation, empty states, and feedback messages. |
| Integration | Lesson content loading, simulation-to-UI flow, progress save and restore. |
| End-to-end | A learner can start a chapter, complete an activity, and return to progress. |
| Accessibility | Keyboard, screen reader, contrast, zoom, reduced motion, and chart alternatives. |
| Content | Equation checks, profile sources, attribution, spelling, and external links. |
| Regression | Previously working lessons remain correct after a content or code change. |

## Physics test examples

```ts
// Illustrative test cases; adapt to the actual test framework.
describe("constant acceleration model", () => {
  it("keeps velocity unchanged when acceleration is zero", () => {
    expect(finalVelocity({ initialVelocity: 4, acceleration: 0, time: 3 }))
      .toBeCloseTo(4);
  });

  it("increases velocity under positive acceleration", () => {
    expect(finalVelocity({ initialVelocity: 2, acceleration: 3, time: 4 }))
      .toBeCloseTo(14);
  });
});
```

For every simulation, test known values, boundary values, unit conversions, invalid inputs, and repeatability. Review the equation independently from the implementation; a test can pass while testing the wrong formula if its expected value is copied from the same faulty logic.

## Deployment checklist

- [ ] Build succeeds from a clean install.
- [ ] The public preview points to the intended release.
- [ ] Environment variables are documented without publishing secrets.
- [ ] No private keys, tokens, or credentials are committed.
- [ ] Main learning flows work at desktop and mobile widths.
- [ ] Core content remains usable if optional media fails.
- [ ] Accessibility checks have been completed.
- [ ] Scientist profiles and lesson references have been reviewed.
- [ ] Privacy notice and contact / correction route are available.
- [ ] Release notes describe new, changed, and removed learning content.

---

# Page 20 — Roadmap, contribution guide, and references

## Suggested roadmap

The roadmap below is a recommended sequence for strengthening the project. It is not a statement that these capabilities are already implemented.

### Phase 1 — Verify and stabilize the published demo

- Extract and inspect `eraslab.zip`.
- Document the actual framework, dependencies, routes, and build process.
- Confirm that the public preview matches the repository archive.
- Replace placeholder copy with a clear learning purpose and project disclaimer.
- Test the main learner journey at mobile and desktop sizes.

### Phase 2 — Strengthen the physics curriculum

- Define measurable learning objectives for each chapter.
- Review equations, variable definitions, units, and worked examples.
- Add accessible text explanations for graphs and interactive models.
- Create a consistent lesson schema and content review process.
- Add practice questions that assess conceptual reasoning as well as calculation.

### Phase 3 — Build the women-in-physics collection

- Publish sourced, reviewed scientist profiles.
- Link every profile to a relevant physics lesson.
- Expand representation across geography, race, time period, and discipline.
- Include collaborators and explain the historical context of scientific recognition.
- Review portraits, diagrams, and other assets for permissions and accessibility.

### Phase 4 — Improve classroom and community value

- Add educator notes and group discussion prompts.
- Create printable, accessible lesson companions.
- Pilot workshops with teachers, students, and women in physics.
- Add curated links to verified outreach and mentorship opportunities.
- Collect voluntary feedback and report limitations honestly.

### Phase 5 — Evaluate and grow responsibly

- Compare concept understanding before and after lessons.
- Conduct accessibility and usability testing with a diverse set of learners.
- Review privacy practices before introducing accounts or analytics.
- Publish learning improvements and known limitations.
- Maintain scientific and editorial review as the content library grows.

## How to contribute

Contributions can improve code, curriculum, accessibility, scientific accuracy, and representation. Good first contributions include fixing a unit label, clarifying a physics explanation, improving keyboard support, adding a sourced profile, or correcting an inaccessible chart.

### Contribution workflow

1. Open an issue describing the problem or proposed improvement.
2. Identify whether the change affects code, science content, biography, accessibility, privacy, or visual assets.
3. Link reliable sources for scientific and historical claims.
4. Keep changes focused and include tests or review notes where appropriate.
5. Confirm that the change does not introduce copyrighted assets or private data.
6. Submit a pull request with a clear summary and verification steps.

### Pull-request checklist

- [ ] The change has a clear purpose and scope.
- [ ] Scientific statements have authoritative references.
- [ ] Equations use correct symbols, units, and assumptions.
- [ ] Profiles credit collaborators and use accurate role descriptions.
- [ ] The interface remains keyboard-accessible.
- [ ] Images and media have documented rights and alt text.
- [ ] No secrets, personal data, or unnecessary tracking are introduced.
- [ ] Relevant tests or manual verification steps are included.
- [ ] User-facing copy is welcoming and avoids stereotypes.

## Scientific and educational references

These resources provide a foundation for the project's inclusion rationale and review process. They should be revisited periodically because participation data, institutional policies, and educational guidance can change.

1. **UNESCO Institute for Statistics (2026).** [Measuring Gender Equality in Science: Why Gender-Disaggregated Science Data Matter](https://www.uis.unesco.org/en/news/measuring-gender-equality-science-why-better-data-matter). Reports global researcher representation and differences across scientific career stages and regions.
2. **American Institute of Physics (2026).** [Physics Bachelor's Degree Recipients: Recent Trends, Educational Characteristics, and Influences](https://www.aip.org/statistics/physics-bachelors-degree-recipients-recent-trends-educational-characteristics-and-influences). Reports U.S. physics degree trends, including the share of degrees awarded to women in 2024–25.
3. **American Physical Society (2024).** [Status of Women in Physics](https://www.aps.org/about/governance/statements/status-women-physics-ethics). Professional-society statement supporting full participation and improved institutional culture.
4. **UNESCO.** [Gender equality in science, technology and innovation](https://www.unesco.org/en/science-technology-and-innovation/gender-equality). Global context and initiatives supporting gender equality in science.
5. **World Wide Web Consortium (W3C).** [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/). Accessibility success criteria for web content.
6. **American Physical Society — Physics Education Research.** [Physical Review Physics Education Research](https://journals.aps.org/prper/). Peer-reviewed research relevant to physics learning, self-efficacy, and inclusive instruction.

For individual scientist profiles, prioritize primary publications, university or laboratory biographies, national academies, professional societies, reputable scientific archives, and peer-reviewed historical scholarship. Cite the specific source used for each factual claim rather than relying on a general biography page alone.

## Project identity and disclaimer

Physics Eras is an independent educational project. The era-inspired framing is used as a learning metaphor and does not imply an endorsement, partnership, or official relationship with Taylor Swift or any music rights holder. All scientific lessons, educational writing, diagrams, and visual assets should be original or appropriately licensed. The project should continue to prioritize accurate physics, accessible learning, and the visibility of women in science.

---

## The message behind the project

Physics is not just a subject in a textbook. It is a way of asking questions about the universe, testing ideas, building instruments, interpreting evidence, and discovering what no one has understood before. Women have contributed to that work across generations—and the next generation should be able to see that history, learn from it, and imagine themselves taking part.

**The goal of Physics Eras is simple: make the science clearer, make the history more complete, and make the path into physics easier to see.**

---

<sub>Documentation prepared for the public project repository. Product-specific implementation details should be reconciled with the contents of `eraslab.zip` before release. Last documentation review: 2026-12-22.</sub>

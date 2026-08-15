# USER FLOW — P0

## Main User Flow

```mermaid
flowchart TD
    A[SCR-AUTH-001 Login] --> B[SCR-HOME-001 Home]
    B --> C[SCR-HAN-002 Handbook List]
    C --> D[SCR-HAN-003 Handbook Detail]
    B --> E[SCR-QUIZ-001 Quiz List]
    E --> F[SCR-QUIZ-003 Quiz Attempt]
    F --> G[SCR-QUIZ-004 Quiz Result]
    G --> H[SCR-COMP-002 Ranking]
    B --> H
```

## Admin Flow

```mermaid
flowchart TD
    A[SCR-AUTH-001 Login] --> B[SCR-ADM-001 Dashboard]
    B --> C[SCR-ADM-008 Question Bank]
    C --> D[Create/Edit Question]
    B --> E[SCR-ADM-004 Handbook Admin]
    E --> F[Create/Edit Article]
```

## Critical Demo Flow

```mermaid
sequenceDiagram
    actor U as User
    participant UI as React UI
    participant M as Mock Data

    U->>UI: Login
    UI->>UI: Open Home
    U->>UI: Choose Quiz
    UI->>M: Load quiz sample
    M-->>UI: Questions
    U->>UI: Answer and submit
    UI->>M: Evaluate mock result
    M-->>UI: Pass/Fail
    UI-->>U: Result screen
    U->>UI: Open ranking
    UI-->>U: Ranking table
```

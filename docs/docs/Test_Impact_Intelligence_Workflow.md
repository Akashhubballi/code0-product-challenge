# Test Impact Intelligence – Workflow

## Feature Workflow

The following workflow explains how the proposed feature would help developers identify potentially affected tests after code changes.

```mermaid
flowchart TD
    A[Developer selects Git diff] --> B[Identify modified files and symbols]
    B --> C[Trace callers and dependencies]
    C --> D[Discover related test files]
    D --> E[Rank potentially affected tests]
    E --> F[Display evidence and confidence]
    F --> G[Developer reviews recommendations]
    G --> H[Select tests to run]
    H --> I[Review test results]
```

## Workflow Explanation

1. **Select Changes:** The developer selects a Git diff or modified files.
2. **Identify Symbols:** The system identifies modified functions, classes, and other symbols.
3. **Trace Dependencies:** It examines relevant callers and dependency relationships.
4. **Discover Tests:** It searches for potentially related test cases.
5. **Rank Recommendations:** It prioritizes tests based on available evidence.
6. **Show Evidence:** It explains why each test is recommended and communicates uncertainty.
7. **Developer Review:** The developer checks the recommendations.
8. **Run Tests:** The developer selects tests to execute.
9. **Review Results:** The developer examines test outcomes and decides whether further testing is needed.

## Expected Outcome

The proposed workflow aims to reduce manual test discovery and help developers make more informed regression-testing decisions.

**Note:** This is a proposed product workflow, not an existing Code0 feature.

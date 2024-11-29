This document outlines the Git branching strategy to ensure a smooth and efficient workflow for all team members. Please follow these guidelines to maintain consistency and avoid conflicts.

## Branching Workflow

```mermaid
%%{init: { 'gitGraph': {'showBranches': true, 'showCommitLabel':true}} }%%
gitGraph
    commit
    branch preprod
    checkout preprod
    commit
    branch staging
    checkout staging
    commit
    branch feature/CNC-690
    checkout feature/CNC-690
    commit id: "Start work"
    commit id: "In progress"
    commit id: "Complete"
    checkout preprod
    merge feature/CNC-690
    checkout staging
    merge feature/CNC-690
    checkout main
    merge preprod tag: "v1.0.0"
    branch hotfix
    checkout hotfix
    commit id: "Fix bug"
    checkout main
    merge hotfix tag: "v1.0.1"
    checkout preprod
    merge hotfix
```

### 1. **Working on a Ticket**
- **Branch Checkout**: When starting work on a ticket, always create a new branch from the `preprod` branch.
- **Branch Naming**:  
  - Use **Linear** to generate branch names:
    - Navigate to the ticket's properties in Linear.
    - Use the **Copy Git Branch Name** feature to ensure consistency.

      <img width="200" alt="Screenshot 2024-11-20 at 15 07 24" src="https://github.com/user-attachments/assets/60542b87-001f-4890-a912-c6f1228a05af">


  - Example branch names:
    - `cnc-690-bug-app-profile-photo-update-action-can-fail`
    - `cnc-281-postpicture-refactor-post-urls-integration`
- **Create a Pull Request (PR)**: After completing your work:
  - Create a PR to merge your branch into `preprod`.
  - The PR title should follow this format: `{ticket_id}: {ticket_title}`.  
    Example: [`CNC-599: App - Post::Picture handle URLs`](https://github.com/techhipvan/androidapp/pull/1134)
  - Provide a detailed description of the changes in the PR.

### 2. **Building the Staging App**
- Before building the staging app:
  1. Merge your working branch into the `staging` branch.
  2. Resolve any conflicts, if necessary.
- The `staging` branch is used to generate the staging build for QA and testing.

### 3. **Releasing the App**
- For a production release:
  1. Ensure all relevant changes are merged into the `preprod` branch.
  2. Create a PR to merge the `preprod` branch into the `master` branch.
  3. For detailed release steps, please refer to the Release documentation: https://github.com/techhipvan/androidapp/wiki/Release.


```mermaid
flowchart TD
    A[Start New Work] --> B{Create Branch}
    B -->|Feature/Bug| C[Branch from preprod]
    B -->|Hotfix| D[Branch from master]
    
    C --> E[Development Work]
    D --> E
    
    E --> F[Create PR]
    F --> G{Review Process}
    G -->|Needs Changes| E
    G -->|Approved| H{Branch Type}
    
    H -->|Feature/Bug| I[Merge to preprod]
    H -->|Hotfix| J[Merge to master]
    
    I --> K[Merge to staging]
    J --> L[Merge to preprod]
    
    K --> M[QA Testing]
    M -->|Pass| N[Ready for Release]
    M -->|Fail| E
    
    N --> O[Merge preprod to master]
    O --> P[Release]

    style A fill:#f9f,stroke:#333,stroke-width:4px
    style P fill:#9f9,stroke:#333,stroke-width:4px
```

## Additional Guidelines

### Code Review
- All PRs must be reviewed by at least one team member before merging.
- Address all feedback and comments before merging your branch.

### Testing
- Before creating a PR, ensure:
  - You’ve tested your changes locally or in a development environment.

### Resolving Conflicts
- Always pull the latest changes from the target branch (`preprod` or `staging`) before merging your branch.
- Resolve conflicts promptly and test thoroughly after resolving them.

### Hotfixes
- For urgent production issues:
  1. Create a branch from `master` with the naming convention: `hotfix/<short-description>` (e.g., `hotfix/fix-critical-bug`).
  2. Resolve the issue, and then merge the hotfix branch into both `master` and `preprod`.

## Summary of Branches

| Branch         | Purpose                                  | Actions                                                                                     |
|----------------|------------------------------------------|---------------------------------------------------------------------------------------------|
| `master`       | Production-ready code                   | Used for releases. Merge from `preprod` and tag versions.                                   |
| `preprod`      | Pre-production environment              | Used for integrating completed features and preparing for release.                         |
| `staging`      | Staging environment for QA and testing  | Used to build the staging app. Merge working branches here for testing.                    |
| Feature/Bugfix | Working branch for individual tickets   | Branch off from `preprod`. Create PRs to merge back into `preprod`.                        |
| Hotfix         | Urgent fixes for production issues      | Branch off from `master`, then merge into `master` and `preprod` after resolution.          |

## Best Practices
- Keep branches small and focused on specific tasks or tickets.
- Regularly update your branch with the latest changes from the target branch to minimize conflicts.
- Write clear, descriptive commit messages that explain the purpose of your changes.
- Use the **Linear Git Branch Name** feature to maintain consistency and descriptive branch names.
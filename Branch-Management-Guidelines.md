# Branch Management Guidelines

This document serves as a guide for contributors on how to use, commit, and merge changes across the `main`, `stable`, and `dev` branches of our GitHub project. Adhering to these guidelines ensures a clean, efficient, and error-free codebase.

## Overview of Branches

- **main**: This branch represents the production-ready state of our project. Only stable, thoroughly tested code is merged here.
- **stable**: This branch serves as a pre-production stage. It holds code that is ready for final testing before being moved to `main`.
- **dev**: The development branch is where all new features, bug fixes, and enhancements are introduced and initially developed.

## Workflow Summary

1. **Development**: Begin work on the `dev` branch.
2. **Testing**: Move changes to the `stable` branch for final testing.
3. **Deployment**: Merge tested changes into the `main` branch for production release.

## Detailed Guidelines

### Setting Up Your Environment

Before you begin contributing, ensure you have the latest version of each branch. Use the following commands to fetch and switch branches:

```bash
git fetch origin
git checkout <branch_name>
git pull origin <branch_name>
```

### Committing Changes

1. **On the `dev` Branch**:
   - Always create a new branch from `dev` for your work: `git checkout -b feature/<your-feature-name> dev`.
   - Make your changes, commit them with a clear message: `git commit -m "Add <feature/fix> to <component>"`.
   - Push your branch to GitHub: `git push origin feature/<your-feature-name>`.

2. **Creating Pull Requests (PRs)**:
   - Once your feature is ready and tested locally, open a PR against `dev`.
   - PRs must be reviewed by at least one other team member.
   - After approval, merge your PR into `dev`. Ensure to keep the commit history clean.

### Testing and Preparing for Release

1. **Moving to `stable`**:
   - Periodically, changes from `dev` are selected for release and merged into `stable`.
   - Use a PR from `dev` to `stable` for this merge.
   - Conduct thorough testing on the `stable` branch. Fix any issues directly on this branch.

2. **Hotfixes on `stable`**:
   - If critical issues are found on `stable`, address them directly on this branch.
   - Hotfixes should be committed with the prefix `hotfix/`, e.g., `hotfix/critical-bug-fix`.
   - Merge hotfixes into both `stable` and `dev` to ensure consistency.

### Deploying to Production

1. **Merging `stable` to `main`**:
   - After confirming that `stable` is fully tested and ready, create a PR to merge `stable` into `main`.
   - This merge signifies a new production release.
   - Tag the merge commit with the release version.

2. **Post-Deployment**:
   - After merging into `main`, also merge `main` back into `dev` to ensure any hotfixes or last-minute changes are not lost.
   - This keeps `dev` up-to-date with production.

### Best Practices

- **Commit Messages**: Write clear, descriptive commit messages. This improves readability and helps in troubleshooting.
- **Review Process**: Participate actively in the review process, both as a submitter and a reviewer.
- **Testing**: Never skip local testing before pushing changes. Ensure your code passes all existing tests and add new ones for your features.

 ### Project Context

This project applies Continuous Integration and Continuous Delivery (CI/CD) practices to the Food Forest Garden (UVC) project.
All implementations were done on an existing team project to demonstrate real-world usage.

## 1 Branching Model & Workflow (LO2)
### Branching Model Used

We use a Git Flow–based branching model:

* main

Contains stable, production-ready code

* develop

Integration branch for completed features

* feature/*

Used for developing new features or improvements

### Workflow

* Developer creates a feature/* branch

* Feature is implemented and committed

* A Pull Request is opened to develop

* Code is reviewed by team members

* CI pipeline runs automatically

* If successful, the PR is merged

### Proof of Usage

Pull Requests show:

* feature branches

* reviews

* merge history

* Issues and commits are linked to branches

### Pros

* Prevents unstable code in main

* Clear ownership of changes

* Supports teamwork and parallel development

### Cons

* Slightly more complex than a single-branch model

* Requires discipline when creating branches

## 2 CI/CD Pipeline (LO3)
### Pipeline Overview

A GitHub Actions pipeline is configured for the project.

The pipeline runs automatically on:

* Pushes

* Pull Requests

### Pipeline Steps

1- Install dependencies

2- Run linter

3- Run automated tests

4- Build the application

### Goal of the Pipeline

* The pipeline must run successfully without errors

* If any step fails, merging is blocked

### Why This Matters

* Ensures consistent builds

* Detects errors early

* Enforces quality before merging

## 3 Software Quality – Linters & Tests (LO5)
### Linter Configuration

* Front-end linter rules were added

* Rules enforced:

* consistent formatting

* no unused variables

* clean and readable code

* A script was added to package.json to run the linter

* Existing code was refactored to comply with rules

### Testing

* Acceptance tests were designed and documented

* Tests verify key user flows

* Tests were executed successfully (9 tests conducted)

### Quality Assurance

* Linter runs in the CI pipeline

* Tests run automatically in the pipeline

* Code that does not meet quality standards cannot be merged

## 4 Release Management (LO4)
### Release Strategy

Releases are created per sprint.

Each release contains:

* Sprint number

* User stories included

* Description of new features and changes

### Release Process

1- Feature completed and merged into develop

2- Release planned and scheduled

3- Issues labeled per release

4- Release created in GitHub with description

### Documentation

* Sprint planning documented

* Release notes written per sprint

* Acceptance tests linked to releases

### Benefits

* Clear overview of delivered functionality

* Controlled quality per release

* Easy traceability from issue to release

## 5 Diagram Explanation (Optional)
### Pipeline Sequence (High Level)

1- Developer pushes code

2- GitHub triggers pipeline

3- Pipeline runs lint, test, and build

4- Result determines merge eligibility

This diagram represents the pipeline stages, not internal code methods.

## 6 Scope Clarification

* CI/CD, linters, and pipelines are demonstrated in one repository

* This is sufficient to prove understanding and correct application

* The focus is on quality and correctness, not repetition

## 7 Conclusion

### This project demonstrates:

* A working CI/CD pipeline

* Enforced software quality

* Structured branching workflow

* Real release management on a live project

All CIN learning objectives (LO2–LO5) are met using industry-standard practices.
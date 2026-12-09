# Phase 00: Development Environment

## Overview

This phase establishes the development environment, tooling,
repository configuration, and professional engineering
practices required for ContractGuard.

## Learning Objectives

By completing this phase, the developer should understand:

- The relationship between C# and .NET.
- The responsibilities of the .NET SDK and runtime.
- How to install and verify .NET on Ubuntu Linux.
- How to configure Visual Studio Code for C# development.
- How to initialize local and remote Git repositories.
- How to use Conventional Commits and feature branches.
- How to configure repository-wide coding conventions.
- How to exclude generated and sensitive files from Git.
- How to control .NET SDK selection using global.json.
- The purpose of software licensing.
- How to maintain version-controlled learning documentation.
- How to organize work using GitHub issues and milestones.

## Verified Development Environment

The following environment was verified on December 9, 2026.

| Component            | Version            |
| -------------------- | ------------------ |
| Operating System     | Ubuntu 26.04.1 LTS |
| Architecture         | x86_64             |
| .NET SDK             | 10.0.115           |
| .NET Runtime         | 10.0.15            |
| ASP.NET Core Runtime | 10.0.15            |
| MSBuild              | 18.0.37            |
| Git                  | 2.53.0             |
| GitHub CLI           | 2.106.1            |
| Visual Studio Code   | 1.149.0            |
| SQLite               | 3.46.1             |
| curl                 | 8.18.0             |
| Shell                | Bash               |

These versions represent the original development environment.
They may change as servicing updates become available.

## Lesson Index

| Lesson | Subject                                 | Status      |
| ------ | --------------------------------------- | ----------- |
| 00.01  | .NET SDK Installation and Verification  | Completed   |
| 00.02  | VS Code Profile and Extensions          | Completed   |
| 00.03  | VS Code User Configuration              | Completed   |
| 00.04  | GitHub Repository Initialization        | Completed   |
| 00.05  | Professional Git Workflow               | Completed   |
| 00.06  | EditorConfig and Repository Conventions | Completed   |
| 00.07  | SDK Version Management                  | Completed   |
| 00.08  | Licensing and Learning Documentation    | In Progress |
| 00.09  | GitHub Project Management               | Planned     |
| 00.10  | Initial Project Release                 | Planned     |

Detailed lesson documents will be linked as they are created.

## Completion Criteria

- [x] Install and verify the .NET SDK.
- [x] Verify supporting development tools.
- [x] Create a dedicated VS Code profile.
- [x] Install development extensions.
- [x] Configure profile-specific user settings.
- [x] Initialize the GitHub repository.
- [x] Establish Git and EditorConfig conventions.
- [x] Configure Git ignore rules.
- [x] Establish the SDK version policy.
- [ ] Complete licensing and documentation.
- [ ] Configure GitHub issues, labels, and milestones.
- [ ] Publish the initial release.

## Expected Deliverable

At the conclusion of Phase 00, ContractGuard will have a
configured development environment, documented engineering
standards, an open-source license, a project roadmap, and
an initialized GitHub repository.

Release milestone: v0.0.1.

## Next Phase

Phase 01 introduces C# programming fundamentals through
the development of ContractGuard's initial console application.

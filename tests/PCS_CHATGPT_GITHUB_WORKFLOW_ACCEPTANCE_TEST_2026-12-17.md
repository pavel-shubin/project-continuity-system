# PCS ChatGPT ↔ GitHub Workflow Acceptance Test

> **TEMPORARY TEST FILE — DO NOT TREAT AS PROJECT DOCUMENTATION**
> Created for the user-approved end-to-end acceptance test on 2026-12-17.
> Remove only after separate explicit user approval.

## Test identity

- Test: PCS-WF-2026-12-17-01
- Repository: `pavel-shubin/project-continuity-system`
- Target branch: `main`
- Purpose: verify ChatGPT GitHub write, commit identification, read-back verification, and local `git pull`.

## Expected verification

1. ChatGPT creates this file through the GitHub integration.
2. The resulting commit SHA is recorded in the test report in chat.
3. ChatGPT fetches this file again and verifies its exact content.
4. The user runs `git pull` in the local PCS clone and confirms that this file appears locally.
5. The user confirms the resulting Git status.

## Safety

This file is isolated from the eight project registers and approved protocol documents. It must not be deleted or modified without the user's explicit approval.

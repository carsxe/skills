---
name: deliver-work
description: Use for any implementation task or deliverable. Clarify the expected outcome before starting, verify it against any supplied ClickUp ticket, attach a video walkthrough, and carry authorized pull requests through review and green CI.
---

# Deliver Work

## Understand the task before implementing

- Read the request, applicable repository instructions, and existing behavior. Identify the intended outcome, scope, deliverables, and how you will verify them.
- When given a ClickUp ticket ID or link, read the task description and any referenced acceptance criteria. Use the ticket alongside the user's instructions. Ask about discrepancies that would change the implementation.
- Resolve questions from the repo and available sources first. Ask the user focused questions about material uncertainties, with a recommended answer when helpful. Follow up until the outcome and acceptance criteria are clear. Use [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) when available and a deeper interview would help.

## Verify and record the result

- Exercise the result through its normal entry point and run the relevant checks. When a ClickUp ticket was supplied, compare each criterion against the implemented behavior and supporting evidence. Fix gaps, or report any criterion you cannot verify and why.
- Record a short video of the actual result and attach it to the final response, including when there is no PR. For UI work, show the user flow. For backend or CLI work, record the request or command and its output. For docs, configuration, or other artifacts, record the changed artifact and its verification.
- Check that the video plays and reviewers can access it. Use a standard video format such as MP4 or WebM. If the current recording or attachment method fails, try another available method. Report any remaining blocker and include the verification evidence you could collect.

## Before sending a pull request

- Run `$pr-review` against the complete intended PR diff, including any uncommitted changes that will ship. If it is unavailable, read and follow the [CarsXE `pr-review` skill](https://github.com/carsxe/skills/tree/main/.agents/skills/pr-review) and its relevant references. When there is a ticket, include `[CU-<id>]` in the proposed PR title so the review also checks ticket correspondence.
- Fix each confirmed review issue, rerun affected checks, and repeat `$pr-review` on the updated diff until it earns an evidence-backed **5/5** with all confirmed issues resolved. If a supplied ticket remains unverified or genuine blockers prevent a 5/5, report what is missing and hold the PR until resolved. Follow any required human review and approval rules.
- Include verification results, the ClickUp ticket and criteria covered when provided, the recorded video, and screenshots of relevant visual states or output in the PR description. Use attachments or links accessible to the PR reviewers. Refresh evidence when a fix changes what it demonstrates. Open or update the PR only within the user's authorization.

## After sending a pull request

- Once the PR is open, post the exact comment `@pr-review` on it when authorized. Check existing comments before retrying a submission to avoid duplicate triggers.
- Monitor review feedback and CI for the latest PR commit. Verify findings against the code, fix confirmed issues, rerun affected checks, and push authorized updates. Refresh the PR evidence when needed. Check that the bot reviewed the updated commit, and request another review if it did not rerun automatically and the workflow allows it.
- Diagnose failed checks from their logs. Fix failures caused by the change and retry confirmed transient failures. Continue until the latest PR commit has completed review, confirmed findings are addressed, and all applicable CI checks are green. If an external dependency, access issue, or missing approval prevents completion, identify the specific blocker and current review and CI status.
- Include the PR link, latest review and CI status, and video in the final response.

# GitHub Copilot

GitHub Copilot is an AI assistant for software development. Depending on the
product, client, plan, and organization policy, it can suggest code, explain a
codebase, help edit or review changes, and work through a task as an agent. It
supports a human-led development workflow; it does not replace engineering
judgment, testing, or code review.

## What Copilot does

- **Assistive workflows:** answer questions, explain code, generate tests, and
  suggest code while you work.
- **Agentic workflows:** take a goal, inspect available context, perform
  multi-step work, and present changes or results for review. The exact tools and
  autonomy depend on the Copilot experience you use.
- **Customization:** repository instructions, reusable prompts, tools, and other
  supported customizations can make responses more relevant to a project.
- **GitHub workflow integration:** depending on access and configuration,
  Copilot can work with repository context and software-development workflows
  such as issues, pull requests, and code review.

Copilot sends an appropriate portion of the available conversation and
development context to an AI model to generate a response. The precise context,
model choices, safeguards, and features vary by client and change over time.
Do not assume the model has seen every file or understands the full application.

## A reliable way to use Copilot

1. **Start with a bounded task.** State the outcome, relevant files or behavior,
   constraints, and what must not change.
2. **Ask for inspection before broad changes.** Have Copilot summarize the
   relevant behavior and identify assumptions when the task is unfamiliar.
3. **Provide a testable definition of done.** Name expected behavior, edge cases,
   project conventions, and the tests or checks that should pass.
4. **Review the result.** Read every changed line, verify dependencies and
   security-sensitive logic, and run the relevant tests and linters.
5. **Iterate with evidence.** Share the failing test or exact observed mismatch
   and ask for a focused correction. Do not accept a plausible explanation in
   place of a passing check.

### Prompt template

```text
Goal: [specific user-visible outcome]
Context: [relevant files, behavior, or existing design]
Constraints: [compatibility, scope, style, and security requirements]
Acceptance criteria: [observable behavior and edge cases]
Validation: [specific tests or commands]
```

For example: “In the existing settings flow, add validation for an empty
notification email. Preserve the current API shape, show the project-standard
error message, and add focused tests for empty and valid input. Run the relevant
tests and report any failures.”

## Improve answers with project context

Keep repository instructions concise and durable: architecture boundaries,
formatting rules, test commands, security requirements, and important design
constraints. Keep task-specific details in the prompt. Point to authoritative
files instead of copying large amounts of source into instructions.

Before using a model-specific capability, tool, or customization, check the
official docs. Supported models and features depend on the plan and client:

- [About GitHub Copilot](https://docs.github.com/en/copilot/get-started/about-github-copilot)
- [Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [AI model comparison](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [GitHub Copilot documentation](https://docs.github.com/en/copilot)

## Review, security, and privacy

Copilot output can be incorrect, incomplete, insecure, out of date, or
incompatible with local conventions. Verify behavior using tests and source
documentation. Inspect generated code for unsafe input handling, authorization
gaps, secret exposure, risky dependencies, license concerns, and unintended
side effects. Treat code from an agent or an external tool as an untrusted
contribution until it passes the same review as code from any other source.

Do not paste secrets, private data, or sensitive code unless your plan and
organization's approved policy allow it. Review organization settings,
retention, and data-use terms; product controls and policies can change. Keep
human approval for high-impact actions and inspect the proposed diff before
merging or deploying.

## Practice projects

1. Ask Copilot to explain a small unfamiliar module, then verify its explanation
   against the code.
2. Ask it to generate tests for an existing function; review coverage and add
   missing boundary cases.
3. Request a small refactor with explicit behavior-preservation criteria, then
   compare test results before and after.
4. Try an agent task in a disposable branch and practice reviewing its plan,
   file changes, and validation report.

The goal is not to maximize generated code. Use Copilot to shorten feedback
loops while keeping requirements, decisions, and accountability with the
developer.

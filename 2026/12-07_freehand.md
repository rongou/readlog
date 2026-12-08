# Freehand: The Bitter Lesson Comes to Agent Harnesses

* Authors: Microsoft
* Link: https://arxiv.org/abs/2612.02442
* Date: 2026-12-01

## Notes

* general-purpose harness built on one rule: give the model a shell, its own memory, and a meter, and let it decide
  everything else
* what served weaker models as a crutch becomes, for frontier models, a cage
* 3 levers:
    * a shell, with time under the model’s control
    * memory as a file
    * a meter instead of rules: after every turn the harness reports context size, tokens, cost, and elapsed time,
      telling the model where it stands but never what to do about it
* inspected Codex, Gemini CLI, Claude Code, DeepSeek Harness, OpenCode, Pi, GitHub Copilot CLI, and Aider:
    * A1: Task-solving behavioral guidance
    * A2: Specialized action and observation interfaces
    * A3: Threshold-driven context management
* freehand: retains only the core observe–reason–act loop while returning strategy (A1), execution (A2), and working
  memory (A3) entirely to the model
* model-facing surface consists of a ∼200-word prompt, a single bash interface, and a one-line per-turn status footer
* behavioral shifts:
  * task-adapted programmatic execution
  * elimination of polling and reminder loops
  * horizon-adaptive memory curation

## Ideas

* how to handle auth?


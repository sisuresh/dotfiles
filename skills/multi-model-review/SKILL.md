---
name: multi-model-review
description: Review a change with other models (GPT, Gemini, etc. via opencode's GitHub Copilot provider) alongside Claude, then cross-check their findings. Use when the user asks for a review "with" or "alongside" named non-Claude models, a GPT/Gemini second opinion, or a multi-model review.
---

# Multi-model review

1. **Models.** Use the ones the user named, resolved against `opencode models | grep github-copilot`;
   otherwise default to the latest frontier models from OpenAI and Google. Check each with
   `opencode run -m github-copilot/<name> "Reply with just: ok"`. Run all `opencode` commands
   outside the Bash sandbox.
2. **Target.** Reviewers see only HEAD, so for uncommitted changes write the diff to a patch file in
   the scratchpad and give its path; otherwise give the commit range.
3. **Independent pass.** In parallel, in the background, run each model with
   `opencode run -m github-copilot/<name> --worktree --archived --auto "<prompt>"`, asking for
   correctness bugs with file:line and a triggering scenario, no style nits, no file edits. Review
   the change yourself meanwhile. Don't share findings between models in this pass.
4. **Cross-check** (if asked or high-stakes). Send each model the merged, unattributed findings and
   ask for CONFIRMED/REFUTED with evidence, plus anything new.
5. **Report.** Verify every finding in the code yourself. Agreement between models is not proof.
   Report the real ones most severe first, with which reviewers raised each, and note what you
   dropped.

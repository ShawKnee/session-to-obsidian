# Session to Obsidian

Turn a work-session handoff into an Obsidian note that records what changed, where the evidence lives, and what still needs checking. Use it when you finish a work session and want enough context to pick the project up again.

## Use in Codex

Copy this repository's `SKILL.md` into a folder named `session-to-obsidian` under your [user skills directory](https://developers.openai.com/api/reference/cli). In Codex, type `$session-to-obsidian` and paste your handoff. You can also provide the existing note or name the vault to check. The skill returns a draft unless you ask it to file the change.

## Example

The fictional Label Printer Cart handoff includes an earlier release claim and a correction from the project owner. The resulting note preserves the approved shelf layout and parts reference, records the 12 mm CAD result, and leaves release pending a physical check.

[Example handoff](examples/label-printer-cart-input.md) · [Generated Obsidian note](examples/label-printer-cart-output.md)

## Testing

The final skill was tested in five fresh Codex CLI runs with the installed instructions supplied to each run. Codex discovery was checked separately.

| Scenario | Result checked |
| --- | --- |
| Corrected project status, run twice | Both drafts retained the CAD result, existing parts reference, and physical release gate. |
| Reusable lesson | The draft kept the damp-wipe trial conditions and the limit on solvent resistance. |
| No new durable information | Codex returned a brief explanation and skipped the note. |
| Conflicting accounts | The draft attributed both reports and kept the test result open pending the video. |

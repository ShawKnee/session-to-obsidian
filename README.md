# Session to Obsidian

Turn a work-session handoff into an Obsidian note that records what changed, where the evidence lives, and what still needs checking. Use it when you finish a work session and want enough context to pick the project up again.

## Use in Codex

1. Download [SKILL.md](SKILL.md) from this repository using GitHub's **Raw** view. Save it as `SKILL.md`.
2. Put it at `~/.agents/skills/session-to-obsidian/SKILL.md` for use across projects. On Windows, `~` is your user folder, such as `C:\Users\YourName`. For one project, use `.agents/skills/session-to-obsidian/SKILL.md` inside that project's folder. [Codex skill locations](https://developers.openai.com/api/reference/cli#use-the-cli-from-a-coding-agent)
3. Start a new Codex chat, enter the prompt below, and paste your handoff. For an update, include the existing note or tell Codex where to find it. The skill returns a draft unless you ask it to file the change.

```text
$session-to-obsidian Turn the handoff below into an Obsidian draft.
```

You can try the linked example without an Obsidian vault. The skill uses Markdown and requires no scripts or extra packages.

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

Two additional handoffs were written after the skill was finalized and run in fresh Codex sessions with the installed skill explicitly selected. Both passed the checks below.

| New handoff | Result checked |
| --- | --- |
| Library return kiosk pilot | Kept the service contact, attributed the reported pilot results, and left the unattended trial pending. |
| Dust hood assembly | Extracted the installation order, linked the confirmed equipment note, and kept airflow unverified. |

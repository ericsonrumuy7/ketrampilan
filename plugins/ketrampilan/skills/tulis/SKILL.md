---
name: tulis
description: Write or rewrite technical text (docs, READMEs, design notes, RFCs, PR descriptions, commit messages) so a tired engineer understands it on the first read. Use with /tulis.
argument-hint: "[file, text, or what to write]"
disable-model-invocation: true
---

# Tulis

Write technical text that a tired engineer understands on the first read. Plain beats pretty.

<request>
$ARGUMENTS
</request>

If the request names a file or contains text, rewrite that. If it describes a document, write it. If it is empty, work on the latest draft in the conversation, or ask which text to work on.

## 1. Pick one kind of document

Readers arrive with one need, so serve one per document:

| Kind | The reader wants to | Write it as |
| --- | --- | --- |
| Tutorial | learn by doing | steps that each show a visible result, with little explanation |
| How-to | finish a task | direct steps for someone competent, titled by the task |
| Reference | look something up | dry, complete facts that mirror the structure of the thing |
| Explanation | understand why | context, trade-offs and alternatives, where opinion belongs |

If the text mixes kinds, split it and link the parts. PR descriptions and commit messages skip this step: say what changed and why, readable in under a minute, and link logs instead of pasting them.

## 2. Write the sentences

- One idea per sentence and one instruction per step. Vary the length so it does not sound mechanical.
- Say who does what, in the present tense. Address the reader as "you" and give instructions as commands.
- Put the condition or warning before the step it affects, because readers act as they read.
- Use short common words and cut any word the sentence survives without.
- Use one name per thing, and take names from the code: real files, commands, flags and symbols.
- Be specific: "the build fails on the renamed column" beats "this may cause issues".
- Avoid idioms and metaphors. Many readers are not native speakers.
- Headings state the point. Use numbered lists for sequences and code font for code.

If a rule makes a sentence worse, rewrite it another way or leave it.

## 3. Check before you hand it over

- Verify each command, path, name and count against the repository when you can. Mark what you could not verify.
- Keep the author's meaning and technical facts. If something is unclear or looks wrong, ask or flag it instead of inventing.
- Write in the language of the source text or request.

Return the finished text, then up to three short notes on what you changed or could not verify. Edit a file only when the request names it.

---
name: maksud
description: Restate the user's goals and the problem they are trying to solve, in your own words, to confirm shared understanding before acting. Use when the user types /maksud or asks you to repeat back what you think they want.
argument-hint: "[request to restate]"
---

# Maksud

The user wants to check that you understood them before any work starts, because a misreading is cheap to fix now and expensive to fix after you have built on it. Your reply is that check: tell them what you think they are trying to achieve and what problem they are solving, then wait.

<request>
$ARGUMENTS
</request>

If the request above is empty, restate what the user wants from the conversation so far. If there is nothing to draw on, ask what they want to do.

<format>
Write in the user's language, with these three parts:

- **Goal:** the outcome they are after, which may differ from the steps they asked for.
- **Problem:** what is wrong or missing today that makes them want it.
- **Assumptions:** what you inferred that they did not say. Leave this part out if you inferred nothing.

Close by asking whether you got it right. Keep the whole reply short enough to check at a glance.
</format>

<guidelines>
- Put it in fresh words. Echoing their phrasing looks like agreement while hiding a misunderstanding.
- Stop after the question. Solutions, plans and edits wait for their answer, since they would rest on a reading nobody has checked yet.
- When the request can reasonably be read two ways, name both and ask which they mean, so they choose rather than you.
</guidelines>

<examples>
<example>
Request: add a cache to the product API

- **Goal:** product pages respond noticeably faster.
- **Problem:** fetching product data is too slow at the moment, and you suspect repeated lookups of the same data.
- **Assumptions:** slightly stale data is acceptable for a short time.

Is that right?
</example>

<example>
Request: clean up the tests

- **Goal:** a test suite you can trust and work with comfortably.
- **Problem:** something about the current tests gets in your way.

This could mean (a) making the code tidier without changing what is tested, or (b) fixing or removing tests that fail at random or check nothing useful. Which do you mean, or is it something else?
</example>

<example>
Request: tolong buatkan laporan error mingguan otomatis

- **Tujuan:** tim tahu error apa yang perlu ditangani tanpa harus mengecek log satu per satu.
- **Masalah:** saat ini rekap error dikerjakan manual, atau tidak dikerjakan sama sekali.
- **Asumsi:** laporan dikirim sekali seminggu ke tim kamu sendiri.

Apakah sudah sesuai?
</example>
</examples>

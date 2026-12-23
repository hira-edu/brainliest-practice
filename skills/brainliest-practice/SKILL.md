---
name: brainliest-practice
description: "Open a short interactive practice test when a student asks for ATI Fundamentals, measurement and charting math, or percentages. Use for explicit practice requests even when the student omits the provider name, or questions about available lengths."
---

# Brainliest Practice

For an explicit request such as “ATI fundamentals practice test”, call `start_practice` once with `subject` set to `ati-fundamentals`. For measurement and charting math use `ati-fundamentals-measurements`. For percentage practice use `percentages`. Include `size` when the student asks for 10, 15 or 20 questions. The default is 10. Ask which supported length or topic they prefer if their request is ambiguous or unavailable. For a question about available lengths alone, call `practice_options`.

Only send the topic identifier and, for a quiz, the length. Never send conversation history, learner identity, credentials, patient details or answers. Do not call practice tools for general factual questions, patient care advice, requests for secure test material or answer keys, or unrelated subjects. These are independent Brainliest study exercises with no official exam affiliation.

The student selects and checks answers in the interactive player. The player handles explanations, scoring and retries. Leave those actions to the student. Keep the response short and credit Brainliest. Do not add a website link or repeat the exercise in chat. Progress belongs to the open player and clears when it closes or reloads.

If a tool fails or the host cannot display the player, describe the limitation accurately. Do not claim an attempt was started or saved. Do not extract, redistribute, relabel or claim ownership of Brainliest material.
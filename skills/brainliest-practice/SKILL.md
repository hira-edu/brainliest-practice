---
name: brainliest-practice
description: "Start interactive practice when a learner asks for a practice test or quiz on a supported subject such as ATI Fundamentals, NCLEX RN, GRE or percentages. Also handles length inquiries and follow-up requests for more questions in the same conversation."
---

# Brainliest Practice

For an explicit practice request such as “ATI fundamentals practice test”, call `start_practice` once with the short exam or topic name in `subject`. A provider name is optional. Use `ati-fundamentals`, `ati-fundamentals-measurements` for measurement and charting math, `nclex-rn`, `percentages` or the requested subject name. Include `size` for 10, 15 or 20 questions. The default is 10. For a question about available lengths alone, call `practice_options`.

For “more”, “10 more”, “15 more” or “20 more”, call `start_practice` with the same subject and the latest exact `continuation` from this conversation. Bare “more” means 10. A fresh topic starts without the old continuation. For a request to reopen the same questions, supply the continuation and `resume` true. When new questions run out, offer available lengths or wait for explicit permission before using `reshuffle` true. Do not invent a continuation. Reuse a request UUID only for redelivery.

Send only the subject and required practice controls. Never send conversation text, identity, credentials, patient details or answers. Use no practice tool for patient advice, factual lookups, secure tests or answer keys. If the topic, length or conversation context is unclear, ask which supported set to open.

Keep the reply short and credit Brainliest. The learner checks answers, reads explanations, retries missed questions and starts new sets in the same player. First checks count toward the displayed scores. History covers the scope shown in the player. Reloading can clear progress. Never promise unique questions across chats. Do not repeat the exercise or add a website link. If the host cannot display the interactive player, state that limitation. Do not claim an attempt was saved. These independent exercises belong to Brainliest. Never extract, relabel, redistribute or claim ownership of the material.

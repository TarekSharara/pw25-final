# 25PW Final – v24.4 "Credits removed" (5 Dec 2026)

Built on v24.3.

1. Removed the lines "First design by: Ahmed MURAD" and "Finalized by: Tarek SHARARA" (Arabic: التصميم الأولي: أحمد مراد / الصيغة النهائية: طارق شرارة) from the top of the page and from the footer. The byline "Prepared by: International Judge Tarek Sharara" / "إعداد: الحكم الدولي طارق شرارة" and "© T.SHARARA" stay.
2. Offline cache version raised to pw25-final-v24.4.

Tested in Chrome at 1280 px and 390 px, in Arabic and English, through all 17 scenarios: no errors and no sideways scrolling.

# 25PW Final – v24.3 "Malfunctions on the results" (2 Dec 2026)

Built on v24.2.

1. Full results card: a series with a malfunction or a completion now shows a code under the score, in amber. The codes are AM (ALLOWABLE malfunction, series completed), AM-NC (further malfunction, no completion, displayed hits count), NAM (NON-ALLOWABLE malfunction, no completion), UZ (unexpected zero, one-shot completion) and LS (late shot, miss). The score shown is the series score after the completion. Penalties stay in red with their deduction.
2. The list under the card is now called "Penalties and malfunctions". It lists each malfunction and completion with the athlete, the series, the code, what happened (for example "ALLOWABLE malfunction: series completed (3 shots)") and the rule.
3. Scoreboard: the athlete gets an amber code for that series (AM, NAM, UZ …), or a red one for a penalty. In the "Last series" dots, the shots fired in the completion have an amber ring. On phones the codes wrap under the athlete, so there is no sideways scrolling.
4. The marks show from the moment the malfunction is decided, are updated with each completion shot, and stay on the results card for the rest of the Final.
5. Offline cache version raised to pw25-final-v24.3.

Tested in Chrome at 1280 px and 390 px, in Arabic and English, through all 17 scenarios and every irregularity added through the panel: no errors and no sideways scrolling. The app reloads offline.

# 25PW Final – v24.2 "Series completion commands" (2 Dec 2026)

Built on v24.1.

1. ALLOWABLE malfunction: the series completion now has its own CRO commands, in the steps, the narration (man's voice) and the real-time CRO trainer:
   "The next Command is for Ms. (Family Name) on (FP) ONLY: FOR THE SERIES COMPLETION … READY" → 15 seconds to be ready → "ATTENTION" (red lights) → 7 s red + 3 s green for each remaining shot → "STOP" right after the last shot. The other finalists stand by. The real family name is used when names are entered (6.17.5 k, 8.9.4.6).
2. The same commands are used for the one-shot series completion after an unexpected zero, on the same target or on a reserve target, after the Jury check (6.17.1.8 b, c).
3. The completion step text explains the commands in English and Arabic.
4. Offline cache version raised to pw25-final-v24.2.

Note: the 2026 sheet gives no wording for a series completion, so the command follows the sheet's tie-break pattern ("The next Command is for Ms. … ONLY: …"), and the 15 seconds come from 6.17.5 k.

Tested in Chrome at 1280 px and 390 px, in Arabic and English, through all 17 scenarios: no errors and no sideways scrolling.

# 25PW Final – v24.1 "Pick the irregularity" (2 Dec 2026)

Built on v24.

1. The "⚠ Add an irregularity or penalty" panel is now open from the start, in its own box, so you see it without clicking.
2. New order: first choose the **Irregularity** (all of them in one list, grouped as Series 1–10, Before the Final and Sighting series), then the **Athlete** who commits it, then **When** (series 1–10), and press **Add**. For irregularities that can only happen before the Final or in the sighting series, the time is filled in for you.
3. Each list has a label (Irregularity / Athlete / When, in Arabic المخالفة / اللاعبة / متى).
4. Offline cache version raised to pw25-final-v24.1.

Tested in Chrome at 1280 px and 390 px, in Arabic and English: all 17 scenarios and every irregularity added through the panel, with no errors and no sideways scrolling. The app reloads offline.

# 25PW Final – v24 "Penalties in the Final" (2 Dec 2026)

Built on v23. Every irregularity in the 25m Pistol Women rules that changes the score can now happen during the simulated Final. The penalty is applied to the score, the CRO announces it, and it appears on the results card. All rules are the ones for this event (6.17.5, the general Finals rules 6.17.1, and 6.12, 8.7, 8.8, 8.9 of A-678 V3). The RFPM rules are not used.

1. New scenario "Irregularities and penalties during the Final": late reporting, an extra shot, a late shot, verbal coaching after a warning, a NON-ALLOWABLE malfunction, a protest not upheld, false information to the Jury and a serious safety violation (DSQ). The 16 v23 scenarios are unchanged.
2. New panel "⚠ Add an irregularity or penalty" (under the scenario list). Choose the athlete, the time (before the Final, the sighting series or series 1–10) and the irregularity, then add as many as you want to any scenario. You can remove each one with ✕. An irregularity is crossed out and not applied if the athlete was already out before that time.
3. Irregularities and penalties, with rule numbers:
   - Late reporting (within 10 minutes): −2 from the first hits, in series 1 (6.17.1.3, 6.17.1.4). Code LR.
   - Dry firing outside the preparation period: −1 (6.17.1.14 e). Code DF.
   - Shot before ATTENTION: the shot is not counted, and −1 from the repeated or completed series (6.17.1.14 j, 8.8.2.3). Code PRE.
   - Shot after ATTENTION but before the green light: the shot is a miss, and −1 (6.17.1.14 j). Code EF.
   - Late shot after the green light goes off: a miss. The rules for this Final give no extra deduction (8.7.6.4).
   - Extra shot: the shot is nullified, and −2 (6.17.1.14 l, 8.8.2.1). Code XS.
   - READY position: −2 with a Green Card and no warning; a second violation is a Red Card (DSQ) (6.17.5 j). Code RP.
   - ALLOWABLE malfunction: the series is completed at once, with 15 seconds to be ready. Any further malfunction: no completion, and the displayed hits count (6.17.5 k, 8.9.4.6).
   - NON-ALLOWABLE malfunction: unfired shots are misses, with no completion. It counts as her one claim, and there is no extra deduction in this Final (6.17.5 k, 8.9.4.4).
   - Unexpected zero: a one-shot series completion, or a reserve target (6.17.1.8 b, c). Claim of shot value: not permitted, and the result stands (6.17.1.7). Both were already in v23.
   - Verbal coaching after a warning (Yellow Card): −2, and the team official leaves the firing line (6.17.1.14 o, 6.12.5.5). Code CO.
   - Protest not upheld: −2 from the series it relates to (6.17.1.13 d). Code PR.
   - False information to the Jury: −2 from the last series fired before she was questioned (6.12.6.1 c). Code FI.
   - Loading and firing before LOAD (6.17.1.14 h), a second READY violation, or a serious safety violation (6.12.6.3): DSQ. She is listed last, and the others move up.
4. CRO commands: after STOP the CRO announces the penalty for that athlete only, without any score, for example "Firing point C – READY POSITION VIOLATION. TWO HITS PENALTY.", or "Ms. (Family Name) on C – …" when names are used. A disqualified athlete is announced as "DISQUALIFIED". After a malfunction or a complaint the CRO makes no announcement until it is resolved. Nothing is ever said between READY and STOP. The CRO trainer uses the same commands.
5. Scores: a penalised series is shown in red on the Full results card with the deduction and its code under it. A "Penalties applied" list (athlete, series, deduction, reason, rule) is shown under the card. Scoreboard totals already include the deductions, and DSQ is shown as the rank. No series score goes below zero (6.17.1.5).
6. Every new irregularity has its own step text in English and Arabic, with the rule numbers on the rule line. The Irregularities & penalties tab has 8 new decide-then-reveal rows that link to the new scenario. The "Deductions" card lists the new penalties.
7. Offline cache version raised to pw25-final-v24, so installed copies update automatically.

Notes:
- The 2026 sheet for this event gives no CRO wording for penalties, and individual scores are not announced in this Final. The penalty announcement therefore names the athlete and the penalty only, with no running total (the RFPM v12 "TOTAL … HITS" part is left out).
- Items in the RFPM v12 list that do not exist in this event: overtime/unfired shots within 4 seconds and two shots on the same target (RFPM has five targets per athlete), the coach in the Ammunition Area (6.17.4 p), the 20-second repeat and the −2 for a NON-ALLOWABLE malfunction (6.17.4 o), and the "net hits under the targets" (this field shows hit dots and no hit count).

Tested in Chrome at 1280 px and 390 px, in Arabic and English, through all 17 scenarios from start to end, and with every irregularity type added through the new panel: no errors, no "undefined" or "NaN", and no sideways scrolling. The app reloads from the pw25-final-v24 cache with the network off.

# 25PW Final – v23 changes (29 Nov 2026)

1. "max. 10 s" is now written and spoken as "maximum 10 seconds" (Arabic: 10 ثوانٍ كحد أقصى). The voice also never says "max" or "10 s" anywhere.
2. The explanation after a tie no longer repeats the CRO's tie command. It now says only: "Tie between … for 8th place: after the Announcer's comments (maximum 10 seconds) the CRO gives the shoot-off command to the tied athletes only." The command itself is spoken by the CRO, in one piece.
3. Offline cache version raised to pw25-final-v23.

# 25PW Final – v22 changes (29 Nov 2026)

1. Tie: the CRO command is now given in one piece, exactly as in the 2026 sheet, with no explanation inside it: "There is a tie for the lowest ranking Finalist to be eliminated. The next Command is for Ms. (Family Name) on (FP) and Ms. (…) … ONLY: FOR THE SHOOT-OFF SERIES … READY", then 20 seconds, then ATTENTION … STOP. The Announcer's max. 10 seconds on the tie stays right after STOP; the explanation of the shoot-off is given before the CRO command starts.
2. From the first CRO command of a series (READY, or the tie command) until STOP, nothing is spoken except the CRO's commands.
3. ATTENTION comes 20 seconds after READY has been spoken (the clock waits for the voice to finish the command).
4. The voice no longer pauses after "Ms.".
5. The field banner shows only "FOR THE SHOOT-OFF SERIES … READY" so it fits; the full command is in the CRO commands list.

# 25PW Final – v21 changes (29 Nov 2026)

1. During each series the Full results card and the Scoreboard update with every shot (hit or miss dots, series value, total and rank), in normal steps, Play and the CRO trainer. Subtitle now reads "updated with every shot".
2. Phone and tablet: a compact live scoreboard (rank, athlete, the 5 shots, total) now appears right under the field while a series or shoot-off is fired, so the shots can be followed without scrolling down. Laptops already show both tables beside the field.

# 25PW Final – v20 changes (29 Nov 2026)

1. STOP comes right after the 5th shot (the extra 10-second wait after the last shot is removed). FIRST SERIES … READY still comes 30 seconds after the sighting STOP (6.17.5 f).
2. READY is now given inside the firing step, after the explanation. The order is: explanation → READY → 20 seconds → ATTENTION, with nothing in between READY and ATTENTION. This applies to the sighting series, every match series and the shoot-off. For a shoot-off, the CRO's "The next Command is for Ms. … ONLY: FOR THE SHOOT-OFF SERIES … READY" is one continuous command right before the 20 seconds.
3. CRO trainer: ATTENTION follows READY after exactly 20 seconds.
4. Series text no longer lists the firing points A–H; it says "Athletes fire at the same time …".
5. The firing explanation (same commands, READY/ATTENTION, lights, 10.2 = hit, no elimination before series 4) is given once, in series 1. Later series show only what happens after that series (elimination or medals).

# 25PW Final – v19 changes (29 Nov 2026)

1. The CRO no longer interrupts the explanation. In firing steps (sighting, match series, shoot-offs, completions) the step clock waits while the explanation voice (woman) is talking. The CRO's commands (man) start only after she finishes, with the normal timing after that (e.g. ATTENTION 20 seconds later).
2. Play (auto) waits for the voice to finish before moving to the next step, so no explanation is cut off.
3. Ranges are read in full: "A–H" is spoken "from A to H" (Arabic: "من A إلى H"), and "15–20", "1–4" or "5–10" are spoken "from 15 to 20" and so on. Target labels such as A-B-R1-C-D-E-F-R2-G-H are read as before.

# 25PW Final – v18 changes (29 Nov 2026)

Built from 25PW-v17, checked again against the ISSF 2026 "Commands and Announcements" sheet (25m Pistol Women) and the Arabic wording of A-678 V3 (rule 6.17.5). The timing in v17 already matched the sheet, so no timings changed.

1. Elimination text no longer names the eliminated athlete or firing point and gives no score, for example "The lowest-ranking athlete is eliminated (8th place)" / "تُقصى اللاعبة الأقل ترتيباً (المركز الثامن)". After series 9: "… and the bronze medal is decided". After series 10: "The silver and gold medals are decided". Tie steps still name the tied athletes, because the CRO must call them, but no longer show the tied score. The tie-break result step says only that the tie is broken and which place is decided. The scoreboard and the results card still show everything.
2. Arabic wording follows A-678 V3 (6.17.5 j): Green Card = كارت أخضر and Red Card = كارت أحمر (was بطاقة).
3. Arabic wording follows A-678 V3 (6.17.5 b): "أهداف تقدير الكتروني 25م" (was أهداف إلكترونية).
4. Arabic wording follows A-678 V3 (6.17.5 e, f): الضوء الأحمر / الضوء الأخضر (was الأضواء الحمراء / الخضراء).
5. "اتخاذ المواقع" replaced by the command itself, TAKE YOUR POSITIONS (A-678 keeps the command in English).
6. New note in the Arabic view under the voice settings: the Arabic voice is translated by AI, so some Arabic words may be mispronounced.
7. Two voices unchanged: a man's voice for CRO commands and a woman's voice for the explanation, both selectable.

Tested in Chrome at desktop (1280 px) and phone (390 px) widths, in Arabic and English, across all 16 scenarios: no errors, no sideways scrolling, and the app reloads with the network off.

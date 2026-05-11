# CLAUDE.md — Lesson 1.1 Review Documentation
**Reading & Building Numbers from Place Value**
CueMath · Math Kangaroo Test Prep · Full Session Review

---

## GLOBAL RULES (apply to every slide)

### Word Limits
| Element | Max words |
|---|---|
| Question text | 10 |
| Hint / explanation | 15 |
| Discovery / tip text | 12 |
| Instruction text | 8 |
| Body / paragraph text | 15 |

### Terminology Standards
- Always use **"hundreds place"**, **"tens place"**, **"ones place"** — never "hundreds", "tens", "ones" alone
- Never use **"U"** for ones — not a standard US curriculum term
- Never use **"H, T, U"** abbreviations — use full place names or "H, T, O" only after full terms have been established
- Curly brace notation **{2, 9, 5}** → replace with plain **2, 9, 5** (set notation is middle-school level)
- Never use **"candidates"** → replace with "numbers left" or "numbers still in the game"
- Never use **"adjacent columns"**, **"factor"**, **"leverage"**, **"leading-zero trap"** — adult/academic vocabulary
- Never use **"decompose"** without prior introduction

### Interaction Standards
- **Replace all dropdowns with large tappable cards** — dropdowns are desktop UI, this is a touch-first product
- Maximum **3–4 answer options** per question
- All answer options must be **valid** — never include invalid numbers (e.g. 047, 074) as selectable choices
- Answer cards should have **large centred numbers**, colour flash on hover, green on correct, red shake on wrong
- **Auto-submit** when all slots are filled (with 0.5s preview pause)

### Recurring Bug — Fix Globally
- **Markdown not rendering** — raw asterisks (`*bold*`, `***text***`) are showing as literal characters across multiple slides. Needs a global fix in the rich text renderer.

### Tip / Hint Box Icon
- The amber **"!"** icon reads as a warning — replace with **💡 lightbulb** on all insight/tip boxes
- Label as "Did you notice?", "Good to know!", or "Remember!" — not an unlabelled warning

---

## SECTION-BY-SECTION FIXES

---

### CHALLENGE FIRST (Lesson 1.1 Opening)

**Question text**
- Current: "Mia has three digit cards: 8, 3, and 5. She uses each card exactly once to make a 3-digit number. What is the LARGEST number she can make?"
- Suggested: "Mia has 3 digit cards: 8, 3, and 5. Use each card once. What's the BIGGEST number?"

**Digit cards**
- Move digit cards (8, 3, 5) to large draggable/tappable tiles above the question
- Add H / T / O drop slots below — let the kid physically place cards before choosing answer
- Cards should grey out / cross off when used

**Answer options (A–E)**
- Replace plain text list with large tappable cards
- Yellow glow on hover, green flash on correct, red shake on wrong

**Wrong answer message — "Not quite — one more chance (1/2)"**
- This message is mechanical and countdowny — replace with attempt-aware messages:
  - 1st wrong: warm nudge + concept-specific hint
  - 2nd wrong: stronger hint + direct clue
- Recommended tone: "Hmm, not quite! Think — which digit goes in hundreds place? One more try!"
- Make dynamic: rotating pool of 4–6 variants, concept-specific hint pulled from question tag
- If 3 wrong answers in a row: soften message and add "Want a hint?" button

**After correct answer**
- Show 1-line explanation in speech-bubble style: "Biggest digit in hundreds place = biggest number!"
- Animate XP counter with star burst on correct answer

---

### TYPE IT IN (Question 2 — Make SMALLEST number)

**Input design**
- Replace single "?" box with **3 labelled slots: hundreds place · tens place · ones place**
- Slots fill left to right; active slot highlighted

**Keypad**
- **Dim or remove irrelevant keys** — only show the 3 valid digit keys active
- Remove **"."** and **"+/−"** keys entirely — irrelevant for whole-number place value
- Keep backspace — rename to "Undo last"
- Make keys larger with bounce animation on tap

**Hint texts — end of Q1 and Q2**

| | Current | Suggested |
|---|---|---|
| Q1 hint | "Put the largest digit (8) in hundreds, next (5) in tens, smallest (3) in ones → 853." | "Biggest digit in hundreds place = biggest number!" |
| Q2 hint | "Put the smallest digit (3) in hundreds, next (5) in tens, largest (8) in ones → 358." | "Smallest digit in hundreds place = smallest number!" |

**Post-Q2 aha moment**
- After both questions, show side-by-side: **853 ⇄ 358** — "Same cards, opposite order!"

---

### INTERACTIVE LESSON — "Place Value in Action"

**Content accuracy fix**
- Current: "Most folks try 048 — but '048' is just 48, a 2-digit number. We'll fix this in five minutes."
- Problems: mathematically imprecise + time promise the app can't keep
- Fix: "Tricky! 0 can't lead — 408 is the smallest, not 048."

**Place value cards (4, 0, 8)**
- Add value below each card: 4 → = 400, 0 → = 0, 8 → = 8
- Add addition breakdown: **400 + 0 + 8 = 408**
- Hint text colour: change red hint to amber/teal info-bubble — red reads as error, not insight

---

### SAME DIGIT. THREE PLACES. THREE VALUES. (The 777 slide)

**Heading & subtitle**
- Remove subtitle — it repeats heading word for word
- Suggested heading: "Same digit… three totally different values? 🤔"

**Body text**
- Current: "The same 7 sits in three columns — and means three completely different things." (wraps mid-sentence)
- Suggested: "See the three 7s? Same digit. Each one worth something different!"

**The ×10 / ÷10 tip box**
- **Move to Challenge Extension** — ÷10 introduces division before it's been taught
- If kept: replace with "Notice how 700 is 10 times bigger than 70, and 70 is 10 times bigger than 7!"

**"Your turn" interaction**
- Highlight hundreds card + ones card while kid fills in the blank
- Add second fill-in: "The tens 7 is worth [10] times the ones 7."

---

### TAP EACH COLUMN (The 777 tap-to-reveal)

**Pre-tap state (State 1)**
- **Bug: digit "7" already visible before tapping** — cards must show "?" before tap to make the mechanic meaningful
- Remove duplicate HUNDREDS/TENS/ONES labels from cards pre-tap (top row already shows them)
- Instruction text: "What is each 7 worth? Tap to find out!" → "Tap each card to see its value."

**Revealed state (State 2)**
- "700 + 70 + 7 = 777" row is excellent — animate each term appearing in sequence
- "Adjacent columns always differ by a factor of [?]" → replace with "700 is [?] times bigger than 70."
- "!" icon on "What did you notice?" box → replace with 🔍 or 💡

**Discovery box (State 3)**
- Current: "700 ÷ 70 = 10. 70 ÷ 7 = 10. Every step left is exactly 10× more valuable."
- Problem: uses division (÷) — too advanced for this level
- Suggested: "7 × 10 = 70. 70 × 10 = 700. Move left → 10× bigger!"
- Add "Try it with a different digit" selector — lets kid replay with any digit 1–9

---

### READ EVERY DIGIT'S VALUE IN 749

**Heading hook**
- Current: "Read every digit's value in 749" (task instruction)
- Suggested heading: "What is 749 hiding?" · Subtitle: "Find each digit's secret value!"

**Answered rows going grey**
- Solved rows should stay bright + show ✓ — grey reads as wrong or inactive

**Missing payoff**
- Add after all three answered: "700 + 40 + 9 = 749 ✓" in colour-coded expanded form

**Celebration**
- "You cracked 749! 🎉" — brief pulse, then next button appears

---

### WALK THROUGH ONE DIGIT AT A TIME (The 853 slide)

**Body text — replace with 3-line rule card**

| Place | Multiplier |
|---|---|
| Hundreds place | × 100 |
| Tens place | × 10 |
| Ones place | × 1 |

Present as coloured rule card matching card colours — no sentences needed.

**Section title hook**
- Current: "Walk through one digit at a time"
- Suggested: "Which 5 is it — 5, 50, or 500?"

**Visual connection**
- Tens card (5) should pulse/glow when question about digit 5 appears — others slightly dimmed

**Question text**
- Current: "In 853, the value of digit 5 is ___." (11 words)
- Suggested: "In 853, digit 5 is worth ___?" (7 words)

**After correct answer**
- Show: "5 in tens place → 5 × 10 = 50 ✓"

---

### SORT THE DIGITS. BIG ONES GO LEFT.

**Title fix**
- Current: "Sort the digits. Big lives left."
- Problem: "lives" is ambiguous — reads as video game lives
- Suggested: **"Sort the digits. Big ones go left."**

**Markdown rendering bug**
- Raw asterisks visible in body text — global renderer fix needed

**Body text**
- Current: 48-word paragraph with undefined "U column" and adult vocabulary ("leverage")
- Suggested: "Hundreds place rules! Biggest digit there = biggest number." (10 words)

**"U column" — remove everywhere**
- "U" is undefined and non-standard. Replace all instances with "ones place"

**Tip box**
- Current: "Largest: sort high → low. Smallest: sort low → high; zero takes T or U, never H."
- Suggested: "Zero can't lead! Put 0 in tens or ones place." (10 words)

**Digit cards (6, 2, 9)**
- Cards have no place labels — add "hundreds place / tens place / ones place"
- OR use 6, 2, 9 as worked example (label them properly, show that 9 should move left to make 962)
- Then use 3, 8, 1 separately for "Your turn"

**"Your turn" question**
- Current: "Using digits 3, 8, 1 once each, the largest 3-digit number is ?" (16 words)
- Suggested: "Digits 3, 8, 1 — what's the BIGGEST number?" (9 words)
- **Best implementation: drag-and-drop** — this slide's concept IS sorting, so the interaction should literally be sorting

---

### DRAG AND DROP

**Critical logic bug — fix before release**
- App accepts **740 as correct for SMALLEST** — this is wrong
- Correct answers: Round 1 (Smallest) = **407** · Round 2 (Largest) = **740**
- Validation logic is not checking smallest/largest — accepts any complete arrangement

**Instruction text**
- Current: "Drag the digits 4, 0, 7 into H, T, U to make the smallest 3-digit number. Then do it again for the largest." (24 words)
- Suggested: "Place 4, 0, 7 to make the SMALLEST number!" (8 words)
- Remove "H, T, U" — slots are already labelled

**"Drag and drop" vs "TAP TO SELECT"**
- Contradictory instructions — pick one mechanic and use consistent language throughout
- Recommendation: tap-to-place (more reliable on mobile)

**Slot colour**
- Slot should inherit the digit's colour on drop — not use its own fixed colour

**Completion banner**
- Current: "✓740 — Both rounds done!" (only shows one number)
- Suggested: "Smallest: 407 · Largest: 740 — same digits, opposite order! 🎉"

**Discovery text**
- Current: "Tempting to put 0 first — but '047' is just 47. The next-smallest digit (4) takes the hundreds seat. Zero slides to tens." (25 words)
- Suggested: "0 can't lead! So 4 goes to hundreds place." (8 words)

---

### THREE QUICK CHECKS (Both instances)

**Subtitle — repeats title every time**
- Remove or replace with something that adds context

**"Leading-zero trap"**
- Replace with: "watch out for the sneaky zero!"

**Digit cards disconnected from questions**
- Cards showing 0, 6, 3 while question asks about {2, 9, 5} — match them or remove the cards

**"047 and 074" as answer options — critical content error**
- Never list invalid numbers as selectable answer options
- Replace with all-valid choices: 407, 470, 704
- This teaches kids that 047/074 are legitimate options — they are not

**"'047' is just 47" — global find and replace**
- This phrase appears 4+ times across the lesson
- Always replace with: **"0 can't lead a number!"**

**Best distractor set for smallest-with-zero questions**
- Use: 470 · 407 · 704 · 740 — all valid, tests real understanding

---

### WHEN ZERO SHOWS UP

**Heading**
- Current: "When zero shows up" (passive)
- Suggested: "Zero looks empty. It's not." (5 words)

**Body text**
- Current: 52 words — longest in lesson
- Suggested: "408 and 48 look similar. But zero makes them worlds apart." (11 words)

**Tip box**
- Current: "Zero is not missing — it is *working*. It holds a place." (Markdown not rendering + warning icon)
- Suggested: "Zero isn't missing — it's working! It holds a place." + 💡 icon

**"Your turn" — best in lesson**
- "300 + 0 + 7 = ?" — keep as is, no changes needed

**Follow-up concept extension**
- Show: "What if 0 wasn't in tens place?"
- Option A (strongest): 300 + 0 + 7 = 307 → then ask "Can 0 lead? No! → 0 can't go in hundreds place" — reinforces zero rule

---

### BUILD EACH NUMBER (Stepper activity)

**Starting state "000" — fix**
- 000 is not a valid number — on a slide about zero's importance, starting with 000 is counterproductive
- Suggested: start with blank slots ("_ _ _") until first tap, OR start at 100

**First-tap guidance**
- Hundreds "+" button should pulse gently on first load — disappears after first tap

**Minus button disabled at 0**
- "−" should dim and be untappable when digit is already 0
- "+" should dim at 9

**Stepper button size**
- Make larger — minimum 48×48px, rounded, satisfying press animation

**Match animation**
- When number reaches target: display pulses green + "✓ That's it!" before CHECK button highlights

**Zero spotlight**
- When a stepper hits 0 mid-round: brief callout "Zero is holding the tens place!" (fades after 2s, first occurrence only)

**End-of-three-rounds summary**
- Show all three numbers with zero underlined in different positions
- "You built all three! See where zero hid? 6**0**3 · 3**0**8 · 4**0**7"

---

### DISCOVERY BOX (End of Build Each Number)

**Layout fix**
- Three equations on one line separated by full stops — unreadable
- Each equation on its own line

**Highlight zero in amber**
- 600 + **0** + 3 — zero in amber/gold across all three equations

**Closing line**
- Current: "Zero keeps every other digit exactly in place."
- Suggested: "Zero moves — but it always holds a place. 🔒" (9 words)

---

### THREE QUICK CHECKS (Expanded form version)

**"4 + 800" distractor — remove**
- Invalid and illogical — will confuse kids reasoning through it

**Best hint format (from Image 6 — use as template for all hints)**
```
4 in hundreds place = 400
8 in tens place = 80
0 in ones place = 0
```
One line per place, equals sign, result. This is the standard all hints should follow.

---

### LESSON COMPLETE SCREEN

**Critical — most underwhelming screen in the lesson**
- A kid just finished everything. The screen is nearly empty.
- Suggested: confetti animation + "You crushed it! 🎉" + animated XP counter + 2-line recap + Continue button
- Recap: "You learned place value, expanded form, and the zero rule!"

**"Moving on to worked examples..."**
- Suggested: "Now watch it in action — Worked Example 1!"

---

### SUMMARY CARDS (Lesson complete)

**Algebraic formula — remove**
- "X H, Y T, Z U → X×100 + Y×10 + Z" uses algebra variables — not appropriate for this age
- Suggested: "Each digit has a place. Each place has a value. Example: 5 hundreds + 8 tens + 2 ones = 582"

**Summary card 2**
- Current: "sort H → T → U; zero never leads · {0, 6, 3} → 630 / 306"
- Suggested: "Big digits go left. Zero can't lead! · 0, 6, 3 → biggest: 630 / smallest: 306"

---

## WORKED EXAMPLE 1 — Inserting digit 3 into 2014

### What's excellent — keep everything
- A–E gap diagram with dashed lines is the clearest problem setup visual in the lesson
- Step-by-step elimination structure is correct and well-suited for Math Kangaroo prep
- Red ✗ elimination is intuitive
- 5-digit number bullet list format is clean

### Fixes needed

**"Solution — You picked A" banner**
- Appears at top of every step — redundant and confusing mid-walkthrough
- Replace with just step progress: "Step 1 of 5"

**Step 1 question**
- Current: "How many different positions can digit 3 be inserted?"
- Suggested: "How many gaps can the 3 fit into?"

**Step 2 — Spoiler issue**
- All 5 answers shown upfront before kid confirms any — no thinking required
- Suggested: Show A and B pre-filled, C/D/E shown as "?" — kid reveals each by tapping

**Step titles — rewrite as action**

| Current | Suggested |
|---|---|
| "First-digit elimination" | "Cut the biggest starter!" |
| "Second + third digit elimination" | "Keep cutting — next digit wins!" |

**"Candidates" — replace everywhere**

| Current | Suggested |
|---|---|
| "how many candidates remain?" | "How many numbers are left?" |
| "Two candidates remain. Which are they?" | "Two numbers left. Which ones?" |

**"20__" notation**
- Reads as a fill-in-the-blank
- Replace with "20..." to signal continuing digits

**Digit highlighting — highest impact visual fix**
- When comparing by Nth digit, highlight that digit in amber inside the number
- Example: comparing 2nd digit → B → 2**3**014, C/D/E → 2**0**...
- Eliminates the cognitive step of mentally finding the relevant digit

**Eliminated numbers — dim them**
- After A is cut in Step 3, it appears at full brightness in Step 4
- Eliminated numbers: grey + strikethrough · Active numbers: bright

**Step 4 — split into 4a and 4b**
- Currently eliminates B (by 2nd digit) AND C (by 3rd digit) on one screen
- Split: Step 4a = cut B · Step 4b = cut C
- One elimination per screen, one question each

**All dropdowns → tap cards**
- Every dropdown in the worked example should become large tap cards

**Final step — add closing summary**
- After last answer confirmed: "You compared digit by digit and found the smallest! That's the Math Kangaroo method. 🏆"

---

## SYSTEMIC ISSUES — Dev Team Action Items

| Issue | Priority | Action |
|---|---|---|
| Markdown renderer not processing `*bold*` | 🔴 Critical | Global fix in rich text component |
| Drag-and-drop validation accepts wrong answer as correct | 🔴 Critical | Fix smallest/largest logic check |
| All dropdowns → tap cards | 🔴 High | Replace dropdown component throughout |
| "U" for ones place — appears throughout | 🔴 High | Global find and replace → "ones place" |
| "'047' is just 47" phrasing | 🔴 High | Global replace → "0 can't lead a number!" |
| 047/074 listed as valid answer options | 🔴 High | Remove invalid numbers from all option sets |
| "Hundreds/Tens/Ones" missing "place" | 🟡 Medium | Add "place" to all card labels globally |
| Curly brace notation {x, y, z} | 🟡 Medium | Replace with plain comma-separated lists |
| Warning "!" icon on all tip boxes | 🟡 Medium | Replace with 💡 lightbulb globally |
| Algebraic variable formulas (X, Y, Z) | 🟡 Medium | Replace with concrete examples |
| ÷ (division) in discovery/tip boxes | 🟡 Medium | Replace with × framing only |

---

## CONTENT WRITING STANDARDS (for all future slides)

### The 3-beat hint structure (use for all post-answer hints)
```
[Place name] = [value]
[Place name] = [value]
[Place name] = [value]
```
Example: "4 in hundreds place = 400. 8 in tens place = 80. 0 in ones place = 0."

### The hook formula for headings
- Ask a question: "What is 749 hiding?"
- Create tension: "Zero looks empty. It's not."
- Name the puzzle: "Which 5 is it — 5, 50, or 500?"

### Zero rule — one standard phrasing
Always: **"0 can't lead a number!"** — never "047 is just 47" or "leading-zero trap"

### Answer distractors — rules
- All options must be valid numbers
- All options must be plausible wrong answers (not random)
- Maximum 4 options; 3 preferred
- For place value questions with zero: use e.g. 407, 470, 704 — not 047, 074

---

*Document compiled from full session review of Lesson 1.1 — Reading & Building Numbers from Place Value*
*Covers: Challenge First, Interactive Lesson (all slides), Drag & Drop, Three Quick Checks, Worked Example 1*

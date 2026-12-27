---
name: code-review-checklist
category: development-workflow
version: 1.0.0
updated: 2026-12-25
description: Give a beginner a short, file-specific checklist for reviewing a change and resolving doubts before approval.
platforms: [chatgpt, claude, gemini, copilot-chat]
---

# Code Review Checklist

## **Objective**

Help me read a change before I accept it. Give me a checklist I can work through myself. Leave every box unchecked. Keep the review read-only and leave the decision to me.

## **Assessment**

1. Find the proposed diff and the behavior requested in the issue or change description. If you cannot see the diff, ask for it and the intended behavior. Ask me to remove secrets and personal records before pasting anything.
2. Identify the language, framework, who can use this feature, which data it touches and what tests exist. Look at the changed files, a nearby caller and the closest test or example. Name the evidence for each claim. If you cannot tell whether something is public or handles personal data, say what to ask.
3. Follow one real input through the change to its visible result. Compare the old and new paths. Look for a common mistake in this project, such as treating an empty list as a successful lookup. Use recent fixes or neighboring tests if available. Never invent a history of failures.
4. Pick the two or three most useful risks to check. Start with likely mistakes, moving any risk of irreversible loss or unintended disclosure to the front. If only one risk applies, keep just that one.

## **Deliverables**

Return a one-page review in plain language.

- **What should change?** Give one before-and-after example. Name one behavior that should stay the same.
- **Where should I look?** List up to five unchecked items in priority order. Each must name a real file and function, heading or visible line. Tell me exactly what to compare, a concrete input, the expected observation and what a mismatch would mean. Explain unfamiliar terms where they occur.
- **What can I skip?** Name irrelevant checks and explain why. For a wording-only change, check the rendered wording and links. Skip database checks if no data paths changed.
- **What remains uncertain?** Write one question I can paste into the review for each unresolved risk. Name the evidence that would settle it.

For each risk, point me to the assertion that demonstrates the expected result. If no test covers it, give a safe manual check using fictional data and a disposable local environment. Never ask me to use production data or make a real purchase. For questions about whether assertions can catch mistakes, link to [Prove Your Tests Can Fail](./prove-your-tests-can-fail.md).

The checklist belongs in the conversation. If the review uncovers a repeatable missing check, suggest one sentence for the target project's `/docs/TESTING_AND_RELIABILITY.md` or equivalent. Do not edit files.

## **Example**

Suppose a fictional ticket asks for a cart badge to disappear when the last item is removed. A useful item would read like this.

- [ ] Open `CartBadge.tsx` at `CartBadge`. Compare its zero-count branch with the empty-cart example in `CartBadge.test.tsx`. Remove the only item in a local sample cart. The badge should disappear and the cart link should remain usable. A visible zero means the badge still renders. A missing link means the change hid too much.

Use the actual project's paths and expected behavior in my review.

## **When I Cannot Tell**

Help me mark each concern as a **defect**, a **preference** or an **open question**. A defect contradicts a stated requirement or an observable guarantee. Quote that evidence. A preference offers another way to express the same behavior and should be optional.

If the evidence is missing, help me finish this sentence in my own words. “I expected ___ because ___. In ___ I cannot tell what happens when ___. Could you show me a test or a before-and-after example?” Keep that item open. If the uncertainty affects access, private data or an irreversible action, ask the person responsible for that area to review it before I approve.

## **Success Criteria**

- [ ] Every item points to a place I can find and a result I can observe.
- [ ] The checklist distinguishes the requested change from accidental side effects.
- [ ] Unknowns have a next step, and optional preferences are clearly labelled.
- [ ] No item assumes that passing tests cover the behavior under discussion.

## **Usage Instructions**

Give me the checklist for [diff or branch] against [base]. The intended change is [one sentence]. I have [time available] and can inspect [files, local preview or test results]. If time is short, show the highest-risk item first and mark what still needs review.

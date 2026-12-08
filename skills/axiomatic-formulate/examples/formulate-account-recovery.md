# Worked example: formulating account recovery

This example takes a sample request through the six steps of `axiomatic-formulate`.
It shows which solution ideas stay apart and why the record stops with questions.

<!-- adx frlint: compound, how, range, vague -->

## The request

> Support says that 30 % of our tickets are people who are locked out of their account. As a user I want a "Forgot password" link that emails me a magic link, so that I can get back into my account myself. It has to work with our existing SendGrid account. Links should expire quickly. We cannot have another account takeover like last year.

## Step 1: sort the input

| Sentence | Tag |
|----------|-----|
| "30 % of our tickets are people who are locked out" | need: account owners regain access without support |
| "a 'Forgot password' link that emails me a magic link" | solution |
| "so that I can get back into my account myself" | need |
| "has to work with our existing SendGrid account" | unknown: mandatory or habit? |
| "Links should expire quickly" | solution (links) with a need behind it: proof of ownership must expire |
| "We cannot have another account takeover" | need |

## Step 2: first draft that the checks catch

FR1: Let users reset their password through an emailed magic link
FR2: Expire links quickly and limit tries

## Step 3: checks

| Draft | Check that fails | Reason |
|-------|------------------|--------|
| FR1 | Neutral | "through an emailed magic link" names a solution. A passkey or support call can also restore access. |
| FR1 | Level | Resetting a password is a solution. The need is to get back into the account. |
| FR2 | Single | Expiry and try limits are two separate functions. |
| FR2 | Level | The two items come from assuming links, so they are derived FRs. |
| FR2 | Bounded | "quickly" gives no design range. |

`adx frlint` flags the same lines: `how` for "through an emailed magic link", `compound` for "and", `vague` for "quickly", and `range` for missing bounds.

## Steps 4 to 6: the record

# Problem: account recovery

## Needs
- CA1: "30 % of our tickets are people who are locked out of their account."
- CA2: "so that I can get back into my account myself"
- CA3: "We cannot have another account takeover like last year."

## Essential FRs
Status: recommended

| FR  | Statement | Design range | From | Basis |
|-----|-----------|--------------|------|-------|
| FR1 | Restore access to an account for its owner | 95 % of owners get access within 5 minutes without support | CA1, CA2 | need stated, range guessed |
| FR2 | Keep every non-owner out during recovery | 0 takeovers in the abuse test set; proof stays valid for at most 15 minutes | CA3 | need stated, range guessed |

The two FRs pass all checks.
Without FR1, the system restores no access.
Without FR2, attackers take over accounts.
Each FR can hold while the other fails, so they stay independent.

## Constraints
- C1 (input, to confirm): send email through the existing SendGrid account.

## Parked solutions
- "Forgot password" link: candidate DP for FR1.
- Emailed magic link: candidate DP for FR1. Passkeys and one-time codes are alternative candidates.
- Link expiry and try limits: derived FRs under FR2 after you select a DP for FR1.

## Open questions
1. Is SendGrid mandatory, or did the writer name it from habit? That decides C1.
2. Which share of locked-out owners must recover without support, and how fast? FR1's range is a guess.
3. Is an owner who lost mailbox access in scope? That adds a new need.
4. For how long can proof of ownership stay valid? FR2's range is a guess.

Work stops here until a person confirms or corrects FR1 and FR2.

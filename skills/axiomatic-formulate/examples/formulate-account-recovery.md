# Worked example: formulating account recovery

Use the six steps of `axiomatic-formulate` to separate needs from solutions. Leave open questions for the person who confirms the requirements.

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

| Requirement | Design range |
|-------------|--------------|
| Let users reset their password through an emailed magic link | |
| Expire links quickly and limit tries | |

## Step 3: checks

| Draft | Check that fails | Reason |
|-------|------------------|--------|
| Reset the password | Neutral | "through an emailed magic link" names a solution. A passkey or support call can also restore access. |
| Reset the password | Level | Resetting a password is a solution. The need is to get back into the account. |
| Expire links and limit tries | Single | Expiry and try limits are two separate functions. |
| Expire links and limit tries | Level | The two items come from assuming links, so they are derived requirements. |
| Expire links and limit tries | Bounded | "quickly" gives no design range. |

`adx frlint` reports `how` for "through an emailed magic link". It reports `compound` for "and" and `vague` for "quickly". It reports `range` for missing bounds.

## Steps 4 to 6: the record

# Problem: account recovery

## Needs
- "30 % of our tickets are people who are locked out of their account."
- "so that I can get back into my account myself"
- "We cannot have another account takeover like last year."

## Requirements
Status: recommended

| Requirement | Design range | From | Basis |
|-------------|--------------|------|-------|
| Restore access to an account for its owner | 95 % of owners get access within 5 minutes without support | Owners who need to regain access | need stated, range guessed |
| Keep every non-owner out during recovery | 0 takeovers in the abuse test set; proof stays valid for at most 15 minutes | No more account takeovers | need stated, range guessed |

The two requirements pass all checks. Owners must get back into their accounts, and attackers must stay out. You can meet one need while the other fails, so the two are independent.

## Constraints
- Input, to confirm: send email through the existing SendGrid account.

## Parked solutions
- "Forgot password" link: one way to restore access.
- Emailed magic link: another way to restore access. Passkeys and one-time codes are alternatives.
- Link expiry and try limits: write these requirements after you select a method to restore access.

## Open questions
1. Is SendGrid mandatory or just familiar? Keep the constraint if it is mandatory.
2. What share of locked-out owners must regain access without support? How soon? The range for access is a guess.
3. Must recovery work for owners who cannot open their mailbox? If yes, add that need.
4. How long can proof of ownership stay valid? The range for keeping non-owners out is a guess.

Wait for a person to confirm or correct the requirements before you design a solution.

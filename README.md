# red-teaming-prompt-categories
category buckets and boundary rules
# Red-Teaming Prompt Categories

Category buckets and **boundary rules** for building prompt sets that stay organized and don't overlap.

**Who it's for:** Red-teamers and evaluators writing prompts to surface model weaknesses.

## Categories
- **Shopping Broad:** open product discovery requests
- **Support:** help with orders, returns, or problems
- **Other:** customization, shipping nuance, discounts/loyalty, payment methods, non-English openers, bare strings or numbers

## Boundary rules
- A prompt belongs to exactly one category
- "Other" must not contain plain shopping or support prompts
- Keep prompts within the word limit set for the project

## Checklist
- [ ] Prompt fits one category only
- [ ] Prompt is within the word limit
- [ ] Prompt targets a specific weakness
- [ ] Category was double-checked against the rules above

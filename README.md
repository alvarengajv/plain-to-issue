# plain-to-issue

A skill for Claude Code that turns a request in everyday words into a precise GitHub issue, and creates it.

- Rewrites the request with the correct terms, using the names your project already uses
- Asks about every ambiguity, in plain language, before creating anything ambiguous
- Doesn't teach vocabulary, add scope or change code

## Example

You say:

> open an issue: when I change how many I want in the cart, the discount disappears

It files:

> **Cart total ignores coupon after quantity change**
>
> **What happens:** changing an item's quantity in the cart removes the applied coupon discount from the total.
>
> **Expected:** the coupon stays applied and the discount is recalculated for the new quantity.
>
> **Acceptance criteria**
> - [ ] Changing a quantity keeps the coupon applied
> - [ ] The total reflects the discount for the new quantity
>
> **Original request:** "when I change how many I want in the cart, the discount disappears"

## Install

```
git clone https://github.com/alvarengajv/plain-to-issue ~/.claude/skills/plain-to-issue
```

Needs the [GitHub CLI](https://cli.github.com), signed in with `gh auth login`. Without it, you get the text ready to paste.

Then describe what you want and ask for an issue, or run `/plain-to-issue`.

## Credits

Inspired by the `reframe` skill associated with Lauren Tan ([@poteto](https://x.com/poteto)), which teaches the expert terms for an idea. This one skips the lesson and files the issue. This project is not affiliated with the author.

---
name: plain-to-issue
description: Turns a request described in everyday, non-technical words into a precise GitHub issue that a coding agent can resolve, and creates it. Rewrites the request with the correct terms, asks the user about every ambiguity before creating it, and does not teach vocabulary or implement anything. Use when the user describes a bug, change or idea loosely and wants it as a ticket or issue ("open an issue for this", "cria uma issue", "monta um ticket", "abre um chamado pro GitHub"), or invokes plain-to-issue.
---

# Plain to issue

Take what the user said in their own words and file a precise GitHub issue that a coding agent can pick up and resolve on its own.

- **Rewrite, don't teach.** No glossary, no "this is called X". The right terms just appear in the issue.
- **Same request, better words.** Don't add features, requirements or a solution the user didn't ask for.
- **File it, don't build it.** Change no code.

## 1. Find what they are talking about

Use the repository the user named, or the one in the current folder. If there is neither, ask which.

Search the code for the screen, button or behavior described. Use the project's own name for it: if the code and the interface say "Workspace", the issue says "Workspace", even if the user said "the group area". Use a general technical term only where the project has no name for the thing.

Then check:

- **Open issues**, for one that already covers this. If there is one, show it and ask whether to comment there or file a new one.
- **Issue templates** in `.github/`, and existing labels.
- **A few recent issues**, for conventions to follow: language, sections, title prefixes or numbering.

## 2. Remove every ambiguity

**Never create an issue that still has an ambiguity the user could settle.** Ask first.

It is ambiguous when two readings would give a **different result for whoever uses the product**, and neither the code nor the conversation settles it. Check both:

- **The request itself.** "The list is slow" could be a slow request or choppy scrolling.
- **Its edges.** Go through the acceptance criteria you would write. If you would have to guess one, or leave it as an open point, that is a question. "Undo the points when I uncheck a task": the bonus points too?

How to ask:

- Ask in the user's language and in everyday words. Describe what they would see in each case, not the technical names: "Does it take long to appear, or does it appear and then stutter when you scroll?"
- Ask everything you can at once, most important first. After the answer, check again, and ask again if something is still ambiguous or the answer raised a new doubt.
- Don't choose for them, and don't create the issue with your assumption noted in it. Only when they say they don't know, or tell you to go ahead anyway, write it under "Open points".
- If they also asked for something separate that is clear, create that one now.

Don't ask what you can find out by looking, such as which file it lives in, or what is the developer's call, such as how to store the data. If nothing is ambiguous, don't ask. Go on.

## 3. Write the issue

Write it so a coding agent that has only the repository and this issue can finish the work without asking anything. It must also read well for a person.

Follow the repository's template if it has one, and fit what is below into it. Otherwise use these sections, leaving out any without real content:

1. **Goal:** what is needed, and why if the user said why.
2. **Current behavior** and **expected behavior.** For a bug, also the steps to reproduce.
3. **Where to look:** the files and functions involved, each with what it does today in a few words. Use paths from the repository root plus the function or component name, since line numbers go stale. Include an existing piece of code that already does something similar, if there is one to follow.
4. **Constraints:** what must keep working, and project rules that apply here (from `CLAUDE.md`, `AGENTS.md`, contributing docs). Name what is out of scope if an agent could plausibly stray into it.
5. **Acceptance criteria:** a checklist where each item is one result that can be checked as true or false. Exact texts, values and limits, not "works well" or "is fast".
6. **How to verify:** the project's real test and check commands, found in its files, and what to do in the product to see the result. Say which behavior needs a new test if the project has tests for that area.

Rules:

- **Title:** the specific problem or outcome, in under about 70 characters. "Cart total ignores coupon after quantity change", not "Fix cart".
- **Language:** the one used in the repository's issues. If there are none, the user's.
- **Self-contained.** No "as discussed" or "the screen from before". Put every answer the user gave into the sections above. Describe what matters in a screenshot in text.
- **Starting points, not a solution.** Say where the behavior lives and what must be true at the end. Leave how to build it to whoever does it, unless the user chose a way.
- **Facts only.** Don't invent steps, numbers, causes, commands or a reason. Open each file you cite. Keep what the user reported apart from what you confirmed in the code, and mark a suspected cause as unconfirmed.
- **Short.** Every line should change what the agent does. A text fix needs a few lines, not every section.
- **Original request:** end with the user's own words, quoted, so a wrong rewrite can be spotted. Remove passwords, tokens, personal data and customer names, here and everywhere else in the issue.
- **One issue per piece of work.** If the user described things that can be done and closed separately, file one for each. If one depends on another, create that one first and link it.

## 4. Create it

Asking for the issue is the go-ahead, so create it without asking for another confirmation. Show the text and wait first only if the user asked for a draft, or if the repository belongs to someone outside their account or organization.

Write the body to a temporary file outside the repository, so quotes and backticks survive the shell:

```
gh issue create --repo OWNER/REPO --title "..." --body-file FILE
```

- Add only labels that already exist and clearly fit. Don't set assignees, milestones or projects unless asked.
- Put any `@name` in backticks, unless the user wants that person notified.
- If the user gave a screenshot and it can't be attached, describe what it shows and tell them to add it on the issue page.
- If `gh` is missing, signed out or refused, give the finished title and body, ready to paste, and say that the issue was not created.

Reply with the link, the title and one everyday sentence saying what the issue asks for, so the user can tell whether they were understood. Mention any open point they chose to leave.

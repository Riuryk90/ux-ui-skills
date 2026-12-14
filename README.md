# UX/UI Skills

Community edition, version 1.0.1. Design with context.

UX/UI Skills is a pair of written Skills that give Claude consistent UX/UI judgment when you design an interface or ask for a critique of one. It is made only of instructions and reference text: it ships no executable code, connects to no service, and declares no tools of its own.

## The two Skills

- **ux-ui-build** designs, builds, or improves user-facing interfaces: pages, components, forms, navigation, layouts, dashboards, and interaction states. It changes files only when you ask for implementation. Asking for advice or for a review is not permission to edit.
- **ux-ui-review** is a read-only expert review of an existing interface, screenshot, flow, or frontend code. It reports findings with severity and confidence and does not modify anything, even when a fix looks obvious.

Each Skill works on its own.

## How to use it

Describe your task in plain language and Claude picks the matching Skill. You can also name the Skill in your request. Three examples:

1. "Design a sign-up form for a small clinic. Keyboard users must be able to complete it."
2. "Review this checkout screenshot and tell me the most serious usability problems. Do not change anything."
3. "Improve the empty, loading, and error states of this dashboard component, keeping our existing design system."

To evaluate and fix in one go, ask for both: "Review this page and fix the problems you find."

## What it reads and what it keeps

The Skills work from what you give Claude for the current task: your message, and the screenshot, description, code, or project files you point to. When you authorize a change, Claude also reads the project files needed to make it. The Skills instruct Claude not to search unrelated files, not to read memory or past conversations, and not to collect, store, profile, or send your material anywhere. The plugin itself collects no data. How Claude and your host application handle your content is governed by their own terms.

## Limits

These Skills do not provide formal WCAG certification, user testing, analytics validation, legal review, or a security audit. They can point out risks and recommend that you validate them. A review is the judgment of a single evaluator, not a panel. Some reference material is written in Spanish; answers follow the language you write in.

## Troubleshooting and support

If a Skill does not activate, name it in your request. If a review comes back too general, share a screenshot or the relevant code and say who the users are and what they are trying to do. To report a problem or a security concern, open an issue in the source repository listed in the plugin manifest.

## Sources and license

The reference guides are original summaries from the author's research. They name their external sources where they rely on them, including WCAG 2.2, specific GDPR articles, FTC guidance, and the usability work of Jakob Nielsen and Nielsen Norman Group. Those works belong to their owners, and naming them implies no endorsement.

Author: Wincenth Matthews Muñoz. License: MIT, see the LICENSE file.

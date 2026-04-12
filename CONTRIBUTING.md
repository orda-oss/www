# Contributing to the Orda website

Thanks for taking the time to look at this. Orda is built by a single person.
Every well-considered contribution makes a real difference.

## What kinds of contributions are welcome

### Legal page review (especially welcome)

The Privacy Policy at `src/pages/privacy.md` and the Terms of Service at
`src/pages/terms.md` were written without a lawyer in the room. They are
honest and reflect what the service actually does, but they are not
professionally drafted.

**If you have legal expertise — privacy law, data protection (KVKK, GDPR,
CCPA, etc.), consumer protection, jurisdictional issues, anything else
relevant — your review is genuinely wanted.** Areas where input is most
useful:

- Accuracy of the rights enumeration in the Privacy Policy
- KVKK-specific compliance for a Turkey-based operator
- Liability cap enforceability in EU and Turkish jurisdictions
- The law-enforcement cooperation language in Privacy Policy section 9
- The suspension and appeal flow in Terms section 10
- Anything else you think is wrong, missing, or could land us in trouble

To contribute a legal review:

1. Open an issue first describing the concern in plain language. This lets
   the maintainer (and other reviewers) understand the context before
   reviewing a PR.
2. After discussion, open a pull request with the proposed change.
3. Include a brief explanation of *why* the change matters legally, not just
   what it changes.

### Copy edits, typos, clarity fixes

Welcome via direct PR. No issue required for small fixes.

### Translations

The website is currently English-only. Translations are welcome but require
discussion first — the maintainer is solo and can only commit to maintaining
languages there's a clear path to keep up to date. Open an issue to discuss.

### Code changes

The website is intentionally minimal. Before opening a code PR:

- Open an issue first to discuss the change
- Keep the brutalist visual style (sharp borders, hard shadows, Epilogue +
  DM Mono fonts)
- Match the existing CSS variable naming and patterns
- No new dependencies without strong justification
- The site should still build to plain static HTML — no client-side
  frameworks beyond what's already here

### Things that are NOT welcome

- AI-generated boilerplate ("I asked ChatGPT to improve your privacy policy
  and here's what it said")
- Commits that bundle multiple unrelated changes
- Style overhauls or framework migrations
- Marketing copy changes that add corporate-speak
- "Fixing" the intentionally direct tone of the site

## How to contribute

1. Fork the repository
2. Create a branch with a short, descriptive name
3. Make your changes
4. Test the build locally: `yarn install && yarn build`
5. Open a pull request with a clear description

## Licensing of contributions

By contributing to this repository, you agree that your contributions will be
licensed under the same terms as the rest of the project:

- **Code** (Astro, JS, CSS, build config): MIT License
- **Prose content** (privacy, terms, page copy): CC0 1.0 (public domain)

See `LICENSE` and `LICENSE-CONTENT.md` for the full terms.

There is no Contributor License Agreement (CLA) and there is no copyright
assignment. You retain ownership of your contributions; you just grant the
project a license to use them under the same terms as everything else.

## Code of conduct

Be decent. The maintainer is one person doing this for the love of it. Aim
for the kind of interaction you would want in your own inbox.

## Questions

For anything unclear about the contribution process, open an issue or email
[hello@joinorda.com](mailto:hello@joinorda.com).

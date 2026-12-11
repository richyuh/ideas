# From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber

- **Source:** [uber.com](https://www.uber.com/at/en/blog/ai-vibe-coding/)
- **Publisher:** Uber Engineering (Jason Varbedian)
- **Added:** 2026-12-11
- **Tags:** internal tools, coding agents, access control, verification

## Summary

Uber’s Vibe platform lets employees describe an internal tool, test a generated version, and publish it for colleagues. Uber reports that employees built over 30,000 apps and that more than half of the builders worked outside Engineering.

## Key takeaways

- Uber reports that over 7,500 apps saw weekly use. Tracking use alongside creation gives the team a way to see which tools people return to.
- When an app queries company data, the underlying service checks the identity of the person using it. Sharing an app therefore preserves each user’s existing access limits.
- Teams can test changes in staging and restore a prior version. When an app needs tighter release controls, its owner can require production releases to come from the main branch in Git.

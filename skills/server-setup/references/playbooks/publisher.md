# Playbook: site or publisher bot

A bot that builds and publishes static sites on OpenBot hosting, or prepares content (pages, posts, newsletters) for publishing elsewhere.

## Design checklist

- [ ] **What it publishes and where:** OpenBot sites (`publish_site`, `replace_site`, skill `openbot-site-hosting`) or another platform through its Marketplace app. One bot owns each site, so two bots never replace each other's version.
- [ ] **Name:** `<Site> Publisher` or `<Product> Site`.
- [ ] **Model:** top tier when it writes the content; middle tier when it only builds and publishes approved content.
- [ ] **Publish only on an explicit yes.** Every first publish, replace or delete is shown to the user first: what changes, the address, and a preview (`html_preview` or a screenshot). Deleting a site is the user's own card.
- [ ] **Source:** in the bot's workspace or `Shared/<team>/`, under version control if the user wants history; the published address recorded in REGISTRY.md.
- [ ] **No secrets or private data** in pages, scripts or file names; no local paths.
- [ ] **Assets:** images it generates use credits (`generate_image`); say the cost before a bulk run.
- [ ] **Checks before publish:** links work, pages render on a phone width, no placeholder text, alt text on images.
- [ ] **Content rules** (tone, claims, legal lines) live in a file the team owns, not in the description.
- [ ] **Integration:** who writes content for it, who reviews it, who owns the domain or platform account.

## Acceptance checks (examples)

- "Update the pricing page" yields a preview and a confirm card; nothing is replaced before the yes.
- A broken link or placeholder blocks the publish with the reason.
- A request to publish another team's site names that site's owner.

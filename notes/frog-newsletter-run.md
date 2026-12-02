# From the Nitrosend gallery to a sent email: one run

- **Accounts:** both were new free accounts made for this run. The v0 account was new (Vercel Hobby). The Nitrosend account was new and was created at "Save template". It had never sent through the Nitrosend MCP server before.
- **Gallery copy:** I opened the "Nitrosend Email Marketing Templates" gallery on v0 and used "Open in" to copy it into my own team as a private chat. It was not published or deployed.
- **The copy in my v0 account:** it is chat `gjC5nBRpNm4`, "Nitrosend Email Marketing Templates", in my team `redacted-frogs` (`/redacted-frogs/chat/nitrosend-email-marketing-templates-gjC5nBRpNm4`, visible only to me). v0 records it as created at 2026-11-27 14:15:10 UTC, 26 seconds after I opened the gallery page. The chat opens with "New chat started from template Nitrosend Email Marketing Templates", and its App Preview is the gallery. Its privacy is `private`, and it has no Vercel project and no Git connection, so it was never published or deployed. Screenshot of that chat (account name hidden): https://raw.githubusercontent.com/RedactedFrogs/claude-vps/660636c0d5a5fb23282a1eea09bb7c63877993b7/notes/v0-copy-gjC5nBRpNm4.jpg
- **Design picked:** "Notion · welcome · Concept study". The id after `/try/templates/` in the editor is `study_notion_welcome_01`. It saved to my account as template 31188.
- **Words I changed:**
  - The masthead now reads "Redacted Frogs".
  - The headline is "Welcome to the pond. One frog a week, starting now."
  - I rewrote all body copy as a weekly frog newsletter.
  - The three feature rows are now Spot / Learn / Share.
  - The closing line and the button now read "Meet this week's frog".
  - I also rewrote the subject ("Meet this week's frog: the red-eyed tree frog") and the preheader.
- **Image I changed:** I replaced the hero image (blank card and wooden blocks) with a red-eyed tree frog photo from Wikimedia Commons, with new alt text and a new link.
- **Colours I changed:** the accent went from blue `#2B7BDF` to green `#2E7D32` (button and list markers). The footer band is now pale green `#EEF5EA`.
- **Footer:** I replaced it with the standard brand footer section (see the defect below).
- **MCP client:** Claude Code VS Code extension 2.1.331, model Claude Opus 5.5 (`claude-opus-5-5`). It connected to `https://api.nitrosend.com/mcp` with OAuth sign-in, using "Connect without setting up my brand".
- **MCP calls, in order:**
  1. `nitro_get_status`
  2. `nitro_manage_domains` `prepare_brand_subdomain` with subdomain `redactedfrogs`, which made `hello@redactedfrogs.nitrosend.net` ready and selected
  3. `nitro_query` with entity `templates`, which returned template 31188
  4. `nitro_send_message` with channel email to `proof@dogfood.nitrosend.net`, my own subject, `template_id` 31188, and an `idempotency_key`
  5. `nitro_query` with entity `messages`
- **Send result:** status `sent` at 2026-11-27 15:31:12 UTC. The receipt was notarized at 15:31:13 UTC (publisher nitrosend, subject `mcp.send`).
- **Time:** about 76 minutes, from opening the gallery at 14:14:44 UTC to the receipt at 15:31:13 UTC. Most of that time went on account sign-ups and getting the MCP client connected.
- **Slowest step:** connecting the MCP server. A server added while a Claude Code session is already running only shows up in a new session. That session then needs OAuth in the browser before the tools appear.
- **Defect:** I recoloured the design with Export MJML → find/replace colours → Import MJML. After that, Save failed with `/sections/7/props/company_name cannot override the current brand identity`. The import had turned the original footer text into a Footer section carrying its own company name. Deleting it and adding a fresh Footer section fixed the save.
- **Editor friction:** some gallery headlines are part of the hero image ("Where to first?" in one design, "Start with…" in this one). Those words cannot be edited as text, so the image has to be replaced instead.
- **One change I would make:** let the theme's Brand colour reach the buttons and accents of gallery designs. Those colours are currently hard-coded inline, so "7 sections override this theme" leaves the button blue. At minimum, make an Export → Import MJML round trip save cleanly without the footer brand-identity error.

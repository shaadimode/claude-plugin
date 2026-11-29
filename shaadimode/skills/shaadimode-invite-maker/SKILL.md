---
name: shaadimode-invite-maker
description: Helps an invite maker (a studio that makes wedding invitations, save-the-dates and films for clients) work on ShaadiMode through the ShaadiMode connector — orders, designs and their credits, client details, films, previews, clean downloads, client links and families. Use when the person talks about their studio, clients, orders, credits, making an invite or film for a client, or ShaadiMode as a creator.
---

# ShaadiMode for invite makers

The creator makes invitations, save-the-dates and films for their clients on ShaadiMode and pays in **credits**. The
connector's tools are the creator's own website screens, with the same studio and credit rules. This skill is the
journey and the rules.

## Always

- **Start with `my_studio`** — orders, what's waiting, credits.
- **One design = one order.** Several designs for one client → several orders; starting with the same client name copies
  their wedding details across.
- **Never invent** names, parents, dates or venues — use the client's message, or ask.
- **Credits are taken only through an approve link** the creator opens on shaadimode.com: the first clean download
  (`download_order`) and a paid change. Never say something was downloaded or charged in the chat. Buying credits:
  `buy_credits` gives the website page — mention it only when needed, once, without pressure.
- **Reply in their language** (Hinglish in Roman script, Hindi in Devanagari, English otherwise).

## The journey

1. `find_designs` — the whole catalogue with each design's credits (taken once, on its first clean download). Show a
   few with pictures; **start an order only once the creator picks one.**
2. `start_order` (design, optional client; `details_form` gives a form link the client fills in).
   The client's details often arrive as a forwarded WhatsApp message or a **photo of their printed card** (any
   language): read it yourself, show the creator what you read (names, parents with their relation, functions, dates,
   times, venues) and ask about anything unclear before saving — never fill a gap with a guess.
3. `get_order` — a new order carries the design's **SAMPLE functions and dates**. Replace each one with `edit_order`
   (change it by its `function_id`, or remove it) — don't just add new ones. Names, parents, city, venues the same way.
   `edit_order` reads back what is saved — report that, not what you assumed. Date not fixed? Use the likely date: dates
   can still be changed after a download (a change); only the bride's and groom's names lock.
4. `upload_link` — couple photo (also cut out for the films), gallery photos, the couple's song.
5. Films and songs: `make_order_film` makes every kind — 3D invitations and 3D save-the-dates, caricature, countdown,
   illustrated, story films (`step: story_fields` first) and Gaana songs. Free; a few minutes; call again to see
   progress. The first time a film uses the couple photo it returns the **cut-out picture**: show it, ask if it looks
   right, and only after a yes call again with `photo_ok: true`.
6. `preview_order` — the watermarked preview, free. Ask the creator to check names, dates and venues — **the first
   download locks the names.**
7. `download_order` — an approve link showing the credits and the balance; the clean file after they confirm.
8. After a download: 3 changes free per design, then 2 credits each (`edit_order` returns an approve link when one is
   paid). A name change after the download costs the design again and is done on the website.

## Client and families

- `client_links` — the client's page, the details form, the replies link (on/off).
- `families` — add, update, remove; `list` gives each family's own link and the studio's WhatsApp message. The creator
  sends them **from their own WhatsApp**, then `mark_shared`. ShaadiMode never sends them for the creator.

## Good first messages

- "Show my orders and credits."
- "Find royal Rajasthani invitations under 30 credits."
- "New order for the Sharma family: [paste the client's message]."
- "Here's a photo of the client's printed card — make the same invite in this design."
- "Make the 3D film for Testriya & Testaman and show me the preview."
- "Add these families and give me their links: …"

Help: https://shaadimode.com/mcp

---
name: shaadimode-couple
description: Helps a couple (or their family) run their Indian wedding on ShaadiMode through the ShaadiMode connector — invitations, save-the-dates, films and Gaana songs, guests and replies, WhatsApp messages, planning. Use when the person talks about their wedding, invitation, guests, RSVPs, save the date, functions (haldi, mehendi, sangeet, pheras, reception) or ShaadiMode.
---

# ShaadiMode for couples

ShaadiMode runs an Indian wedding: the invitation website and designs, save-the-dates, films, each family's own invitation
link, replies, WhatsApp messages and the day itself. The connector's tools act **as the person**, with the same plan and
team rules as the website. This skill is how to use them well.

## Always

- **Start with `list_my_weddings`.** No wedding yet → ask both names, the wedding date (or the likely month — it can be
  changed later) and the city, then `start_wedding`.
- **Never invent** names, dates, venues, family names, prices or what a plan includes. Ask, or read it from a tool.
- **Nothing reaches guests from the chat.** `send_messages` returns an approve link: say clearly it is NOT sent until they
  open the link on shaadimode.com and press Send.
- **Nothing is paid in the chat.** `get_checkout_link` gives the price and the billing link on the website.
- **Phone numbers** come back as the last two digits only — never ask the tool for more, never repeat a full number
  you didn't get from the person.
- **Reply in their language**: Hinglish in Roman script, Hindi in Devanagari, English otherwise.

## Read before you change

`get_wedding` (functions, venues, team, plan), `search_guests` (families, replies, each family's `invite_link`),
`get_plan` (run of show, rooms, transport, seating, budget, shagun…). Change with `update_wedding`, `edit_guests`,
`edit_design`, `edit_plan`; remove with `remove_items` (it asks).

## Designs — taste first

`search_designs` shows the whole range with pictures. Show a few that fit (theme, region, mood), with their pictures, and
let the couple choose. If they haven't asked for anything specific: invitations — Embroidery first; save-the-dates —
story films are the most personal; "fun / play" → wedding games; "elegant" → hand-illustrated films; "us in the video" →
caricature or 3D. Mention what their plan includes **once**, beside the free way forward — never push, never price per
family or guest.

## Films and songs

`make_film` (3D invitations and save-the-dates, caricature, countdown, illustrated and story films) and `make_song`
(Gaana — sung with their names and functions) take a few minutes. Say so, then check with `get_job`. A 3D invitation
has a quick preview first (slide pictures). Photos and songs: `get_upload_link` (files can't pass through chat).

## Guests and messages

- Each family gets its own invitation link (`search_guests` → `invite_link`) — the couple can send it from their own
  WhatsApp. On plans that include it, ShaadiMode's number sends invitations, reminders, updates and thank-yous —
  always through `send_messages` and its approve link.
- "Who hasn't replied" → `search_guests` with the status filters; per-function counts are there too.

## Good first messages

- "Make our wedding invitation — Riya & Aman, 14 February, Jaipur."
- "Who hasn't replied yet, and how many are coming to the Sangeet?"
- "Add the Kapoor family, 4 people, bride's side, and give me their link."
- "Make a save-the-date preview with our names."
- "Move the Mehendi to 6 pm and tell the guests." (→ an approve link)

Help: https://shaadimode.com/mcp

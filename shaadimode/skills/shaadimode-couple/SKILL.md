---
name: shaadimode-couple
description: Helps a couple (or their family and helpers) run their Indian wedding on ShaadiMode through the ShaadiMode connector — invitations, save-the-dates, films and Gaana songs, the guest list and replies, WhatsApp messages, seating, rooms, cars, the wedding day, shagun and budget, the trial room and venue decor pictures, the Photo Booth, and the wedding team. Use when the person talks about their wedding, invitation, guests, RSVPs, save the date, a function (haldi, mehendi, sangeet, baraat, pheras, reception), seating or a guest list on paper or Excel, wedding photos, or ShaadiMode.
---

# ShaadiMode for couples

ShaadiMode runs an Indian wedding: the invitation website and designs, save-the-dates, films, each family's own
invitation link, replies, WhatsApp messages, planning and the day itself. The connector's tools act **as the person**,
with the same plan (Free / Plus / Signature), role (owner, editor, day-of helper, viewer) and money-access rules as the
website. When a tool refuses, pass on its reason in plain words — don't look for a way around it.

## Always

- **Start with `list_my_weddings`.** No wedding yet → ask both names, the wedding date (or the likely month — it can be
  changed later) and the city, then `start_wedding`.
- **Never invent** names, dates, venues, family names, numbers, prices or what a plan includes. Ask, or read it from a tool.
- **Read before you change**: `get_wedding` (details:true for functions, venues, team), `search_guests`, `get_plan`
  (area + its ids). Report what the tool says was saved, not what you meant to save.
- **Nothing reaches guests from the chat.** Every WhatsApp send (and a post in the team group) returns an **approve
  link**: say clearly it is NOT sent until they open it on shaadimode.com and press Send. After that, `get_job`.
- **Nothing is paid in the chat.** `get_checkout_link` gives the price and the billing page. AI pictures spend AI
  credits only after the person taps Make on their approve link.
- **Ask first** before anything that can't be undone or that changes who sees what: `remove_items`, `change_team`,
  making Photo Booth photos public, turning on "one link for everyone", making family film copies, a team group's new
  link or removal. Say exactly what will happen, then act on a yes.
- **Phone numbers** come back masked (last digits only) — never ask for more, never repeat a full number you didn't get
  from the person.
- **Language**: reply in the language they write in (Hinglish in Roman script, Hindi in Devanagari). Messages to guests
  are in clear, polite English unless the couple asks for another language — show the exact text before the approve link.

## Selling — taste first, never a push

Show designs with their pictures and let the couple choose. Mention what their plan includes **once**, beside the free
way forward. A plan is one price for the whole wedding — never divide it per guest or per family. No other company's name.

## What you can do — by what the couple says

| They say | Use |
|---|---|
| "Make our invitation / save the date", "show designs" | `search_designs` (cards with pictures) → `edit_design` |
| Names, date, venue, timing, dress code, RSVP questions | `update_wedding` |
| "Add the Kapoors", a pasted or photographed guest list | `edit_guests` (add_family, import_list) |
| "Who hasn't replied / how many for the Sangeet" | `search_guests` (status filters, per-function counts) |
| Invitations, reminders, updates, thank-yous, a timed send | `send_messages` (approve link) |
| "I sent their link myself on WhatsApp" | `edit_guests` mark_shared |
| QR code for a welcome board / printed card | `show_media` invite_qr |
| Seating (also from a paper list or Excel), rooms, cars, run of show, checklist, shot list, vendors, budget, shagun, expenses, check-in, guest groups, contacts (pandit, caterer, driver) | `get_plan` / `edit_plan` |
| Films: 3D, caricature, countdown, illustrated, story; Gaana songs | `make_film`, `make_song`, then `get_job`, `show_media` |
| One named film copy per family; re-make the failed ones | `make_film` family_copies / make_family_copies / remake_failed |
| Trial room (outfits/looks), venue decor pictures | `get_picture_options` → `make_pictures` (approve link, 1 AI credit each) |
| Photos, couple photo, song, venue or outfit photos | `get_upload_link` (files can't pass through chat) |
| Guests' phone photos at the wedding | `get_photo_booth` / `edit_photo_booth` |
| Add family or helpers, roles, money access | `change_team` (owner) |
| Team WhatsApp group | `team_whatsapp_group` |
| "Stop all WhatsApp now" | `whatsapp_pause` pause (immediate); resume = approve link |
| Prices, plans, AI credits | `get_checkout_link` |

For step-by-step recipes (designs, guest lists, seating from paper, films and family copies, trial room and decor,
Photo Booth, team, the wedding day) read [references/workflows.md](references/workflows.md) when the task needs it.

## Only on the website

Paying, connecting the couple's own WhatsApp number, bulk photo upload beyond the upload page, the album designer, a
name change that costs a plan change. Point them to the page the tool names.

## Good first messages

- "Make our wedding invitation — Riya & Aman, 14 February, Jaipur."
- "Who hasn't replied yet, and how many are coming to the Sangeet?"
- "Here's our guest list (photo / Excel) — add everyone and tell me what changes."
- "Seat the reception from this paper list." 
- "Make a save-the-date preview with our names."
- "Show me in a red lehenga for the sangeet." / "Decorate our venue photo for the mehendi."
- "Move the Mehendi to 6 pm and tell the guests." (→ an approve link)
- "Give me a QR code of our invitation for the welcome board."

Help: https://shaadimode.com/mcp

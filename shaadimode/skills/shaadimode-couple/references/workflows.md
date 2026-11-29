# ShaadiMode — how to do each job well

Each recipe uses only the connector's tools. The tools enforce the plan, role and money rules; these steps are about
doing the job the way a careful wedding planner would. "Plus" / "Signature" = the plan that includes it.

## Contents

1. Designs: invitation and save the date
2. Guest list: one family, a pasted list, a photo or an Excel sheet
3. Sending, sharing and the QR code
4. Seating, including a paper list
5. Rooms, cars, run of show and the wedding day
6. Money: shagun, expenses, budget
7. Films, Gaana songs and family copies
8. Trial room and venue decor (AI pictures)
9. Photo Booth (guests' phone photos)
10. Team, helpers and WhatsApp

## 1. Designs

1. `search_designs` (branch invitations / save_the_dates; category_id e.g. embroidery, story-films, wedding-games,
   caricature, 3d-save-the-dates; feel e.g. 'Top pick', 'Devotional', 'Beach'; in_plan for "what comes with Plus?").
   The person sees picture cards — reply in one or two lines, don't list them again.
2. No preference given: invitations → Embroidery first; save-the-dates → story films are the most personal; "fun" →
   games; "elegant" → hand-illustrated films; "us in it" → caricature or 3D.
3. `edit_design` to use one. A Plus/Signature design on Free: say once what the plan includes and that the free design
   keeps working; `get_checkout_link` only if they ask.

## 2. Guest list

- **One family**: `edit_guests` add_family (name; seats, side, phone, group optional). The same name or phone already on
  the list is returned, not added twice. Then their `invite_link` is in `search_guests`.
- **Many families** (Plus): turn whatever they gave you into text — read a photo of a handwritten list yourself; for an
  Excel/CSV file read it with code and paste the rows as text. Then `edit_guests` import_list **without save** → show
  the preview: new families, families already on the list and exactly what would change, lines not understood, and the
  totals the tool gives (use its totals, don't add up yourself). Save only after a yes (`save: true`).
- Families already on the list are **updated, never wiped**: empty cells keep what's saved, nobody is removed, replies
  stay. If they don't want existing families touched: `update_existing: false`.
- Vendors and helpers (pandit, caterer, decorator, driver) are **not guests**: `edit_plan` area contacts, action save.
- Guest groups (`edit_plan` groups): put families in a group only as the couple says — never guess religion, caste or
  community from a surname.

## 3. Sending, sharing and the QR code

- `send_messages` prepares; the approve link sends. Show who gets it, how many, and the exact text first.
  send_invitations (Free: from their own WhatsApp — give each family's `invite_link` instead), send_update (only to
  families who said yes to updates), send_rsvp_form / send_day_links / schedule_* (Signature), send_room_details (Plus),
  send_thank_yous, send_team_message.
- The couple sent links **themselves** → `edit_guests` mark_shared {family_ids, card: invitation | save_the_date}, so
  those families stop showing as "not sent".
- **QR code** for a welcome board or printed card: `show_media` invite_qr (a picture in the chat + a 1-hour download
  link; the QR itself never expires). It works only while **"one link for everyone"** is on — the answer says which.
  Turning it on (`update_wedding` one_link_for_everyone: true) lets anyone with the link see the invitation: ask first.
- Something went out wrong → `whatsapp_pause` pause at once, then explain. Resuming needs their approve tap.

## 4. Seating (Plus)

- Every seating call needs the **function** (`event_id` = function_id from `get_wedding` details:true) — one seating
  plan per function.
- **From a paper list, a photo or a sheet**: `edit_plan` seating seat_from_list with every table and the names EXACTLY
  as written (don't tidy or guess). It previews: who sits where, names it couldn't place and why (not on the list / not
  coming to that function), too many people for the seats. Show that, ask about unclear names, then call again with
  `save: true` and `choices {"name as written": family_id}`.
- Otherwise: add_table, assign {tableId, householdId}, auto_seat (seats every family that's coming; VIP families at VIP
  tables first), set_vip (a FAMILY) vs update_table vip (a TABLE), set_hall / set_decor for the 3D hall view.

## 5. Rooms, cars, run of show, the day

- Rooms and cars (Plus): `get_plan` rooms / transport → `edit_plan` (add_rooms from the hotel's pasted list, assign,
  suggest → apply_suggestion; vehicles, pickups, shuttles). Telling families is send_messages send_room_details.
- Run of show, checklist, shot list, vendors/tasks, check-in (Signature). "Everything is 30 minutes late" →
  run_of_show delay {id, minutes, shiftFollowing: true}, then offer send_update to guests.
- No-login pages for drivers, the hotel desk or the venue team: share_links (Signature); door check-in: desk_link.
- "The wedding is over" → send_messages close_wedding_day (owner; cuts day-of links — explain before the link).

## 6. Money

Shagun, expenses and budget need **money access** (owner, or a member given it). Shagun entries → later
send_thank_yous. Never show money to someone the tool refuses.

## 7. Films, songs, family copies

- `make_film` preview (watermarked, any plan) → make_my_copy (included in Plus/Signature or a film bought on its own).
  3D invitations: quick preview = slide pictures first; never make the full film unless asked. Story films: preview
  gives the editable fields; pass story_values. A missing couple photo → `get_upload_link` couple_photo.
- `make_song` (Gaana with their names and functions; Plus 1 song, Signature 3; singing again past that spends AI credits).
- Films take minutes: say so, `get_job`, then `show_media` job_id.
- **A named copy for every family** (Plus): choose the film per guest group (`edit_plan` groups
  set_group_save_the_date_film) → `make_film` family_copies (ready vs held back and why — no phone, no group, no film
  chosen) → make_family_copies after a yes (it makes every ready family again) → if some fail, `remake_failed` makes
  only those groups. Nothing is sent to families by making copies.

## 8. Trial room and venue decor (AI credits)

1. `get_picture_options` feature trial_room or venue_decor — only its ids work; it shows the credit balance.
2. Missing photos → `get_upload_link` (trial_bride / trial_groom / trial_together / trial_outfit; venue_photo with the
   spot; decor_inspiration with function_id).
3. `make_pictures` (up to 4; 1 AI credit each) → tell them which pictures and how many credits → approve link. A failed
   picture gives its credit back. `get_job`, then `show_media` job_id. Change a decor picture: decor_change.
4. Low credits → `get_checkout_link` ai_credits, once.

## 9. Photo Booth

- `get_photo_booth` overview / photos (state to_check by default) / best / links / requests / guests / reels.
- States: To check, Public (every guest), Only people in it (Signature face match), Private (couple only), Hidden, Trash
  (7 days). Making photos public shows them to guests — name the photos and get a yes. "Pick the best" → view best,
  show them, then set_photos to public.
- add_photographer returns an upload link and PIN — nothing is sent; give them to the couple to pass on.
- Guest requests: answer_request done (hides the photo) or declined. Missions REPLACE the whole list (Signature).

## 10. Team, helpers, WhatsApp

- `change_team` (owner): invite_link is the main way (role editor / dayof / viewer; a day-of helper can be tied to one
  function); invite by email; change_role; set_member (label, money_access, question_approval, ends_on); remove.
  A family helper without email → send_messages invite_helper_by_whatsapp (Plus).
- `team_whatsapp_group` (Signature): status, create (empty group; people join by its link), new_link, post (approve
  link), remove. WhatsApp allows groups only on a number with Meta's green tick — if it refuses, say why and use
  send_messages send_team_message instead.
- `whatsapp_pause` status / pause / resume.

# Seat View: the build prompt

Secret Menu build 002. Paste the prompt below into Claude, fill in the parts in [brackets], and ask for one HTML file.
Live demo: https://getsecretmenu.ai/builds/seat-view/

---

Build a mobile-first ticket page where buyers see the view from their seat before they pay.
Deliver ONE self-contained HTML file (inline CSS and JavaScript, no frameworks).

Event: [Event name], [date and time], [venue name].
Sections with photos (file name, display name, one-line description, price per ticket, seats left, one tag):
- floor-a.jpg, Floor A, standing at the barrier, [$189], [12], Closest to the stage
- floor-b.jpg, Floor B, back half of the floor, [$129], [85], Big crowd energy
- s105.jpg, Section 105, lower tier side view, [$149], [31], Catwalk passes below
- s101.jpg, Section 101, lower tier dead centre, [$169], [24], Whole stage in view
- s210.jpg, Section 210, upper tier at the back, [$69], [140], Best price
- vip.jpg, VIP Suite, private suite with a bar, [$420], [2], Drinks included
All other sections are sold out.

Layout on a phone (360 x 640 must fit without scrolling):
1. A slim top bar: event name, date and venue, and a small "DEMO" chip if this is not a real sale.
2. The view photo of the selected section, 16:9, with the section name and description on the photo, a price tag, and a small label "AI-generated photo" if the photos are generated.
3. Three small chips: seats left, rows, the tag.
4. An arena map drawn in SVG: stage at the top with a glow, a catwalk, Floor A and Floor B in front of the stage, lower tier sections on both sides and behind the floor, upper tier sections at the edges, two VIP boxes next to the stage. Sections with photos are tappable; sold-out ones are grey.
5. A bottom bar: a ticket count stepper (1 to 8) and a button "Add 2 tickets · $338" that updates live.

Behaviour:
- Tapping a section crossfades the photo, updates name, price, chips and the button total, and highlights the section.
- Sections work with the keyboard (Enter and Space) and have aria labels.
- The buy button opens a ticket card: the photo of the chosen view at the top with the label "Your view", event, section, seats, quantity x price = total, and the line "Demo ticket, not valid for entry" if this is a demo. Escape and a Done button close it.
- Preload all photos so switching is instant.

Look: dark night background, one hot accent colour for the stage and the buy button, one warm accent for the selected section and prices, rounded corners, generous spacing. On a desktop, show the photo large on the left and the map with the buy bar on the right.

---

## Make the six view photos

Open file seat-view-image-prompts.md. You generate one arena photo first, then the same stage from six seats, using the first photo as a reference so the lights and the screen match.

Made by Secret Menu (@secretmenu.ai). Not affiliated with Anthropic or Higgsfield.

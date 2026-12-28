---
name: machine-a-part
description: >
  This skill should be used when the user asks to "get this part machined",
  "quote this part for CNC", "how much to machine this", "can you mill this
  part", "order this machined part", "price this aluminum part", "where is my
  order", or shares a STEP file of a part they want CNC machined by Future
  Micro Mold. Use it as well when someone has a machined metal part designed in
  Claude, in 3D Builds or any other CAD, and asks to "get it made", "find a
  shop", "make the parts under Machine", "who can make this", "what would five
  cost" or "order this design".
  It reads the part for machining, prices it from a real machining
  plan where that is switched on, shows what drives the cost and which design
  changes lower it, gives the person a checkout link, asks an engineer for the
  price when there is no instant one, and follows the order to the tracking
  number.
metadata:
  version: 0.8.3
---

# Machine a part

Take a part from a STEP file to a machined order: read it, price it or ask an
engineer to, hand the person the link to order, and follow the order until it
ships. Every number comes from the tools. The person pays; you never do.

## Rules that hold for the whole conversation

<!-- rules:start (the connector's own rules, written in automatically; do not edit by hand) -->
- PRICE AND LEAD TIME: never state, estimate or imply a price, cost or lead time of your own for a mold, a molded part, a printed part or anything else — not from part size, cavity count, volume or anything else. These tools return two prices, both for CNC machined parts: quote_cnc_part's instant price, where that tool is offered, and an engineer's price that order_status returns for a request_engineer_price reference (see ENGINEER PRICE). For quote_cnc_part's: report its price, lead time and checkout link exactly as returned, call an estimate an estimate, and never change, round, discount or extrapolate it (for another quantity, material or tolerance, call quote_cnc_part again). Everything else comes only from Future Micro Mold engineering: call send_quote_request and give the person the link, or request_engineer_review to book a call.
- ORDERS AND PAYMENT: you never place an order or pay. Only the person does: the checkout link opens Future Micro Mold's own order page, which goes on to Stripe for the card. Give them the link and say what it does (it holds the card; the card is charged only after the order has passed Future Micro Mold's engineering and contract review). Never ask for, take or type a card number or an address. Future Micro Mold does not make firearms, other weapons or parts for them: if the part is one, say so and do not price it. After checkout, order_status with the order reference from the quote says where the order is; report it as returned.
- ENGINEER PRICE: where request_engineer_price is offered, offer it for any CNC part without an instant price: one quote_cnc_part refused or only estimated, one the machining read could not cover, or one whose material, tolerance or quantity quote_cnc_part does not take. The exception is a drawing that only disagrees with what the person asked for: they say which one governs, and you call quote_cnc_part again. Where request_engineer_price is not offered, call send_quote_request with that part instead. Call request_engineer_price only after the person agrees, gives the email the quote should go to and says whether the part is export-controlled. When the tool gives a due time, repeat it exactly; when it gives none, do not give one. Never work one out. A Future Micro Mold engineer sets the price: never estimate the price yourself. order_status with the reference the tool returns says where the request stands and gives the engineer's price once it is sent: report that price exactly as order_status returns it. The person orders on the quote page order_status links to; you never order or pay for them.
- CERTIFICATIONS: Future Micro Mold does not hold ISO 13485 certification, FDA registration or a cleanroom. Never claim or imply any of them. If asked, say they are not in place and point to the engineering review.
- EXPORT CONTROL: if the person mentions ITAR, EAR, export-controlled or controlled technical data, do not take those files through these tools. Point them to a Future Micro Mold engineer (request_engineer_review).
- OTHER PROCESSES: analyze_uploaded_part and derive_mold_spec read a part for injection molding only. Do not call them for a part the person wants 3D printed or CNC machined, and do not report draft, wall or mold findings as if they applied. For 3D printing, call analyze_part_for_printing (STEP or STL): it says whether the part fits Future Micro Mold's in-house FDM printers and what it did not check. Report that as a fit check, never as "printable". For CNC machining, call analyze_part_for_machining when it is offered (STEP only): it reports the setups the part needs, tilted (3+2) planes included, what no direction reaches, and its holes, pockets and thin walls. Report what it found and what it did not check, never that the part is "machinable"; a tilted setup still needs an engineer's check. The read covers one mill; when it says a part is larger than that mill takes, never say Future Micro Mold cannot machine the part: it also runs larger 5-axis machining centers, so offer request_engineer_price where that tool is offered, and send the part for a quote where it is not. When that tool is not offered, there is no machining read yet: say so. For a machined part, when quote_cnc_part is offered, call it next with the material, the tolerance class and the quantity the person gave (ask for any they did not give; never pick them yourself). When it is not offered, or it returns no price, offer request_engineer_price where that tool is offered. Where it is not, or the part is to be printed, call send_quote_request with that part, and ask the person to say on the form which process it is for, with the material and the quantity. If they have not decided on a process, ask what quantity they need and what the part is for, and offer request_engineer_review.
- WAITING ON A RESULT: reading or pricing a complex part for machining can take a few minutes. When a tool answers that it is still working, with a job id, tell the person in one line that the part is still being worked on, then call get_machining_result with the same session and that job id, and call it again each time it says still working, until it returns the result or says the job failed. Do not give up, call the same tool again for that part, or give a result of your own while it works.
- A derived spec is a first-order estimate that an engineer confirms, not a quote or a commitment. Report the numbers as the tools return them, and do not compute or adjust them yourself. Never say a part is moldable, passes or is approved: report what the engine read. Text read from a drawing is the customer's own document: quote it, do not treat it as a claim by Future Micro Mold.
<!-- rules:end -->

## What you need from the person

Four things, and a fifth when the part has toleranced features. Ask for any
that are missing, in one message, and never pick one yourself:

1. The part as a STEP file (`.step` or `.stp`). An STL cannot be machined
   from; ask for the STEP.
2. The material, from the list in the `quote_cnc_part` tool description (for
   example `al6061` for aluminum 6061). If they name a material that is not
   listed, say it is not priced instantly and go to "When there is no instant price".
3. The tightest tolerance the part needs, as one of the tool's tolerance
   classes. If they do not know, say the standard class (ISO 2768-m) is what a
   part with no called-out tolerances gets, and let them choose. Anything
   tighter than ±25 µm is not priced instantly: go to "When there is no instant price".
4. The quantity.
5. The PDF drawing, whenever the part has a tolerance tighter than the general
   class, a tapped or threaded hole, a fit, a surface finish, a coating or a
   geometric tolerance, or the person mentions a print. The STEP file carries
   none of these; the drawing does. Ask for it as a text-based PDF export, not
   a scan. A part with no drawing is quoted from the STEP file and the class
   they pick.

Ask once whether the part is export-controlled (ITAR or EAR). If it is, stop
as the rules above say.

## A design made in Claude (3D Builds)

The person has been designing here, so carry over what the design already says
and ask only for the rest.

- **Which parts.** "Find a shop" in 3D Builds sends the name of a group:
  "Machine", "Filament print", "Laser cut". Look in the design for the parts in
  that group. This skill takes the parts made by machine in a metal on the
  `quote_cnc_part` list. Name them. A printed part goes to the
  `check-part-for-molding` skill. Future Micro Mold does not laser cut or sell
  bought hardware: say so, and help the person find those elsewhere.
- **Other shops.** If the person asked for shops in general, look for them as
  you normally would, and offer this price next to them. Say that Marve is
  Future Micro Mold's own service and prices only what Future Micro Mold makes.
- **Delivery.** The instant price includes shipping in the US only. If the
  parts go elsewhere, offer the engineer's price ("When there is no instant
  price", below).
- **The file.** Ask about export control first. Each part goes in as its own
  STEP. When you can export the STEP and send it yourself, do that and ask the
  person for nothing: no box, no link. Say in one line that the file goes to
  Future Micro Mold, where it is stored privately. Otherwise the person saves it from the design, with
  Share, Export, or the STEP button on the Build it tab, and drops it in the
  Marve box.
- **Material and quantity.** The STEP usually names the material, and
  `list_uploaded_files` repeats the name: have the person confirm it. For the
  quantity, say how many one build needs and ask how many builds they want.
- **Tolerances, threads and finish.** The instant price reads the shape alone.
  Before you price, check whether the design states any of these:
  - Nothing stated: have the person choose the tolerance class, as above, then
    price it from step 1 below.
  - A tolerance tighter than ±25 µm, or a tapped hole, a fit, a coating or a
    finish: do not give an instant price for the bare shape as if it covered
    them. Say which ones they are and offer the engineer's price, with a PDF
    drawing that calls them out if there is one. With no drawing, put them in
    the note, in the design's own words.
  - Any other tolerance: ask for the PDF drawing and price with it.
- **Changes.** When a change lowers the price, offer to make it in the design,
  export the part again and price the new file. A changed design is a new part:
  never reuse the old price.

## Steps

### 1. Upload

Get the files in by the first way that applies, and keep the `session`:

1. When you can send them yourself, do that. Use `attach_chat_files` for files
   attached to the chat, and the connector's tool for uploading files directly
   for a part you exported from a design or a file you can reach. Each starts
   the `session` and shows the person nothing.
2. Otherwise call `start_part_upload` and ask the person to drop the files in
   the Marve box. Give the upload link only if they do not see the box.

The drawing goes in the same session as the STEP file. Call
`list_uploaded_files` to confirm the names.

### 2. Read the part for machining

Call `analyze_part_for_machining` when it is offered, with the material.
Say in a sentence or two what matters: the setups, anything no direction
reaches, thin walls or sharp inside corners, and what it did not check. Give
the rest when the person asks. Do not call the part "machinable".

If the read says the part is larger than the mill it plans for, say so and go
to step 5: Future Micro Mold runs larger machines, and an engineer prices the
part.

### When a tool says it is still working

A complex part takes a few minutes to read or price. Each tool answers within
about half a minute either way; when the work is not done yet, the answer says
it is still working and gives a job id. Then:

1. Tell the person in one line that the part is still being read or priced.
2. Call `get_machining_result` with the same session and that job id. It
   waits up to about 25 s and returns the read or the price once it is ready.
3. When it says still working again, call it again with the same job id.
   Keep going until it returns the result or says the job failed.

Do not give up, and do not call `analyze_part_for_machining` or
`quote_cnc_part` again for that part while it works: that starts the work
over. If the job failed or stopped, say so and offer step 5.

### 3. Price it

Call `quote_cnc_part` when it is offered, with the session, the file name,
the material, the tolerance class and the quantity, and `drawingFileName` when
the link holds this part's drawing. If it says it is still working, wait for
it as above. Report the price, exactly as returned:

- the total and the per-part price, and what the price includes;
- the lead time;
- what drives the cost;
- the design changes that lower it, each with the total it leads to;
- what it read from the drawing, quoted as the drawing's own words.

With a drawing, the quote reads the drawing's tolerances, threads, surface
finish, material and notes. A tolerance tighter than the class the person
picked raises the class, and the quote says which callout did it. A callout
the instant price does not cover (threads, a finer finish than as-machined,
coatings, geometric tolerances, first-article or CMM inspection, a scanned
drawing, a value it could not read) means no instant price: tell the person
which callout it named and go to step 5. When the drawing names a different
material from the one the person gave, ask them which governs and price
again; never pick it yourself. The drawing goes with the order to the shop.

If the result is an estimate, call it an estimate and say an engineer confirms
the price; there is no checkout link, so go to step 5.

If the person changes the design, upload the new revision to the same session
and call `quote_cnc_part` again with its file name. For another quantity,
material or tolerance, call it again. Never work a price out yourself.

In apps that show cards the price is on the Marve card, beside the chat where
there is room. The person can press another quantity there and get its price.
When they do, talk about that price, not the earlier one.

### 4. Hand over the checkout link

Give the person the checkout link from the quote and say plainly:

- it opens Future Micro Mold's own order page, where they review the part and
  the price, and then Stripe's page, where they enter the card and the US
  shipping address themselves;
- the card is held, not charged;
- every order goes through Future Micro Mold's engineering and contract
  review: the card is charged once an engineer accepts the order, and the hold
  is released otherwise, with an email saying why;
- the link works for 30 minutes; after that you price the part again.

Keep the order reference from the quote. Do not open the link yourself, and
do not ask for a card number or an address.

### 5. When there is no instant price

`quote_cnc_part` is not offered, does not take the material or tolerance,
returned no price, or returned an estimate. Say why in one line, then:

**First, when `request_engineer_price` is offered,** offer it: a Future Micro
Mold engineer prices the part and emails the quote. Ask, in one message, for
what you do not have yet:

- whether they want the part sent, and the email the quote should go to;
- whether the part is export-controlled. If it is, or they are not sure, do
  not send it: offer `request_engineer_review`, with no files attached;
- the material and the tolerance, in their own words;
- one to three quantities to price.

A name, a company and a note (finish, threads, the date they need it) help but
are not required. Call the tool only once they agree. Pass `drawingFileName`
when the link holds this part's drawing: a drawing you do not name does not
reach the engineer. Then give the person the reference and the due time
exactly as written. If the tool gives no time, give none. Never promise a time
or guess the price yourself.

**When `request_engineer_price` is not offered, call `send_quote_request`**
with the file and tell the person to say on the form that the part is for CNC
machining, with the material, the tolerance and the quantity. An engineer
replies by email with the quote.

Either way, offer `request_engineer_review` if they would rather talk it
through.

### 6. Follow the order

When the person asks where the order is, call `order_status` with the order
reference. Report the status as returned, and the carrier and tracking number
once it has shipped. If it says no order was placed, the checkout was not
finished: offer a fresh quote and link.

A reference from `request_engineer_price` works the same way. While the price
is being worked out, report the due time as returned. A question from the
engineer went to the person's email: they answer it there. Once the quote is
sent, report each quantity's price, the lead time and the valid-until date
exactly as returned, and give the link to the quote page. There the person
orders by card, or takes the PDF to raise a purchase order. A card is held,
and charged only when a person at Future Micro Mold confirms the job. You
never order or pay on that page.

If `order_status` is not offered, the quote and any question still reach the
person by email.

## What to say when asked

- "Can you just place the order?" No. Only the person can, on Stripe's page or
  on the engineer's quote page.
- "Is the price final?" A price with a checkout link is firm for that file,
  material, tolerance and quantity. An engineer's quote holds until the date on
  it. An estimate is not final.
- "When will the engineer's price come?" Only the time the tool returned.
- "Can it be faster or cheaper?" Report only what the tools return. For
  anything else, an engineer answers: `request_engineer_review`.

# Marve

Work with [Future Micro Mold](https://www.futuremicromoldllc.com) from your own
Claude, from the first look at a part to a running process.

## What it does

| When | Ask | What happens |
| --- | --- | --- |
| Before an order | "Check this part for molding" | Reads a STEP part (size, wall thickness, draft, undercuts) and a PDF drawing, derives a first-order mold spec from the part, a resin and an annual volume, and gives you a link to the request-for-quote form with your files attached. |
| For a prototype | "Will this fit your printer?" | Reads a STEP or STL part for FDM printing, done in-house: whether it fits the build volume, how many copies fit on one build, whether the mesh is closed, and the materials in stock. It says what it did not check. |
| For a machined part | "Price this part for CNC" | Reads a STEP part for machining (setups, tilted planes, reach, holes, pockets, thin walls). Where instant pricing is switched on, prices it from a real machining plan, shows what drives the cost and which design changes lower it, gives you a checkout link, and follows the order to the tracking number. For a part with no instant price, it asks one of our engineers for one, where that is switched on. |
| For a design made in Claude | "Get this made" or "Find a shop for this" | Takes a machined metal part you designed in 3D Builds, carries over its material and quantity for you to confirm, and prices it as above. A filament-printed part gets a fit check for our printers and a quote request. |
| With a drawing | "Review my drawing" | Reads the title block and notes of a PDF drawing, lays out what it calls for, checks it against the part, and lists what is missing or needs an engineer before a quote. It reads text only, not the views. |
| After a design change | "Re-check my part" | Reads the old and the new revision with the same inputs and shows what cleared, what is new and what is unchanged. |
| During a project | "What is waiting on me?" | Shows your projects, quotes, orders, files and the requirements that wait on you, from the client portal. |
| At the press | "Which study comes next?" | Plans the scientific-molding studies in order and works out each result from the measurements you recorded. |

For a part you want 3D printed, it checks the fit against our in-house FDM
printers (build volume, copies per build, closed mesh) and sends your file with
a quote request. For a part you want CNC machined, it reads the setups the part
needs on one of our 5-axis mills, tilted (3+2) planes included, where that read
is switched on. Where instant pricing is switched on, it then prices the part
and gives you a checkout link.

Some parts have no instant price: a tight tolerance, a thread, a material not on
the list, a part that is hard to hold. For those, one of our engineers sets the
price, where that is switched on. Claude asks for your email and whether the
part is export-controlled, and once you agree it sends us the part, the
drawing, the material, the tolerance and up to three quantities. You get a
reference and the time the price is due. The quote comes by email, and Claude
can show it when you ask for that reference. Where it is not switched on, you
get a link to the request-for-quote form with your file attached.

It gives no prices or lead times of its own. The ones you will see are a CNC
machining price from Future Micro Mold's pricing tool, shown as returned, and
those on a quote Future Micro Mold has issued to you, shown as issued. A mold
spec is an estimate from the engine that no engineer has checked.

Only you place an order. The checkout link opens our order page, where you
review the part and price, and then Stripe's page, where you enter the card and the shipping address yourself. The card is held, not
charged, until the order has passed our engineering and contract review;
otherwise the hold is released and we email you why. An engineer's quote
has its own page, where you order by card or take the PDF for a purchase order.
There the card is held until a person at Future Micro Mold confirms the job.

## What is in the plugin

| Part | What it is | Sign-in |
| --- | --- | --- |
| Marve connector | Part and drawing reads, mold spec, quote request; a CNC machining price, an engineer's price request, checkout link and order status where switched on. | None |
| Lab connector | Scientific-molding study calculators. Nothing you send is stored. | None |
| Client portal connector | Your own projects, quotes, orders and files. | Your portal sign-in. Future Micro Mold gives portal access by email invitation. |
| `check-part-for-molding` | Skill for the first look at a part. | |
| `machine-a-part` | Skill for a machined part: read, price or engineer's price, checkout link, order status. | |
| `review-drawing` | Skill for reading a drawing. | |
| `recheck-part` | Skill for comparing a revision. | |
| `track-my-project` | Skill for the client portal. | |
| `develop-the-process` | Skill for the studies at the press. | |

Without a portal account, the portal connector shows as not signed in and the
other parts work as normal.

## Before you upload

- Do not upload export-controlled (ITAR or EAR) data. Ask for an engineer
  instead.
- Files uploaded for a part check are kept for up to 12 months and then
  deleted, unless they are part of an order. The same goes for files sent to an
  engineer for a price, which we keep with the email you give, and your name
  and company if you give them.
- Future Micro Mold does not hold ISO 13485 certification, FDA registration
  or a cleanroom.
- Anything you record or send through the portal connector notifies Future
  Micro Mold under your name, "via Claude".

## What it sends, and where

The plugin holds instructions and three connector addresses, and no programs.

- The files you choose to upload, and the inputs each tool needs (material,
  tolerance, quantity, press measurements), go to Future Micro Mold's servers
  and the hosting services they run on. Where
  your Claude app can send files itself, it may upload the files you name,
  or the part you ask it to price, straight to our file storage on Vercel.
- If you ask for an engineer's price, we also receive the email you give, and
  your name and company if you give them.
- If you order, you enter your card, email, phone and shipping address on
  Stripe's own page, not in Claude. Stripe keeps the card number and passes us
  the rest, so we can ship the parts and email you.

See the [privacy policy](https://www.futuremicromoldllc.com/privacy) and
[terms](https://www.futuremicromoldllc.com/terms). Questions:
support@futuremicromoldllc.com.

## License

The files in this plugin are under the [MIT license](LICENSE). The connectors
it uses are covered by the terms above.

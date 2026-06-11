# LocalBusiness structured data

A listing page describes one business, and the structured data that fits it is LocalBusiness. This is a machine-readable statement of the business's identity, location, contact details, and hours, placed in the page so engines can read the facts directly rather than parsing them out of prose. The template is in `templates/localbusiness.json`.

## What it states

The LocalBusiness data states the essentials: the business name, its address broken into parts, its phone, its location coordinates, its hours of operation, the kind of business it is, and a link to its page. Each field has a defined meaning, so an engine reading it knows that this string is the street address and that one is the opening time, with no inference required.

## Use the most specific type that fits

LocalBusiness has more specific subtypes for particular kinds of business, such as a restaurant, a store, or a professional service. Where a specific subtype fits the business, use it, because a more specific type tells the engine more. Where none fits cleanly, the general LocalBusiness type is the safe default. The template uses the general type; change it to a specific subtype when one applies.

## Fill what is true, omit what is not

Include the fields you can state accurately and leave out the ones you cannot. An empty or guessed value is worse than an absent one, because it can be wrong. Hours you are unsure of, a coordinate you have not verified, a field that does not apply: omit them rather than inventing them. The structured data should contain only facts you stand behind.

## Match the visible page exactly

Every value in the structured data should correspond to something a visitor can see on the listing page. The name, address, phone, and hours in the data match the name, address, phone, and hours displayed. This is the NAP consistency rule applied at the page level, and it is what keeps the structured data trustworthy rather than contradictory.

## Validate before you trust it

Structured data with a syntax error or a misused field may be ignored entirely. After filling the template, validate it with a structured-data testing tool before relying on it. Validation catches the missing comma, the wrong field name, and the misplaced value that would otherwise make the whole block useless. Treat validation as a required step, not an optional one.

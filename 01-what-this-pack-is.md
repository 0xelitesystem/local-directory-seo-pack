# What this pack is

A local directory is a structured collection of business listings, and its job is to be the clearest answer to "what businesses are there for X in this place." This pack treats the directory as three levels of page, each with a structured-data type that fits it, joined by consistent information and internal links.

## The three levels

A directory has a homepage at the top, category pages in the middle, and listing pages at the bottom. The homepage introduces the directory and links to the categories. A category page lists the businesses in one grouping, such as a type of service or a neighborhood. A listing page is the detailed page for a single business. Each level answers a different question, and each gets structured data that states what it is.

## The structured data that fits each level

A listing page describes one business, so it uses LocalBusiness structured data with that business's details. A category or directory page presents an ordered set of items, so it uses an ItemList that points at the listings. Every page benefits from a BreadcrumbList that states where it sits in the hierarchy. Matching the structured-data type to the page's role is what lets a search or answer engine understand the directory's shape rather than guessing.

## Why this beats a pile of pages

A directory built as just many pages with no structure forces engines to infer everything. A directory built on this model tells them directly: this page is a business with this address and these hours, this page is a list of those businesses, and here is how the pages nest. The structure turns a collection of pages into a machine-readable map of local businesses, which is exactly what answer engines need to cite you when someone asks a local question.

## How this pack differs from a generic schema snippet

A single schema snippet marks up one page. This pack is about the directory as a system: the consistency rules that keep details matching across hundreds of listings, the page patterns that make categories and listings coherent, the internal linking that ties the levels together, and the templates for each structured-data type. It is the kit for the whole directory, not one tag.

# Internal linking

Internal links tie the three levels of the directory into a structure that engines can follow and that distributes importance sensibly. The homepage links down to categories, categories link down to listings, listings link back up, and breadcrumbs state the path. Good linking turns a set of pages into a navigable whole.

## Link down through the hierarchy

The homepage should link to every category page, and each category page should link to every listing it contains. These downward links are how an engine discovers all the pages and understands which pages belong under which. A listing that no category links to is hard to find and reads as an orphan. Make sure every listing is reachable by following links down from the homepage.

## Link back up with breadcrumbs

Every category and listing page should carry a breadcrumb that names the path back to the homepage, and back that breadcrumb with BreadcrumbList structured data. The breadcrumb tells a visitor where they are and tells an engine the page's place in the hierarchy explicitly. The template is in `templates/breadcrumb.json`. Breadcrumbs are a small addition that adds clear structural context to every deep page.

## Use descriptive link text

Link text should describe the destination, such as the category name or the business name, rather than a vague phrase. Descriptive link text helps engines understand what they will find at the other end and helps visitors choose where to go. A directory full of meaningful link text is easier to read at every level than one full of generic links.

## Keep related listings connected

Where it genuinely helps a visitor, link related listings or related categories to each other, for example businesses of the same type in nearby areas. These lateral links can aid navigation, but they should be real relationships, not links added only to manufacture connections. Useful links serve the visitor first; links that exist only to game structure tend to read as noise.

## Avoid dead ends and loops to nowhere

Every page should offer a clear way onward or back: a listing links up to its category and out to the business, a category links to its listings and back to the homepage. Avoid pages that trap a visitor or an engine with no meaningful link out. A directory that always offers a sensible next step is one that both people and engines can traverse fully.

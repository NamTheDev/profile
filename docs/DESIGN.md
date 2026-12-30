# Profile design and implementation

Profile uses locally vendored, unmodified Bootstrap 6.0.0-alpha.2 CSS. Load order is bootstrap.min.css, shell.css, style.css. Preserve the vendor stylesheet and license notices.

The site uses Bootstrap’s stock dark palette and system typography with a fluid reading column, left page navigation and right table of contents. The Profile header marquee uses native scrolling: native wheel and touch scrolling are never cancelled, automatic motion pauses on hover or keyboard focus, and the reduced-motion preference shows the original links as a static wrap. Bootstrap utilities handle spacing and alignment; local CSS scopes ticker layout and the edge mask to the header.

Native Bootstrap utilities cover flex alignment, spacing where suitable, borders, controls, rounding, typography and rendered Markdown tables/images. Local CSS owns the three-column grid, responsive rails, article typography and marquee. No Bootstrap JavaScript is needed. Profile remains a static site with its existing Markdown rendering and navigation. The contents rail and mobile contents disclosure share a nested heading-based list (H2–H6). Branches are expanded by default and use native HTML details/summary disclosure with Bootstrap utilities for spacing, nesting, typography, borders and active states. Top-level links use Bootstrap's fg-success utility, with the stock semantic success color. Do not add tree-specific CSS or dependencies; section links retain their original anchors. Bootstrap 6 requires current browsers (Chrome/Edge 138+, Firefox 147+, Safari 26+).

The service worker precaches the local stylesheets and only clears its own versioned caches. The existing external Markdown libraries remain unchanged; full offline rendering still depends on those resources being available in the browser cache.

## Verification

GitHub Actions runs syntax checks, cache and manifest tests, plus browser verification for desktop and mobile layouts, navigation, native controls and reduced motion.

The stock dark theme is declared in the HTML, including the native dark color scheme and Dark Reader’s Dynamic-mode opt-out. There is no alternate light or system theme. The Open issues links and visible page or index loading errors use Bootstrap’s semantic danger palette; normal links, the Markdown catalogue fallback and warnings keep their usual colors.

## Bootstrap-first styling

Minimize custom CSS. The local stylesheet retains only application-specific exceptions: fluid three-column reading geometry, responsive navigation rail and drawer, marquee animation, and small Markdown reading adjustments. Use existing Bootstrap utilities in markup for generic spacing, sizing, borders and color.

## Editorial style

Write descriptions in neutral third-person, encyclopedic prose. Preserve Nam's original personal statements and first-person language verbatim as Markdown block quotations, with italic text inside double quotation marks: `> *"Original statement."*`. Use attribution only when necessary to establish who is speaking; surrounding section context can supply it. Avoid formulaic quotation introductions (such as "Nam describes himself as"), redundant navigation prompts, conversational transitions and sentences that merely introduce lists. Prefer direct factual descriptions, meaningful links and concise article leads. Apply the same treatment to direct statements by collaborative projects; never present generated or paraphrased text as the author's own words. Do not add first-person statements on the author's behalf.

## Project content and catalogue

The Projects lead remains in pages/PROJECTS.md. The manifest's ordered parts array assembles category headings and individual project Markdown files under pages/projects/creative-works and software into one article. Archived Markdown remains in the repository but is not included in the active manifest. Active section anchors and table of contents are preserved. Add a file and register it in manifest.json when expanding the article. When synchronizing repositories, update the source list, metadata snapshot, Markdown fragments and header links together. Move archived software descriptions to the historical folder and remove them from the active manifest and header. Remove references to deleted repositories; Git retains their previous articles.

data/sources.json holds public channel and repository identifiers. data/catalogue.json holds a portable metadata snapshot; js/projects.js renders native Bootstrap repository cards with clickable GitHub statistics, navigation and compact 320px-wide responsive Open Graph images. Repository cards use Bootstrap w-100, min-w-0 and bg-1 within a responsive article grid and use the stock Bootstrap surface treatment shared with blockquotes. YouTube sections display every captured upload as a linked 304 × 171px thumbnail, title and publication date; no channel cards or large players. A narrowly scoped thumbnail width cap preserves text space in responsive rows. No client-side API credentials. The browser reads the deployed metadata snapshot alongside its matching Markdown and manifest. No interactive app iframes or unreliable Facebook embeds. Markdown sanitization remains unchanged.

Channel metadata may be captured by the official API but is not displayed as a separate card. Do not invent video titles or statistics. Original source links are retained in Markdown.

The Refresh project catalogue workflow runs daily and on source changes or manual dispatch. It updates repository metadata from the public GitHub REST API. Without a YouTube API key it reads public Atom feeds (recent uploads only) and replaces the list on each successful refresh; with the optional repository Actions secret `YOUTUBE_API_KEY` it uses the official YouTube Data API and paginates through the uploads playlist to collect all available public uploads and channel statistics. Failed sources retain existing records. The workflow reports partial failures and commits successful updates. No API key is exposed to the browser. Successful refreshes replace each channel's video list, removing entries no longer returned by YouTube. RSS mode shows only the current feed window; API mode supports complete public upload pagination. If a request fails, the last successful snapshot is retained rather than erased.

The reading shell spans the viewport without a centered maximum width. The center column grows between the existing navigation rails; A single full-width outer wrapper provides responsive horizontal padding and bottom spacing using Bootstrap utilities. The header and content grid share its inset; the grid uses a Bootstrap gap for column separation, with no individual horizontal padding on the rails or reading pane. The mobile drawer retains its own internal padding because it is a fixed overlay. Paragraphs and lists use the available width, while quotations and repository cards remain compact.

## Bandcamp players

The Music section renders two official Bandcamp track players, using artist-supplied track IDs in `js/projects.js`: May The War End and My Time. Each uses the supplied large player with small artwork, no tracklist, 640px preferred width, 120px height, responsive Bootstrap max-width and border utilities, and Bandcamp dark background (`333333`) and blue link (`0f91ff`) colors. The players appear before YouTube uploads; no autoplay, automated scraping, separate catalogue or custom CSS. The artist profile link remains in the Markdown article. Browser tests intercept the external iframe to verify markup and responsive sizing without depending on third-party availability.

## Website metadata

The static HTML head identifies the website as namchill235 — Personal Archive, with the description "A personal archive of namchill235.", author attribution, white browser theme color, canonical URL, Open Graph fields, X summary-large-image card and linked Schema.org WebSite, ProfilePage and Person records. The original favicon and Apple touch icon remain assets/icon.png. The social preview uses the artist-supplied banner, center-cropped and resized to a 1200 × 630 JPEG (quality 95, no chroma subsampling) at assets/social-preview.jpg; metadata dimensions and MIME type match the file. All social metadata is available before JavaScript executes. About and Projects are query-based views of a single canonical website, so sitemap.xml lists the canonical root only. No invented X handles, redundant index directives, PWA conversion or subdirectory robots.txt. Browser tests verify the tags, structured data, decoded banner dimensions and sitemap.

The header brand is noninteractive text; navigation is provided by the page links.

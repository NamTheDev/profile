# Profile design and implementation

Profile uses the same locally vendored Bootstrap 6.0.0-alpha.2 CSS and local design configuration as the now-retired Keep and Clipboard projects. Load order is bootstrap.min.css, config.css, shell.css, style.css. Maintain config.css locally; do not edit the vendor stylesheet. Preserve all license notices.

The site intentionally retains its original reading identity: Source Sans 3, larger article typography, Lavender links and neutral text headings, dark Catppuccin Mocha, fluid full-width reading column, left page navigation and right table of contents. These are local exceptions to the generic app defaults. The scrolling header uses the same standalone marquee as Docs. Manual horizontal input wraps infinitely in both directions, including with reduced motion enabled. Native scroll buffers cover physical endpoints, hover and keyboard focus pause automatic movement, and mouse exit resumes from the manual position. Bootstrap utilities handle link spacing, alignment and overflow; local CSS only handles the ticker's sizing, hidden scrollbars and mask.

Native Bootstrap utilities cover flex alignment, spacing where suitable, borders, controls, rounding, typography and rendered Markdown tables/images. Local CSS owns the three-column grid, responsive rails, article typography and marquee. No Bootstrap JavaScript is needed. Profile remains a static site with its existing Markdown rendering and navigation. The contents rail and mobile contents disclosure share a nested heading-based list (H2–H6). Branches are expanded by default and use native HTML details/summary disclosure with Bootstrap utilities for spacing, nesting, typography, borders and active states. Top-level links use Bootstrap's fg-success utility, mapped to the semantic success color through the Bootstrap success foreground token. Do not add tree-specific CSS or dependencies; section links retain their original anchors. Bootstrap 6 requires current browsers (Chrome/Edge 138+, Firefox 147+, Safari 26+).

The service worker precaches the local stylesheets and only clears its own versioned caches. The existing external Markdown libraries and font delivery remain unchanged; full offline rendering still depends on those resources being available in the browser cache.

## Verification

GitHub Actions runs syntax checks, cache and manifest tests, plus browser verification for desktop and mobile layouts, navigation, native controls and reduced motion.

The fixed dark theme is advertised through the color-scheme meta element, the root CSS color-scheme property and data-bs-theme. Do not disable browser extensions with a lock.

## Bootstrap-first styling

Minimize custom CSS. The local stylesheet retains only application-specific exceptions: fluid three-column reading geometry, responsive navigation rail and drawer, marquee animation, Markdown article typography and link behavior, and configuration overrides required by Profile's established visual identity. Use existing Bootstrap utilities in markup for generic spacing, sizing, borders and color.

## Editorial style

Write descriptions in neutral third-person, encyclopedic prose. Preserve Nam's original personal statements and first-person language verbatim as Markdown block quotations, with italic text inside double quotation marks: `> *"Original statement."*`. Use attribution only when necessary to establish who is speaking; surrounding section context can supply it. Avoid formulaic quotation introductions (such as "Nam describes himself as"), redundant navigation prompts, conversational transitions and sentences that merely introduce lists. Prefer direct factual descriptions, meaningful links and concise article leads. Apply the same treatment to direct statements by collaborative projects; never present generated or paraphrased text as the author's own words. Do not add first-person statements on the author's behalf.

## Project content and catalogue

The Projects lead remains in pages/PROJECTS.md. The manifest's ordered parts array assembles category headings and individual project Markdown files under pages/projects/creative-works and software into one article. Archived Markdown remains in the repository but is not included in the active manifest. Active section anchors and table of contents are preserved. Add a file and register it in manifest.json when expanding the article.

data/sources.json holds public channel and repository identifiers. data/catalogue.json holds a portable metadata snapshot; js/projects.js renders native Bootstrap repository cards with clickable GitHub statistics, navigation and compact 320px-wide responsive Open Graph images. Repository cards use Bootstrap w-100, min-w-0 and bg-1 within a responsive article grid and use the Catppuccin Mocha Mantle surface shared with blockquotes. YouTube sections display every captured upload as a linked 304 × 171px thumbnail, title and publication date; no channel cards or large players. A narrowly scoped thumbnail width cap preserves text space in responsive rows. No client-side API credentials. The browser reads the public main-branch snapshot when reachable and falls back to the deployed copy. No interactive app iframes or unreliable Facebook embeds. Markdown sanitization remains unchanged.

Channel metadata may be captured by the official API but is not displayed as a separate card. Do not invent video titles or statistics. Original source links are retained in Markdown.

The Refresh project catalogue workflow runs daily and on source changes or manual dispatch. It updates repository metadata from the public GitHub REST API. Without a YouTube API key it reads public Atom feeds (recent uploads only) and replaces the list on each successful refresh; with the optional repository Actions secret `YOUTUBE_API_KEY` it uses the official YouTube Data API and paginates through the uploads playlist to collect all available public uploads and channel statistics. Failed sources retain existing records. The workflow reports partial failures and commits successful updates. No API key is exposed to the browser. Successful refreshes replace each channel's video list, removing entries no longer returned by YouTube. RSS mode shows only the current feed window; API mode supports complete public upload pagination. If a request fails, the last successful snapshot is retained rather than erased.

The reading shell spans the viewport without a centered maximum width. The center column grows between the existing navigation rails; A single full-width outer wrapper provides responsive horizontal padding and bottom spacing using Bootstrap utilities. The header and content grid share its inset; the grid uses a Bootstrap gap for column separation, with no individual horizontal padding on the rails or reading pane. The mobile drawer retains its own internal padding because it is a fixed overlay. Paragraphs and lists use the available width, while quotations and repository cards remain compact.

## Bandcamp players

The Music section renders two official Bandcamp track players, using artist-supplied track IDs in `js/projects.js`: May The War End and My Time. Each uses the supplied large player with small artwork, no tracklist, 640px preferred width, 120px height, responsive Bootstrap max-width and border utilities, and Bandcamp dark background (`333333`) and blue link (`0f91ff`) colors. The players appear before YouTube uploads; no autoplay, automated scraping, separate catalogue or custom CSS. The artist profile link remains in the Markdown article. Browser tests intercept the external iframe to verify markup and responsive sizing without depending on third-party availability.

## Website metadata

The static HTML head identifies the website as Nam — Personal Archive, with the description "A personal archive of Nam.", author attribution, dark theme color, canonical URL, Open Graph fields, X summary-large-image card and linked Schema.org WebSite, ProfilePage and Person records. The original favicon and Apple touch icon remain assets/icon.png. The social preview uses the artist-supplied banner, center-cropped and resized to a 1200 × 630 JPEG (quality 95, no chroma subsampling) at assets/social-preview.jpg; metadata dimensions and MIME type match the file. All social metadata is available before JavaScript executes. About and Projects are query-based views of a single canonical website, so sitemap.xml lists the canonical root only. No invented X handles, redundant index directives, PWA conversion or subdirectory robots.txt. Browser tests verify the tags, structured data, decoded banner dimensions and sitemap.

The header brand is noninteractive text; navigation is provided by the page links.

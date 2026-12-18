# Sizer visual refresh

The homepage is the visual reference for the remaining site. The goal is a cohesive, premium travel utility with the clarity of a measurement instrument and the restraint of an editorial publication.

## Design direction

- Instrument Sans for interface text and headlines, Instrument Serif for prominent numeric highlights, IBM Plex Mono for dimensions and technical data.
- Warm ivory, dark ink, fine neutral rules, generous whitespace, and a small rust-colored brand accent.
- Deep blue for actions and the established verdict colors for fit status.
- Use the homepage's editorial catalogue treatment and existing luggage silhouettes. Individual product photography is outside this refresh.
- Prefer open layouts and fine separators. Retain bordered surfaces where they help group controls or explain a result.
- Use confident, natural consumer language, with exact terminology for baggage rules and source limitations.

## Rollout

### 1. Shared foundations

**Files:** Base.astro, Header.astro, Footer.astro, app.css, home.css.

- Extract the homepage's typography, palette, spacing, wordmark, navigation and footer into shared design tokens and components.
- Make the header and footer consistent on every route, including mobile.
- Keep the centered navigation, responsive two-row mobile header, unit control and focused keyboard states.
- Establish a consistent display-heading scale and readable prose widths. Retain a denser layout in data tables and interactive forms.

**Acceptance:** Every navigation and footer destination works, active navigation is visible, and the metric/imperial preference persists across pages. Homepage retains its approved composition.

### 2. Bag catalogue (/bags/)

- Simplify the introduction and highlight the reason to browse.
- Apply the editorial card treatment to the full catalogue. Use neutral line illustrations, strong compatibility figures and readable outside dimensions.
- Align the filters visually with the catalogue and keep the active selections and results count easy to see.
- Keep provenance visible and explain the difference between outside and packing measurements where reported.
- Use responsive grid/list layouts without horizontal overflow.

**Acceptance:** All catalogue entries, coverage groups, brand and type filters, personal-item and carry-on filters, price bands, weight and shell filters, filter counts, reset behavior, source indicators and detail links work as before.

### 3. Bag detail (/bags/[slug]/)

- Build a clear product introduction with the brand/model, key measurements, coverage and source information.
- Give the existing 3D gate-sizer comparison a prominent, spacious stage. Show the generic bag in its resting state before an airline selection if the existing geometry and rendering lifecycle support it.
- Keep airline and fare controls close to the comparison. Make the fit result, dimensional difference and selected fare apparent.
- Rework the airline-by-airline table using fine rules, stronger hierarchy and clear verdicts.
- Keep alternative sizes, better-fitting bags and review links accessible.

**Acceptance:** The existing three-dimensional comparison, airline/fare selection, animation, views, outline mode, fit verdicts, measurement annotations, eligibility and fallback states work correctly. Source citations and coverage denominators remain accurate. An airline with no cabin allowance or an unknown/linear-only rule continues to show the appropriate non-comparison state. No geometry or rendering calculation changes the fit engine's verdict.

### 4. Trip checker (/check/)

- Treat this page as the product's principal workspace. Use a calm, structured input column and a clearly defined results column with a strong visual hierarchy.
- Preserve the cumulative flow: flights and fares, bags and bag roles, risk preference, then the trip result.
- Improve flight and bag rows, add/remove controls, loading and empty states, and the selected flight or bag context.
- Give the strictest leg, per-leg results and compatible-bag suggestions distinct visual emphasis.
- On mobile, retain readable controls and results in natural document order.

**Acceptance:** Multiple itinerary legs and bags can be added and removed independently. Airline/fare matching, personal-item and carry-on roles, custom dimensions, risk selection, shared weight and piece-count logic, verdict bands, source links, recommendations, and copy/share permalink round trips retain their behavior. Empty, unavailable and no-allowance states remain understandable. All working controls remain keyboard accessible.

### 5. Guide and trust pages

- Guide (/guide/): an editorial article layout with comfortable reading measure, clear anchors, diagrams and a visible table of contents.
- Methodology (/methodology/): consistent headings, refined source tables, a clearer explanation of verdicts and enforcement estimates.
- Sources (/sources/): a readable reference register with dated citations and reliable external-link affordances.
- About (/about/), privacy and terms: consistent typography and spacing, with existing factual and legal content retained.

**Acceptance:** Every anchor, citation, source URL, cross-link and legal statement is present and usable. Existing quantitative examples remain tied to their data. Copy improvements preserve the distinction between researched facts, estimates and unknowns.

## Verification at each phase

Work in reviewable increments. Check the narrow mobile layout, tablet and desktop layouts, hover/focus states, keyboard navigation, and the global unit switch. Exercise the affected user journeys with known real records, rather than relying on screenshots alone. Run the project's tests and production build with each phase, and document any pre-existing check failures separately. Confirm there are no regressions in data, URLs, interactive states, accessibility or visual continuity before moving to the next phase.

The final portfolio pass should capture the homepage, a populated trip checker with multiple flights and bags, and a bag detail page showing its 3D comparison. Together they should demonstrate the full product experience.

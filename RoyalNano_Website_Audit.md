# Royal Nano Car Care
## Website Bug & UX Audit Report
**royalnanouae.com**
Date: 07 July 2026

---

This document outlines bugs, UX issues, performance problems, and improvement recommendations identified during a review of the Royal Nano website. Issues are grouped by priority: HIGH (blocking or broken functionality), MEDIUM (significant UX degradation), and LOW (polish and minor improvements). Performance data is sourced from a GTmetrix audit conducted on July 7, 2026 (Chrome 142 / Lighthouse 12.6.1, Seattle server). All issues should be addressed before the next public release.

> **⚠ Current GTmetrix Score: Grade E — 36% Performance, LCP 3.7s, TBT 1.1s, Total Page Size 29.4 MB**

### Priority Legend
- 🔴 **HIGH** — Broken functionality; must fix immediately.
- 🟡 **MEDIUM** — Significant UX issue; fix in next release.
- 🟢 **LOW** — Polish/minor improvement; address when possible.

**Total Issues Found: 21 | HIGH: 8 | MEDIUM: 8 | LOW: 5**

---

## Summary of Issues

| # | Issue Title | Section | Priority |
|---|---|---|---|
| 1 | Video sound/mute control not working; multiple videos play simultaneously | Home Page – Video Carousel | 🔴 HIGH |
| 2 | Video carousel cannot be swiped on mobile | Home Page – Video Carousel (Mobile) | 🔴 HIGH |
| 3 | Hamburger menu covers full screen; close button not visible | Mobile Navigation | 🔴 HIGH |
| 4 | Phone number field accepts invalid input (letters & non-UAE numbers) | Book Appointment Form | 🔴 HIGH |
| 5 | Services carousel: no swipe support & auto-animation doesn't pause on interaction | Home Page – Services Carousel | 🟡 MEDIUM |
| 6 | Reviews text too small; 'View More' has no 'View Less' toggle | Reviews Section | 🟡 MEDIUM |
| 7 | Text and icon alignment incorrect in English footer (should be LTR) | Footer – Contact Page (English) | 🟡 MEDIUM |
| 8 | Unequal padding inside social icon circles | Footer – Icon Circles | 🟢 LOW |
| 9 | Back-to-top button not visible on hover | UI / Back to Top Button | 🟢 LOW |
| 10 | Arabic text alignment incorrect in contact section (should be RTL) | Footer – Contact Page (Arabic) | 🟡 MEDIUM |
| 11 | Side arrow on Before & After section has no clear purpose | Before & After Section | 🟢 LOW |
| 12 | Language switch scrolls user back to top of page | Language Switcher | 🟡 MEDIUM |
| 13 | Multiple videos can play simultaneously; video keeps playing when scrolled out of view | Video Gallery Page | 🔴 HIGH |
| 14 | Dropdown menu should appear on hover, not on click (Desktop) | Navigation – Desktop | 🟡 MEDIUM |
| 15 | Gallery images have no service title/label | Photo Gallery Page | 🟢 LOW |
| 16 | GTmetrix Grade E (36% Performance) — Critical overall score | Performance – Page Speed | 🔴 HIGH |
| 17 | Enormous network payload — 29.4 MB total page size | Performance – Network Payload | 🔴 HIGH |
| 18 | 20 long main-thread tasks blocking interactivity (TBT: 1.1s) | Performance – JavaScript | 🔴 HIGH |
| 19 | Render-blocking resources delaying FCP and LCP by ~240ms | Performance – CSS/JS Loading | 🟡 MEDIUM |
| 20 | 18 resources not served via CDN | Performance – CDN | 🟡 MEDIUM |
| 21 | 11 images missing explicit width and height attributes (CLS risk) | Performance – Images | 🟢 LOW |

---

## Detailed Issue Descriptions

---

### #1 Home Page – Video Carousel
**[HIGH] Video sound/mute control not working; multiple videos play simultaneously**

**Description:** The video carousel on the home page has two issues: (1) the sound/mute button is non-functional — clicking it does not toggle audio on any video; (2) if a video is already playing and the user opens another video, both videos play at the same time with overlapping audio.

**Steps to Reproduce:**
1. Navigate to the home page.
2. Scroll to the video carousel section.
3. Play a video, then click the sound/mute icon — audio does not toggle.
4. While the first video is playing, navigate to a second video and play it.
5. Both videos now play simultaneously with overlapping audio.

**Expected Behavior:**
- The sound/mute button must correctly toggle audio on and off for the active video.
- When a new video is played, any currently playing video must be automatically paused/stopped before the new one starts.
- Only one video should ever be active at a time.

📎 *Reference: Image 1 – Video carousel (mobile view)*

---

### #2 Home Page – Video Carousel (Mobile)
**[HIGH] Video carousel cannot be swiped on mobile**

**Description:** On mobile devices, the video carousel section does not respond to touch/swipe gestures. The only navigation method available is the arrow buttons at the bottom, which is poor UX.

**Steps to Reproduce:**
1. Open the home page on a mobile device.
2. Scroll to the video carousel.
3. Attempt to swipe left or right to change videos.

**Expected Behavior:**
- The carousel should support touch swipe gestures (swipeLeft/swipeRight) to navigate between videos.

📎 *Reference: Image 1 – Video carousel (mobile view)*

---

### #3 Mobile Navigation
**[HIGH] Hamburger menu covers full screen; close button not visible**

**Description:** When the hamburger menu is opened on mobile, the overlay covers almost the entire screen. Additionally, the X (close) button is either absent or not visible against the dark background, forcing the user to press the Home link to dismiss the menu — causing an unwanted page refresh.

**Steps to Reproduce:**
1. Open the website on a mobile device.
2. Tap the hamburger menu icon.
3. Observe the menu takes up nearly the full screen.
4. Try to locate and tap the X (close) button.

**Expected Behavior:**
- The menu should occupy approximately 50–60% of the screen width (slide-in drawer).
- The close (X) button must be clearly visible — use white (`#FFFFFF`) or a high-contrast color against the dark background.

📎 *Reference: Image 2 – Mobile menu*

---

### #4 Book Appointment Form
**[HIGH] Phone number field accepts invalid input (letters & non-UAE numbers)**

**Description:** The mobile number field in the appointment/contact form accepts any input including letters and non-UAE phone numbers. There is no validation to ensure the number belongs to a UAE number (starting with 05x or +9715x).

**Steps to Reproduce:**
1. Go to the appointment booking form.
2. Enter letters or a random number (e.g. `12345` or `abcdef`) in the phone field.
3. Submit the form.
4. Form submits successfully without any validation error.

**Expected Behavior:**
- Accept numbers only — no letters or special characters.
- Validate UAE format: `05X-XXXXXXX` (local) or `+9715X-XXXXXXX` (international).
- Show an inline error if the format doesn't match before allowing submission.
- Accepted prefixes: 050, 052, 054, 055, 056, 058 (and their +971 equivalents).

📎 *Reference: Image 3 – Booking form*

---

### #5 Home Page – Services Carousel
**[MEDIUM] Services carousel: no swipe support & auto-animation doesn't pause on interaction**

**Description:** The 'Our Services' carousel section has two issues: (1) it cannot be swiped by touch on mobile, only navigated via the bottom buttons; (2) the auto-rotating animation does not stop when the user is actively reading or trying to interact with a card.

**Steps to Reproduce:**
1. On mobile, attempt to swipe the services carousel — it does not respond.
2. On desktop or mobile, hover/tap a service card and wait — it still auto-rotates away.

**Expected Behavior:**
- Add swipe gesture support (touch events) for mobile.
- Pause auto-rotation when: user is hovering over a card (desktop), user has swiped or tapped a card (mobile), user is actively reading.
- Resume auto-rotation only after user inactivity (e.g. 3–5 seconds after last interaction).

📎 *Reference: Image 4 – Services carousel*

---

### #6 Reviews Section
**[MEDIUM] Reviews text too small; 'View More' has no 'View Less' toggle**

**Description:** The reviews/testimonials section displays text at a font size that is difficult to read. Additionally, once the user clicks 'View More' to expand a review, there is no way to collapse it back — the 'View Less' button is missing.

**Steps to Reproduce:**
1. Navigate to the reviews section.
2. Observe the small font size of review text.
3. Click 'View More' on any review.
4. Note there is no 'View Less' button to collapse the review.

**Expected Behavior:**
- Increase review body font size to at least 14–16px.
- After clicking 'View More', the button text should change to 'View Less' and clicking it should collapse the expanded review back to its truncated state.

---

### #7 Footer – Contact Page (English)
**[MEDIUM] Text and icon alignment incorrect in English footer (should be LTR)**

**Description:** In the English version of the footer/contact section, the text and icon alignment does not follow the correct left-to-right (LTR) reading direction. Icons and labels appear misaligned or right-aligned when they should follow standard LTR layout.

**Steps to Reproduce:**
1. Switch to English language.
2. Scroll to the footer / contact section.
3. Observe icon + text rows (address, phone, email).

**Expected Behavior:**
- In English (LTR), icons should appear to the LEFT of the text. Text should be left-aligned.
- Layout direction must be set to `dir="ltr"` and `text-align: left` for the English version.

📎 *Reference: Image 5 – English footer*

---

### #8 Footer – Icon Circles
**[LOW] Unequal padding inside social icon and back to top circles**

**Description:** The social media icons (Instagram, TikTok, X/Twitter) inside their circular containers have inconsistent padding — the icon does not appear perfectly centered horizontally and vertically within the circle.

**Steps to Reproduce:**
1. Scroll to the footer on desktop.
2. Inspect the social icons and back to top button.
3. Notice icons appear slightly off-center or padding differs between horizontal and vertical.

**Expected Behavior:**
- Apply equal padding on all sides (e.g., `padding: 10px`) or use `display: flex; align-items: center; justify-content: center;` on the circle container.
- All icons should appear perfectly centered.

📎 *Reference: Image 6 – Icon Circles*

---

### #9 UI / Back to Top Button
**[LOW] Back-to-top button not visible on hover**

**Description:** The 'Back to Top' floating button does not have a visible hover state. When hovering on desktop, the button background is too light or transparent, making it hard to see.

**Steps to Reproduce:**
1. Scroll down any page.
2. Hover the mouse over the Back to Top button.
3. Observe it does not change to a clear visible state.

**Expected Behavior:**
- On hover, the button background should change to a solid dark color (e.g., `#000000` or the site's primary dark) with sufficient contrast so the arrow icon remains clearly visible.

---

### #10 Footer – Contact Page (Arabic)
**[MEDIUM] Arabic text alignment incorrect in contact section (should be RTL)**

**Description:** In the Arabic version of the footer/contact section, text is not properly aligned right-to-left. Icons and labels appear in the wrong order or left-aligned instead of right-aligned as expected for Arabic (RTL) content.

**Steps to Reproduce:**
1. Switch to Arabic language.
2. Scroll to the footer / contact section.
3. Observe icon + label alignment.

**Expected Behavior:**
- In Arabic (RTL), text should be right-aligned, icons should appear to the RIGHT of the text.
- Layout direction must be set to `dir="rtl"` and `text-align: right`.

📎 *Reference: Image 7 – Arabic footer*

---

### #11 Before & After Section
**[LOW] Side arrow on Before & After section has no clear purpose**

**Description:** There is an arrow button on the left side of the Before & After comparison slider. Its function is unclear — if it is meant to navigate to a previous comparison, it should be clearly labeled or made consistent with the right-side navigation. If it has no function, it should be removed.

**Steps to Reproduce:**
1. Navigate to the Before & After section.
2. Observe the left arrow.
3. Click it and note it navigates to the previous comparison pair.

**Expected Behavior:**
- If the arrow navigates between Before/After image sets: ensure both left and right arrows are clearly visible and symmetrically placed. Add a tooltip or label if needed.
- If it serves no purpose, remove it to avoid confusion.

📎 *Reference: Image 8 – Before & After section*

---

### #12 Language Switcher
**[MEDIUM] Language switch scrolls user back to top of page**

**Description:** When the user switches the language (AR ↔ EN), the page refreshes and takes the user back to the very top of the page instead of keeping them at the section they were viewing.

**Steps to Reproduce:**
1. Scroll to any section (e.g., Services, Reviews).
2. Click the language toggle.
3. Page reloads and user is taken to the top.

**Expected Behavior:**
- Store the current scroll position (or section anchor) before switching language.
- After the page reloads in the new language, restore the scroll position or scroll to the same section using anchor IDs.
- Alternatively, implement language switching without a full page reload using JavaScript i18n.

---

### #13 Video Gallery Page
**[HIGH] Multiple videos can play simultaneously; video keeps playing when scrolled out of view**

**Description:** In the video gallery, opening a second video while another is already playing does not stop the first — multiple videos can play at the same time, causing audio overlap and performance issues. Additionally, if the user scrolls away from an open/playing video, it continues playing in the background.

**Steps to Reproduce:**
1. Go to the video gallery page.
2. Click to open/play the first video.
3. Click to open/play a second video — both play simultaneously.
4. Scroll away from the video — it keeps playing.

**Expected Behavior:**
- Only one video should play at a time. Opening a new video must automatically pause/close the previously playing one.
- Implement an Intersection Observer: when a video scrolls out of the viewport (on both desktop and mobile), it should automatically pause and close.
- This is important for performance and bandwidth, especially on mobile.

---

### #14 Navigation – Desktop
**[MEDIUM] Dropdown menu should appear on hover, not on click (Desktop)**

**Description:** On desktop, the 'تعرف علينا' (About Us) nav item requires a click to show the dropdown submenu. Standard desktop UX expects dropdown menus to appear on hover.

**Steps to Reproduce:**
1. On desktop, hover over 'تعرف علينا' in the navigation.
2. Dropdown does not appear until clicked.

**Expected Behavior:**
- On desktop viewports, the dropdown should appear on `mouseenter` / `:hover` and disappear on `mouseleave`.
- Click behavior can be kept for mobile/touch devices.

📎 *Reference: Image 9 – Desktop dropdown*

---

### #15 Photo Gallery Page
**[LOW] Gallery images have no service title/label**

**Description:** The photo gallery page shows a grid of car images with no labels indicating what service was performed (e.g., 'Ceramic Coating', 'PPF', 'Polishing'). This misses an opportunity to inform and convert visitors.

**Steps to Reproduce:**
1. Navigate to the Photo Gallery page.
2. Observe images have no caption or service label.

**Expected Behavior:**
- Each gallery image (or at minimum each group/category) should display the name of the service performed — either as an overlay caption on hover (desktop) or as a label below the image (mobile).

📎 *Reference: Image 10 – Photo Gallery*

---

### #16 Performance – Page Speed
**[HIGH] GTmetrix Grade E (36% Performance) — Critical overall score**

**Description:** The website scored Grade E with only 36% performance on GTmetrix (tested July 7, 2026 via Chrome 142 / Lighthouse 12.6.1, Seattle server). LCP is 3.7s and TBT is 1.1s — both well above acceptable thresholds. This directly impacts SEO rankings, bounce rate, and conversion. The total page payload is 29.4 MB.

**Steps to Reproduce:**
1. Visit https://gtmetrix.com and run a test on royalnanouae.com.
2. Observe: GTmetrix Grade E, Performance 36%, Structure 78%.
3. LCP: 3.7s (should be under 2.5s), TBT: 1.1s (should be under 200ms), CLS: 0.01 (good).

**Expected Behavior:**
- Target GTmetrix Grade B or higher (Performance ≥ 70%).
- LCP should be reduced to under 2.5s.
- TBT should be reduced to under 200ms.
- Total page size should be reduced from 29.4 MB to under 5 MB ideally.

📎 *Reference: GTmetrix Screenshot 1 – Grade & Web Vitals*

---

### #17 Performance – Network Payload
**[HIGH] Enormous network payload — 29.4 MB total page size**

**Description:** The total network payload is 29.4 MB, flagged as HIGH severity by GTmetrix. This is extremely large and is the primary reason for the slow load time. Likely causes include uncompressed or full-resolution images/videos loaded on page init, unminified JS/CSS bundles, and assets not served via CDN.

**Steps to Reproduce:**
1. Open Chrome DevTools → Network tab.
2. Hard reload the home page.
3. Filter by Img, Media, JS, CSS and check file sizes.

**Expected Behavior:**
- Compress all images using WebP format with 80% quality or less.
- Lazy-load all images and videos that are below the fold (use `loading="lazy"` on `<img>` and Intersection Observer for videos).
- Minify all JS and CSS files.
- Remove unused JS/CSS — use Coverage tab in DevTools to identify.
- Do not auto-load videos on page init — load poster images first and only load video on user interaction.

📎 *Reference: GTmetrix Screenshot 2 – Top Issues*

---

### #18 Performance – JavaScript
**[HIGH] 20 long main-thread tasks blocking interactivity (TBT: 1.1s)**

**Description:** GTmetrix detected 20 long tasks on the main thread, resulting in a Total Blocking Time (TBT) of 1.1s. This means the page is unresponsive for over a second after it appears to have loaded, which is a very poor user experience especially on mobile.

**Steps to Reproduce:**
1. Open Chrome DevTools → Performance tab.
2. Record a page load.
3. Look for red 'Long Task' markers in the main thread lane.
4. Identify which scripts are causing blocking.

**Expected Behavior:**
- Break up long JavaScript tasks into smaller chunks using `setTimeout`, `requestIdleCallback`, or Web Workers.
- Defer non-critical JavaScript with `defer` or `async` attributes.
- Remove or replace heavy third-party scripts (e.g. chat widgets, analytics) that block the main thread.
- Consider code-splitting to only load JS needed for the current page/section.

📎 *Reference: GTmetrix Screenshot 2 – Top Issues*

---

### #19 Performance – CSS/JS Loading
**[MEDIUM] Render-blocking resources delaying FCP and LCP by ~240ms**

**Description:** GTmetrix identified render-blocking CSS and JS resources that delay the First Contentful Paint (FCP) and Largest Contentful Paint (LCP) by a potential 240ms. These are resources loaded in the `<head>` that prevent the browser from rendering the page until they are fully downloaded and parsed.

**Steps to Reproduce:**
1. Open Chrome DevTools → Lighthouse tab.
2. Run a performance audit.
3. Check 'Eliminate render-blocking resources' in the Opportunities section.

**Expected Behavior:**
- Move non-critical CSS to load asynchronously: `<link rel='stylesheet' media='print' onload='this.media="all"'>` pattern.
- Add `defer` to all non-critical `<script>` tags.
- Inline critical CSS (above-the-fold styles) directly in the `<head>`.
- Use a tool like Critical CSS or PurgeCSS to extract and inline only what's needed for first render.

📎 *Reference: GTmetrix Screenshot 2 – Top Issues*

---

### #20 Performance – CDN
**[MEDIUM] 18 resources not served via CDN**

**Description:** GTmetrix flagged 18 resources (images, scripts, fonts, or media files) that are being served directly from the origin server instead of a Content Delivery Network (CDN). This significantly increases load times for users in the UAE and the Middle East since the server appears to be hosted outside the region.

**Steps to Reproduce:**
1. In GTmetrix report, expand 'Use a Content Delivery Network (CDN)'.
2. Review the list of 18 resources not on a CDN.

**Expected Behavior:**
- Serve all static assets (images, videos, JS, CSS, fonts) through a CDN.
- Recommended CDNs: Cloudflare (free tier available), AWS CloudFront, or BunnyCDN (cost-effective for MENA region).
- Cloudflare is strongly recommended — it offers free CDN, DDoS protection, and automatic image optimization with minimal setup for WordPress/custom sites.

📎 *Reference: GTmetrix Screenshot 2 – Top Issues*

---

### #21 Performance – Images
**[LOW] 11 images missing explicit width and height attributes (CLS risk)**

**Description:** GTmetrix found 11 `<img>` elements without explicit width and height attributes in the HTML. While the current CLS score is good (0.01), this is a latent risk — missing dimensions can cause layout shifts as images load, especially on slower connections.

**Steps to Reproduce:**
1. Inspect the HTML source of the page.
2. Search for `<img>` tags missing `width` and `height` attributes.

**Expected Behavior:**
- Add explicit `width` and `height` attributes to all `<img>` elements matching the image's natural dimensions.
- This allows the browser to reserve space for the image before it loads, preventing layout shifts.
- Example: `<img src='car.webp' width='800' height='600' alt='...' loading='lazy'>`

📎 *Reference: GTmetrix Screenshot 2 – Top Issues*

---

*— End of Report —*

*Please address HIGH priority issues first. Contact us for clarifications on any item.*

---
*Nael Advertising Expert League FZCO*
*Admin@naeladvertising.ae | www.naeladvertising.ae | +971521785223*
*Dubai, JLT, Cluster C, Palladium Tower, Office 01: 907, Office 02: 905*

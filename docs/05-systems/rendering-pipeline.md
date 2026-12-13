# Carousel rendering pipeline

<!-- nav:start -->
[Home](../../README.md) › [05 Core systems](README.md) › Carousel rendering pipeline
← [Content moderation](moderation.md)  ·  [Instagram DM entry intake](dm-entry-intake.md) →
<!-- nav:end -->

Every Instagram face-off post, result post and leaderboard post is a **carousel rendered by code**.

<a href="../../docs/00-overview/tech-stack.md">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/stacks/instagram-ffmpeg-lambda-s3-python-dark.svg">
  <img alt="Built with Instagram, FFmpeg, AWS Lambda, Amazon S3, Python" src="../../assets/stacks/instagram-ffmpeg-lambda-s3-python-light.svg" width="100%">
</picture>
</a>

## <img src="../../assets/icons/map.svg" width="22" height="22" align="top"> At a glance

**Rendering flow**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/pages/05-systems/rendering-pipeline/ataglanc-1-dark.svg">
  <img alt="Diagram: Source media from archive → Choose canvas: 4:5, 1.91:1 or 1 → Renderer → Headless Chromium template" src="../../assets/pages/05-systems/rendering-pipeline/ataglanc-1-light.svg" width="100%">
</picture>

## Renderers

| Renderer | Used for | Notes |
|---|---|---|
| **Headless Chromium** (primary) | HTML/CSS templates → stills | Chromium is pulled from a pinned Playwright build **at image build time only**. Playwright itself never ships in the Lambda runtime. Run timeout 120 s with a 60 s reserve |
| **Pillow** (fallback) | the same layouts drawn in Python | Supersampled (3×) drawing helpers: gradients, glows, pills, rounded masks, text fitting/wrapping with embedded fonts |
| **FFmpeg** | video entry slides | probe, extract the cover frame, compose the video into the template, clamp to 60 s |

The renderer is chosen per run (`_ig_choose_renderer`). If Chromium is unavailable, the run falls back to Pillow and doesn't fail.

## Slide plan (face-off post)

1. **Cover**: both entrants, category, "swipe" cue
2. **Entry A**: media in the template (image, or video composed with FFmpeg)
3. **Entry B**
4. **Vote/conclusion slide**: the call to action. The poll attaches to the post when the face-off is Instagram-voted.

Result posts and leaderboard posts (weekly/overall: 10 rows per slide, up to 10 slides) use the same system.

## <img src="../../assets/icons/book-open.svg" width="22" height="22" align="top"> Determinism and caching

- A **template version** (`v5`) and a **slide signature** (hash of inputs) let unchanged slides be reused across retries.
- Canvas: 1080-wide, aspect ratio clamped to Instagram's allowed range. Letterbox colour comes from the template's own backdrop.
- Rendered files are uploaded to S3, and a public HEAD check confirms each image URL is reachable before Meta is asked to fetch it.

## <img src="../../assets/icons/sliders-horizontal.svg" width="22" height="22" align="top"> Limits

| Limit | Value |
|---|---|
| Image source | 25 MB |
| Video source | 150 MB, ≤ 60 s (Instagram carousel limit) |
| Child container wait | ≤ 150 s |
| Publish settle (uncertain response) | 120 s |

Publishing itself is the resumable state machine described in [ADR-016](../04-decisions/016-resumable-publish-state-machine.md).

## How a slide is actually produced (engineering detail)

### Renderer selection
A configuration value chooses `auto`, `chromium` or `pillow`. In `auto`, Chromium is used when a **usable binary is found** (checked once per container and cached), otherwise Pillow. If someone forces `chromium` and no binary exists, the run **fails loudly** instead of silently producing a different look. Behaviour is explicit, never accidental.

### The Chromium path
1. A single self-contained **HTML template** has its fonts embedded as base64 web fonts, the logo inlined, and a **JSON config injected with `<`, `>` and `&` escaped**, so usernames or captions can't break out into markup.
2. Each slide is rendered by **one headless launch** with a hard timeout (120 s) and a **reserve of time held back** for later steps, so a slow render can't consume the budget the publish step needs.
3. The result is a screenshot cropped from the page's top-left to the slide size, and **rejected if the viewport was smaller than expected**.
4. **The template reports on itself.** It writes `ready`, `missing` pictures and `bounds` flags into the DOM, and the renderer refuses any slide where the template didn't finish, a picture failed to load, or **content crossed its slide border**. Layout bugs surface as render failures, not as ugly posts.
5. Entry pictures are prepared first: an image uses its source, a reel uses its retained cover, and a video with no cover has a frame cut from the file itself.
6. **Video slides** place a chroma-key green box in the template, and FFmpeg composes the real video into that region, so one layout drives both stills and moving slides.

### The Pillow path
A full alternative implementation of the same layouts, built on:
- **3× supersampling** for smooth edges, with helpers for rounded-rectangle masks, ring masks, horizontal gradients, glows and blurred fills;
- **text fitting and wrapping** that shrinks type to fit and measures cap height, with tracking support;
- **embedded fonts** with a directory search fallback.
It exists so a missing browser binary degrades the look slightly instead of stopping publishing.

### Canvas selection
One canvas is chosen for **every slide of a post** from the entries' real display sizes, so the carousel is consistent:
| Entries | Canvas |
|---|---|
| Both portrait | 4:5 |
| All wide (about 16:10 or wider) | 1.91:1 |
| Mixed or other | 1:1 |
Width is **1080**, or **1440** only for photo-only posts whose sources are all at least 1440 wide. Heights are forced **even** (a video encoder requirement) and the ratio is clamped to Instagram's allowed range (0.8 to 1.91).

### Source handling
Source files are bounded (25 MB images, 150 MB video, 60 s of video), downloaded from the **permanent archive** rather than expiring signed links, and retained covers are used so a post can still be rebuilt after a source link has expired ([Meta integration](../06-integrations-security/meta-instagram-integration.md)).

### Post types
Face-off posts, **result posts**, and **weekly and overall leaderboard posts** (10 rows per slide, up to 10 slides, top 20 by default, each behind its own enable switch) share the template system ([leaderboard](leaderboard.md)).

### Step model
Publishing a post is a **resumable sequence**: creator accounts, links, download, render, upload, create container, publish, app record, notify. Each step records progress; a lease of 10 minutes lets another invocation take over a stalled run; and a step isn't started when too little Lambda time remains (45 s for ordinary steps, 75 s before publish). A failure records the **step and a machine code**, so retries resume rather than redo ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md), [incident 007](../08-incidents/007-stuck-job-trackers.md)).

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Gaps

- Two renderers must be kept visually in sync by hand.
- Template changes require bumping the template version to invalidate reused slides.

## <img src="../../assets/icons/triangle-alert.svg" width="22" height="22" align="top"> Failure modes

| Failure | Result |
|---|---|
| Renderer forced to Chromium but no binary found | Fails with a render error instead of silently using the other renderer |
| Screenshot smaller than the slide, template not finished, a picture failed to load, or content crossed its border | The slide is rejected with a render error |
| A source is missing or its link expired and no archive exists | Source-unavailable error |
| Too little time left in the function | The step doesn't start; the run resumes later ([ADR-016](../04-decisions/016-resumable-publish-state-machine.md)) |
| An error carries a machine code | The step and code are recorded, so retries are targeted |

<!-- related:start -->
---
## Related documents

**Decisions**
- [ADR-003: AWS Lambda for heavy and time-based work](../04-decisions/003-lambda-for-async-work.md)
- [ADR-016: Instagram publishing as a leased, resumable state machine](../04-decisions/016-resumable-publish-state-machine.md)

**Core systems**
- [Leaderboards](leaderboard.md)
- [Media pipeline: upload → compress → moderate → serve](media-pipeline.md)

**Integrations and security**
- [Meta / Instagram integration guide](../06-integrations-security/meta-instagram-integration.md)

**Infrastructure and operations**
- [Infrastructure](../07-infra-ops/infrastructure.md)

**Code reference**
- [Backend: Instagram publishing and DM entry intake](../10-code/backend/instagram-publish.md)
- [Lambda: compress, validate and render (media and Instagram posts)](../10-code/lambdas/compress-validation.md)

<!-- related:end -->

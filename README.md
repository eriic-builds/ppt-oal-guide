# Organization Asset Library for PowerPoint Templates

> A single-page, interactive guide for SharePoint admins.
> It makes corporate PowerPoint templates show up for **every user** in your tenant, under **File → New** — in **nine short steps**.

**Live page:** https://eriic-builds.github.io/oal-live-guide/

---

## What's in it for you

You have approved brand templates. You need them to appear — the **same way, for every person** — inside PowerPoint on desktop and web. Do that, and you get:

- **One source of truth.** Every user sees the *same* templates, in a tab named after your org.
- **On-brand decks by default.** People click a template and start on-brand. No hunting, no stale copies.
- **A path that actually works end to end.** Nine steps, in order, with the PowerShell filled in for your own tenant, site, and library as you type.
- **The traps removed.** The exact spots where this breaks are called out *before* you hit them.

> **The promise:** read one page, top to bottom, and you are done — instead of stitching four Microsoft doc pages together and starting over on the first cryptic error.

**Cost if you don't:** searching scattered docs, guessing whether *templates*, *images*, or *Brand Kits* is the right feature, and re-running failed commands until something sticks.

---

## Tell them → Teach them → Tell them again

This guide is built on a simple teaching arc, so nothing gets lost:

1. **Tell them** — up front, what you will achieve and why it matters (this section and the one above).
2. **Teach them** — the nine steps, each with the exact clicks, commands, and the trap to avoid.
3. **Tell them again** — a recap and a checklist, so the result sticks and you can verify it.

---

## Tell them: what you will achieve

> Push approved templates to everyone, and have them appear the same way for each person.

**Why this guide exists.** The official Microsoft docs are spread across **four pages** — the library, the PowerShell, saving a `.potx`, and how users open the gallery. None of them walks the **full path** end to end, and none warns you where it breaks. This page does both.

**One thing to get straight first — OAL vs Brand Kit:**

| Feature | What it does |
| --- | --- |
| **OAL** (this guide) | Powers the **File → New** template gallery for everyone. |
| **Brand Kit** | Applies your theme to **Copilot-generated** content. |

> Different features. Run them in parallel — don't confuse one for the other.

---

## Teach them: the nine steps

You read **one page**, top to bottom, and you are done.

| Step | Section |
| --- | --- |
| Intro | Why this guide exists, and OAL vs Brand Kit |
| 01 | Prerequisites — licensing, app versions, roles, limits |
| 02 | Build the SharePoint site and library from scratch |
| 02 C | Set permissions, with the exact click path |
| 03 | Build, save, and upload your `.potx` templates |
| 04 | Install the SharePoint Online Management Shell |
| 05 | Connect to SharePoint |
| 06 | Register the library with one command |
| 07 | How users find the templates — Windows, Mac, web |
| 08 | Manage and update commands |
| 09 | Gotchas checklist |

### The traps — the part the official docs *do not* say

These were learned by running the setup, hitting the real errors, and correcting course. If you removed everything the Microsoft docs already cover, this table is what remains — and the reason to keep this page.

| The trap | What works |
| --- | --- |
| Read permission on the **site** | It must go on the **document library**. Path: Settings → Site permissions → Share site → set to **Read**. |
| Uploading a `.pptx` | Templates must be `.potx`. A `.pptx` does not appear in the gallery. |
| The CDN prompt | Answer **Y**. It is the default and the right choice — it ships with your SharePoint Online subscription. |
| `-CopilotSearchable` on templates | The server **rejects** it. It does not work on a template library. |
| OAL vs Brand Kit | **OAL** powers File → New. A **Brand Kit** themes Copilot content. Different features, run in parallel. |

### Built-in features that make the teaching stick

- **Personalize bar.** Type your tenant, site, and library once. Every URL and command updates as you type.
- **Three reading modes.** Light, Dark, and a **dyslexia-friendly Reading mode** — warm background, readable font, looser spacing.
- **Side rail.** Tracks your place as you scroll and lets you jump between sections.
- **Per-command copy buttons.** Take one command at a time.

---

## Tell them again: recap and checklist

You came here to do **one thing**, and now you can:

> Push approved templates to everyone, and have them appear the same way for each person.

**Before you close the page, confirm:**

- [ ] Templates are saved as **`.potx`** (not `.pptx`) and uploaded to the library.
- [ ] **Read** permission is set on the **document library**, not the site.
- [ ] You answered **Y** to the CDN prompt during registration.
- [ ] You did **not** use `-CopilotSearchable` on the template library.
- [ ] `Get-SPOOrgAssetsLibrary` lists your library as an **OfficeTemplateLibrary**.
- [ ] A test user sees the templates under **File → New** in PowerPoint.

**How to use this guide:**

1. Open the HTML file in a browser.
2. Type your **tenant**, **site**, and **library** into the personalize bar at the top.
3. Follow the **nine steps** in order.
4. Copy each command as you reach it.

**To host it as a public page:** rename the file to `index.html` and serve it from any static host, such as GitHub Pages.

---

## Who this is for

- SharePoint Administrators.
- Microsoft 365 admins.
- The people who own brand templates for an organization.

> You do not need to be a developer. You need admin access and a few minutes.

---

## Grounding and disclaimer

Built and grounded on **official Microsoft documentation**, plus hands-on testing against a live tenant.

> **Unofficial community resource. Not affiliated with Microsoft.**

**Sources**

- Microsoft Learn, Create an organization assets library.
- Add-SPOOrgAssetsLibrary cmdlet reference.
- Microsoft Support, Use your organization's templates in PowerPoint.
- Microsoft Support, Create and save a PowerPoint template.

---

## Why I built this

Three reasons.

**1. Learn the process.** The OAL setup was new to me. The best way to learn a thing is to do it and write it down — building the guide forced me to understand every step.

**2. Use AI to build something useful to me.** Not a generic doc — a guide shaped to how I read and how I work. I directed it, tested it, and corrected it until it fit.

**3. Learn to host it.** GitHub Pages, git, commits, branches. Publishing a page was a skill I did not hold, so I made a real page worth publishing and learned hosting by shipping it.

### How this came together

I built it in a **loop**, not in one pass.

- **Caught the wrong source.** The first doc covered brand images, not templates. I switched before building.
- **Found real bugs.** The side rail vanished at one width. The scroll tracking lit the wrong section. I fixed both.
- **Ran the real PowerShell.** I hit a permission error, a CDN prompt, and a Copilot rejection. Each fix went back into the guide.
- **Rewrote it in my own voice.** So it did not read like generated filler.

> I kept testing it against reality, not against my assumptions.

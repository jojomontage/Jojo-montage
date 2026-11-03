# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primarily Joël Li, an assistant editor (assistant monteur) working in Avid Media Composer on film and series post-production, and the editors and assistants on the productions Joël works with. Joël gives those teams the password to the private tools. They use the tools during real jobs, often next to an Avid session: estimating media sizes before ingest or export, comparing EDL versions, tracking VFX shots and checking markers before a turnover.

The public Codec Size tool can be used by anyone, but the site is not built to win over a wide audience or to market Joël to employers.

## Product Purpose

A personal toolbox of small utilities that speed up assistant-editor work and make it more reliable ("Des utilitaires d'assistant monteur pour mieux avancer en post-production"). It succeeds when someone on the team gets a trustworthy answer (a file size, a list of what changed, a VFX report) faster than by doing it by hand, and checks it before anything leaves Avid.

## Positioning

The tools are made by a working assistant editor for the exact jobs Joël's teams face in Avid, and they run entirely in the browser. Nothing is installed, no account is needed, and no media or project files leave the machine.

## Operating Context

- Used alongside Avid Media Composer, in edit suites and on laptops during post-production.
- Inputs are industry files exported from Avid: EDLs, marker exports and AAFs. Outputs are reports that get copied into spreadsheets or used in turnovers.
- Main domain terms: Avid DNx (LB, SQ, HQ, HQX, 444), legacy DNxHD names, Apple ProRes, frame rates (23.976 to 60), resolutions (HD, 2K, UHD, 4K DCI), PCM audio and the MXF/MOV containers.
- The site is grouped by when a tool is needed: *Pendant le montage* (during the edit), *Suivi VFX* (VFX tracking) and *Sorties* (outputs and deliveries).

## Capabilities and Constraints

- **Public tool:** Codec Size estimates DNx and ProRes media sizes from duration, frame rate, resolution, units and audio settings. A clip duration can be entered instead of the film's duration.
- **Private tools, unlocked with a password:** `vfx-traceur` (compares two EDLs and shows what changed), `marker-diff` (compares two marker exports), `effets-markers` (an AAF effects report you can copy to a spreadsheet), `markers-no-vfx` and `edl-subcap`. They are stored encrypted in the page and are decrypted in the browser after the password is entered.
- **Hard constraint:** nothing leaves the browser. Files are read only on the user's machine. No uploads, no server-side processing and no third-party tracking or analytics.
- **Hosting:** static hosting from this repository (GitHub Pages). The deployed file is the single, self-contained, compressed `index.html`. Keep that deploy format.
- Has a dark theme by default and a light theme, with the viewer's choice remembered.
- **Undecided:** whether to keep a readable, unpacked copy of the source in the repo alongside the packed `index.html`.

## Brand Commitments

- Name and byline: "By Joël Li", with Joël Li named as an assistant editor (assistant monteur). The site links to Joël's IMDb page (nm9282378).
- Voice in the current copy: French, informal ("tu"), short and practical, with a bit of warmth ("Super outils pour super assistant monteur").
- Required legal copy: © Joël Li, the "provided as is, without warranty" disclaimer, the reminder to always check your own work before anything leaves Avid, and the notice that Avid, DNx and ProRes trademarks belong to their owners.

## Evidence on Hand

- Published DNx data rates from Avid and target rates from Apple's ProRes white paper are built into Codec Size, with the method explained on the page.
- Every private tool includes example (demo) files.
- There are no testimonials, user counts or press, and none should be invented.

## Product Principles

1. **Local and private.** Users trust the tools with their projects' files because nothing is sent anywhere. Never weaken that.
2. **Accurate, and honest about limits.** Show where numbers come from and what they leave out, and remind people to check before anything leaves Avid.
3. **Built around the job.** Group and name tools by the stage of post-production, using the terms assistant editors already use.
4. **Fast during real work.** Tools should be quick to open, use and copy from while an Avid session is running.
5. **Small and self-contained.** A single static file that keeps working without a build step or a backend.

# MGO Documentation Changelog

All notable changes to the MGO documentation site, based on its [deployments](https://github.com/synergyvr-org/mgo/deployments). Entries before 2026-06-30 come from the site's previous home, [dstrus/mgo-tutorial](https://github.com/dstrus/mgo-tutorial/deployments).

The site deploys continuously from `main`, so entries are grouped by date rather than version. Each date collects everything that went live that day. Multiple deployments of the same commit (re-runs and retries) are merged. The format is based on [Keep a Changelog](https://keepachangelog.com/).

## 2026-12-16

### Added
- VR Physical Lockpicking page, covering how to work the pick and the shiv (with video), and what to do when the keyhole is out of reach.
- Immersive Harvesting page about gathering plants and insects by hand, with a bonus section on Cut The Wheat, plus videos for both.
- Immersive Gathering page about mining and woodcutting, also with video.

### Changed
- Interaction is now a section with multiple pages (HIGGS, Interactive Activators VR, Immersive Reading, Interactive Torches, and the new pages listed above), plus a More Interaction page for Immersive Smithing and Interactive Instruments VR. The old URL, `/how-to-play/interaction/`, still works and now lists the sub-pages.
- The FAQ's torch answer and the glossary's HIGGS entry now link to the new pages.

### Removed
- Realistic Mining for VR from the Interaction docs. Immersive Gathering has replaced it.

## 2026-12-11

### Added
- Added the load order for the latest internal build, MGO 4.0 RC4.9. It takes over the _Internal_ spot under MGO 4.0 BETA, along with the `/load-order/internal/` and `/load-order/next/` URLs.

### Changed
- The RC4.8 load order page is now hidden and removed from navigation, but (as usual) direct links will not break.

## 2026-12-05

### Added
- Added the load order for the latest internal build, MGO 4.0 RC4.8. It takes over the _Internal_ spot under MGO 4.0 BETA, along with the `/load-order/internal/` and `/load-order/next/` URLs.

### Changed
- The RC4.7.1 load order page is now hidden and removed from navigation, but (as usual) direct links will not break.

## 2026-12-03

### Changed
- The internal build is now MGO 4.0 RC4.7.1, and its load order is listed. The URL did not change.

## 2026-11-28

### Added
- Added the load order for the latest internal build, MGO 4.0 RC4.7. It takes over the _Internal_ spot under MGO 4.0 BETA, along with the `/load-order/internal/` and `/load-order/next/` URLs.

### Changed
- The RC4.6 load order page is now hidden and removed from navigation, but direct links will not break.

## 2026-11-24

### Added
- Added the load order for MGO 4.0 RC4.2, the new current release. It now takes over `/load-order/current/`.

### Changed
- RC4.1 moves to the _Previous_ spot under MGO 4.0 BETA, and `/load-order/previous/` now points to it. The RC3 load order page is now hidden and removed from navigation, but direct links will not break.
- Onboarding now follows RC4.2's setup steps.
- The internal build's changelog now compares against RC4.2, the current release, instead of RC4.1.
- SkyrimNet links now go to its new Nexus page.

## 2026-11-20

### Added
- Added the load order for the latest internal build, MGO 4.0 RC4.6. It takes over the _Internal_ spot under MGO 4.0 BETA, along with the `/load-order/internal/` and `/load-order/next/` URLs.

### Changed
- The RC4.5 load order page is now hidden and removed from navigation, but direct links will not break.

## 2026-11-07

### Added
- A Mod Keybindings page in the Controller Bindings section, built from a spreadsheet compiled by @DonQuibrote. It's a searchable reference of the default inputs for mod actions throughout MGO, sorted into VR controllers, keyboard/mouse, and gamepad controls. Desktop tools (just BodySlide and Outfit Studio at the moment) have their own section.

## 2026-11-06

### Added
- A load order page for MGO 3.8.8.1, which remains the main download on Nexus until 4.0 is final.

### Changed
- Updated the virtual memory requirements on both the Requirements page and the Virtual Memory page.
- Reorganized the Load Order chapter around three choices: MGO 4.0 BETA, MGO 3.8.8.1, and MGO 2.5.5. The 4.0 beta builds are together under MGO 4.0 BETA, as _Internal_, _Current_, and _Previous_.
- What used to be the "next" build is now labeled _internal_. These builds are shared with the dev team on the way to the next release, and they won't be released in this form. `/load-order/next/` still works, alongside the new `/load-order/internal/`, and there's a new `/load-order/previous/` to go with `/load-order/current/`. The old load order URLs all redirect to the new pages.

### Fixed
- The changelog against 3.8.8.1 on the internal build's page filed most of 3.8.8.1's mods under "Other", which inflated its _Moved_ count and scrambled the folders in _Removed_. It now groups them under their real 3.8.8.1 folders.
- The "next page" links at the bottom of each page no longer dead-end inside MGO 4.0 BETA. They now run from the section into its builds, and from the last build on to MGO 3.8.8.1.

## 2026-10-26

### Added
- Added MGO 4.0 RC4.5 load order, the newest devs-only preview of the not-yet-released RC5. It takes over `/load-order/next/` and the "next" spot on the Load Order page.
- A new "What's New in 4.0" page at the top of Getting Started, highlighting what has changed since 3.8.8.1, category by category.

### Changed
- The preview load order pages now have proper changelogs instead of plain diffs. Along with what's been added and removed, they show what's been swapped for something else, renamed, or updated (with old and new versions), what's newly enabled or disabled by default, and what's moved to a different folder. Each one can be downloaded as Markdown.
- The "What's New In 4.0" section on the home page has been rewritten, with a link to a longer summary. (The old version was written for the first beta and was quite out of date.)

### Removed
- A stale note on the home page about "Troned's Community Shaders fork". It's now called Community Shaders Expanded (CSX), and the What's New section covers it.

## 2026-10-24

### Removed
- A dead link on the Getting Started page to the old RC2 onboarding, a page that was removed some time ago.

## 2026-10-14

### Added
- Added MGO 4.0 RC4.4 load order (a devs-only preview of the not-yet-released RC5), with a diff against RC4.1 and a diff against MGO 3.8.8.1.

## 2026-10-07

### Added
- Added MGO 4.0 RC4.3 load order (a devs-only preview of the not-yet-released RC5), with a diff against RC4.1 and a diff against MGO 3.8.8.1.
- Stable aliases for the load orders: `/load-order/current/` always points at the current release, and `/load-order/next/` at the preview build.
- The unpublished drafts from the old `content-wip` branch (11 tutorials, a Skyrim console reference, and more) now live on `main` as hidden pages: absent from the sidebar, reachable by URL.
- `/hidden`, an unlisted index of every hidden page on the site.

### Changed
- MGO 4.0 RC4.1 is the current release again. (I published the RC4.2 load order almost a month ago thinking that it was about to release.) Onboarding (including the LOD entry's restored "24GB VRAM Recommended" label) now reflects that, as do version references throughout the site.
- The RC2 load order page is hidden from navigation, joining the FUS chapter in the Island of Misfit Pages.

## 2026-10-06

### Removed
- The FUS Load Order chapter is hidden from navigation. Its pages still work at their URLs, but the sidebar and next-page links skip the whole chapter.

## 2026-09-10

### Changed
- MGO 4.0 RC4.2 replaces RC4.1. The load order page follows the new export, and RC4.1 references across the site now read RC4.2.
- The load order diff summary notes removals as well as additions.
- Onboarding's quality-LOD note follows the entry's updated label.

## 2026-09-04

### Changed
- Updated Alternate Perspective page with details for all of the new add-ons in RC4.
- Update First Launch page with explanation that CSX now includes pre-compiled shaders. That was already noted elsewhere, but not on this page.

## 2026-09-04

### Changed
- Replace MGO 4.0 RC4 with RC4.1. The load order page follows the new export, and RC4 references across the site now read RC4.1.
- Onboarding's Step 3 incorporates RC4.1's reshuffled Community Shaders presets (no longer unified).

## 2026-09-03

### Changed
- MGO 4.0 RC4 is officially released! The RC4 load order page now is up-to-date.
- The RC4 Load Order page now lists the changes from RC3.
- RC4 takes the "current" spot on the Load Order page, and RC3 moves down to the older lists.

### Removed
- The "Onboarding (4.0 RC3)" page. No one should be installing RC3 anymore. (Its old URL now resolves to the regular Onboarding page, and the RC3 load order is still around.)

## 2026-09-01

### Changed
- Updated Onboarding to reflect changes in RC4.
- Moved RC3 onboarding to a separate page.


## 2026-08-29

### Changed
- Updated MGO 4.0 RC4 load order with the latest dev build.
- Marked RC4 as "next" and RC2 as "previous"

### Removed
- Onboarding instructions for MGO 4.0 RC2. No one should be installing that at this point.

## 2026-08-23

### Added
- A **show in list** button on every row of the load order tables. Filter down to the mod you're after, then click its row (or the crosshair at its right edge) and the filter drops away, leaving that mod highlighted where it actually sits in the list, with its folders opened around it. That's usually the question a filter can't answer: not whether a mod is in the list, but what loads next to it.

### Changed
- Load order tables start with their folders closed, so a page opens as an outline of the list's sections instead of seventeen hundred mod names. Hit **Expand all** if you'd rather have the lot.
- The filter box searches versions as well as mod names.
- Rewrote the intros on every load order page, the FUS ones included, to explain all of the above. They'd also been telling you to filter by "download file" ever since those tables switched to showing versions.
- Page titles sit centered on their cover images now, rather than down at the bottom.
- The load order tables run their sections flush against each other, with no rule between them, the way MO2's own pane does. It also stops the line interrupting the gradient down the list.
- The hairlines down the right edge of the sidebar are gone, so the sidebar and the topbar read as one panel. They marked the edge in a gray borrowed from the theme, which read as a gap over on the Synergy docs. The sidebar and the content area are still different shades, so the boundary is still there, just fainter.
- The screenshots on Overwrite, Virtual Memory, and Shader Cache moved into the shared module. None of them show anything MGO-specific (they're MO2's Overwrite folder, Windows' System settings, and the NVIDIA control panel), and the Synergy docs want the same ones.

### Fixed
- Button and filename pills no longer leave a gap before the punctuation that follows them.

### Removed
- A "retina" screenshot on the Shader Cache page that was the same size as the standard one, and so wasn't doing anything.

## 2026-08-22

### Added
- New RC4 cover art for the page banners. The old banners were from 3.9.0.6 or older, so they're all gone.
- Retina versions of those covers.

### Changed
- Moved a bunch of stuff to a new Hugo module, to be shared across the sites for Synergy Team's various lists.
- The page banners are taller now, and they scale with the window. They used to show a tiny sliver of the screenshot, and now they show roughly two-thirds. The page title sits at the bottom over a soft shade so it stays readable against bright shots.
- Load order tables show each mod's **version** instead of the name of the archive it came from.
- The page background tile is translucent now, so the color behind it comes from the site's own palette. Looks the same here, but makes life easier for the other lists.
- Load order separator colors and the rest of MGO's palette now live in this repo instead of the shared module, so the other lists can't accidentally inherit them.

### Fixed
- The little images and hover GIFs beside chapter headings were 404ing. No more!
- Three glossary entries and a VRAMr bullet linked unpublished pages. The links are gone until the referenced pages appear.

### Removed
- The old cover art, and their (unused, as it turns out) high-DPI variants.

## 2026-08-18

## Changed
- Increased virtual memory guidance (again).

## 2026-08-16

### Added
- FUS load orders and diffs, with custom branding.
- Shortcode for easy (and nice looking) mod list diffs.

## Changed
- Some minor markup and stylesheet changes for chapter headings
- Updated load order shortcode to accommodate lists that don't use the nested folder plugin that MGO uses.

## 2026-08-15

### Added
- New FAQs for opening Dwemer doors (like the door to Markarth) and restoring enemy healthbars.
- Load order for the first dev build of MGO 4.0 RC4

### Removed
- Notice saying that RC3 isn't out yet. It is!

## 2026-08-13

### Changed
- Fixed RC3 load order to include the file names, and noted that it has been released.

## 2026-08-11

### Added
- New Virtual Desktop guide.

### Changed
- Updated VRAMr guide to note that it may detect your Flatrim installation instead of Skyrim VR.

## 2026-08-10

### Changed
- Increased virtual memory recommendation to 60 GB for folks with 32 GB of system memory.
- Add an alert to the VRAMr guide reminding players to double-check that it's not pointed at Flatrim.

### Removed
- Page dedicated to Fake Edge VR (URL redirects to Combat now), and removed all incoming links across 5 other pages

## 2026-08-09

### Changed
- MGO 4.0 RC3 load order finalized (with the possible exception of the CSX version number)
- Onboarding page updated to match RC3, which differs significantly from RC2
- Update home page to reflect how to actually find the beta downloads
- Updated FAQ "brawling" answer to point out "VRIK Closed Fist"
- Updated Virtual Memory instructions to note that the 40 GB swap file just needs to be on a fast disk, not necessarily the one where MGO is installed.
- Increase NVIDIA shader cache requirement to 20 GB
- Clarified VR application (like Skyrim) vs. runtime (like Steam VR) in onboarding docs.
- Update several pages to reflect that Kvite controller bindings are now the default
- Update Magic page to reflect RC3 (and to generally be more thorough).

## 2026-07-30

### Changed
- Updated 4.0 RC3 (still in dev) load order.
- Moved Physical Collision VR out of the RC3 optional section (now part of the core list).
- Documented Blade and Blunt's optional Adjusted Difficulty Scaling companion.

## 2026-07-26

### Added
- New "Sheogorath in Solitude" 404 page.

### Changed
- Updated Onboarding and the load order for latest RC3 dev build.
- Scoped the `.highlight` CSS so it no longer clashes with the Relearn theme.

## 2026-07-23

### Added
- "Sync Plugins" screenshot and endorsement reminder.
- Nexus and MO2 screenshots in "Installing a Mod."
- Previously missing images.

### Changed
- Finished the per-question permalink anchors in the FAQ.
- Updated Tutorials copy and the "Installing a Mod" walkthrough.

### Fixed
- Repaired the broken "How To Play" chapter page.

## 2026-07-22

### Added
- FAQ page, with per-question permalink anchors and a click-to-copy icon.
- Alternate Perspective page and the RC3 Onboarding page.
- MGO 2.5.5 in the chapter page and navigation.
- FAQ link on the Reference chapter page.

### Fixed
- Cleaned up some Markdown formatting.

## 2026-07-21

### Added
- "Download CSV" button on the Load Order pages.
- MGO 2.5.5 (ENB) load order.
- Updated 4.0 RC3 (dev) load order.

### Changed
- Reworked load order colors: correct separator gradients inside and outside onboarding, zebra striping, and indentation.
- Made the load order filter, count, and buttons responsive.
- Updated Load Order copy to reflect the removed Status column.

### Fixed
- Repaired a broken controller diagram.

## 2026-07-20

### Added
- Searchable load order pages for RC2 and RC3.
- "Clean install" explanation in Onboarding.
- Built out the VRAMr page.
- Requirements note about moving the Steam folder manually (the easy way).

### Changed
- Updated Onboarding for RC2.
- Documented the latest Community Shaders features, including renderscale and performance tuning.
- Added "Sync Plugins" guidance to the Fake Edge page.
- Updated the Glossary and the Reference index.
- Styled code blocks (with an INI filetype label and syntax highlighting) and extracted SCSS rules into partials.

## 2026-07-16

### Added
- Tutorial for installing a mod.
- Built out the Reference chapter index.

## 2026-07-15

### Added
- Mod Highlights chapter index, with Spell Wheel VR, VRIK, and Weapon Throw VR pages.
- Magic page.
- Immersive Reading, Interactive Torches, and Interactive Instruments entries.
- Aside about OCU gestures.

### Changed
- Updated Combat, Marksmanship, and Movement pages.
- Minor edits to DovaVR and a re-order of the Fake Edge content.

### Fixed
- Fixed the VRAMr YouTube link, several broken links, and the missing low-DPI sidebar logo.

## 2026-07-13

### Added
- GitHub Issues configuration.
- Dynamic "next chapter" links.

### Changed
- Renamed "Appendices" to "Reference" and updated the glossary.
- Rearranged the mod-specific pages and other reference material.
- Updated the controller bindings chapter page.
- Added a "wait for MCMs" note.

### Fixed
- Repaired a broken link.

## 2026-07-10

### Added
- Dedicated DovaVR Locomotion page.

### Changed
- Renamed "Pre-Game" to "Onboarding" throughout the site.
- Updated the Movement page.

## 2026-07-09

### Added
- Performance chapter (the OCU and Community Shaders pages moved here).
- BETA alert.

### Changed
- Updated the glossary.

## 2026-07-08

### Added
- Skills & Perks page.
- SkyrimNet coverage.

### Changed
- Updated Onboarding to move "Stop Unsheathing" out of the optional section, and linked to the OCU page from Onboarding.
- Revised the Convenience and AI/Voice sections.
- Added a note about FPS selection with frame generation enabled.

## 2026-07-07

### Added
- Up-to-date OpenComposite Unleashed details.
- Fake Edge VR details, plus INI-editing instructions.
- Troned's recommended settings for Community Shaders.

### Changed
- Renamed "Before You Play"/"Pre-Start" to "Onboarding" and finished the onboarding flow for 3.9.0.7.

### Fixed
- Fixed shortcode issues.
- Disabled/hid the copy-to-clipboard buttons on code blocks.

## 2026-07-06

### Changed
- Updated the MO2 onboarding details for build 3.9.0.7 (in progress).

## 2026-07-05

### Added
- Custom video controls actually wired into the `video` shortcode.
- Kvite and Cangar binding details.

### Changed
- Extensive controller-binding documentation improvements, especially for Optimized Oculus.
- Improved the inline stick-press images.
- Applied SCSS nesting to more rules.

## 2026-07-04

### Added
- Custom video player controls.
- VR Safe controller bindings.

### Changed
- Expanded the intro copy (including Snippy's beta announcement) and updated the `aside` style.
- Clarified that using the SteamVR runtime means *not* using OpenComposite.
- Refactored custom video control CSS to SCSS.

### Removed
- Static experiments for the synergyvr.org homepage (now in a separate repo).

## 2026-07-02

### Changed
- Adjusted the sidebar logo spacing.
- Made footer links identifiable without hovering.

## 2026-06-30

### Changed
- Migrated the site to its new home at https://synergy.org/mgo (repo `synergyvr-org/mgo`), from its previous home at https://daveystrus.com/mgo-tutorial (repo `dstrus/mgo-tutorial`). Updated the base path from `/mgo-tutorial` to `/mgo`.
- Updated the README.

## 2026-06-26

### Added
- Discord invite.

### Changed
- Updated the MO2 walkthrough (in progress) and clarified installation instructions.
- Adjusted the MO2 onboarding separator colors.

## 2026-06-17

### Added
- Glossary.

### Changed
- Rearranged, simplified, and improved the glossary.
- Tweaked the topbar link hover color.

## 2026-06-16

### Fixed
- Fixed typos and H1/H2 line-height issues.

## 2026-06-15

### Changed
- Replaced the Sovngarde font with Futura and restyled chapter headings (with color adjustments).
- Added a static test page with a custom video player.

### Fixed
- Fixed the `control` shortcode's display when nested inside another shortcode.

## 2026-06-03

### Added
- Parallax test page (in progress).

## 2026-05-31

### Added
- Inline controller diagrams.
- "Convenience" subheading for optional mods.

### Changed
- Updated the shader compilation details.
- Clarified what is and isn't written to the Overwrite folder, what "Verify integrity of game files" does, and the Virtual File System.
- Replaced the old icon links with the new MGO 4.0 icon (with preview).

## 2026-05-26

### Changed
- Updated the VRIK bindings copy to mention Index controls.
- Updated the "Pre-Game" page for MO2 as of 3.9.0.4.

## 2026-05-25

### Added
- `steam` shortcode and the start of the Interaction details.

### Changed
- Updated the README.

## 2026-05-24

### Changed
- Updated the main and sidebar with MGO 4.0 logos.

## 2026-05-20

### Changed
- Updated branding for MGO 4.0, began updating the MO2 changes, and updated the VRIK bindings image.

### Fixed
- Fixed a typo.

## 2026-05-19

### Changed
- Updated the favicon and background gradients.

## 2026-05-17

### Added
- Marksmanship content.

### Changed
- Updated branding.

## 2026-05-14

### Changed
- Updated the Interaction page.

## 2026-05-12

### Changed
- Started building out the "How To Play" sub-pages and replaced the interaction GIF.

## 2026-05-09

### Added
- `chapter-heading` shortcode and "How To Play" GIFs.

### Fixed
- Fixed a typo and removed a footnote that failed to parse.

## 2026-05-08

### Added
- "How To Play" chapter page, with placeholders for its sub-pages.

### Changed
- Renamed the Alternate Start page.

## 2026-05-07

### Added
- Built out the "Before You Play" and "First Launch" chapter pages.
- Filled out "Start a New Life" with footnotes.
- Videos on the home page.

## 2026-05-06

### Changed
- Improved the alert gradient, the "next" button background, and added a bunch of new background images (Dragon Claw, Amulet of Mara, Kartaag's Skull); removed unused styles.
- Updated the note about broken RaceMenu options.

## 2026-05-05

### Changed
- Updated cover and main content to scroll independently of the topbar.
- Updated the home page with the logo and removed the cover screenshot.

### Fixed
- Added a missing image.

## 2026-05-04

### Added
- "Monstrosity" image and "undress" info on the character creation page.

## 2026-05-03

### Changed
- Added video borders.
- Stopped auto-hyphenating page titles (H1).

## 2026-05-02

### Added
- Character creation page, with captioned videos and character-naming info.

### Changed
- Mentioned the Experience mod and increased the opacity of info-box background gradients.

### Fixed
- Fixed typos.

## 2026-05-01

### Fixed
- Fixed the repeating background attachment and applied it to the active sidebar link.

## 2026-04-30

### Changed
- Added a repeating background image.

## 2026-04-28

### Added
- MO2 Overwrite folder page.

## 2026-04-27

### Changed
- Rearranged the Community Shaders intro and updated background art.

## 2026-04-24

### Added
- First Launch section and the Community Shaders page.

### Fixed
- Fixed banner-image JS that was overwriting `window.onload`.

## 2026-04-23

### Changed
- Randomized the alert-box backgrounds and added helmet/mask art (Daedric, Dragon Priest, Dwarven) to the rotation.

## 2026-04-22

### Changed
- Updated the VRIK bindings diagrams with a new photo angle and separate front and side views.

## 2026-04-21

### Added
- VRIK controller bindings and OCU keyboard instructions, in their own section.
- Music-replacement mod descriptions and the start of the AI section.

### Changed
- Formatted external links more consistently and linked the shader cache instructions from the installation page.

## 2026-04-20

### Added
- MO2 page (in progress) and OpenComposite page.
- OCU screenshots, MO2 shortcut menu and configuration details.
- Detailed shader cache size instructions.
- Nexus page links.

### Changed
- Linked full-size images from smaller, captioned versions; randomized the h1 banner screenshots; added background art for asides; removed chapter numbers; added a "reboot after installing runtimes" note; decorated the Nexus and GitHub links.

### Fixed
- Fixed the webfont path and prevented mid-word breaks.

## 2026-04-19

### Added
- Virtual memory screenshots.

### Changed
- Replaced most PNGs with WebP.

### Fixed
- Fixed H2/anchor spacing.

## 2026-04-18

### Changed
- Cleaned up the logo/title layout.

## 2026-04-17

### Added
- Initial deployment of the site: Hugo with the Relearn theme, GitHub Actions deployment, favicon, and the Sovngarde webfont.
- Core shortcodes (`file`, `btn-inline`, asides, and captions).
- Start, Installation, Requirements, and home pages, with "next" links between chapters.
- MGO desktop-shortcut instructions, with video.

### Changed
- Expanded Requirements (NVMe storage, virtual memory details, and a game-folder move link) and refined page titles.
- Canonified URLs.

### Fixed
- Fixed image URLs and file extensions, the `btn` shortcode, and a stray `C:\Program Files` path.

## 2026-04-05

### Add
- Everything! Initial commit.
- Initial Hugo configuration.
- Initial shortcodes (resurrecting ones from past projects and making them work with the current Hugo release; it's been a few years!)
- Began writing initial content: Home, Requirements, Installation, Start.

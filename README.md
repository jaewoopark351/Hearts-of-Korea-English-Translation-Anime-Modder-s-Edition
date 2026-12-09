# Hearts of Korea English Translation (Anime Modder's Edition)

British English localisation for the current **Hearts of Korea** revision. The translation covers the mod's Korean text, including national focuses, events, news, decisions, national spirits, names, equipment and the domestic influence panel.

The aim is faithful English that sounds natural to a British reader, including someone unfamiliar with Korean history and culture. Accuracy takes priority over speed. The original alternative history, characters, humour and gameplay information are preserved.

## Playing in English

This is a localisation submod and requires the underlying Hearts of Korea content. Select **English** as the game language and enable the standard HoK revision followed by this translation. Keep **Korean Language** and the legacy English translation disabled for an English playthrough. After updating the files, restart the game to load the updated text.

The [mod descriptor](descriptor.mod) currently declares:

| Item | Declared value |
| --- | --- |
| Mod version | `1.0.0` |
| HOI4 version | `1.19.*` |
| Current translation Workshop item ID | `3823285419` |

The current release is [Hearts of Korea English Translation (Anime Modder's Edition)](https://steamcommunity.com/sharedfiles/filedetails/?id=3823285419). Item `3370616163` belongs to the legacy English translation and is not this release's upload target. These are metadata values; the compatibility checks completed so far are described below.

The descriptor lists both of these dependency names:

- `하츠 오브 코리아 Hearts of Korea[1.19 호환](씹덕 모드 제작자 개정)`
- `하츠 오브 코리아 Hearts of Korea[Road to 56 호환]`

The current translation targets the standard Korean source in `C:\hoi\hearts_of_korea`, published as [Hearts of Korea for HOI4 1.19](https://steamcommunity.com/sharedfiles/filedetails/?id=3793992662). Both dependency names exactly match the corresponding local mod descriptors and are retained as ordering entries. Their presence is not a declaration that the two base variants belong in the same playset or that this translation is compatible with both.

The local launcher configuration checked on 20 October has the standard HoK revision first and this translation second, with English selected. Korean Language, the legacy English translation and the Road to 56 variant are not enabled in that configuration. Subsequent game runs confirmed English output in sampled country selection, focus, national spirit, decision and event screens. The detailed scope and limitations are recorded in the [implementation and game verification report](docs/2026-10-20-implementation.md).

### Playsets to verify

| Test | Enabled content | Status |
| --- | --- | --- |
| A: standard English baseline | Current standard HoK revision and this translation; English language; Korean Language and the legacy translation disabled | Sampled English output confirmed; country-history follow-up below; introductory event overflow unresolved |
| B: Korean Language comparison | Test A with Korean Language added before the two HoK entries | Mixed Korean and English reproduced; unsuitable for an English playthrough |
| C: Road to 56 | The Road to 56 and its HoK compatibility port with built-in English; this standard translation disabled | RT56 port English checked statically; game display untested |

The installed Korean Language mod supplies English-channel Korean text and overlaps 79 translation keys, including country, party and place names. It also supplies fonts and interface files. In Test B, the main menus and some map labels became Korean while the sampled HoK country, party and focus names remained English. This is an observed result for that configuration, not a claim that all 79 overlaps were individually checked or that every load order behaves identically. The original HoK descriptor's dependency is preserved.

**The HoK Road to 56 port now includes its own British English localisation.** Select English and use that built-in translation with The Road to 56; keep this standard-source translation submod disabled in that configuration. The port's built-in English defines 32 unique keys absent from this standard translation, including four successor-equipment names, and several shared state IDs refer to different places. For example, this translation names `STATE_1028` Hamgyeong, while Road to 56 uses it for Dalarna. The standard submod would therefore still risk renaming unrelated regions. The retained RT56 dependency entry does not establish compatibility. The [RT56 design record](docs/rt56-compatibility-design.md) distinguishes the earlier separate-build proposal from the port's integrated English.

### Country history and long events

The country-selection history panel now has a larger text area and a scrollbar. The candidate allowed all three paragraphs of Korea's English history to be read at 1920×1080. The identical GUI file passed the deployed 1280×720 check with English selected, windowed mode, UI scale 1.0 and only the standard HoK and this translation enabled. Korea's final paragraph was accessible by dragging the scrollbar; Germany's shorter two-paragraph history fitted, and the country-selection button worked. These results cover the sampled country-history panel. The [UI verification report](docs/2026-10-20-ui-verification.md) records the conditions and evidence.

**The long introductory event still overflows.** Event-window trials C1, C2 and C3 did not provide usable access to both the complete text and the choices; C2 and C3 truncated the body. No event-window override was adopted. The country-history change does not resolve this event problem, and full release verification remains incomplete.

## Translation approach

- Translate the current Korean source in full, checking the surrounding events, focuses and scripts when meaning depends on context.
- Use natural British vocabulary, grammar and spelling. Established official names retain their recognised spelling.
- Preserve each speaker's voice, political perspective, irony and humour. Explain unfamiliar concepts through clear wording while retaining the Korean setting.
- Keep dates, quantities, costs, conditions, durations, cooldowns and cancellation rules precise.
- Preserve localisation keys and technical expressions, including variables, substitutions, colour codes, icons and escaped line breaks.
- Check existing English against the current Korean text before reusing it. The source mod's `english` directory contains substantial Korean text and is not a complete English translation.

## Update of 9 December 2026

Added the new German submarine procurement paragraph to **The State of the Navy**. It preserves the decade of large purchases and technical cooperation, recent refits and equipment standardisation, and continuing maintenance, crew training and German-made parts costs. The source gives no fixed submarine count in this narrative. The original five paragraphs are unchanged; the translation remains **54 files and 3,211 keys**.

Korean comparison, independent meaning review and full static localisation checks passed. RT56 now includes the same paragraph in its own Korean and English; continue using its built-in English with this standard translation disabled. The base mods supply the starting-submarine reinforcement update. This review did not run the game, so the longer event's display and clipping remain unverified. See the [9 December update record](docs/2026-12-09-source-update.md).

## Update of 6 December 2026

The [6 December source review](docs/2026-12-06-source-update.md) covers **78 revised values in two files**: 36 communist/fascist focus titles and 42 non-aligned/royal focus descriptions. These translations were already present when this review began; source and independent meaning checks confirmed them, with one correction from ‘the Yamato people’ to ‘Yamato’ to follow the revised national reference. The standard translation remains **54 files and 3,211 keys**. The same 78 values now match RT56's built-in English, including the review correction; variant-specific conditions and state references are retained. The new wording has been checked statically; this review did not run the game.

## Update of 5 December 2026


The latest source recheck confirms **54 English localisation files and 3,211 keys**, matching the current standard Korean source. All **32 new keys and 261 revised values** from the ideological and MMA updates are already reflected in the working translation and were preserved. Full static localisation checks passed, and independent meaning reviews found no further required corrections. RT56 includes English for the same changes; use its built-in English with this standard submod disabled. This recheck did not run the game or repeat the earlier display tests. See the [latest source recheck](docs/2026-12-05-source-recheck.md).

A further update names the **Military Manpower Administration I/II** and translates its five additional call-ups: **30 values in two files** (six revised and 24 new). Checks cover a human mixed-choice five-round run, more than 90 days without recurrence, cancellation boundaries and separate completed, ended and reloaded-save inspections (**19, 18 and 17 checks**). The later completed-save reload used Korean with HoK and a loss-test overlay, with this translation disabled. One natural AI event sequence passed its **three assertions**, accepted all five call-ups and remained capped through the daily check 91 days after completion; its focus prerequisites and final focus were prepared by a fixture. The latest accept, defer and next-round tooltips were read in both Korean and English game windows, including valid-only effects and safe closure of invalid notices. **The revised fifth-round completion tooltip has only been checked statically.** All eight original configuration files were restored byte for byte, including the original Korean language settings; 211 existing saves retained their recorded sizes and modification times, and the test processes were closed. These scoped results do not establish every text, political route, older save, DLC set or multiplayer case. The [MMA call-up update record](docs/2026-12-05-mma-callup-update.md) records the separate evidence and remaining limits.

A later update on 5 December translates the revised communist and fascist focus names and speeches, connected policy text and four new political-power spirits: **269 values in nine files** (261 revised and eight new). Scoped source, meaning and preservation checks are complete. Representative English focus text was checked through normal completion, and a new political-power spirit was checked after reloading a new save with the diagnostic mod disabled. These samples do not cover all 269 values or older saves; the save retains diagnostic event-history warnings, recorded separately from spirit persistence. The [ideological focus update record](docs/2026-12-05-ideological-focus-update.md) gives the sources, terminology and remaining checks.

Earlier on 5 December, nine British English strings were added for **Asia's Arsenal of Democracy**: its domestic event, world news, options and factory-placement tooltips. The standard Korean source and translation then each contained **52 localisation files and 3,179 keys**. The text preserves the six initial military factories, four additional factories on selecting the option, events after placement, and retained grants when territory or building space is unavailable. Existing translations are unchanged.

Korean comparison, independent semantic review and full coverage, encoding, syntax and protected-token checks passed. Standard-game checks confirmed the focus tooltip and, with a temporary startup trigger, the domestic event and option tooltip. The world news loads in English, but its final line still partly overlaps the confirmation button at 1280×720, UI scale 1.0. This display issue remains unresolved. The [5 December update record](docs/2026-12-05-source-update.md) separates static checks from game observations and records the exact source revisions. RT56 already includes English for the same nine additions; continue using its built-in English with this standard translation disabled. City/unit placement, source refactoring and starting submarines are supplied by the base mods and require no copied gameplay files in this translation.

## Update of 20 November 2026

The standard Korean source and this translation now contain **51 localisation files and 3,170 keys**. Added 20 strings for repeatable support for Chinese and Japanese democrats, the Korean Secret Intelligence Service and the Free Republic of Shandong. Updated six existing focus descriptions and tooltips to match the current Korean, including support-based Japanese civil-war shares and Shandong's founding territory, military defections and Korean dominion status.

All 26 values passed Korean-to-English comparison and an independent English review. Coverage, encoding, syntax and protected-token checks passed. A new standard English game confirmed sampled intelligence and Shandong text. At the configured 1280×720 resolution, the intelligence description's final line overlaps the Effect heading and the long Shandong tree tooltip clips; the Shandong detail window provides a working effect scrollbar. These display issues remain unresolved. The [20 November update record](docs/2026-11-20-source-update.md) records the exact scope and untested gameplay. RT56 already includes English for these additions; continue using its built-in English with this standard translation disabled. The standard source's faction invitation when Korea is not the faction leader remains a separate gameplay question, documented in the [source review notes](docs/source-review-notes.md).

## Update of 14 November 2026

The standard Korean source and this translation still contain **48 localisation files and 3,150 keys**. Removed the obsolete sentence promising Hong Beom-do, Kim Jwa-jin and Ahn Jung-geun at the start of Super-Korea; their military roles now unlock through **Prepare for the Next War** in new games. The rest of the option description and all other localisation files are preserved. The new automatic commander tooltips use existing English names.

Coverage, encoding, syntax and protected-token checks passed, and the revised value matches the RT56 port's built-in English. Portrait, generated-name and news-trigger updates come from the base mod. **The current changes have not been tested in the game.** Continue using RT56's built-in English with this standard translation disabled. The [14 November update record](docs/2026-11-14-source-update.md) records the exact source versions, changes and remaining checks.

## Review of 11 November 2026

The current standard Korean source and this translation each contain **48 localisation files and 3,150 keys**. The 36 new strings for American defence costs, stationing negotiations, dominion status and related events were already present in an uncommitted English file. Comparison with the Korean, connected scripts and an independent English review found no required corrections, so all localisation files were preserved byte for byte. The fission research bonus is generated from the source script and requires no additional translation.

Static checks passed for coverage, syntax, encoding and protected tokens. The RT56 port's new 36-string module is byte-identical to this translation, and its existing corporate terminology also matches. There are still 102 earlier wording differences where the Korean is identical; these are listed separately from variant-specific text. **The current additions have not been tested in either game configuration.** A source-side exception for old treaty saves without the new national spirits is recorded for follow-up. The [11 November source review](docs/2026-11-11-source-update.md) records the exact scope and remaining checks.

## Review of 10 November 2026

At this review, the standard Korean source and this translation each contained **47 localisation files and 3,114 keys**. Six new strings for northern industrial investment projects and 11 updated strings for separate southern/northern projects and the nuclear research place name were already present in the working tree. Comparison with the then-current Korean, connected scripts and an independent English review confirmed them; those localisation files were preserved byte for byte.

Static checks passed for coverage, duplicates, syntax, UTF-8 BOM, headers, versions, protected tokens and escaped line breaks. **The current changes have not been tested in the game.** The RT56 port separately includes the industrial update in its own English and has one additional civic tooltip absent from the standard source. Keep this standard submod disabled when using RT56. The [10 November source review](docs/2026-11-10-source-update.md) records the exact scope, source versions and remaining screen checks.

## Review of 9 November 2026

At this review, the standard Korean source and this translation each contained **47 localisation files and 3,108 keys**. The 8 November commit already included 56 new strings for split-state names, national development projects and civic tooltips, plus five updated education, industrial investment and naval research descriptions. A fresh comparison against the Korean and connected scripts confirmed that coverage and corrected five wording details in two files, including regional scope and consistent place spelling.

Static checks passed for file/key correspondence, duplicates, English headers, UTF-8 BOM, versions, protected tokens and escaped line breaks. **This review did not test the current text in the game.** The RT56 port already includes English for the new strings; its state IDs and variant-specific text remain separate. Use its built-in English with this standard submod disabled. The [9 November source review](docs/2026-11-09-source-update.md) records that scope and the then-outstanding nuclear research place-name imprecision, resolved in the 10 November source update.

## Update of 31 October 2026

Updated against the standard Korean source at commit `07de265c1e992abb6584bdfcdf140320188c07f9`. This source update adds **6 localisation files and 73 keys**, with no changes to existing Korean values. All 73 new strings are translated and independently reviewed against the Korean and connected scripts: civilian nuclear research, military industrial organisation specialisations, naval captain UI, the Nagasaki raid, research facilities and Soyanggang Dam floodgate operations.

The translation now has **44 English localisation files and 3,048 keys**, matching the standard Korean source. The existing 38 localisation files are unchanged. Checks passed for file/key correspondence, duplicate keys, English headers, UTF-8 BOM, versions, protected tokens and escaped line breaks. The raid's `10%p` experience reward is rendered as **10 percentage points**.

The RT56 working-tree update was checked separately at HEAD `e871bd1246152c2d32f67c43181441ff31a706e7`. Its naval, air and nuclear research tooltips refer to different state IDs; the standard translation keeps its own IDs. This remains the standard-source submod, and neither source folder was modified.

**The new English text has not been tested in the game.** Existing screen-test results above do not cover these additions. The [31 October update record](docs/2026-10-31-source-update.md) records terminology choices, an inherited captain-experience wording inconsistency and the remaining screen checks. Static evidence is stored in `C:\hoi\test\hok-english-translation-anime\20261031-source-update-01\`.

## Update of 20 October 2026

This update was prepared against branch `feat/korean-focus-expansion-ai` in `C:\hoi\hearts_of_korea`, at source commit:

```text
d4031aaa0c1f85bb89b0e6ca21d041beade8bd26
```

| Recorded result | Count |
| --- | ---: |
| English localisation files | 37 |
| Keys in the initial source comparison | 2,971 |
| Previously missing keys added | 1,112 |
| Existing translation values revised | 1,155 |
| Existing values retained after review | 704 |
| Obsolete keys removed | 205 |

The old Japanese localisation override was replaced by the current source's namespaced content. Outdated map-name overrides were also removed so that old identifiers would no longer rename unrelated locations.

The recorded static checks passed: matching source and English key sets, no duplicate keys, no untranslated Korean display text, UTF-8 BOM and English headers, preserved key versions, protected tokens, escaped quotation marks and line-break counts. Translators checked the Korean text and English wording, with additional independent review of the country events and selected existing files.

At the initial update stage, game display was untested. Later runs on HOI4 `1.19.3.0.c01a (b244)` confirmed sampled English text and reproduced a long-event overflow. They do not establish complete coverage of all branches, dynamic expressions, saved games, DLC combinations or Road to 56. Earlier logs and subsequent test logs are kept as separate evidence.

### Release audit of 20 October 2026

At the release-audit stage, the local source matched the commit above. The installed game's launcher metadata reports HOI4 `1.19.3.0`; the older `1.19.2` development records are not a test of this translation on the installed version.

The audit corrected the current Workshop ID in this README. The project's `descriptor.mod` and the registered local `.mod` already contained the correct ID, `3823285419`, and were preserved. Public Steam metadata identifies the new item as an HOI4 mod; matching upload dates do not prove that published source files are identical to the local Git commit.

Two English strings received small corrections: the RagnaROK option's ordinary status annotation now uses parentheses, and a past-tense error in the 1946 election event was corrected. The parenthesis change avoids confusion with dynamic-localisation notation; an actual engine error from the former brackets has not been reproduced. Valid variables and scripted expressions were left intact.

At the release-audit stage, game display checks could not proceed because the Windows Computer Use connection was unavailable. The connection subsequently recovered and allowed the A/B tests above. The historical [release audit](docs/2026-10-20-release-audit.md) retains its original NOT TESTED results; the [later implementation report](docs/2026-10-20-implementation.md) records the actual runs.

One source inconsistency is preserved in `KOR_conquest_indu_desc`: its opening verse refers to the west, while its parenthetical explanation refers to the east. The translation retains both rather than choosing a direction without sufficient evidence.

The later review compared all 2,971 Korean and English values and corrected 14 values in 10 files, including reinforcements described as volunteers, an ambiguous reference to communism, missing equipment wording and unclear policy descriptions. The subsequent country-history GUI change preserves those 37 localisation files and 2,971 keys. Unresolved source and script discrepancies are listed in the [source review notes](docs/source-review-notes.md). [Road to 56 support has a separate design](docs/rt56-compatibility-design.md); no RT56 build has been released by this work.

### Emergency shipbuilding source update of 20 October 2026

The source HEAD remains `d4031aaa0c1f85bb89b0e6ca21d041beade8bd26`, with local changes adding the Emergency Special Shipbuilding Programme and increasing Vision 1950 dockyard output from +20% to +30%. These working-tree changes are now included in the translation baseline; they are not part of that source commit.

Added `localisation/english/HOK_KOR_emergency_shipbuilding_l_english.yml`, translating all four new decision and national-spirit strings from Korean. The description preserves the cost of 150 political power, 180-day duration, restriction while active, and unlimited reuse after expiry without an additional waiting period. Existing Vision 1950 text contains no fixed output percentage, so its generated +30% modifier needs no additional translation override.

The current source and translation each contain **38 localisation files and 2,975 keys**. Existing Korean values are unchanged from the earlier baseline. Static checks pass for file/key correspondence, duplicate keys, UTF-8 BOM, English headers, versions, protected tokens and escaped line breaks. The earlier reviewed colour ordering and ordinary-language brackets are retained. The four new strings also received independent review against the Korean source and connected scripts.

The game launched with English menus, but the new decision and national-spirit text remains NOT TESTED in the game: the temporary external startup fixture did not load. The original language and mod configuration were restored, and the temporary fixture was removed. Evidence is stored outside the mod in `C:\hoi\test\hok-english-translation-anime\20261020-source-update-01\`.

### Alignment with the updated RT56 English wording

Compared the current English and Korean files in `C:\hoi\hearts_of_korea_Road_to_56`, at HEAD `1cb07066bc929489293a21f9418f3d427cfab8a6` plus its local emergency-shipbuilding update. Of the common English values, 2,691 were already identical. The four emergency-shipbuilding strings use identical Korean in both variants and now match the port's reviewed British English, including **Launch the Emergency Special Shipbuilding Programme**. Their cost, duration and reuse conditions are unchanged.

The remaining 25 common-value differences reflect different Korean text: 24 Manchurian descriptions contain RT56-specific target-state conditions, and the RagnaROK description omits options removed from the port. These differences are preserved, together with the 27 RT56-only keys and 255 standard-only keys. This project remains the standard-source translation with 38 files and 2,975 keys; the RT56 port has 37 files and 2,747 keys, including its four new shipbuilding strings.

Static checks and independent review confirm the four adopted values, Korean correspondence, numbers, protected tokens, English header, BOM and file structure. This wording alignment has no new game-display test. Both source folders, existing unrelated translations and game settings are preserved. Comparison and validation evidence is in `C:\hoi\test\hok-english-translation-anime\20261020-rt56-wording-align-01\`.

### Resource expansion source update of 7 November 2026

Added the four British English strings for **Expand the Gangwon Coal Mines** and **Expand the Pohang Steelworks**, using the latest Korean source, including its uncommitted changes. Both descriptions retain the current narrative text; requirements and numerical effects remain in the game's generated tooltips. The existing 3,048 Korean values are unchanged from the previous baseline. Source and translation now each contain **45 localisation files and 3,052 keys**.

Static checks and independent source review passed. An English run of the standard variant confirmed both decision titles and complete descriptions, together with the generated prerequisite and effect tooltips, without clipping in the tested window configuration. Decision execution and the focus reward window were not tested.

The RT56 source was checked separately and already includes English for the same four new strings. Its state IDs and variant-specific text remain separate; this standard-source submod's RT56 compatibility status is unchanged. See the [source update and verification record](docs/2026-11-07-source-update.md).

## Project files

```text
localisation/
  english/
    *_l_english.yml
    replace/
      *_l_english.yml
interface/
  frontendgamesetupview.gui
AGENTS.md
docs/
descriptor.mod
README.md
thumbnail.png
```

English strings use the game's `l_english:` channel. British English is the writing convention within that channel.

## Working on the translation

Read [AGENTS.md](AGENTS.md) before editing. The current Korean source and its related design notes are held in:

```text
C:\hoi\hearts_of_korea\localisation\korean\
C:\hoi\hearts_of_korea\docs\
```

Use that current source as the translation baseline. Historical releases can help establish provenance, but do not override its text or settings.

For RT56-specific work, use `C:\hoi\hearts_of_korea_Road_to_56` as the separate read-only Korean source. Keep its keys, state IDs and source version separate from the standard release.

Work in connected groups of focuses, spirits, decisions, tooltips and events. Compare the English with the Korean for meaning and completeness, then read the English independently for clarity and natural phrasing. Record unresolved source ambiguities and distinguish static checks from actual game observations.

Localisation `.yml` files must retain **UTF-8 with BOM**, the `l_english:` header and their existing technical syntax. HOI4 localisation is not ordinary YAML; generic YAML formatters must not rewrite these files.

The GUI override is the complete installed HOI4 `1.19.3` `interface/frontendgamesetupview.gui`, with only the shared country-history widget changed: `maxHeight` from `30` to `190`, and `scrollbartype = "standardtext_slider"` added. It applies to the country-selection history widget across countries. Other GUI definitions retain their installed bytes, and no `eventwindow.gui` is included. Future game updates require comparing this whole-file override with the new installed file and reapplying the small change. Compatibility with other UI mods that replace the same file is untested.

Create all new test scripts, fixtures, temporary reports, copied logs, screenshots and test backups inside this project's dedicated external directory:

```text
C:\hoi\test\hok-english-translation-anime\<task-or-run-id>\
```

The 20 October update's backups and review records are stored locally in:

```text
C:\hoi\test\hok-english-translation-anime\20261020-full-update-01\
```

That directory includes `completion_report.json`, `validation.json` and the translators' review records. It is separate from the mod's runtime files.

The later release audit, including its pre-change copies, scanner, dependency and Workshop identity reports, is stored in:

```text
C:\hoi\test\hok-english-translation-anime\20261020-release-audit-01\
```

The full text review and later UI investigations have separate local evidence folders:

```text
C:\hoi\test\hok-english-translation-anime\20261020-implementation-01\
C:\hoi\test\hok-english-translation-anime\20261020-implementation-02\
C:\hoi\test\hok-english-translation-anime\20261020-implementation-03\
```

Keep reports, logs, screenshots and backups as evidence. Remove one-off diagnostic code and temporary test mods after their work is finished, following `AGENTS.md`; preserve reusable tools and user files.

When reporting a translation issue, include the localisation key if available, the English shown, the corresponding Korean passage and the relevant screen or event. This makes it possible to check meaning and context together.

## Credits

Hearts of Korea's original creators and contributors retain credit for its setting, writing, gameplay and assets. This project provides English localisation for the current revision. Existing attribution comments are retained in the localisation files.

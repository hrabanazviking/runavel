# Sága Research Ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals for this repository alone. These are research suggestions, not implemented changes or executed tests. A short or empty list reflects the evidence available in that day's review.

## 2026-12-16

Source revision: Head `0d356a5f`; scope: runavel/cli.py, cipher.py, divination.py; packaging.

1. _encode_substitution: offer strict unknown-character policy; punctuation and non-Latin tests.
2. _decode_substitution: report ambiguity as alternatives; test multi-phoneme runes.
3. shift methods: normalize negative keys consistently; canonical round-trip fixture.
4. _encode_wyrd: expose structured weights and lossy label; assert weight total.
5. Divination.__init__: permit injected RNG; verify two fresh seeded sequences.
6. draw_three_aett: validate membership and duplicate positions; deterministic each-aett fixture.
7. interpret: separate interpretation data from output styling; verify identical meanings.
8. _resolve_format: reject incompatible explicit format and suffix; test PNG to SVG suffix.
9. _write_output: atomic replacement with opt-in overwrite; failed conversion preserves bytes.
10. packaged PNG extra: smoke-test SVG without native dependencies and PNG with extra.

## 2026-12-17

Source revision: Not recorded in the original report.

1. cmd_info: disambiguate multiple matches and offer the resolved canonical name; check a shared alias fixture.
2. cmd_draw: produce machine-readable output separately from display glyphs; snapshot one fixed draw.
3. cmd_spread: label output positions by stable identifiers for programmatic consumers; verify the IDs survive translated labels.
4. _build_svg_options: bound input dimensions and reject invalid ratios with actionable usage text; test nonpositive dimensions.
5. cmd_render_bindrune: preserve explicitly ordered input runes through rendering; compare reversed sequences.
6. cmd_render_circle: make start-angle and direction explicit in options; validate the coordinates of two opposite items.
7. cmd_render_futhark: assert deterministic ordering when exporting a whole alphabet; compare stable glyph metadata.
8. cmd_render_stave: add an explicit plain-output mode with a documented SVG structure; inspect output for unwanted card text.
9. cmd_render_all: return a manifest of per-artifact results so interrupted batches are reproducible; mock one failed render among several.
10. pyproject.toml: assert script entry-point agreement with documented module invocation; snapshot help text from both after a disposable wheel install.

## 2026-12-18

Source revision: Not recorded in the original report.

1. runavel/cli.py cmd_shift_encode: Preserve explicit zero instead of conflating it with an omitted key; compare zero-shift and default outputs.
2. runavel/cli.py cmd_shift_decode: Share key normalization with encoder and test negative/oversized keys round-trip where conversion is reversible.
3. runavel/cli.py cmd_encode: Add a quiet result-only mode for pipelines; verify decorated output remains default.
4. runavel/cli.py cmd_decode: Capture unsupported-rune policy in structured output; verify a string with punctuation leaves its payload distinguishable from diagnostics.
5. runavel/cli.py cmd_wyrd_encode: Label the CLI result as lossy in generated help; assert a no-round-trip warning is present.
6. runavel/cli.py cmd_futhark: Test plain output without terminal styling; verify all glyph rows remain available to a screen reader.
7. runavel/cli.py cmd_info: Offer suggestions based on normalized rune names without silently changing requested identity; test a single typo and ambiguous spelling.
8. runavel/cli.py cmd_draw: Inject a seeded random provider for reproducible fixtures; verify default remains unseeded and callbacks receive stable rune identifiers.
9. runavel/cli.py _build_svg_options: Test theme selection alongside explicit caller overrides and document precedence.
10. pyproject.toml: Add build-time verification that declared console script resolves from a wheel without importing optional rendering extras; check in an isolated environment.

## 2026-12-19

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. runavel/cli.py _resolve_format: Pin precedence when suffix and explicit format disagree; verify inconsistent requests have a clear, stable result.
2. runavel/cli.py _write_output: Separate serialization from destination selection; test stdout and a temporary file receive the same SVG bytes when no conversion is requested.
3. runavel/cli.py _write_output: Surface missing optional PNG support as a format-specific diagnostic; check a fake SVG-only environment still completes SVG writes.
4. runavel/cli.py cmd_render_rune: Validate export commands never partially overwrite an existing output on failed conversion; exercise failure using a fake writer.
5. runavel/cli.py cmd_render_bindrune: Keep normalized labels separate from caller order; verify reversing two inputs only affects rendering where order is semantically relevant.
6. runavel/cli.py cmd_render_spread: Provide a text counterpart to generated visual output; verify it names the same draw sequence without depending on fonts.
7. runavel/cli.py cmd_spread: Clarify result label order when a spread uses multiple positions; test data position order survives plain formatting.
8. README.md SVG/PNG Rendering: Document the implications of sending rendered output to stdout versus a destination; verify examples don't mix payload and progress text.

## 2026-12-20

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. `cmd_spread`: separate timestamp acquisition from presentation to make fixture snapshots repeatable while retaining local time in normal use; compare two snapshots with an injected fixed clock.
2. `cmd_info`: list candidate rune display names for an exact normalized alias collision rather than picking one silently; verify a synthetic alias ambiguity and an ordinary exact match.
3. `_build_svg_options`: centralize construction from a single declared set of render arguments so different renderer commands cannot diverge when a flag is introduced; compare options for rune, spread, and bindrune inputs under a common flag set.

## 2026-12-21

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. `cmd_draw`: expose optional deterministic seed selection consistently with spread for demonstrations; verify repeated single draws with the same supplied seed and separate behavior when omitted.
2. `cmd_render_circle`: treat repeated highlight names as one highlight while retaining first-requested order; compare SVG produced for duplicate and unique equivalent lists.
3. `cmd_render_rune` and `cmd_render_stave`: share entity lookup across both renderers so valid rune aliases do not depend on selected renderer; compare reference, card and stave lookups of the same symbol.
4. `cmd_info`: return a tested nonzero outcome for unresolved rune lookup so shell callers can detect it without parsing copy; contrast a recognized Unicode rune and an unknown label.
5. `cmd_render_spread`: derive descriptive and filename timestamps from one acquired instant, avoiding mismatched dates at rollover; inject midnight rollover and compare both rendered fields.
6. `cmd_futhark`: add a simple single-column presentation option for narrow terminals and screen readers; confirm the same sequence of rune names with a narrow simulated terminal.

## 2026-12-22

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. In render_rune_stave either honor the width parameter by padding the existing stave rows or remove the unused argument with compatibility notice; test width six and width twelve using a known rune.
2. In render_rune_circle choose a placement grid that has at least 24 distinct positions before plotting, or report a too-small radius; count unique rune glyphs at the minimum accepted radius.
3. In render_rune_circle keep highlighting in a separate presentation layer so a decorated glyph cannot consume an adjacent column silently; check a highlighted and unhighlighted ring preserve the same glyph centers.
4. In render_rune_card centralize the field truncation logic so ellipsis and closing quotes receive a consistent width budget; check boundary-length meanings and galdr entries against the border.
5. In render_spread_visual wrap multiline player questions into separate framed lines rather than allowing line breaks in a frame cell; compare visual boundaries for one-line and two-line fictional questions.
6. In render_spread_visual validate a minimum supported width before calculating separators, and indicate the supported minimum in the exception; check widths zero and the accepted minimum.
7. In render_futhark_table provide a test for membership and order independent of the strings' visual representation; check each canonical rune appears in its own entry even when a heading contains the same glyph.
8. In RUNE_STAVES enforce equal row count and declared shape coverage for all known characters at test time, so an accidental new artwork entry is detected without a visual inspection; compare the table keys with the canonical dataset.

## 2026-12-23

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. In Divination.interpret handle an empty Spread with a clear validation result before computing a dominant element; test an explicitly constructed empty sequence as well as a normal seeded draw.
2. In Divination.interpret represent tied dominant elements explicitly rather than selecting the first encountered tally key; compare reordered draws that preserve the same element counts.
3. In Spread.__str__ optionally include timestamp metadata when supplied so an archived reading has a stable presentation date instead of an implicit current-time assumption; inspect output from a fixed dated spread and an undated one.
4. In Divination.interpret separate the digit-sum reduction into a small validated arithmetic helper with a clearly stated permitted interval for underlying values; check canonical sums and an artificial out-of-domain test without changing symbolic meanings.
5. In DrawnRune validate that an externally constructed reversed result is compatible with the rune's own reversibility field; test symbolic display of a reversible and non-reversible fixture.
6. In Spread support a nonmutating validation method for explicit spread_type versus member metadata, preserving public dataclass usage while detecting contradictory imported readings; pass a three-rune container carrying a single-draw member and a well-formed control.

## 2026-12-24

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. In runavel/runes.py validate uniqueness of reference keys before constructing lookup dictionaries so accidental duplicate names or positions cannot silently replace another dataset member; test deliberately duplicated toy records.
2. In ELDER_FUTHARK validate that each global position matches its family and within-family index independently of tuple order; test a synthetic misplaced entry with otherwise valid metadata.
3. In RUNES_BY_ELEMENT enforce membership in ELEMENTS and ensure each rune is returned by exactly one reference grouping; test a toy entry with a misspelled element.
4. In Rune distinguish externally supplied arbitrary keyword collections from the intended tuple of textual tags by defining a metadata validation helper; check empty, duplicate and heterogeneous keyword fixtures.
5. In AETTIR make the intended ordering contract explicit and verify each grouping preserves position_in_aett independent of how a source dataset is loaded; compare shuffled test data.
6. In runavel/runes.py add a reference-data snapshot version for exported descriptions and meanings, enabling readers to tell editorial revisions apart from stable rune identities; compare two mock data versions.

## 2026-12-25

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. In Divination.draw_three_rune separate the randomness used for orientation from the randomness used to choose the three runes, if an explicit reproducibility-version mode is added, so disabling reversals cannot change later draw selection; compare matched seeded sequences under both modes.
2. In Divination.draw_three_aett add an allow_reversals argument matching the three-rune option, while keeping current defaults, enabling fixture parity; verify a disabled-orientation sample contains no reversed results.
3. In render_spread_visual label the interpretation section with the actual spread type so a single draw is not presented as a multi-position reading; snapshot single and three-rune symbolic fixtures.
4. In render_rune_circle return or expose placement metadata alongside visual text for tests, allowing callers to detect which rune failed to fit without parsing artwork; check a fixed radius and selected highlighted entries.
5. In render_rune_card offer a show-keywords count independent of the stave display option, with a documented limit so readers may select compact or detailed reference views; compare two widths for a mock long-keyword record.
6. In DrawnRune.__str__ and render_spread_visual centralize the vocabulary for displaying orientation, preserving the same meaning in both textual forms; test normal and reversed symbolic examples.

## 2026-12-26

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. In render_rune_svg compute the horizontal translation from the scaled stave center, aligning individual paths correctly at alternate card widths; verify the transformed midpoint at three widths.
2. In SVGOptions validate the minimum dimensions for the fixed metadata and border layout or compute a compact layout, avoiding negative drawable dimensions; test small and default canvases.
3. In render_rune_svg provide an explicit metadata-hidden layout that centers the stave within the newly available height instead of preserving empty reserved space; snapshot both presentation modes.
4. In _wrap_text define a policy for unbroken words longer than max_chars, avoiding labels extending beyond their allotted width; test a long synthetic label and a short ordinary one.
5. In render_bindrune_svg report invalid requested components consistently rather than silently omitting them from the rendered legend, allowing callers to distinguish intentional subsets; check a list mixing one supported and one unknown symbolic name.
6. In render_bindrune_svg render each fallback glyph once rather than re-rendering the entire rune collection whenever a component lacks a path; compare a mixed-path synthetic fixture with the expected glyph count.
7. In render_rune_svg add title and description elements reflecting the visible rune metadata and associate the image semantics with them, making the SVG accessible outside a visual viewer; check an XML parse and screen-reader-oriented metadata fixture.

## 2026-12-27

Source revision: Default branch `main` at [`0d356a5f9aee`](https://github.com/hrabanazviking/runavel/tree/0d356a5f9aeed442ce26c026bf06b7b43abbdb43); active.

1. In Divination.draw_single and draw_three_aett expose the same reversal policy interface as draw_three_rune, allowing callers to make a consistent choice across spreads; check seeded samples with reversals disabled.
2. In Divination.interpret reject or clearly display an empty Spread before computing the dominant element, rather than raising from max on an empty tally; check a no-runes synthetic spread.
3. In Divination.interpret display a tie between dominant elements as a tie rather than privileging first insertion order, making interpretation invariant to irrelevant ordering; test a mock equal tally in two permutations.
4. In divination.py Spread record the draw timestamp via an injectable clock when constructing a spread instead of leaving the declared field unused; check deterministic fake-clock outputs.
5. In DrawnRune.__str__ use a neutral reversal marker without a separate rune glyph that could be mistaken for an extra draw; check a reversed and nonreversed fixture string.
6. In renderer.py render_rune_stave either honor its width argument when padding rows or remove the unused parameter in a compatibility-managed revision; check two requested widths for a known and fallback glyph.
7. In renderer.py render_rune_card introduce terminal-column-aware wrapping for long metadata labels, retaining the box border under display-width differences; compare a short label and a synthetic wide-character label.

## 2026-12-28

Default branch `main` at [`cb4ceed5309e`](https://github.com/hrabanazviking/runavel/tree/cb4ceed5309e5f4b70ed829e8513b72c8a21316b); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned source/document review; static, proposal only; cumulative SAGA_IDEAS.md checked.

1. In runavel/cipher.py RunicCipher._encode_wyrd handle Unicode uppercase expansion before ord (for example sharp-S uppercases to two code points), with an explicit normalization or unknown marker rule; compare composed and expansion cases.
2. In _encode_shift process recognized digraphs before successful single-character matches, so common th/ng pairs are not accidentally unreachable through the current fallback-only digraph branch; pin a versioned resolution policy and test ordinary digraph and single-letter fixtures.
3. In _char_to_base_rune and _phoneme_to_rune specify precedence for ambiguous direct versus alternate phoneme mappings and use a single lookup contract for the shift path, avoiding divergent case handling; test a table of uppercase alternate phonemes.
4. In RunicCipher.analyze distinguish the documented unknown rune marker from an unrelated unknown character, allowing tooling to identify encoder substitution loss; check marker, punctuation, and ordinary non-rune codepoint.
5. In runavel/divination.py Spread.__str__ use the actual terminal display width for long questions, rather than expanding a fixed decorative boundary without indication; snapshot two neutral lengths and wide Unicode characters.
6. In runavel/divination.py Divination.interpret allow an explicit documented summary mode for individual rune descriptions that currently truncate at 44 characters, enabling full text for accessible terminal users; compare concise and full fixture without changing readings.

Limitations: No execution; no claims of demonstrated failures; fewer than 10 when not justified.

## 2026-12-29

Default branch `main` at [`4a16f1291cef`](https://github.com/hrabanazviking/runavel/tree/4a16f1291cef9ff731cfed2197968fc1559041ee); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: runavel/svg_renderer.py; cumulative SAGA_IDEAS.md checked.

1. In runavel/svg_renderer.py SVGOptions validate minimum positive card dimensions before scale math, avoiding negative border sizes or zero divisors; check narrow invalid and ordinary valid sizes.
2. In render_rune_svg center the scaled 100-unit path using its actual scaled width rather than unscaled 50-unit offset; parse the transform and check the center for two card dimensions.
3. In render_rune_svg allocate bottom metadata rows dynamically or validate that available height fits all rows, avoiding clipped Wyrd/position text; check compact and default card bounding extents.
4. In render_bindrune_svg report unresolved component names rather than silently omitting them from an apparently complete composition; test a mixed known/unknown list.
5. In render_bindrune_svg move fallback glyph generation outside the per-rune loop or render just the missing glyph, preventing duplicate overlays when multiple paths lack data; check a synthetic missing-path fixture.
6. In render_bindrune_svg reserve enough height for wrapped meaning lines and combined Wyrd caption before choosing stave bottom; check a multi-component composition with long labels.
7. In _wrap_text break or explicitly flag indivisible long words beyond max_chars and validate the argument as positive, preserving layout on long names; check whitespace and a single long token.
8. In render_rune_circle_svg validate radius as positive and apply a documented upper bound before calculating canvas size; test zero, negative and ordinary radius.
9. In _svg_header and SVGOptions centralize validated XML attribute formatting so legal punctuation in custom theme strings doesn't produce malformed SVG; parse benign custom font/color fixtures.
10. In render_rune_svg add a descriptive SVG title element independent of visible metadata, improving access when visuals are hidden; parse a metadata-off card and verify accessible label.

Limitations: Static proposal-only inspection; no code executed, fewer than ten where warranted.


## 2026-12-30

Default branch `main` at [`788c8cd686fd`](https://github.com/hrabanazviking/runavel/tree/788c8cd686fd76cbe2e64015e10a9500f61c2808); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static sample: runavel/divination.py, runavel/cipher.py; cumulative SAGA_IDEAS.md reviewed; no execution.

1. **runavel/divination.py Divination.interpret** — Handle empty Spread explicitly rather than max on empty tally.
   - Payoff: Readable invalid-spread error.
   - Check: Construct empty spread.
2. **runavel/divination.py Divination.interpret** — Report ties in elemental dominance rather than arbitrary first element.
   - Payoff: Preserve multi-element readings.
   - Check: Use equal elemental counts in swapped orders.
3. **runavel/divination.py SpreadType.FULL_FUTHARK** — Add explicit supported-mode list or implement full spread method before advertising the enum.
   - Payoff: Clarify selectable operation contract.
   - Check: Assert advertised types correspond to callable methods.
4. **runavel/divination.py draw_single/draw_three_aett** — Offer consistent explicit reversal option across spread modes.
   - Payoff: Support identical reader preference.
   - Check: Use seeded draws with reversals disabled across types.
5. **runavel/divination.py Spread** — Validate rune count and position uniqueness against spread type at construction or interpretation.
   - Payoff: Avoid mislabeling malformed manually prepared spreads.
   - Check: Compare duplicate position and correct three-rune fixture.
6. **runavel/divination.py Divination.interpret** — Expose structured tally and reduced Wyrd as independent data before formatting.
   - Payoff: Allow accessible/non-terminal clients to reuse values.
   - Check: Compare structured result and rendered labels.
7. **runavel/cipher.py _encode_substitution** — Expose lossiness metadata for phoneme expansions or many-to-one mappings.
   - Payoff: Do not imply text-exact decoding.
   - Check: Check q/x and a direct unambiguous mapping.
8. **runavel/cipher.py _encode_shift** — Normalize shift key modulo actual alphabet length once on initialization.
   - Payoff: Make arithmetic and displayed key consistent.
   - Check: Compare keys -1 and alphabet-length minus one.
9. **runavel/cipher.py _encode_shift** — Use same digraph precedence as substitution mode.
   - Payoff: Avoid inconsistent phonetic tokenization between modes.
   - Check: Compare th/ng token counts before and after shifting.
10. **runavel/cipher.py RunicCipher.analyze** — Provide explicit entry for unrecognized characters rather than silently omitting their span.
   - Payoff: Allow callers to locate unsupported input.
   - Check: Analyze mixed rune and ordinary symbol.

Coverage note: Ten proposals from sampled source, not exhaustive; no runtime proof.



## 2026-12-31

Default branch `main` at [`31870c51875b`](https://github.com/hrabanazviking/runavel/tree/31870c51875b2060ffcfad7c2748f4aa93fb3e4b); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **runavel/cli.py _resolve_format** — Expose format selection rationale in a structured optional diagnostic (extension vs explicit flag).
   - Payoff: Makes export behavior clear.
   - Check: Check matching and conflicting flags with temporary names.
2. **runavel/svg_renderer.py render_bindrune_svg** — Distinguish repeated component runes that are intentional from redundant duplicate input through optional labeled multiplicity.
   - Payoff: Makes composition legends intelligible.
   - Check: Compare a repeated component and a distinct pair.

Coverage note: 2 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`6cf1d95530a4`](https://github.com/hrabanazviking/runavel/tree/6cf1d95530a42620fad48604985ae191c2bfeb71); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **runavel/svg_renderer.py _svg_header** — Layout metadata: Include stable title/description and accessibility label distinct from visual glyphs.
   - Payoff: Screen reader can interpret standalone SVG.
   - Check: Parse SVG and check title/desc..
2. **runavel/svg_renderer.py SVGOptions** — Finite stroke widths: Validate finite nonnegative stroke and margin settings before geometry calculations.
   - Payoff: Invalid style produces clear errors.
   - Check: Mock NaN and valid half-width..
3. **runavel/cipher.py _encode_substitution** — Canonical Unicode normalization: Normalize composed/decomposed Latin input before phoneme processing while retaining unknown policy.
   - Payoff: Equivalent spellings map consistently.
   - Check: Compare composed and decomposed accented text..
4. **runavel/cipher.py decode** — Explicit many-to-one examples: Publish normalized round-trip guarantees, separate phonetic from literal identity in API docs.
   - Payoff: Users understand noninvertible punctuation and mapping.
   - Check: Check two equivalent phonetic spellings..
5. **runavel/cipher.py _phoneme_to_rune** — Registry invariants: Validate primary and alternate mappings point to recognized alphabet entries.
   - Payoff: Data changes cannot yield orphan runes.
   - Check: Synthetic missing alternate target..
6. **runavel/runes.py ELDER_FUTHARK** — Document alphabet completeness: Check exactly 24 distinct canonical positions and 8 per group, rather than trusting each entry.
   - Payoff: Incomplete dataset gets actionable validation.
   - Check: Fixture missing one entry while remaining entries unique..
7. **runavel/runes.py Rune.keywords** — Typed keyword collection: Narrow annotation to tuple of strings and validate nonempty normalized phrases.
   - Payoff: Improves structured export tooling.
   - Check: Fixture blank or nonstring keyword..
8. **runavel/runes.py RUNES_BY_ELEMENT** — Partition completeness: Verify all data elements are represented in declared element vocabulary.
   - Payoff: New classification isn't silently omitted.
   - Check: Fixture rune with misspelled element..
9. **runavel/runes.py Rune.inverse** — Reversal metadata: Distinguish absent inverse metadata from explicitly nonreversible entry if future reference sources introduce gaps.
   - Payoff: Imported uncertainty does not become categorical claim.
   - Check: Compare declared irreversible and unknown inverse fixture..
10. **runavel/runes.py Rune.unicode** — Glyph shape validation: Specify one codepoint per canonical glyph and a separate display alias field if needed.
   - Payoff: Lookup and render remain stable.
   - Check: Fixture accidental multi-codepoint canonical field..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-02

Default branch `main` at [`a76f795e3137`](https://github.com/hrabanazviking/runavel/tree/a76f795e3137a3bfc5c7831a695f9da7234af75b); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **runavel/renderer.py** — Missing stave indication: Label the fallback as glyph-only rather than silently suggesting that a stave representation was available
   - Payoff: Distinguishes absent artwork from a supported visualization
   - Check: Test a rune with an art entry and a benign missing entry.
2. **runavel/__init__.py __all__** — Public export fixture: Add a static export-surface snapshot covering names declared in __all__ and their documented module identities
   - Payoff: Detects accidental disappearance of a supported import
   - Check: Compare expected export names in a harmless installed package fixture.
3. **runavel/cli.py cmd_render_bindrune** — Glyph identity parity: Accept the same documented rune name or Unicode symbol form as cmd_render_rune, using a shared input resolver
   - Payoff: Keeps individual and composite render commands consistent
   - Check: Compare a valid rune name and its Unicode glyph in both command validators.
4. **runavel/cipher.py RunicCipher.analyze** — Source character position: Include a source character offset in structured analysis entries, allowing editors to tie displayed metadata to the location in the input
   - Payoff: Supports interactive highlighting without reconstructing positions
   - Check: Compare symbolic text containing spaces and punctuation against entry offsets.
5. **runavel/svg_renderer.py module output contract** — Optional renderer dependency parity: Align module introductory documentation naming Pillow with actual PNG implementation and documented installation extra
   - Payoff: Prevents mistaken installation troubleshooting
   - Check: Check package metadata and implementation import paths against docs.
6. **runavel/svg_renderer.py save_png** — Truthful fallback: Return an explicit unsupported-renderer outcome when neither conversion backend can render the actual SVG rather than reporting a blank image as successful
   - Payoff: Prevents incorrect exported artwork
   - Check: Use stub backends that cannot convert a known SVG and verify no success receipt.
7. **runavel/svg_renderer.py save_png** — Temporary conversion ownership: Use a uniquely allocated temporary SVG with cleanup limited to that file rather than deriving an intermediate name from the destination suffix
   - Payoff: Prevents ordinary conversion from replacing an unrelated neighboring SVG
   - Check: Use a mock output directory with a pre-existing same-basename SVG.
8. **runavel/svg_renderer.py save_png** — PNG dimension parity: Honor or explicitly reject requested output dimensions in the secondary conversion path, rather than only in the CairoSVG branch
   - Payoff: Makes output sizing consistent across optional backends
   - Check: Compare mocked converter dimension receipts for one requested size.
9. **runavel/svg_renderer.py render_all_rune_cards** — Direct batch format validation: Reject unsupported format arguments in render_all_rune_cards rather than silently selecting SVG
   - Payoff: Makes library callers aware of invalid format selection
   - Check: Compare a documented and invalid mock format.
10. **runavel/cli.py cmd_render_spread** — Pure stdout payload: Suppress or reroute additional interpretation output on cmd_render_spread's explicit stdout path so a consumer receives one complete SVG document
   - Payoff: Keeps generated output directly parseable when piping to another tool
   - Check: Use fake rendering and capture stdout to verify one parseable XML document.

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.

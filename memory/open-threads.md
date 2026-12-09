# Open threads — unresolved work, TODOs, things to revisit

## Canon scope still open (from `framework.yaml` decisions.open)

- **Exact song counts per movement** within the 18 / 36 / 18 arc targets — and whether any hinge
  (e.g. a closing Amen or doxology) is deliberately a single song.
- **Whether to publish with a companion keyboard/accompaniment edition** from the outset, given
  the single-instrument, congregation-led intent.

## Songwriting backlog

- Songs **001–013** exist (Movements 1 and 2 complete at draft or better) against a target of ~72; **Movements 3–9 unwritten**.
  Each new song needs the full seven-section defense before its lyric.

## Known inconsistency to clean up

- **Stale claims left in `prompts/003-*.md`** (Song 3): after reconciling the song `.md` to the
  recording, the prompt file was left carrying both new and stale claims side by side (the cue
  says "REFRAIN after every verse" while bullets below still say "NO REFRAIN... five stanzas only"
  and "the B-line breathes; it does not climax"). When a `prompts/NNN-*.md` is revised, rewrite it
  to be internally consistent rather than layering new claims on old. (`prompts/` is gitignored,
  local-only.)

## Production traps to keep in mind

- Music generation defaults toward a threefold "Holy, Holy, Holy" wherever it detects Isaiah 6 —
  watch for it on the relevant movements.
- Set Mixed/Choir gender in generation; a Male picker locked Songs 1–2 into solo baritone.
- Vary one axis at a time when riffing generations.

## Scores workflow — not yet settled

- The **piano-score pipeline** (ByteDance/Klangio transcription → MusicXML → flat.io, vs step-time
  entry from the Roland FP-E50) was explored but not confirmed as the adopted process. Revisit and
  lock a repeatable path before generating scores at scale.

## Commission: the first Movement 3 song — Psalm 73:2–14 (identified 2026-08-13)

All seven completed Paraverses (001–007) sit in **Movement 1, "The God Who Is"**. **Movement 3, "The
Fracture — fall, exile, and honest lament", has nothing written**, and that absence has now bitten in
practice: preparing RCBE's 16 Aug service on **Psalm 73** ("Surely God is good to those who are pure in
heart"), neither the congregation's existing canon **nor Paraverses** could carry the psalm's middle —
the envy of the wicked, the near-slip, the "brute beast" confession — so it falls entirely to the sermon.

**Psalm 73:2–14 → v17 is a textbook Movement 3 text** and the most concrete first commission available:
envy of the prospering wicked, feet almost slipping, the sanctuary as the hinge where the view changes,
and the confession of having been senseless before God. Writing it would close a hole that the
congregation's whole song list currently has — the strongest possible argument for a new song, since it
does something nothing they own can do.

**Related, from the same exercise:** the canon has essentially **no lament or doubt song at all**, so
this isn't a Paraverses gap alone — it's a gap in what that congregation can sing.

## Rendered videos leak the stage direction in the lyric heading (found 2026-08-13)

The choir render of **003 "My Eyes Have Seen the Lord"** displays
`REFRAIN *(HALF THE SPEED OF THE VERSE)*` — **raw markdown asterisks and all** — on the first two
refrain cards. On a projector in a service it reads as a mistake rather than as a performance note.

Found while building RCBE's 16 Aug deck, where this song is Paraverses' first proper outing in that
congregation, so it lands in front of people who have never seen the work before. **Cheap fix:** keep
the direction out of the *lyric* heading (or strip annotations in the render step), then re-render.
Worth checking whether the other completed songs' renders carry the same leak before the next outing.
_(Related: `claude-home/memory/rcbe-song-canon.md` — Paraverses introduction policy.)_

## Movement 2 — where it stands (2026-12-09, branch `claude/eloquent-borg-476ff8`)

Songs 008–013 written and revised to `draft-lyric`; five commits, **unmerged on purpose** — main
auto-deploys the public site and Attie reviews first. Review with `make dev` from the worktree.

**Standards this movement established** (apply to Movements 3–9):
- **Every lyric line end-stopped** — a line is a breath; see `memory/decisions.md`.
- **One confessional or awe line per stanza.** Narration that only reports reads as "rhyming
  facts"; the stanza must turn, not just inform.
- **Address, not third person,** except where the text is creedal — 011 (Colossians 1) is the
  deliberate exception, and mixing the two footings inside one song was rejected outright.
- **Scansion is checked, not assumed.** No weak word (preposition, conjunction, relative) on an
  ictus; count and scan every line before claiming the metre.

**Still open:**
- **009 S5L2 collision.** 008 sings *the fish, the birds that fly*; 009 sings *the fish, the birds
  that wing* — same four words, same slot, adjacent songs. Proposed fix, awaiting Attie's word:
  009 becomes `All flocks and herds, all beasts and fish, / the birds upon the wing,`.
- **Paraverse 1's LM shape is reserved for a Movement 3 song** (decided 2026-12-09). 008's
  rewrite moved it LM → CM, leaving three of Movement 2's six in CM and 001's shape unused.
  Converting 008 back was costed and rejected: it meant rewriting 14 of Attie's lines, and 001's
  6.5 refrain cannot hold *we bow before You, **God*** — *God* is the landing word. So the shape
  waits for Movement 3, where the Psalm 73 commission is already identified.
- **Two contrafactum breaks, to resolve when melodies are set:** 011's hook-line is six notes
  against Paraverse 6's five; 013's chorus is 8.6.8.6 against Paraverse 7's 10.6.8.6 and needs
  its own melody.
- **013 V3L4** (*and strength for man's long day*) scans only by demoting *long* — worth a listen.
- **Generation for 008 unresolved.** The corridor is narrow both ways: push away from hymn and it
  lands in lo-fi hip hop, push away from that and it returns to traditional hymn. Rule found:
  **modernity comes from the writing, never the gear** — name harmonic devices (no perfect
  cadences, pedal under changing chords, movement by thirds) and keep the palette acoustic. Full
  run log in `prompts/008-*.md` (local-only), including the tool silently replacing artist names
  and reading "add nines" as a rapper.

## Congregational settings — now a public commitment (2026-12-09)

A reader who worked through the site raised the question the canon has been deferring: the
theology and the melodies read well, **but is the published form singable by a congregation in a
service, or will the form be adapted?** Attie answered publicly that congregational versions are
in progress and will be published when ready. That makes it a commitment to a reader, not an
internal intention.

This is the same gap named from outside for the second time (after the RCBE outing on 16 Aug).
The framework's premise is congregation-led melody singable without a band, and the recordings
were always meant to be artistic renderings with **singability living in the lead sheet** — but
almost no lead sheets exist, so the public site currently offers the art-version only. That is
exactly what the reader heard.

**What it needs:** a congregational setting per song — modest range, stepwise motion, strong
regular metre — as an ABC block in the song `.md`; the build already renders ABC to notation via
`abcm2ps`. Start with songs already sung publicly (001 first). The contrafactum design does the
heavy lifting: one four-square tune per metre carries several texts, so a CM setting and an LM
setting between them cover most of Movements 1–2.

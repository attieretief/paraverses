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

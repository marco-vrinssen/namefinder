---
name: namefinder
description: >-
  Generate original names and coined words using sound symbolism and
  phonosemantics so the spoken sound conveys intuitive meaning across languages
  without relying on dictionary definitions. Invoke as /namefinder <concept>,
  or use whenever the user asks for coined names, phonosemantic names,
  character names, brand names or project names built from a concept or feeling.
---

# Namefinder

Invoke with `/namefinder <concept>` to design original, pronounceable words whose speech sounds carry the concept intuitively across languages.

## Usage and defaults

- Input: treat everything after `/namefinder` as the target concept, mood or traits (for example: `/namefinder diversity and manifold` or `/namefinder calm forest shapeshifter 5 letters`).
- Defaults: 10 names, 4 to 7 letters (max 12 for games), plain ASCII letters, effortless to pronounce aloud. Honor any count, length, sound flavor or favorite reference words given in the message.
- Generate immediately whenever a concept is given. If `/namefinder` is called alone with no concept, ask one short line for the concept.

## Phonosemantic matrix

Map target traits to speech sounds before crafting words.

### Vowels

| Sound | Articulation | Intuitive feel |
| --- | --- | --- |
| i, e | Front and tight | Bright, swift, agile, keen, slender, light |
| a | Open and central | Vast, warm, clear, blooming, abundant |
| o, u | Back and rounded | Deep, ancient, grounded, calm, resonant, protective |
| Shifting arc (i-a-o, a-e-i-o, o-a-i) | Changing mouth shape | Diversity, manifold facets, shapeshifting, growth |
| Echoed vowel (o-o, a-a, i-i) | Steady mouth shape | Permanence, stability, echo, ritual calm |

### Consonants

| Group | Letters | Intuitive feel |
| --- | --- | --- |
| Liquids and glides | l, r, y, w | Flow, wind, water, organic growth, smooth motion |
| Nasals | m, n | Warmth, hum, unity, shelter, bond |
| Voiced fricatives | v, z | Vitality, breeze, shimmer, shifting energy |
| Voiceless fricatives | s, h, f | Air, mist, whisper, quiet speed, light |
| Voiced stops | b, d, g | Earth, weight, roots, strength, fullness |
| Voiceless stops | k, t, p | Precision, spark, crystal, clean facets |

### Word shape

- Open vowel endings (-a, -o, -i, -e, -ai, -io) feel unfolding, organic and open.
- Sonorant endings (-n, -l, -r, -m) feel grounded, resonant and complete.
- Stop endings (-k, -t, -d) feel decisive, structured and bounded.
- Alternating consonant-vowel rhythm keeps pronunciation clear on the first read.

## Workflow

1. Break the concept into two or three sensory traits.
2. Map each trait to a vowel arc, consonant textures and ending shape from the matrix.
3. Spread candidates across different consonant families so the list never repeats one onset or suffix.
4. Filter every candidate before replying:
   - Unambiguous first-read pronunciation in English and German.
   - Free of common dictionary words, known brands, awkward slang and unintended soundalikes unless real words were requested.
   - Fits length limits, uses ASCII letters and contains no duplicates.
5. Reply with one short line stating the vocal strategy, one markdown table (`Name`, `Sound`, `Vocal design`, `Feel`) and one short closing line highlighting the top two or three fits.

## Refining favorites

When the user picks favorites from a batch, extract their shared phonetic fingerprint (length, syllable count, vowel progression, consonant softness and ending) and generate a tighter follow-up batch tuned to that sound.

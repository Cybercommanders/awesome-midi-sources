# Awesome MIDI Sources - Repository Documentation & Review

## Status Summary

| Aspect | Status |
|--------|--------|
| **Branch** | `claude/review-document-code-01TAUjBp6XDy3ZVYGCNTgz2b` |
| **Working Tree** | Clean |
| **Repository Type** | Documentation/Curated List |
| **License** | CC0 1.0 Universal (Public Domain) |
| **Last Updated** | Recent (commit c4a90dd) |

---

## Repository Overview

**Awesome MIDI Sources** is a curated "awesome list" that catalogs websites and resources containing MIDI (Musical Instrument Digital Interface) files on the web. It follows the [awesome list](https://awesome.re) format, which is a community-driven approach to curating high-quality resources for specific topics.

### Purpose

This repository serves as a central reference for musicians, researchers, developers, and hobbyists looking for MIDI file collections across various genres and use cases.

---

## File Structure

```
awesome-midi-sources/
├── README.md           # Main curated list of MIDI sources
├── LICENSE             # CC0 1.0 Universal license
├── contributing.md     # Contribution guidelines
├── unavailable.md      # Archive of defunct/unavailable links
└── var/
    ├── midi_list.txt   # Large dataset of MIDI files (~11.2 MB)
    └── oldnotes.md     # Research notes for MIDI-LD project
```

---

## File Analysis

### 1. README.md (Main List)

The primary file containing curated MIDI sources organized by category:

| Category | Description | Resources |
|----------|-------------|-----------|
| **Aggregated Collections** | Large compilations and datasets | 5 links |
| **Pop-rock** | Popular music MIDI files | 2 links |
| **Classical** | Classical music (Bach, Josquin, etc.) | 4 links |
| **Folk Music** | World music collection | 1 link |
| **Videogames** | Game music archives | 2 links |
| **Drums** | Percussion-focused MIDIs | 1 link |
| **Miscellaneous** | Other sources | 1 note |

**Notable Resources Included:**
- The Lakh MIDI Dataset (176,581 unique MIDI files)
- Utrecht University MIDI Archive
- Video Game Music Archive (vgmusic.com)
- MuseData classical music library

### 2. LICENSE

Uses **CC0 1.0 Universal** (Creative Commons Zero), meaning:
- The work is dedicated to the public domain
- No copyright restrictions
- Anyone can copy, modify, distribute without permission
- No attribution required

### 3. contributing.md

Brief contribution guidelines with:
- Instructions for reporting broken links
- Process: Move defunct links from README.md to unavailable.md

### 4. unavailable.md

Archive of previously listed resources that are no longer accessible:
- `midi-files-for-free.biz` - Large pop-rock collection (down)
- Two Reddit song stems threads (banned/removed)

### 5. var/midi_list.txt (~11.2 MB)

A large text file containing a comprehensive list of MIDI filenames. This appears to be a dataset inventory file, likely containing 100,000+ entries based on the size.

### 6. var/oldnotes.md

Research notes for a **MIDI-LD (Linked Data)** project. Key insights:

**Dataset Statistics:**
- 119,502 MIDI files processed
- 113,565 successfully converted to N-Quad format (95.03%)
- 4,911,643,092 RDF triples generated

**Research Goals:**
- Link MIDI files to Linked Open Data (LOD) resources (DBpedia, Wikidata, MusicBrainz)
- Create semantic web applications for music
- Bridge symbolic music information with textual metadata
- Connect to RISM (musical incipits database)

---

## Code Review

### Assessment: No Executable Code

This repository contains **no executable code**. It is purely a documentation project consisting of:
- Markdown files for content curation
- Text files for data inventories
- Standard awesome-list infrastructure

### Quality Assessment

| Criterion | Rating | Notes |
|-----------|--------|-------|
| **Organization** | Good | Clear category structure |
| **Documentation** | Minimal | Basic contribution guidelines only |
| **Maintenance** | Moderate | Some links may need verification |
| **Completeness** | Moderate | Could expand categories |
| **Accessibility** | Excellent | Simple markdown, easy to navigate |

---

## Recommendations

### Content Improvements

1. **Link Verification**: Several links should be tested for availability
   - Some resources from early 2000s may be defunct
   - Consider automated link checking

2. **Expand Categories**:
   - Add "Jazz" category
   - Add "Electronic/EDM" category
   - Add "Film/TV Soundtracks" category

3. **Resource Details**: Consider adding:
   - Number of files available at each source
   - File quality/format notes
   - Access restrictions (if any)

4. **API/Programmatic Access**: Document which sources offer:
   - Direct download URLs
   - API access
   - Bulk download options

### Documentation Improvements

1. **README Enhancements**:
   - Add "What is MIDI?" section for newcomers
   - Include usage examples
   - Add badges for last-updated status

2. **Contributing Guidelines**:
   - Add template for new submissions
   - Define quality criteria for new entries
   - Include link verification steps

3. **Metadata**:
   - Add a CONTRIBUTING.md with detailed guidelines
   - Consider adding a CODE_OF_CONDUCT.md

### Technical Improvements

1. **Awesome List Compliance**:
   - Verify against [awesome-lint](https://github.com/sindresorhus/awesome-lint)
   - Ensure all required sections present

2. **GitHub Features**:
   - Add issue templates for broken links
   - Add PR templates for new sources

---

## Link Inventory & Status

### Active Sources (to verify)

| Source | URL | Status |
|--------|-----|--------|
| Reddit MIDI Collection | reddit.com/r/WeAreTheMusicMakers/... | Needs verification |
| Lakh MIDI Dataset | colinraffel.com/projects/lmd/ | Needs verification |
| Utrecht Archive | archive.cs.uu.nl/pub/MIDI/ | Needs verification |
| MIDIWORLD | midiworld.com | Needs verification |
| FreeMidi | freemidi.org | Needs verification |
| Dave's Bach Page | jsbach.net/midi/ | Needs verification |
| MuseData | musedata.org | Needs verification |
| Josquin Research | josquin.stanford.edu | Needs verification |
| Bach Central | bachcentral.com | Needs verification |
| Midikaos | midikaos.mnstrl.org | Needs verification |
| VGMusic | vgmusic.com | Needs verification |
| SCUMM Bar | scummbar.com | Needs verification |
| Drum Archive | reddit.com/r/WeAreTheMusicMakers/... | Needs verification |

### Known Unavailable Sources

- `midi-files-for-free.biz` - Down
- Two Reddit SongStems threads - Banned

---

## Historical Context

This repository appears to have originated from academic research at:
- **VU Amsterdam** (Vrije Universiteit)
- **Utrecht University**

The `var/oldnotes.md` file reveals this was part of a larger MIDI-to-Linked-Data research project exploring:
- Semantic web applications for music
- Entity linking between MIDI files and knowledge bases
- Music information retrieval techniques

---

## Conclusion

**Awesome MIDI Sources** is a well-structured curated list serving the music and research communities. While it contains no executable code, it provides valuable documentation for finding MIDI resources on the web.

**Strengths:**
- Clear organization by genre
- Public domain license
- Research-backed origins
- Includes major academic resources

**Areas for Improvement:**
- Link freshness verification needed
- Could benefit from expanded categories
- More detailed contribution guidelines

---

*Documentation generated: 2025-11-29*
*Review by: Claude Code*

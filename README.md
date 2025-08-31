# KrushBox Juicer

CLI support application for KrushBox

This program takes a directory of music files and a Markdown file of
album metadata as inputs, then performs the following tasks:

1. Parse Markdown file for metadata.
2. Add metadata to music files.
3. Rename and move music files to music library.
4. Add metadata to KrushBox database.

## Metadata Template

```markdown
# Album Artists - Album Title

**Release date:** (YYYY-MM-DD)
**Label:**
**Collective:**
**Type:** (Album, Multidisc, Single)

## Disc 1 - Title

### 1. Song Title

**Artists:**
**Producers:**
**Groups/Members:**

## Bonus Tracks

### 1. Song Title

**Artists:**
**Producers:**
**Groups/Members:**
```

**Collective** is an optional field that assigns a group member's solo
album to the group (i.e.:  GZA - Liquid Swords will be in Wu-Tang Clan's
albums).  
**Groups/Members** is an optional field that assigns a group's song to
the individual members featured or a group member's song to the group
when it features other members (i.e.: Wu-Tang Clan - "Protect Ya Neck"
will be in Ghostface Killah's songs or Raekwon - "Wu-Gambinos" will be
in Wu-Tang Clan's songs).  
The **Disc** heading is only used for multidisc albums.  
The **Bonus Tracks** section is only used if the album has extra songs
to include (regional exclusives, store exclusives, etc.).

If a field has multiple entries (i.e.: multiple song artists), separate
them with a semicolon.

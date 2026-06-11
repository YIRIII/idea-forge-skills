# Content Engine

A context-trained content lifecycle management system that ingests existing materials, extracts their writing DNA (style, terminology, structure), and produces/updates formal documents that match the learned quality and voice.

Built for managing large document portfolios (50+ deliverables) in formal organizational contexts — training packages, reports, plans, and awareness content.

## Triggers

This skill activates when:
1. User runs any `/ce-*` command (`/ce-setup`, `/ce-ingest`, `/ce-terminology`, `/ce-create`, `/ce-update`, `/ce-review`, `/ce-status`)
2. User says "content engine", "create training package", "ingest document", "update deliverable", "check terminology"

## Commands

| Command | Purpose |
|---------|---------|
| `/ce-setup` | Initialize a new project workspace |
| `/ce-ingest` | Learn from existing materials (docs, videos) |
| `/ce-terminology` | Manage approved/forbidden terms |
| `/ce-create` | Generate new deliverables |
| `/ce-update` | Apply changes across deliverables |
| `/ce-review` | QA check on deliverables |
| `/ce-status` | Dashboard view |

## Route to the correct section below based on the command invoked.

---

# Section 1: `/ce-setup` — Initialize Project Workspace

**Purpose**: Create a new project workspace with full scaffolding, CLAUDE.md, and empty knowledge base.

## Step 1.1: Gather Project Info

Ask the user for:
- **Organization name** (e.g., MOHU, وزارة الحج والعمرة)
- **Track/Department** (e.g., Training & Awareness, التدريب والتوعية)
- **Year** (Hijri year, e.g., 1447)
- **Project location** (default: `~/Desktop/Projects/Content-Engine/`)

Generate the project slug: `{org}-{track}-{year}` in lowercase with hyphens (e.g., `mohu-training-awareness-1447`).

## Step 1.2: Check Prerequisites

Run these checks:
```bash
which ffmpeg    # Required for video processing
which whisper   # Required for Arabic audio transcription (openai-whisper)
```

If missing, inform the user:
> **Prerequisites for video processing:**
> - `ffmpeg`: Install with `brew install ffmpeg`
> - `whisper`: Install with `pip install openai-whisper`
>
> You can proceed without these — video ingestion will be unavailable until installed.

## Step 1.3: Create Folder Structure

Read the scaffold template from `.claude/skills/content-engine/references/project-setup-template.md`.

Create the full directory tree under `{project-location}/projects/{slug}/`:

```
{project-location}/
├── CLAUDE.md
├── DELIVERABLES_TRACKER.md
├── projects/
│   └── {slug}/
│       ├── PROJECT.md
│       ├── CHANGE_LOG.md
│       ├── knowledge-base/
│       │   ├── STYLE_GUIDE.md
│       │   ├── GLOSSARY.md
│       │   ├── DOMAIN_KNOWLEDGE.md
│       │   ├── VIDEO_STYLE.md
│       │   └── content-types/
│       │       ├── training-package.md
│       │       ├── report.md
│       │       ├── plan.md
│       │       └── awareness-content.md
│       ├── source-materials/
│       │   ├── README.md
│       │   ├── training-packages/
│       │   ├── reports/
│       │   ├── plans/
│       │   ├── awareness/
│       │   └── videos/
│       ├── change-requests/
│       │   └── README.md
│       ├── deliverables/
│       │   ├── training-packages/
│       │   ├── reports/
│       │   ├── plans/
│       │   └── awareness/
│       └── exports/
│           └── README.md
```

## Step 1.4: Generate CLAUDE.md

Read the template from `.claude/skills/content-engine/references/project-setup-template.md` and generate the project's `CLAUDE.md` at the workspace root, filling in project-specific values (org name, track, year, slug).

If `CLAUDE.md` already exists at the workspace root (from a previous project), merge the new project into the existing instructions — do NOT overwrite.

## Step 1.5: Generate DELIVERABLES_TRACKER.md

Read the template from `.claude/skills/content-engine/references/tracker-template.md` and generate an empty tracker at the workspace root.

If the tracker already exists (from a previous project), add a new project section — do NOT overwrite.

## Step 1.6: Initialize Knowledge Base

Read the knowledge base templates from `.claude/skills/content-engine/references/knowledge-base-templates/` and create initialized (but empty) knowledge base files:
- `STYLE_GUIDE.md` from `style-guide-template.md`
- `GLOSSARY.md` from `glossary-template.md`
- `DOMAIN_KNOWLEDGE.md` from `domain-knowledge-template.md`
- `VIDEO_STYLE.md` from `video-style-template.md`
- `content-types/*.md` from `content-type-template.md` (one per category)

## Step 1.7: Generate PROJECT.md

Create `PROJECT.md` with:
```markdown
# Project: {Organization} — {Track}

| Field | Value |
|-------|-------|
| Organization | {org name Arabic + English} |
| Track | {track name Arabic + English} |
| Year | {Hijri year}هـ |
| Slug | {slug} |
| Language | Arabic (formal, ministry-level) |
| Created | {today's date} |
| Status | Active |

## Scope
{Brief scope from user — can be filled later}

## Deliverable Categories
- الحقائب التدريبية (Training Packages)
- التقارير (Reports)
- الخطط (Plans)
- التوعية (Awareness Content)
```

## Step 1.8: Confirm

Show the user:
> **Project workspace created!**
>
> Location: `{project-location}`
> Project: `{slug}`
>
> **Next steps:**
> 1. `/ce-ingest` — Feed existing materials to build the knowledge base
> 2. `/ce-terminology` — Capture terminology rules from your experience
>
> **Tip**: Start by ingesting 2-3 documents of each type. The more the skill learns, the better it matches your writing style.

---

# Section 2: `/ce-ingest` — Learn From Existing Materials

**Purpose**: Process existing documents and videos to populate the knowledge base with writing style, terminology, structure patterns, and domain knowledge.

**This is the most critical command.** Since Claude cannot be fine-tuned, this command extracts the "DNA" of the user's writing and stores it in structured knowledge files that all other commands read.

## Step 2.1: Detect Active Project

Look for the Content Engine workspace. Check common locations:
1. Current working directory
2. `~/Desktop/Projects/Content-Engine/`

Read `CLAUDE.md` to identify available projects. If multiple projects exist, ask the user which one.

If no project exists, tell the user to run `/ce-setup` first.

## Step 2.2: Get Input Source

Ask the user how they want to provide the material:

**(a) Paste content** — The user pastes text directly into the chat. Best for short documents or excerpts.

**(b) File path** — The user provides a path to a file. Supported formats:
- `.md`, `.txt` — Read directly
- `.pdf` — Read using the Read tool (supports PDF)
- `.docx` — Convert using `pandoc` if available, otherwise ask user to paste content
- `.pptx` — Convert using `pandoc` if available, otherwise ask user to describe the structure

**(c) Video file** — The user provides a path to `.mov`, `.mp4`, `.avi`, or `.webm`. See Step 2.6 for video processing.

**(d) Batch folder** — The user points to a folder containing all their materials organized in subfolders. **This is the recommended approach for initial setup.** See Step 2.2B for the full batch ingestion workflow.

For options (a), (b), (c): proceed to Step 2.3.
For option (d): proceed to Step 2.2B.

## Step 2.2B: Batch Folder Ingestion

This mode processes an entire folder of materials automatically. The user provides a root folder path and optionally a mapping guide — the skill does the rest.

### Step 2.2B.1: Scan the Folder

Recursively scan the provided folder path. Build a complete inventory:

```bash
# List all files recursively with sizes
find "{folder_path}" -type f | head -500
```

Group the findings into a structured inventory:

```
📁 Folder Scan: {folder_path}
===============================

Found: {total_files} files in {total_folders} folders

📂 {subfolder_1}/
   ├── file1.docx (245 KB)
   ├── file2.pdf (1.2 MB)
   └── subfolder_1a/
       ├── file3.pptx (3.4 MB)
       └── file4.pdf (890 KB)

📂 {subfolder_2}/
   ├── video1.mov (45 MB)
   └── file5.docx (320 KB)

...

File Type Summary:
  .docx: {count} files
  .pdf:  {count} files
  .pptx: {count} files
  .mov:  {count} files
  .mp4:  {count} files
  .png/.jpg: {count} files (images — will be noted but not ingested as standalone)
  Other: {count} files
```

### Step 2.2B.2: Ask for Folder Mapping

Present the folder structure to the user and ask them to map each top-level subfolder to a content category. The user can describe it naturally:

> I found these folders in your content directory. Please tell me what each folder contains — you can describe it naturally and I'll map it:
>
> 1. `حقائب تدريبية/` — contains?
> 2. `التقارير/` — contains?
> 3. `الخطط/` — contains?
> 4. `التوعية/` — contains?
> 5. `فيديوهات/` — contains?
> 6. `{other folders...}` — contains?
>
> **Or** just tell me in your own words, e.g.:
> "The first folder has all training packages, each in its own subfolder. The second folder has reports. The videos folder has awareness motion graphics."

Parse the user's response to build a **Folder Mapping Table**:

| Folder Path | Category | Sub-type | Grouping | Notes |
|------------|----------|----------|----------|-------|
| `حقائب تدريبية/حقيبة نسك/` | Training Package | all components | Folder = 1 deliverable | Contains presentation + guides |
| `حقائب تدريبية/حقيبة العمليات/` | Training Package | all components | Folder = 1 deliverable | |
| `التقارير/التقرير التشغيلي.docx` | Report | operational | File = 1 deliverable | |
| `التقارير/تقرير أثر التدريب.pdf` | Report | impact | File = 1 deliverable | |
| `الخطط/` | Plan | mixed | File = 1 deliverable | |
| `فيديوهات/` | Awareness | motion-graphic-script | Video files | Will transcribe + analyze |

**Grouping rules** (ask user to confirm):
- **Folder = 1 deliverable**: All files in a subfolder belong to one deliverable (e.g., a training package folder with presentation + guide + assessment)
- **File = 1 deliverable**: Each file is a separate deliverable (e.g., each report is independent)
- **Mixed**: Let the skill analyze and group intelligently

### Step 2.2B.3: Confirm the Ingestion Plan

Present the final ingestion plan before processing:

```
📋 Ingestion Plan
=================

Deliverables to ingest: {count}

Training Packages ({count}):
  TP-001: حقيبة منظومة نسك (4 files: .pptx, .docx ×2, .pdf)
  TP-002: حقيبة العمليات التشغيلية (3 files: .pptx, .docx, .pdf)
  ...

Reports ({count}):
  RPT-001: التقرير التشغيلي (1 file: .docx)
  RPT-002: تقرير أثر التدريب (1 file: .pdf)
  ...

Plans ({count}):
  PLN-001: الخطة التشغيلية (1 file: .docx)
  ...

Awareness ({count}):
  AWR-001: فيديو توعوي — نسك (1 file: .mov) [VIDEO]
  AWR-002: سيناريو انفوجرافيك (1 file: .docx)
  ...

Total files to process: {count}
Estimated processing: {count} sub-agent calls

⚠️ Files that will be SKIPPED (unsupported or not relevant):
  - images/*.png (decorative images — not standalone content)
  - {other skipped files}

Proceed with ingestion? (y/n)
- Or type specific IDs to ingest a subset (e.g., "TP-001, TP-002, RPT-001")
```

### Step 2.2B.4: Create Batch Progress Tracker

Before starting, create a batch progress file at `source-materials/BATCH-INGEST.md`:

```markdown
# Batch Ingestion Progress

**Source Folder**: {folder_path}
**Started**: {today}
**Status**: In Progress

## Progress

| # | ID | Name | Category | Files | Status | Extraction | Updated |
|---|----|------|----------|-------|--------|------------|---------|
| 1 | TP-001 | حقيبة منظومة نسك | Training Package | 4 | pending | — | — |
| 2 | TP-002 | حقيبة العمليات | Training Package | 3 | pending | — | — |
| 3 | RPT-001 | التقرير التشغيلي | Report | 1 | pending | — | — |
| ... | ... | ... | ... | ... | ... | ... | ... |

## Summary
- Total: {count}
- Completed: 0
- In Progress: 0
- Pending: {count}
- Failed: 0

## Knowledge Base Growth
| After | Style Observations | Terms Found | Domain Concepts | Structures Learned |
|-------|-------------------|-------------|-----------------|-------------------|
```

### Step 2.2B.5: Process Deliverables Sequentially

For each deliverable in the ingestion plan:

1. **Update progress**: Mark as `in-progress` in `BATCH-INGEST.md`

2. **Launch sub-agent** for the deliverable (same as Step 2.4), but with these batch-specific additions:
   - Sub-agent receives ALL files belonging to this deliverable (not just one)
   - For multi-file deliverables (e.g., training package with presentation + guide + assessment):
     - Process each file and save as separate markdown files under the deliverable's source folder
     - Combine observations into a single extraction report
     - Identify which file is which sub-type (presentation vs guide vs assessment) based on content analysis
   - For video files: follow Step 2.6 (extract audio, transcribe, analyze frames)

3. **Save source materials**:
   - Single-file deliverable: `source-materials/{category}/{ID}-{slug}.md`
   - Multi-file deliverable: `source-materials/{category}/{ID}-{slug}/{sub-type}.md` for each file

4. **Receive extraction report** (~800 tokens) from sub-agent

5. **Update knowledge base** (Step 2.5) — accumulate observations incrementally

6. **Update progress**: Mark as `complete` in `BATCH-INGEST.md`, record extraction summary

7. **Update tracker**: Add row to `DELIVERABLES_TRACKER.md`

8. **Log knowledge base growth**: After every 5 deliverables, update the "Knowledge Base Growth" table in `BATCH-INGEST.md`

### Step 2.2B.6: Handle Interruptions

If processing is interrupted (context limit, user stops, error):

1. Save current progress to `BATCH-INGEST.md`
2. Show the user:
   ```
   ⏸️ Batch ingestion paused

   Completed: {X}/{total} deliverables
   Next up: {next deliverable ID and name}

   To resume, run: /ce-ingest resume
   ```

When `/ce-ingest resume` is invoked:
1. Read `BATCH-INGEST.md`
2. Find the first `pending` deliverable
3. Continue from there — all previously completed work is preserved

### Step 2.2B.7: Batch Complete Report

After all deliverables are processed:

```
✅ Batch Ingestion Complete
============================

Processed: {total} deliverables from {folder_path}

  Training Packages: {count} ingested
  Reports: {count} ingested
  Plans: {count} ingested
  Awareness: {count} ingested
  Videos: {count} transcribed and analyzed

Knowledge Base:
  Style observations: {count} rules extracted
  Terms found: {count} (pending review in GLOSSARY.md)
  Domain concepts: {count} added
  Content blueprints: {count}/4 categories populated
  Video patterns: {count} learned

⚠️ Attention needed:
  - {count} terms pending review → run /ce-terminology review
  - {count} style conflicts detected → check STYLE_GUIDE.md
  - {count} files could not be processed → see BATCH-INGEST.md for details

Next steps:
  1. /ce-terminology review — approve/reject auto-detected terms
  2. Review STYLE_GUIDE.md — resolve any conflicts
  3. /ce-create — start generating this year's deliverables
```

Update `BATCH-INGEST.md` status to `Complete`.

---

## Step 2.3: Classify Content (Single File Mode)

**Skip this step if using Batch Folder Ingestion (Step 2.2B)** — classification is handled during folder mapping.

For single-file ingestion, ask the user:
- **Content category**: Training Package / Report / Plan / Awareness
- **Content sub-type** (if applicable):
  - Training Package: presentation / trainer-guide / trainee-guide / scenarios / assessment / handouts
  - Report: operational / analytical / impact / readiness
  - Plan: operational / training / execution / evaluation
  - Awareness: awareness-plan / infographic-script / motion-graphic-script / text-content
- **Brief description** (e.g., "Nusuk platform training package for Hajj operators")

Assign a deliverable ID:
- Training Packages: `TP-NNN` (sequential)
- Reports: `RPT-NNN`
- Plans: `PLN-NNN`
- Awareness: `AWR-NNN`

Check `source-materials/README.md` for the next available number.

## Step 2.4: Process Document (Sub-Agent Pattern)

Launch a sub-agent with the following instructions:

**Sub-agent receives:**
- The full document content (text, PDF pages, or pasted content)
- The content category and sub-type
- The current knowledge base files (STYLE_GUIDE.md, GLOSSARY.md, DOMAIN_KNOWLEDGE.md, and the relevant content-type blueprint)

**Sub-agent does:**

1. **Clean and convert** the document to well-structured markdown, preserving:
   - All Arabic text exactly as written
   - Section headings and hierarchy
   - Tables, lists, and formatting structure
   - Any embedded terminology or formal constructions

2. **Save** the cleaned markdown to:
   `source-materials/{category}/{ID}-{slug}.md`

3. **Extract and analyze** the following, writing observations directly into a structured extraction report:

```
EXTRACTION REPORT
=================
Document: {ID} — {description}
Category: {category} / {sub-type}
Date Processed: {today}

## Style Observations
- Tone: [formal/semi-formal + specific markers found]
- Voice: [active/passive + patterns observed]
- Paragraph style: [avg length, bullet vs prose ratio]
- Header conventions: [numbering style, Arabic/English, levels used]
- Opening pattern: [how the document begins]
- Closing pattern: [how the document ends]
- Formality markers: [specific formal constructions used, e.g., "تجدر الإشارة إلى", "نود التوضيح بأن"]
- Exemplar phrases: [5-10 representative phrases that capture the voice]

## Terminology Found
- Approved terms: [list of formal/official terms used]
- Domain-specific terms: [ministry/track-specific vocabulary]
- Acronyms: [abbreviations and their full forms]

## Structure Analysis
- Total sections: [count]
- Section sequence: [ordered list of Arabic section headings]
- Section purposes: [what each section contains]
- Required vs optional sections: [if discernible]
- Tables used: [count and types]
- Visual elements: [references to infographics, diagrams, etc.]

## Domain Concepts
- Ministry references: [organizational units, systems, platforms mentioned]
- Regulatory references: [laws, policies, circulars cited]
- Operational concepts: [Hajj/Umrah specific terms and processes]
```

4. **Return** only the extraction report (~800 tokens max) to the main agent. The full cleaned document is already saved to file.

## Step 2.5: Update Knowledge Base

After receiving the sub-agent's extraction report, update the knowledge base files:

### STYLE_GUIDE.md
- Append new style observations under the appropriate sections
- If a new observation contradicts an existing rule, flag it:
  > **CONFLICT**: Document {ID} uses [X], but existing rule says [Y].
  > Which is correct? (The user must resolve this.)
- Add new exemplar phrases to the exemplar collection
- Note the source document ID for each observation

### GLOSSARY.md
- Add newly found terms to the Approved Terms table
- Add newly found acronyms to the Acronyms section
- If a term contradicts an existing entry, flag it with `⚠️ CONFLICT`
- Do NOT add terms the user hasn't reviewed yet — add them to a "Pending Review" section

### DOMAIN_KNOWLEDGE.md
- Add new ministry references, systems, platforms
- Add new regulatory references
- Add new operational concepts
- Include source document ID for traceability

### Content-Type Blueprint (`knowledge-base/content-types/{category}.md`)
- If this is the first document of this type: create the structural blueprint from the extraction
- If a blueprint already exists: merge new structural observations, noting differences
- Track how many documents contributed to this blueprint

## Step 2.6: Video Processing

When the input is a video file (.mov, .mp4, .avi, .webm):

### Step 2.6.1: Check Prerequisites
```bash
which ffmpeg
which whisper
```
If either is missing, abort with installation instructions (see Step 1.2).

### Step 2.6.2: Extract Audio
```bash
# Extract audio as WAV for whisper
ffmpeg -i "{video_path}" -vn -acodec pcm_s16le -ar 16000 -ac 1 "{output_dir}/audio.wav" -y
```

### Step 2.6.3: Transcribe Arabic Audio
```bash
# Transcribe with whisper (Arabic language)
whisper "{output_dir}/audio.wav" --language ar --model medium --output_format txt --output_dir "{output_dir}"
```

Read the transcription output. This is the video's script/narration.

### Step 2.6.4: Extract Key Frames
```bash
# Extract one frame every 10 seconds
ffmpeg -i "{video_path}" -vf "fps=1/10" -q:v 2 "{output_dir}/frame_%04d.jpg" -y
```

### Step 2.6.5: Analyze Visual Content

Read each extracted frame using the Read tool (Claude can see images). For each frame, note:
- Text overlays (Arabic/English)
- Slide content (titles, bullet points, diagrams)
- Infographic elements
- Branding elements (logos, color schemes)
- Scene transitions

To manage context, process frames in batches of 5-10. Write observations to a visual analysis file.

### Step 2.6.6: Combine Into Video Analysis

Save combined output to `source-materials/videos/{ID}-{slug}/`:
```
{ID}-{slug}/
├── transcript.md        # Full Arabic transcription
├── visual-analysis.md   # Frame-by-frame visual content
├── video-summary.md     # Combined analysis (script + visuals)
└── frames/              # Extracted key frames (kept for reference)
```

### Step 2.6.7: Update VIDEO_STYLE.md

From the video analysis, extract and add to `VIDEO_STYLE.md`:
- Narration style (formal/conversational, pacing, sentence length)
- Script structure (intro pattern, section transitions, closing)
- Visual-to-narration sync (how visuals relate to spoken words)
- Common narration phrases and transitions
- Video duration patterns
- Branding and visual identity notes

## Step 2.7: Update Tracker

Add a new row to `DELIVERABLES_TRACKER.md`:

| ID | Name | Category | Status | Source | Changes | Updated |
|----|------|----------|--------|--------|---------|---------|
| {ID} | {name Arabic} | {category} | source-ingested | [View](source-materials/...) | — | {today} |

Update the Summary counts.

## Step 2.8: Report to User

Show:
> **Ingested: {ID} — {description}**
>
> **Key findings:**
> - Style: {1-2 line summary}
> - Terms found: {count} new terms (added to Pending Review in GLOSSARY.md)
> - Structure: {brief structural summary}
>
> **Knowledge base updated:** STYLE_GUIDE.md, GLOSSARY.md, DOMAIN_KNOWLEDGE.md, {content-type}.md
>
> **Next**: Ingest more documents with `/ce-ingest`, or review pending terms with `/ce-terminology`

---

# Section 3: `/ce-terminology` — Manage Terminology

**Purpose**: Capture, view, edit, and enforce terminology rules.

## Modifiers

- `/ce-terminology` (no modifier) — Show current glossary summary
- `/ce-terminology add` — Add approved or forbidden terms interactively
- `/ce-terminology import` — Bulk import from a pasted list
- `/ce-terminology check <deliverable-ID or file>` — Scan for violations
- `/ce-terminology review` — Review pending terms from ingestion

## Step 3.1: Detect Active Project

Same as Step 2.1.

## Step 3.2: Route by Modifier

### `/ce-terminology` (no modifier)

Read `GLOSSARY.md` and present a summary:
- Total approved terms
- Total forbidden terms
- Total contextual rules
- Total pending review terms
- Show the full glossary tables

### `/ce-terminology add`

Interactive session. For each term, ask:
1. **Term** (Arabic)
2. **Type**: Approved / Forbidden
3. **Context**: When does this rule apply? (General / Specific context)
4. If **Approved**: Any terms it replaces? (these become forbidden)
5. If **Forbidden**: What to use instead?
6. **Notes**: Why this rule exists (helps the skill understand edge cases)

Add to the appropriate table in `GLOSSARY.md`.

The user can add multiple terms in one session. Ask "Add another? (y/n)" after each.

### `/ce-terminology import`

Ask the user to paste a list of terms. Accept formats:
- Simple list: one term per line
- Table format: `term | type | replacement | notes`
- Free-form text: the skill parses and categorizes

After parsing, show the user what will be added and ask for confirmation before writing to `GLOSSARY.md`.

### `/ce-terminology check <target>`

Scan the target for terminology violations:
- If `<target>` is a deliverable ID (e.g., `TP-001`): scan all files in that deliverable's folder
- If `<target>` is a file path: scan that specific file
- If `<target>` is `all`: scan all deliverables

For each violation found:
```
TERMINOLOGY VIOLATION
File: deliverables/training-packages/TP-001-slug/trainer-guide.md
Line 45: "...using نظام نسك to manage..."
  ❌ Forbidden: "نظام نسك"
  ✅ Use instead: "منظومة نسك"
```

At the end, show a summary:
```
Terminology Check: TP-001
Total violations: 7
  - Forbidden terms used: 4
  - Missing approved terms: 3

Auto-fix available? (y/n)
```

If the user confirms auto-fix, apply all replacements (simple term substitutions). For context-dependent replacements, show each one and ask.

### `/ce-terminology review`

Show all terms in the "Pending Review" section of `GLOSSARY.md` (these were auto-detected during ingestion).

For each pending term:
> **Term**: {term}
> **Found in**: {document ID}
> **Context**: "{surrounding sentence}"
>
> (a) Approve — add to approved terms
> (b) Mark as forbidden — specify replacement
> (c) Skip — remove from pending (not a rule)
> (d) Discuss — need more context

Move reviewed terms to the appropriate section.

---

# Section 4: `/ce-create` — Generate New Deliverables

**Purpose**: Generate a new deliverable that matches the learned style, terminology, and structural patterns.

## Step 4.1: Detect Active Project

Same as Step 2.1.

## Step 4.2: Gather Requirements

Ask the user:
1. **Content category**: Training Package / Report / Plan / Awareness
2. **Sub-type**:
   - Training Package: Which components? (presentation / trainer-guide / trainee-guide / scenarios / assessment / handouts — or all)
   - Report: operational / analytical / impact / readiness
   - Plan: operational / training / execution / evaluation
   - Awareness: awareness-plan / infographic-script / motion-graphic-script / text-content
3. **Topic/Subject**: What is this deliverable about?
4. **Key content points**: What must be included? (user can provide bullet points, paste requirements, or reference a change request)
5. **Base on existing?**: Is this an update of an existing deliverable (provide ID) or completely new?
6. **Additional context**: Any specific requirements, audience, or constraints?

Assign a new deliverable ID (next sequential in the category).

## Step 4.3: Load Knowledge Base

Read the following files from the active project:
1. `knowledge-base/STYLE_GUIDE.md` — writing style rules
2. `knowledge-base/GLOSSARY.md` — terminology enforcement
3. `knowledge-base/DOMAIN_KNOWLEDGE.md` — ministry context and domain concepts
4. `knowledge-base/content-types/{category}.md` — structural blueprint for this content type
5. If video-related (awareness scripts): `knowledge-base/VIDEO_STYLE.md`

If the user specified "base on existing," also read the source material:
- `source-materials/{category}/{base-ID}-*.md`

Optionally, read 1-2 similar completed deliverables as exemplars (choose the most recently approved ones in the same category).

## Step 4.4: Generate Content (Sub-Agent Pattern)

For each sub-document in the deliverable (e.g., a training package has 6 sub-documents):

**Launch a sub-agent** with:
- The structural blueprint for this sub-type
- The style guide rules
- The glossary (full approved + forbidden terms)
- The domain knowledge
- The user's topic description and content points
- If available: the base document and/or exemplar
- If video script: the VIDEO_STYLE.md patterns

**Sub-agent instructions:**

1. **Follow the structural blueprint exactly** — use the same section sequence, heading formats, and organization learned from source materials.

2. **Match the writing style** — use the tone, voice, formality markers, paragraph structure, and exemplar phrases from the style guide. The output must be indistinguishable from the source materials.

3. **Use approved terminology only** — every term must match the glossary. Never use forbidden terms. Use domain-specific terms correctly per DOMAIN_KNOWLEDGE.md.

4. **Arabic only** — all content in formal, ministry-level Arabic. No English except for proper nouns of systems/platforms (e.g., "Nusuk") if that's how they appear in the source materials.

5. **If creating a video script** (infographic/motion graphic):
   - Follow VIDEO_STYLE.md patterns for narration style and pacing
   - Structure: scene number | visual description | narration text | duration
   - Match the tone and transitions learned from existing videos

6. **Write the complete document** to:
   `deliverables/{category}/{ID}-{slug}/{sub-doc}.md`

7. **Return only a summary** (~300 tokens) to the main agent:
   ```
   CREATED: {sub-doc}.md
   Sections: {count}
   Word count: {count}
   Terms used: {count approved terms referenced}
   Style notes: {any style decisions made}
   ```

## Step 4.5: Create Deliverable README

After all sub-documents are generated, create `deliverables/{category}/{ID}-{slug}/README.md`:

```markdown
# {ID} — {Name Arabic}

| Field | Value |
|-------|-------|
| Category | {category Arabic} |
| Sub-type | {sub-type Arabic} |
| Status | draft |
| Created | {today} |
| Based On | {base ID or "New"} |
| Components | {list of sub-documents} |

## Components

| File | Status | Word Count |
|------|--------|------------|
| presentation.md | ✅ Created | {count} |
| trainer-guide.md | ✅ Created | {count} |
| ... | ... | ... |

## Notes
{Any notes about style decisions, ambiguities, or areas for user review}
```

## Step 4.6: Run Terminology Check

Automatically run the terminology check (Section 3, `/ce-terminology check`) on all generated files. Report any violations and offer to auto-fix.

## Step 4.7: Update Tracker

Add the new deliverable to `DELIVERABLES_TRACKER.md` with status `draft`.

## Step 4.8: Present to User

> **Created: {ID} — {Name Arabic}**
>
> **Components generated:**
> - ✅ presentation.md ({word count} words)
> - ✅ trainer-guide.md ({word count} words)
> - ...
>
> **Terminology check**: {PASS / N violations found — see above}
>
> **Next steps:**
> 1. Review the generated content
> 2. `/ce-review {ID}` — Run full QA check
> 3. `/ce-update` — Apply any needed changes

---

# Section 5: `/ce-update` — Apply Changes to Deliverables

**Purpose**: Take a change (official document, regulation update, or user instruction) and apply it systematically across all affected deliverables.

## Step 5.1: Detect Active Project

Same as Step 2.1.

## Step 5.2: Get Change Source

Ask the user:

**(a) Official change document** — User pastes or provides a file path to an official memo, circular, or update document. The skill parses it into a structured change request.

**(b) Manual change description** — User describes what changed in their own words. Examples:
- "Platform X has been renamed to Platform Y"
- "New drill procedure for emergency evacuation has been added"
- "The training hours requirement changed from 20 to 30 hours"
- "New regulation requires all training to include a safety module"

**(c) Change request ID** — Reference an existing change request from `change-requests/` that hasn't been applied yet.

## Step 5.3: Parse Into Change Request

Create a structured change request:

```markdown
# Change Request: CR-{NNN}

| Field | Value |
|-------|-------|
| Source | {Official memo / User analysis} |
| Date | {today} |
| Change Type | {Terminology / Procedure / Structure / Data / Policy / Addition / Removal} |
| Priority | {High / Medium / Low} |
| Status | Pending |

## Summary
{Clear description of what changed}

## Details
{Specific changes — what was before, what it is now}

## Scope
{Which areas/topics are affected}
```

Save to `change-requests/CR-{NNN}-{slug}.md`.

## Step 5.4: Impact Analysis

Scan all deliverables to identify which ones are affected by this change.

**For terminology changes**: Search all deliverable files for the old term. Count occurrences per file.

**For procedure/policy changes**: Read each deliverable's README to check if its topic overlaps with the change scope. For potential matches, scan the content.

**For structural changes**: Identify deliverables of the affected content type.

Present the impact analysis:

```
📊 Impact Analysis for CR-{NNN}
================================
Change: {summary}

Affected Deliverables:
  TP-001 — {name} (12 references found)
  TP-003 — {name} (3 references found)
  RPT-002 — {name} (1 reference found)
  PLN-001 — {name} (5 references found)

Unaffected: 46 deliverables

Options:
  (a) Apply to all affected deliverables
  (b) Select specific deliverables
  (c) Preview changes first
```

## Step 5.5: Apply Changes (Sub-Agent Pattern)

For each affected deliverable, **launch a sub-agent** with:
- The current deliverable content
- The change request details
- The knowledge base (style guide, glossary, domain knowledge)
- The content type blueprint

**Sub-agent instructions:**

1. **Read the current document** carefully.

2. **Apply the change** while maintaining:
   - Writing style consistency (per STYLE_GUIDE.md)
   - Terminology compliance (per GLOSSARY.md)
   - Structural integrity (per content type blueprint)
   - Contextual coherence (changes should flow naturally, not look patched in)

3. **For terminology changes**: Replace all occurrences, but also check surrounding sentences — a simple find-replace may not read naturally. Rewrite sentences if needed to maintain flow.

4. **For procedure/policy changes**: Rewrite affected sections entirely. Add new sections if the change introduces new content. Remove obsolete sections.

5. **For additions**: Add new content following the same structural pattern as existing content.

6. **Write the updated file** directly (overwrite the existing file).

7. **Return a diff summary** (~300 tokens) to the main agent:
   ```
   UPDATED: {file path}
   Changes made:
   - Section "{heading}": Rewrote paragraph 3 (terminology update)
   - Section "{heading}": Added new subsection on {topic}
   - 5 term replacements: "old term" → "new term"
   Lines changed: {count}
   ```

## Step 5.6: Update Change Log

Append to `CHANGE_LOG.md`:

```markdown
## CR-{NNN} — {summary} | {today}

**Source**: {source}
**Type**: {change type}
**Deliverables updated**: {count}

| Deliverable | Changes |
|-------------|---------|
| TP-001 | {brief summary of changes} |
| TP-003 | {brief summary} |
| ... | ... |
```

## Step 5.7: Run Terminology Check

Run terminology check on all updated deliverables to ensure no violations were introduced.

## Step 5.8: Update Tracker

Update `DELIVERABLES_TRACKER.md`:
- Change status of updated deliverables to `draft` (they need re-review after changes)
- Update the "Changes" column with the CR number
- Update the "Updated" column with today's date
- Update Summary counts

## Step 5.9: Report to User

> **Change Request CR-{NNN} applied**
>
> **Deliverables updated: {count}**
> - TP-001: {summary of changes}
> - TP-003: {summary}
> - ...
>
> **Terminology check**: {PASS / violations found}
>
> **Next**: Review updated deliverables, then `/ce-review {ID}` for QA

---

# Section 6: `/ce-review` — Quality Assurance

**Purpose**: Run a comprehensive QA check on one or more deliverables to ensure terminology compliance, style consistency, structural completeness, and Arabic language quality.

## Step 6.1: Detect Active Project

Same as Step 2.1.

## Step 6.2: Select Target

Ask the user:
- **Specific deliverable**: Provide an ID (e.g., `TP-001`)
- **Category**: Review all deliverables in a category
- **All**: Review everything with status `draft` or `review-failed`

## Step 6.3: Run QA Checks (Sub-Agent Pattern)

For each deliverable, launch a sub-agent with:
- The deliverable's files
- The full knowledge base (style guide, glossary, domain knowledge, content type blueprint)

**Sub-agent performs 6 checks:**

### Check 1: Terminology Compliance
- Scan for forbidden terms from GLOSSARY.md
- Verify approved terms are used correctly
- Check acronyms are expanded on first use
- **Result**: PASS / WARNING (minor issues) / FAIL (forbidden terms found)

### Check 2: Style Consistency
- Compare writing tone against STYLE_GUIDE.md rules
- Check paragraph length patterns
- Verify formality markers are present
- Check header conventions match the style guide
- Verify opening/closing patterns
- **Result**: PASS / WARNING / FAIL

### Check 3: Structural Compliance
- Compare document structure against the content type blueprint
- Verify all required sections are present
- Check section ordering
- Verify table and list formatting conventions
- **Result**: PASS / WARNING (missing optional sections) / FAIL (missing required sections)

### Check 4: Cross-Reference Consistency
- Check that referenced deliverable IDs exist
- Verify cross-references are accurate (referenced info matches source)
- **Result**: PASS / WARNING / FAIL

### Check 5: Completeness
- Verify all expected sub-documents exist for the content type
- Check for placeholder text or TODO markers
- Verify minimum word counts per section (based on blueprint)
- **Result**: PASS / WARNING / FAIL

### Check 6: Arabic Language Quality
- Check for informal/colloquial Arabic
- Verify consistent use of formal constructions
- Check for grammar patterns that violate ministry standards
- Verify proper use of Hijri dates, official titles, and honorifics
- **Result**: PASS / WARNING / FAIL

**Sub-agent writes** the full QA report to `deliverables/{category}/{ID}-{slug}/QA-REPORT.md` and **returns** only the scorecard (~200 tokens):

```
QA SCORECARD: {ID}
Terminology: PASS
Style: WARNING (2 informal phrases found)
Structure: PASS
Cross-refs: PASS
Completeness: PASS
Arabic Quality: WARNING (1 colloquial term)
Overall: WARNING
```

## Step 6.4: Update Status

Based on QA results:
- All PASS → status becomes `review-passed`
- Any WARNING (no FAIL) → status becomes `review-passed` with notes
- Any FAIL → status becomes `review-failed`

Update `DELIVERABLES_TRACKER.md` accordingly.

## Step 6.5: Present Results

> **QA Review: {ID} — {Name}**
>
> | Check | Result | Issues |
> |-------|--------|--------|
> | Terminology | ✅ PASS | — |
> | Style | ⚠️ WARNING | 2 informal phrases |
> | Structure | ✅ PASS | — |
> | Cross-refs | ✅ PASS | — |
> | Completeness | ✅ PASS | — |
> | Arabic Quality | ⚠️ WARNING | 1 colloquial term |
>
> **Overall: ⚠️ WARNING** — Review details in `QA-REPORT.md`
>
> **Auto-fix available for**: 2 informal phrases, 1 colloquial term
> Apply auto-fixes? (y/n)

If the user approves auto-fixes, apply them and re-run the affected checks.

---

# Section 7: `/ce-status` — Dashboard View

**Purpose**: Show a quick overview of all deliverables and project health.

## Step 7.1: Detect Active Project

Same as Step 2.1. If multiple projects exist, show a project selector.

## Step 7.2: Read Tracker

Read `DELIVERABLES_TRACKER.md` and present:

### Project Summary
```
📊 Content Engine — {Project Name}
===================================
Last Updated: {date}

Summary:
  Total Deliverables: 50
  Source Ingested: 34    ████████████████████░░░░░ 68%
  Draft: 9               █████░░░░░░░░░░░░░░░░░░░ 18%
  Review Passed: 4       ██░░░░░░░░░░░░░░░░░░░░░░  8%
  Approved: 3            █░░░░░░░░░░░░░░░░░░░░░░░  6%
  Exported: 0            ░░░░░░░░░░░░░░░░░░░░░░░░  0%

By Category:
  Training Packages: 15 (3 drafts, 1 approved)
  Reports: 12 (2 drafts, 1 review-passed)
  Plans: 10 (2 drafts)
  Awareness: 13 (2 drafts, 1 approved)

Knowledge Base:
  Style Guide: {line count} lines ({observation count} observations)
  Glossary: {term count} approved, {forbidden count} forbidden, {pending count} pending
  Domain Knowledge: {concept count} concepts
  Video Style: {pattern count} patterns
  Content Blueprints: {count}/4 categories defined

Pending Actions:
  - {count} terms awaiting review (run /ce-terminology review)
  - {count} deliverables need QA (run /ce-review)
  - {count} change requests pending (run /ce-update)
```

### Recent Activity
Show the last 10 entries from `CHANGE_LOG.md`.

---

# Context Management Protocol

For all commands that process multiple documents or deliverables:

1. **Never hold more than one deliverable's full content in context** — always use sub-agents
2. **Sub-agents write full output to files** — return only structured summaries (200-800 tokens)
3. **Progress tracking**: Every multi-step operation uses a progress table in README.md files
4. **Resumable**: If interrupted, re-read the progress table and continue from where stopped
5. **Batch operations**: Process items sequentially via sub-agents, not all at once

When context runs low during a long operation:
1. Save progress to the relevant README.md / tracker
2. Inform the user of progress so far
3. Provide a continuation prompt they can use in a new session

---

# Modifiers

## help
Usage: `/ce help` or `/ce-setup help` (any command + help)

Show this help:
```
Content Engine — Commands
=========================
/ce-setup        Initialize a new project workspace
/ce-ingest       Learn from existing materials (docs, videos)
/ce-terminology  Manage approved/forbidden terms
/ce-create       Generate new deliverables
/ce-update       Apply changes across deliverables
/ce-review       QA check on deliverables
/ce-status       Dashboard view

Modifiers:
  /ce-ingest resume        Resume interrupted batch ingestion
  /ce-terminology add      Add terms interactively
  /ce-terminology import   Bulk import terms
  /ce-terminology check    Scan for violations
  /ce-terminology review   Review pending terms from ingestion

Video support: .mov, .mp4, .avi, .webm (requires ffmpeg + whisper)
```

## resume
Usage: `/ce-ingest resume`

Resume an interrupted batch ingestion. Reads `source-materials/BATCH-INGEST.md` to find the progress tracker, identifies the next `pending` deliverable, and continues processing from there. All previously completed work is preserved.

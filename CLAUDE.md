# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a pure Markdown knowledge base for IELTS Academic exam preparation (target: 7.5+ from 4.5-5.5 baseline, 14-week/98-day plan). There is no build system, no code, and no tests — only structured `.md` documents written in bilingual Chinese/English.

## Repository Structure

```
├── IELTS-Master-Guide.md          # Master strategy guide (三阶段备考规划)
├── IELTS-98-Day-Study-Plan.md     # Day-by-day 98-day schedule with checkboxes
├── IELTS-Exam-Complete-Guide.md   # Comprehensive exam guide
├── English-Mastery-Methodology.md # Language acquisition methodology (Krashen i+1, shadowing, etc.)
├── Workplace-English-Dialogues.md # Professional English dialogue practice
├── 01-Vocabulary/                 # ~22 files: topic-based vocab (01A-01J), analogy methods (05A-05D), CS vocab (06A-06D), work vocab (07A-07C)
├── 02-Grammar/                    # 7 files: POS → tenses → clauses → advanced → applied → 500 exercises
├── 03-Writing/                    # 5 files: Task 1 charts, Task 2 essays, 30 samples, phrases
├── 04-Listening/                  # 5 files: synonyms, section practice, scene vocab, dictation
├── 05-Reading/                    # 4 files: synonym training, passage analysis, timed practice
└── 06-Speaking/                   # 6 files: Part 1-3 topics, pronunciation, idioms
```

## Content Conventions

- **Language**: All content is bilingual — Chinese headings/explanations with English vocabulary, examples, and sentences
- **Vocabulary format**: `### N. word /IPA/` followed by POS, numbered definitions with example sentences (English + Chinese translation), then `▸ 搭配:`, `▸ 同义:`, `▸ 反义:`
- **Numbering**: Directories use `0N-` prefix; files within use section codes (e.g., `01A`, `05D`, `06C`)
- **Study plan**: Uses `- [ ]` checkbox format for daily task tracking
- **File naming**: Kebab-case with descriptive English names, Chinese content inside

## When Editing Content

- Maintain the existing bilingual format — never convert to English-only or Chinese-only
- Vocabulary entries must include IPA phonetic transcription
- Keep the `▸ 搭配 / 同义 / 反义` annotation format for vocabulary files
- The 98-day plan uses markdown checkboxes (`- [ ]`) for progress tracking — preserve these
- Root-level `.md` files are high-level guides; detailed content goes in numbered subdirectories

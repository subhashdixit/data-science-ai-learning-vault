# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **personal learning vault** for Data Science and AI topics, managed as an Obsidian-based knowledge base. The repository contains structured learning notes with a color-coded system designed to mimic handwritten notes with highlighters.

**Key characteristics:**
- **Not a code project** - This is a documentation/notes repository with markdown files
- **Obsidian vault** - Uses Obsidian markdown extensions (callouts, wiki-links)
- **Color-coded learning system** - 5-color system (blue/green/red/yellow/purple) for different content types
- **Structured learning paths** - From foundations (Python, Math) through ML/DL to AI systems and interview prep

## Repository Structure

The vault is organized into numbered topic folders representing a learning journey:

- **01-Foundations/** - Programming (Python, NumPy, Pandas, SQL) and Math (Linear Algebra, Calculus, Probability)
- **02-Statistics-and-Data/** - Statistics, EDA, Data Visualization, Time Series
- **03-Machine-Learning/** - Supervised/Unsupervised Learning, Model Evaluation, Feature Engineering
- **04-Deep-Learning/** - Parent introduction, then ANN, RNN, CNN, Transformers,
  generative models, language models, computer vision, and multimodal notes
- **05-NLP/** - Basics (tokenization, embeddings), Advanced techniques, Applications
- **06-AI-Systems/** - RAG, AI Agents, Prompt Engineering
- **07-MLOps-Deployment/** - MLOps, LLMOps, deployment and governance
- **08-Projects/** - Practical learning projects
- **09-Interview-Prep/** - Coding practice, ML Theory, System Design, Behavioral questions
- **10-Resources/** - External resources, books, courses

## Color-Coding System

All notes follow a strict 5-color callout system (see `COLOR-CODING-GUIDE.md`):

| Color | Purpose | Callout Syntax |
|-------|---------|----------------|
| 💙 Blue | Concepts & Definitions | `> [!blue] 💙 **Title**` |
| 💚 Green | Examples & Working Code | `> [!green] ✅ **Title**` |
| ❤️ Red | Warnings & Common Mistakes | `> [!red] ⚠️ **Title**` |
| 💛 Yellow | Important Tips & Best Practices | `> [!yellow] 💡 **Title**` |
| 💜 Purple | Advanced & Deep Dives | `> [!purple] 🔮 **Title**` |

**When creating or editing notes:**
- Use color callouts strategically (don't overuse)
- Each note should follow the template in `00-TEMPLATE.md`
- Include section structure: What is it? → Examples → Pitfalls → Best Practices → Advanced
- Add wiki-links to related topics: `[[topic-name]]`
- End with tags, difficulty level, and date metadata

## Note Templates

**Standard note structure** (from `00-TEMPLATE.md`):
1. Title with emoji
2. Quick definition in blue callout
3. Main concept explanation (blue)
4. Examples section (green callouts with code)
5. Common pitfalls (red callouts)
6. Best practices (yellow callouts)
7. Advanced concepts (purple callouts)
8. Related topics (wiki-links)
9. Resources (external links)
10. Metadata footer (tags, date, difficulty)

**Reading order:** Follow the numbered Markdown files and the reading links inside each main topic note.
Use `CURRICULUM.md` as the granular topic map. All Machine Learning notes,
including learning types, regression, classification, algorithms and shared
concepts, belong in `03-Machine-Learning/Machine-Learning.md`.
Keep this as the only file in `03-Machine-Learning/`; do not recreate its former
subfolders or separate topic notes. The topic hierarchy and earlier folder/file
outline are recorded in `CURRICULUM.md`. Shared images remain under `images/`.
Daily notes, generated HTML, notebooks, and generators are archived outside the vault.

## Obsidian-Specific Features

This vault uses Obsidian markdown extensions:

**Callouts:** `> [!type] Title` where type = blue/green/red/yellow/purple
**Wiki-links:** `[[note-name]]` or `[[folder/note-name|Display Text]]`
**Inline highlights:** `==highlighted text==<!--color-->` (requires CSS snippet)
**CSS snippets:** `.obsidian/snippets/handwritten-colors.css` defines color styles

## Git Workflow

The user maintains this vault with regular commits:

```bash
git add .
git commit -m "Daily update - YYYY-MM-DD"
git push
```

**When helping with commits:**
- Default commit messages should be descriptive: "Add [topic] notes" or "Update [topic] with [detail]"
- For daily updates: "Daily update - [date]: [what was learned]"
- Group related changes logically

## Working with Notes

**When creating new notes:**
1. Check if a template structure applies (`00-TEMPLATE.md`)
2. Use appropriate color callouts for content type
3. Include code examples in green callouts with triple backticks
4. Add warnings/gotchas in red callouts
5. Link related concepts with `[[wiki-links]]`
6. Add metadata footer (tags, date, difficulty)

**When editing existing notes:**
- Preserve the color-coding system
- Maintain consistent emoji usage (💙💚❤️💛💜)
- Keep the structure: concept → example → pitfall → best practice → advanced
- Update the "Last Updated" date in metadata

**When searching for notes:**
- Each broad topic has one main note with its definitions, types, purpose,
  examples, and reading links. Foundation and Statistics/Data child folders each contain one named subject note.
  Machine Learning, Deep Learning, NLP, AI Systems and MLOps each use one main note. Do not create a separate overview Markdown just because a folder exists.
- Maintain complete Deep Learning study notes in
  `04-Deep-Learning/Deep-Learning.md`: foundations, forward/backpropagation,
  architectures, training, workflow and applications. Explain shared concepts
  once and link back to them. Use architecture diagrams that match the described
  information paths. Keep this as the only file in `04-Deep-Learning/`; its former
  subfolders are recorded in `CURRICULUM.md`, not separate study notes.
  Maintain NLP notes in `05-NLP/NLP.md` with the same short explanations,
  editable steps/tables and meaningful diagrams.
  AI overview and classical AI foundations belong in the main AI Systems note.
- Number curriculum folders according to reading order. Machine Learning,
  Deep Learning and NLP use numbered headings inside their single main Markdown.
  The type order is supervised, unsupervised, self-supervised, semi-supervised,
  and reinforcement learning, followed by the shared concepts and workflow.
- Deep Learning groups architecture/model types, shared training/workflow and
  applications as sections of `Deep-Learning.md`. Do not recreate its old folders.
  AI Systems groups methods/system types separately from common system workflow.
  Use this grouping only when a subject has both kinds of content; do not add
  empty type or workflow branches to subjects that already fit one note.
- Use wiki-link format when referencing: `[[folder/note-name]]`
- Interview prep content is in `09-Interview-Prep/`

## Common Operations

**Create a new learning note:**
```bash
# Use the template as base
cp 00-TEMPLATE.md "path/to/new-topic.md"
# Then edit with appropriate content
```

**Find notes by topic:**
```bash
# Search across all markdown files
grep -r "topic-name" --include="*.md"
```

**List all notes in a category:**
```bash
find 01-Foundations -name "*.md" -type f
```

## Important Files

- **README.md** - Main overview, learning paths, progress tracker
- **COLOR-CODING-GUIDE.md** - Complete color system documentation with examples
- **00-TEMPLATE.md** - Template for new notes (copy this for new topics)
- **QUICK-START.md** - Obsidian setup instructions
- **GITHUB-SETUP.md** - Git workflow documentation
- **.obsidian/snippets/handwritten-colors.css** - CSS for color rendering in Obsidian

## Note-writing preference

- Write like a person making study notes: simple English, standard technical terms,
  short sentences and crisp explanations. Apply this to definitions, every process
  step, table explanations, interpretation and checks—not just opening paragraphs.
- Explain what happens and why it is needed. Keep calculations, assumptions,
  qualifications and depth; simpler wording must not remove the concept.
- Keep technical names such as variance, gradient, covariance and regularization.
  Explain an unfamiliar term briefly instead of replacing it with a vague phrase.
- Keep worked processes in editable Markdown steps and tables. Use small diagrams
  when they explain a relationship; do not replace the whole process with a poster.
- Approved example: “Random Forest Regressor trains multiple decision trees using
  different training samples and feature choices, then averages their predictions.
  This reduces the instability of a single tree, whose predictions may change
  greatly when the training data changes slightly.”

## Goals and Context

### Google Docs study notes

- Maintain one Machine Learning Google Doc and develop it in reviewable stages:
  `https://docs.google.com/document/d/1POj5zqY75vJLDKQ5wu2ktYV6hHPopBoNnx_oPasZn78/edit`.
- Read in this order: fundamentals and a brief learning-type map; supervised
  regression and its algorithms; supervised classification and its algorithms;
  unsupervised algorithms; broad self-supervised, semi-supervised, and
  reinforcement learning introductions. Expand one agreed portion at a time.
- A visual must explain a relationship, process, architecture, calculation,
  distribution, or diagnostic pattern. Do not turn a repeated text definition
  or list into an image just to give every topic an image.
- Prefer meaningful trees, set diagrams, real plots, flow diagrams, and worked
  calculations. Give plots labeled axes, and identify dummy data or assumptions.
- Explain each common concept fully at its natural location and cross-reference
  it from algorithm lessons. Use short definitions and simple English. Existing
  later reference sections remain available until their turn for review.

This vault tracks the user's learning journey from foundations through advanced AI topics with a focus on:
- Building strong fundamentals (Python, Math, Statistics)
- Progressing through ML → DL → LLMs → AI Systems
- Interview preparation for Data Science/ML roles
- Daily learning habits and progress tracking

The user prefers:
- Visual, color-coded notes (like handwritten study notes)
- Structured learning paths with clear progression
- Practical examples with working code
- Interview-focused content with common gotchas
- Daily journaling of learning progress


## Current note filenames and consolidation

- Foundations: `Python.md`, `NumPy.md`, `Pandas.md`, `SQL.md`, `Math.md`,
  `Computer-Science.md`, `Software-Engineering.md`, each in its numbered subject folder.
- Statistics and Data: `Data-Engineering.md`, `Statistics.md`, `Data.md`,
  `Product-Analytics.md`, `Time-Series.md`, each in its numbered subject folder.
- AI Systems: `06-AI-Systems/AI-Systems.md` only; methods, agents, RAG,
  search/recommendations and common workflow are internal sections.
- MLOps: `07-MLOps-Deployment/MLOps.md` only; includes LLMOps and governance.
- Projects: `08-Projects/Projects.md`; Interview Prep: `09-Interview-Prep/Interview-Prep.md`.
- Resources is `10-Resources/`; there is no section 11 or gap at 10.
- Do not recreate the removed Foundations or Statistics-and-Data overview notes.
- Use `README.md` for the live file index and `CURRICULUM.md` for the detailed topic map.
- Preserve useful technical details while simplifying wording. Prefer bold, readable
  definitions, short steps, worked tables and meaningful diagrams. A picture must
  add understanding rather than repeat a definition as an image.

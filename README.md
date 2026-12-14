# Final Review Pack

Turn a semester of Blackboard materials into lecture notes, a guide to solving homework problems, an A4 cheatsheet and two English practice exams with worked solutions.

This skill runs inside an AI agent such as Codex. It can collect released files from a signed-in Blackboard course or work from a local folder. You handle login and Duo. The agent checks exam notices, organizes the materials and reports missing files or uncertain rules.

## Start with Blackboard

1. Open this repository in an agent with browser controls, local file access, Word and Excel document generation, and PDF rendering.
2. Sign in to Blackboard, complete Duo and open the course for the correct semester. The agent needs access to that signed-in browser session.
3. Paste this prompt.

> Use skills/final-review-pack/SKILL.md on the Blackboard course open in my browser. Confirm the course and term, collect all released materials for the semester, and check announcements and the final lecture for exam rules. Build the full review pack in a new folder under outputs/. Tell me which materials and rules you could not verify.

The agent checks downloads, groups files by course and category, and tracks duplicates and revisions. If the session expires, sign in again yourself. If the agent cannot access the browser, use the local option below.

## Start with local files

Put course files in `inputs/my-course/` or substitute another path. Include the syllabus, exam notices, slides, assignments and released solutions when available.

> Use skills/final-review-pack/SKILL.md on inputs/my-course/ for the final exam. Index the files in place and save the full review pack in a new folder under outputs/.

## What you get

| Folder | Contents |
| --- | --- |
| 00_Course_Materials | Verified downloads from Blackboard. Local inputs stay in place. |
| 01_Study_Notes | Word notes in lecture order and a Word guide organized by problem type, with recognition cues, steps, variations and examples. |
| 02_Cheatsheet | An editable Word sheet and its PDF, with compact formulas and short Chinese glosses for key English terms. |
| 03_Mock_Exams | Two Word papers. Each includes its own worked solutions after the questions. If the format is unknown, the agent labels them practice sets. |
| 04_Quality_Check | Excel workbooks for materials and concept coverage, plus a Word report listing gaps and unresolved exam rules. |

## Customize a run

Add preferences to your prompt. For example, ask for English-only notes, a two-column sheet or one practice paper focused on calculation questions. The default notes explain concepts in Chinese with English exam terms. Exam rules take priority. If printing permission is unclear, use the sheet for study only.

## Privacy and limits

Keep downloads, personal notes and generated packs local. This repository ignores new files outside the skill and project documentation by default. Never put passwords, Duo codes or authenticated download links in prompts.

The Blackboard pilot verified two lecture downloads. Whole-semester trials used local course folders. A complete live semester download through final document generation remains unverified. Check the coverage report and official exam rules before relying on the pack.

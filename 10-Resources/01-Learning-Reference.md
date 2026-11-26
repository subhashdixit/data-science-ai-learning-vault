# Learning Reference

**Contents**

1. [Notes in this section](#notes-in-this-section)
2. [Learning Reference](#learning-reference)
3. [Check a technical claim](#practice-check-a-technical-claim)
4. [How to use the hub and the syllabus](#how-to-use-the-hub-and-the-syllabus)
5. [Study paths, progress, and note conventions](#study-paths-progress-and-note-conventions)
6. [Chapter map and suggested reading order](#chapter-map-and-suggested-reading-order)
7. [Resources Master List](#resources-master-list)
8. [Glossary](#glossary)
9. [Note and Lab Standards](#note-and-lab-standards)
10. [Create a reproducible note card](#practical-case)

## Notes in this section

Read these notes in order after the introduction.

1. [Learning Roadmap](02-Learning-Roadmap.md)


## Learning Reference

References, glossary, and conventions for notes and labs.


## <a id="practice-check-a-technical-claim"></a>Check a technical claim

> **Intuition.** Treat a note like a lab record. The result is useful only if someone can reconstruct the conditions.

![Workflow: Find evidence — Use a method paper or official documentation.; Record context — Save version, inputs, and measurement.; Reproduce — Work an example or rerun the comparison..](../images/curriculum/00-Start-Here/Learning-Reference/001-chapter-workflow.png)

> **Workflow.** **Find evidence** → **Record context** → **Reproduce**

> **Worked example.** If a tutorial reports 0.90 AUC, record its dataset, split, baseline and definition. Reproduce the score on the same design before comparing it with your own deployment cohort.

![Decision guide: A formula seems wrong — Check units and work an edge case.; An API example fails — Check the installed version and signatures.; A claim sounds universal — Look for the population and assumptions..](../images/curriculum/00-Start-Here/Learning-Reference/002-chapter-decision-guide.png)

| Situation | What to try |
| --- | --- |
| A formula seems wrong | Check units and work an edge case. |
| An API example fails | Check the installed version and signatures. |
| A claim sounds universal | Look for the population and assumptions. |

> **Interview lens.** Distinguish what you verified from what a source reported, and name the assumptions that transfer. [Practice in Interview Preparation](../09-Interview-Prep/Interview-Prep.md#project-discussion)

## <a id="how-to-use-the-hub-and-the-syllabus"></a>How to use the hub and the syllabus

![Open a note in the HTML reader and jump to its contents. Use the curriculum as a coverage map when adding material. For example, attach a new residual diagnostic to Model Evaluation instead of repeating the full metric definition in every model chapter.](../images/curriculum/00-Start-Here/Learning-Reference/003-how-to-use-the-hub-and-the-syllabus.png)

Open a note in the HTML reader and jump to its contents. Use the curriculum as a coverage map when adding material. For example, attach a new residual diagnostic to Model Evaluation instead of repeating the full metric definition in every model chapter.

## <a id="study-paths-progress-and-note-conventions"></a>Study paths, progress, and note conventions

![Track progress at the heading level and use the same notation throughout related notes. A prediction of y is written as ŷ. A score on validation data is a development result. Reserve the word test for data kept outside tuning.](../images/curriculum/00-Start-Here/Learning-Reference/004-study-paths-progress-and-note-conventions.png)

Track progress at the heading level and use the same notation throughout related notes. A prediction of y is written as ŷ. A score on validation data is a development result. Reserve the word test for data kept outside tuning.

## <a id="chapter-map-and-suggested-reading-order"></a>Chapter map and suggested reading order

![Start with a problem, identify its inputs and desired output, choose a baseline, and decide how you'll know the method helped. Read the method chapter for the mechanism and the evaluation chapter for the metric.](../images/curriculum/00-Start-Here/Learning-Reference/005-chapter-map-and-suggested-reading-order.png)

Start with a problem, identify its inputs and desired output, choose a baseline, and decide how you'll know the method helped. Read the method chapter for the mechanism and the evaluation chapter for the metric.

## <a id="resources-master-list"></a>Resources Master List

![When a detail matters, prefer the original method paper, the library's official documentation, and a worked check you can reproduce. Record the library version for implementation details and label illustrative numbers.](../images/curriculum/00-Start-Here/Learning-Reference/006-resources-master-list.png)

When a detail matters, prefer the original method paper, the library's official documentation, and a worked check you can reproduce. Record the library version for implementation details and label illustrative numbers.

## <a id="glossary"></a>Glossary

![Feature means an available input. Target means the outcome to predict. Parameter is fitted, while a hyperparameter is chosen around training. Leakage is training or evaluation access to evidence unavailable in the intended prediction setting.](../images/curriculum/00-Start-Here/Learning-Reference/007-glossary.png)

**Feature** means an available input. **Target** means the outcome to predict. **Parameter** is fitted, while a **hyperparameter** is chosen around training. **Leakage** is training or evaluation access to evidence unavailable in the intended prediction setting. **Calibration** compares predicted probabilities with observed frequencies.

## <a id="note-and-lab-standards"></a>Note and Lab Standards

![Each note should explain the problem, mechanism, assumptions, useful alternatives, and a small worked check. Label diagrams and units. A runnable lab needs a setup, expected output, and validation protocol. A hand-worked example needs enough intermediate steps to check the arithmetic.](../images/curriculum/00-Start-Here/Learning-Reference/008-note-and-lab-standards.png)

Each note should explain the problem, mechanism, assumptions, useful alternatives, and a small worked check. Label diagrams and units. A runnable lab needs a setup, expected output, and validation protocol. A hand-worked example needs enough intermediate steps to check the arithmetic.

Place a visual next to each topic. Use a plot for quantities, a branch diagram for categories, and a flow diagram or optional animation for a sequence. Give each image alt text with the information needed to follow the explanation.

Store images under `assets/` using the same numbered folders as the note. For example, Statistics figures live in `assets/02-Data-Science/02-Statistics-and-Experimentation/`. Name images with a three-digit figure index and a short topic name. Pages at the root use `assets/00-Start-Here/`.

**Worked process — A numerical note carries enough evidence to audit its answer**

![A numerical note carries enough evidence to audit its answer. Predictions=(2,4); targets=(1,6); reduction=mean absolute error. Absolute errors=(1,2). Mean absolute error=(1+2)/2=1.5. A reviewer can recover the same 1.5 from the diagram and compare its units with the target.](../images/curriculum/00-Start-Here/Learning-Reference/010-note-and-lab-standards-worked-calculation.png)

**Inputs and assumptions.** Predictions=[2,4]; targets=[1,6]; reduction=mean absolute error.

**Process.** Keep the input values, operation, intermediate errors, aggregate, and interpretation together with the figure and method convention.

**Calculate.** Absolute errors=[1,2]. Mean absolute error=(1+2)/2=1.5.

**Result and next decision.** A reviewer can recover the same 1.5 from the diagram and compare its units with the target.

**When this helps.** Use this trace as a writing standard for future algorithms and operational calculations.

**Check before applying.** Changing sum to mean or mixing target units changes the quantity. Record those choices beside the calculation.

## <a id="practical-case"></a>Create a reproducible note card

![Situation. Suppose the terms observation, sample, and population keep getting mixed up. Write one row of listing data, then name the observation and the larger population you want the conclusion to apply to. Reason through it. Record the exact note heading and the data snapshot used. A card that says 7 of 20 West listings sold within a month exposes the denominator and is easier to check than a card that says conversion was high. Verify. When updating a chart, preserve the units and axis labels. Add the input values and explain the figure aloud from a hidden copy. If you cannot reproduce the conclusion, update the note with the missing step.](../images/curriculum/00-Start-Here/Learning-Reference/009-practical-case.png)

> **Intuition.** Suppose the terms observation, sample, and population keep getting mixed up. Write one row of listing data, then name the observation and the larger population you want the conclusion to apply to.

> **Worked example.** Record the exact note heading and the data snapshot used. A card that says 7 of 20 West listings sold within a month exposes the denominator and is easier to check than a card that says conversion was high.

> **Decision.** When updating a chart, preserve the units and axis labels. Add the input values and explain the figure aloud from a hidden copy. If you cannot reproduce the conclusion, update the note with the missing step.

# Learning Roadmap

**Contents**

1. [START HERE](#start-here)
2. [Plan one learning loop](#practice-plan-one-learning-loop)
3. [Learning Roadmap](#learning-roadmap)
4. [Study Schedule](#study-schedule)
5. [Progress Tracker](#progress-tracker)
6. [Role Based Learning Paths](#role-based-learning-paths)
7. [Curriculum and Prerequisite Map](#curriculum-and-prerequisite-map)
8. [Trace one prediction from data to a decision](#practical-case)

## START HERE

Permanent entry page with the subject map, suggested reading order, and study paths.

[Full curriculum outline](../CURRICULUM.md) · [Open the HTML reader](../CURRICULUM.md)

## <a id="practice-plan-one-learning-loop"></a>Plan one learning loop

> **Intuition.** Treat the hub like a gym. Reading shows the movement, recall checks your form, and an example tests whether you can repeat it alone.

![Workflow: Read: one concept — Name the decision and baseline.; Recall: one sketch — Draw a split or mechanism from memory.; Apply: one change — Change the deployment assumption and explain the result..](../images/curriculum/00-Start-Here/START-HERE/001-chapter-workflow.png)

> **Workflow.** **Read: one concept** → **Recall: one sketch** → **Apply: one change**

> **Worked example.** For your first ML session, read the split section, close the note and sketch training → validation → test, then redesign the split for repeat listings from one property.

![Decision guide: Stuck on terminology — Use the reference and return to the example.; Stuck on a method — Work a tiny case by hand first.; Can already explain it — Test the idea under a different constraint..](../images/curriculum/00-Start-Here/START-HERE/002-chapter-decision-guide.png)

| Situation | What to try |
| --- | --- |
| Stuck on terminology | Use the reference and return to the example. |
| Stuck on a method | Work a tiny case by hand first. |
| Can already explain it | Test the idea under a different constraint. |

> **Interview lens.** Explain why your split resembles the future decision and what information each partition may use. [Practice in Interview Preparation](../09-Interview-Prep/Interview-Prep.md#ml-fundamentals-questions)

## <a id="learning-roadmap"></a>Learning Roadmap

![Learn the decision before the algorithm. Start with Python, SQL, probability, and statistics. Next work through data preparation, the Machine Learning note, and evaluation. Choose a learning type or applied domain only after you can explain a split, a baseline, and the cost of an error.](../images/curriculum/00-Start-Here/START-HERE/003-learning-roadmap.png)

> **Workflow.** Learn the decision before the algorithm. Start with Python, SQL, probability, and statistics. Next work through data preparation, the Machine Learning note, and evaluation. Choose a learning type or applied domain only after you can explain a split, a baseline, and the cost of an error.

## <a id="study-schedule"></a>Study Schedule

![Use a repeatable three-session cycle: read a section, reproduce its key diagram or calculation from memory, and apply it to a different example. If a topic takes several sessions, finish the core example before branching into variants.](../images/curriculum/00-Start-Here/START-HERE/004-study-schedule.png)

Use a repeatable three-session cycle: read a section, reproduce its key diagram or calculation from memory, and apply it to a different example. If a topic takes several sessions, finish the core example before branching into variants.

## <a id="progress-tracker"></a>Progress Tracker

![Mark a topic as read, explained from memory, or applied. An applied example has an input, a decision, a baseline, and a failure you can diagnose. Record the heading link and what is still unclear.](../images/curriculum/00-Start-Here/START-HERE/005-progress-tracker.png)

Mark a topic as **read**, **explained from memory**, or **applied**. An applied example has an input, a decision, a baseline, and a failure you can diagnose. Record the heading link and what is still unclear.

**Worked process — A study cycle checks whether the calculation can be reproduced**

![A study cycle checks whether the calculation can be reproduced. Choose three worked cases: line fitting, tree splitting, and logistic prediction. If two cases are reproduced correctly and one needs the note, progress is 2/3 for this explicit recall check. Revisit the failed step, change one input number, and recompute rather than marking the whole topic complete after reading.](../images/curriculum/00-Start-Here/START-HERE/009-progress-tracker-worked-calculation.png)

**Inputs and assumptions.** Choose three worked cases: line fitting, tree splitting, and logistic prediction.

**Process.** Read the input table and diagram, reproduce each intermediate value without the note, then compare with the stored answer and explain the decision.

**Calculate.** If two cases are reproduced correctly and one needs the note, progress is 2/3 for this explicit recall check.

**Result and next decision.** Revisit the failed step, change one input number, and recompute rather than marking the whole topic complete after reading.

**When this helps.** Use a concrete reproducible task to distinguish reading progress from working understanding.

**Check before applying.** A small recall score tracks this exercise only. Applying the method to a new realistic dataset is a separate milestone.

## <a id="role-based-learning-paths"></a>Role Based Learning Paths

![For analytics, prioritize SQL, data modelling, statistics, and experiments. For data science, add ML, error analysis, and a modeling case. For ML engineering, add pipeline reliability, serving, and monitoring. For AI engineering, read retrieval, evaluation, and tool workflow design before production GenAI.](../images/curriculum/00-Start-Here/START-HERE/006-role-based-learning-paths.png)

For analytics, prioritize SQL, data modelling, statistics, and experiments. For data science, add ML, error analysis, and a modeling case. For ML engineering, add pipeline reliability, serving, and monitoring. For AI engineering, read retrieval, evaluation, and tool workflow design before production GenAI.

## <a id="curriculum-and-prerequisite-map"></a>Curriculum and Prerequisite Map

![Use the curriculum to find the owning note for a concept. Probability precedes statistical inference, validation precedes tuning, and retrieval precedes RAG. Follow point-to-point links when reviewing rather than restarting an entire chapter.](../images/curriculum/00-Start-Here/START-HERE/007-curriculum-and-prerequisite-map.png)

Use the curriculum to find the owning note for a concept. Probability precedes statistical inference, validation precedes tuning, and retrieval precedes RAG. Follow point-to-point links when reviewing rather than restarting an entire chapter.

## <a id="practical-case"></a>Trace one prediction from data to a decision

![Situation. A property marketplace wants to flag listings likely to stay vacant beyond 30 days. The action is a review at publication. Define one prediction row per publication and cut every feature off at that instant. Reason through it. Read Python and SQL, then construct a three-row table with a publication date, area, and a 30-day label. Read Statistics to quantify uncertainty and Machine Learning to build an earlier-to-later split. Add realistic variables only after the date boundary works. Verify. Keep the simplest score that helps choose which listings to review. Compare top-50 recall with a rule based on asking price per square metre. Record why a year with no observed outcomes cannot go in the test denominator.](../images/curriculum/00-Start-Here/START-HERE/008-practical-case.png)

> **Intuition.** A property marketplace wants to flag listings likely to stay vacant beyond 30 days. The action is a review at publication. Define one prediction row per publication and cut every feature off at that instant.

> **Worked example.** Read Python and SQL, then construct a three-row table with a publication date, area, and a 30-day label. Read Statistics to quantify uncertainty and Machine Learning to build an earlier-to-later split. Add realistic variables only after the date boundary works.

> **Decision.** Keep the simplest score that helps choose which listings to review. Compare top-50 recall with a rule based on asking price per square metre. Record why a year with no observed outcomes cannot go in the test denominator.

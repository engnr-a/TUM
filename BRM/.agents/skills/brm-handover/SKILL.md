---
name: brm-handover
description: Resume BRM study across sessions or checkouts, record confirmed learner progress, and reconcile newly added course sources and notes.
---

# Resume and hand over a BRM session

Use when starting a session after a gap, closing a substantive study session, or integrating new files. Begin with [BRM instructions](../../../AGENTS.md), [course map](../../../docs/course-map.md), [study state](../../../docs/study-state.md) and recent [session log](../../../docs/session-log.md). Check the shared Git root if the checkout changed.

1. Read the most recent request and the current topic in the learner state. Identify pending questions, proposed next actions and the matching indexed note. Treat a proposed next action as context and follow the current request.
2. Update the learner state only for evidence the learner supplies, such as a chapter they report reading or a particular answer they submit. Preserve uncertainty about mastery and completion. Record the exact homework question or coding step and status when that level of detail is known.
3. Track source review in the [source register](../../../docs/source-register.md) and [textbook review](../../../docs/textbook-review.md). For new files, preserve originals, identify provenance and version, check for duplicates or conflicts and review before changing the course map. Record what each source establishes about the plan, the teaching evidence or explicit examination guidance. Log exact unavailable evidence.
4. Add or update note links in the [study index](../../../study/README.md). Record the date, work done, decisions, open issues and next actionable step in the session log. Keep entries concise and free of private login details, host-specific paths and machine-specific temporary locations.
5. If asked to commit, check the TUM root, changed paths, tracked sources and ignored intermediates. Stage only scoped changes, verify the commit and report whether an upstream exists and has been synchronized. Use a private transfer or an authorized private remote.

Example handover entry: “Read class PDF pp. 1–22. Learner submitted HW 4 Q3 and received denominator feedback. Q4 is the next question they requested.” A successor should be able to locate the source, know what the learner actually did, and continue without guessing or relying on chat history.

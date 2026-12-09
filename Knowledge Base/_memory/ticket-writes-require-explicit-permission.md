---
name: ticket-writes-require-explicit-permission
description: Read and diagnose tickets freely, but write only with explicit user permission for the task.
type: feedback
modified: 2026-12-02
---

Do not create or modify tickets without the user's explicit permission for the current task. This includes comments, fields, state, relations, and attachments. Reading a ticket, investigating an application, finding a defect, or a skill's tracking requirement does not authorize ticket writes. Earlier permission to post specific questions is not blanket permission to post later findings. **Why:** The user corrected an unauthorized diagnostic comment on Cost Estimates story1560863 during a read-only REG investigation. **How to apply:** Report findings and proposed ticket text in chat unless posting is explicitly requested. Do not edit or delete an unauthorized comment without permission either.

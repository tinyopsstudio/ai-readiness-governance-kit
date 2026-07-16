# AI Readiness Questionnaire

Use these questions in stakeholder interviews or a working session. Record evidence, unknowns, and disagreements. A confident answer without evidence should remain open.

## Strategy and Outcomes

1. Which business outcome should improve, and what is the current measured baseline?
2. Who owns that outcome and can stop or redirect the initiative?
3. Which decisions must remain human decisions?
4. What would make the use case not worth pursuing?
5. Is a non-AI process or rules-based automation a simpler option?

## People and Operating Model

6. Who performs the work today, and who handles exceptions?
7. Which roles will approve, operate, monitor, and support the AI-enabled process?
8. What training is required before those roles can use or supervise the system?
9. How can staff and affected users report a harmful or incorrect outcome?
10. Who has authority to pause the system?

## Process Readiness

11. Is the current workflow documented from trigger through final outcome?
12. Which inputs, handoffs, reviews, and exception paths are stable?
13. Where does the current process already fail, and how often?
14. What acceptance criteria define a successful output?
15. Can the process fall back safely when the AI service is unavailable or uncertain?

## Data Readiness

16. Which data categories enter the system, including personal, confidential, licensed, or regulated data?
17. What is the documented right or authority to use each data source for this purpose?
18. How are data quality, freshness, completeness, and provenance checked?
19. Where will prompts, outputs, logs, and feedback be stored, and for how long?
20. Can data and derived artifacts be deleted or exported when required?

## Technology and Delivery

21. Which systems must the solution access, and with what minimum permissions?
22. How will environments, secrets, identities, and access be separated?
23. What test set represents normal, edge, failure, and adversarial cases?
24. How will model, prompt, data, and vendor changes be versioned and retested?
25. What availability, latency, cost, and recovery thresholds are acceptable?

## Governance and Risk

26. Has the use case been assigned a risk tier with a documented rationale?
27. Which approvals are required before pilot, production, and material changes?
28. What will be logged, monitored, sampled, and reviewed after deployment?
29. What incident process covers bad outputs, data exposure, misuse, drift, and vendor failure?
30. What evidence must exist at the 30-day, 60-day, and quarterly review points?

## Decision Summary

End the session by recording one of four outcomes:

- **Proceed to a bounded pilot:** owner, baseline, acceptance checks, and hard-stop conditions are clear.
- **Gather evidence:** the use case may be viable, but named evidence is missing.
- **Redesign:** the outcome matters, but the workflow or control model is not ready.
- **Do not proceed:** risk, economics, or feasibility do not support further work.


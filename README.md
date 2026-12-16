# Construction Project — Causal Loop Diagram (AnyLogic)

A system dynamics causal loop model built in **AnyLogic** to analyze how workload, overtime, fatigue, work quality, and hiring interact during a construction project.

## Repository Structure
- `model/ConstructionProjectCLD.alp` — AnyLogic causal loop model file
- `assets/cld-diagram.png` — Screenshot of the causal loop diagram (optional)
- `README.md` — Model overview and feedback loop summary

## Diagram Preview
![Causal Loop Diagram](assets/cld-diagram.png)

## Key Variables & Feedback Loops
- **Variables:** `workToDo`, `workDone`, `overtimeHoursRequired`, `fatigue`, `qualityOfWork`, `requiredWorkforce`, `actualWorkforce`, `productivity`
- **Feedback loops:**
  - *Fatigue / quality* (`R`)
  - *Overtime / completion* (`B`)
  - *Hiring / staffing* (`B`)

## Tools
- AnyLogic (Causal Loop Diagram / System Dynamics)

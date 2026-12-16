# Construction Project — Causal Loop Diagram (AnyLogic)

A system dynamics causal loop model built in **AnyLogic** to analyze how workload, overtime, fatigue, work quality, and hiring interact during a construction project.

## Repository Structure
- `model/ConstructionProjectCLD.alp` — AnyLogic causal loop model file
- `report/ComputerSimulation.docx` — Causal loop analysis report covering feedback loops, overtime trade-offs, hiring delays, and additional factors
- `assets/cld-diagram.png` — Screenshot of the causal loop diagram
- `README.md` — Project overview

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

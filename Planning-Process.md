1. Issue wird eingestellt (Story-Template)
2. Issue wird betrachtet und bewertet (Prio-Termin)
3. Issue wird geschätzt (Refinement)
4. Assessment Termin
5. Vorbereitung Review

```mermaid
flowchart TD
A@{ shape: processes, label: "💥new Issue" } --> B@{ shape: stadium, label: "Priorisierung" }
B --> C@{ shape: processes, label: "Ideenpool" }
C --> D{"Rückfragen?"}
D --> |Ja| E@{ shape: stadium, label: "💬assessment" }
D -----> |Nein| F{"Backlog?"}
E ----> C
F --> |Ja| G@{ shape: stadium, label: "🤔refinement" }
F --> |Nein| C
G --> H@{ shape: processes, label: "Backlog" }
H --> I[Planning]
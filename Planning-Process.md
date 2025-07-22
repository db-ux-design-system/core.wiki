1. Issue wird eingestellt (Story-Template)
2. Issue wird betrachtet und bewertet (Prio-Termin)
3. Issue wird geschätzt (Refinement)
4. Assessment Termin
5. Vorbereitung Review

```mermaid
flowchart TD
A@{ shape: processes, label: "Issues" } --> B@{ shape: stadium, label: "Priorisierung" }
B --> C@{ shape: processes, label: "Ideenpool" }
C --> D{"Rückfragen?"}
D --> |Ja| E@{ shape: stadium, label: "💬assessment" }
D -----> |Nein| F{"Backlog?"}
E ----> C
F --> |Ja| G@{ shape: stadium, label: "🤔refinement" }
F --> |Nein| C
G --> H@{ shape: processes, label: "Backlog" }
H --> I[Planning]


```


```mermaid
graph TD;
    A(["Story wird als Issue eingestellt"])
    A-->B{🚦new: Prio-Termin};
    B-->C["Vergabe von Prio-Label"];


    C-->D{"🤔refinement: Refinement-Termin"};
    D-->E["Issue wird geschätzt"];
    E-->Z["Issue kommt in den Backlog"];


    B-->F{"💬assessment: Assessment-Termin"};
    F-->G["Offene Fragen klären, DOD prüfen"];
    G-->C{"🤔refinement"};


```

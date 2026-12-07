# Power map

Who answers for what, who decides what, and who sees what on Bluebin. Every cell restates a rule of [CONTEXT.md](CONTEXT.md), which stays the source; no cell is left open.

```mermaid
flowchart TB
  EX["`**Executive**
  the choice between Products,
  the Mix when Asks exceed a Line`"]
  US(["User"])
  CU(["Customer"])
  CE["`**Chief Engineer**
  one Product, to its Users`"]
  AN(["Anyone signed in"])

  subgraph LINE["Line"]
    GL["`**Group Leader**
    the Line: its Demands,
    whether it delivers`"]
    subgraph TEAM["Team: decides its own Standards"]
      TL["`**Team Leader**
      the Team: levels and training`"]
      TM["`**Team Member**
      the Assignment in hand,
      their own Plan`"]
      MA(["Machine"])
    end
  end

  EX -- helps --> CE
  EX ~~~ US & CU
  US -- is seen: Observations --> CE
  CU -- asks for a Demand --> CE
  CU --- |is told a Promise| GL
  CE -- accepts Demands, shapes each Change --> LINE
  AN -- records a Defect --> LINE
  GL -- helps --> TEAM
  TL -- comes at an Andon --> TM & MA
```

Each box names what its role answers for and the first thing it decides; the tables below hold every rule.

## Roles on the platform

| Role | Answers for | Decides | Is helped by | Helps |
|---|---|---|---|---|
| **Team Member** | the Assignment in their hands | their own Plan; whether to use the Team Member level at all; when to raise an Andon; whether to bring an unclear Standard to the Team | the Team Leader | another Team Member, without taking the Assignment |
| **Team Leader** | one Team | with each Team Member, their level and Target level on each Job; who is trained next | the Group Leader | the Team Members: comes when an Andon is raised |
| **Group Leader** | one Line: what its Demands are and whether it delivers | the Promise told to a Customer; what the Line makes (the figure the Asks are checked against); a change by hand to the Mix or the Sequence, shown as one; passing a Defect Sheet to another Line; every Defect of its Line whose maker is not known, until a Team is named; which Team takes each Job and Machine of a Team that ends; the Milestones when there is no Chief Engineer | the Chief Engineer | the Teams of the Line |
| **Chief Engineer** | one Product, to its Users | which Demands are accepted into its Product; what each Change carries, after a discussion where the trade-offs are shown; the Aim and the Review of each Change; its Criteria, Targets and Scores; its Ask (Cadence and size of a Change); its Milestones | the Executive, when Asks exceed the Line | the Line |
| **Executive** | the choice between Products | the Mix when the Asks exceed what a Line makes; adding or ending a Product | nobody on the platform | the Chief Engineers |

A **Team** decides together, with nobody above adding a line: the Standards of its Jobs, its Working Calendar, how it cuts a Demand into Pieces, how it uses a Machine, and its Countermeasures and Learnings.

## What each role cannot do

| Role | Cannot |
|---|---|
| **Team Member** | read another Team Member's Plan or Execution |
| **Team Leader** | push work to a Team Member; move an Assignment by helping; see the Team's figures split per person; read a Team Member's Plan or Execution |
| **Group Leader** | accept or refuse a Demand when the Product has a Chief Engineer; write a Team's Standards; read a Skill Matrix; rank or compare Teams; decide between two Products |
| **Chief Engineer** | tell a Promise; set its Product's share; set the Sequence; change a Score without an Observation; read a Team's facts of learning |
| **Executive** | set a Sequence, a Promise or a Team's Standard; see anything below the Product level; decide without a dated line |

## Who sees what

| | Team Member (own) | Team | Group Leader | Chief Engineer | Executive |
|---|---|---|---|---|---|
| A Plan and its Execution | yes | no | no | no | no |
| The Skill Matrix | yes | yes | no | no | no |
| The Team's facts of learning | yes | yes | yes, three of four | no | no |
| Andons, Defects, Overburden, Takt Time and Cycle Time of the Line; Pieces Finished and waiting | yes | yes | yes | yes | no |
| Jobs and their Standards; Defect Sheets | yes | yes, whole Line | yes | yes | no |
| Asks, shares and what each Product received | yes | yes | yes | yes | yes |
| Scores, Observations and Milestones | yes | yes | yes | yes | yes |
| An Executive's decisions | yes | yes | yes | yes | yes |

A Team's figures are seen by the Team and its Group Leader and are never broken down by Team Member. The only things held for one person are their own Plan and Execution, seen by them alone, and their level, seen by their Team.

## Outside the platform's roles

| Who | Can | Cannot |
|---|---|---|
| Anyone signed in | record a Defect in one line against any Line's work | record one without signing in; name who made it |
| **Customer** | ask for a Demand and its quantity; be told a Promise; propose a Milestone | ask for a position in the Sequence; set a date; create a Milestone |
| **User** | be gone to and seen: the source of every Observation | nothing on the platform is asked of them |
| **Machine** | do part of an Assignment; stop and raise an Andon | hold an Assignment; appear in a Skill Matrix |
| Whoever manages access | invite and remove people | read any Team's facts by that right |
| The business (sales, marketing, finance) | appear as a Customer | anything else: out of scope |

## Outside the platform

The platform records who holds each role and takes no part in choosing them. One rule only: a Team Leader is a Team Member of the Team they lead.

# Bluebin

Bluebin is a platform of independent tools, built on the Toyota Production System, that helps a company become a learning company: each Team sees what comes first, sees its Gaps every day, and improves its Standards from them. One Team can start alone; a company is what appears when several Teams use it.

## Language

### Seeing the problem

**Standard**:
The best way a **Team** knows to do a thing at a certain time, or a promise it made, for example a week or a pace.
_Avoid_: expectation, plan, commitment, baseline, rule

**Target**:
A level a team has never reached and sets out to reach, for example a score its product does not have yet.
_Avoid_: goal, objective, OKR, ambition, vision

**Actual**:
What happened, seen where the work is done.
_Avoid_: result, reality, status, outcome

**Gap**:
The difference between a **Standard** or a **Target** and the **Actual**; the TPS definition of a problem.
_Avoid_: issue, delay, variance, deviation, bug

**Countermeasure**:
What a **Team** changed in answer to a **Gap**, written in one line beside that **Gap**.
_Avoid_: action item, fix, retro note, kaizen (the work, done off the platform)

**Learning**:
What a **Team** knows after a **Gap** that it did not know before, written in one line beside that **Gap**.
_Avoid_: lesson learned, takeaway, retro note, post-mortem, insight

### Answering a Gap

**Andon**:
The signal that work has stopped on a **Gap** and someone is needed now.
_Avoid_: alert, alarm, notification, blocker, escalation, flag

**Help**:
Joining work that is stuck in someone else's hands, without taking it from them.
_Avoid_: reassignment, takeover, escalation, status check, support

### Load

**Working Calendar**:
The days and hours a **Team** has set as its working time.
_Avoid_: schedule, business hours, availability, capacity

**Overburden**:
Work asked of a **Team** or a **Line** beyond what it can give in its **Working Calendar**: **Pieces** moved outside it, or shares that add up to more than the **Line** makes.
_Avoid_: overtime, crunch, burnout, overload, heroics

### Quality

**Defect**:
Something a **Team** made or runs that does not do what was asked, found after the **Team Member** who made it handed it on.
_Avoid_: bug, issue, incident, ticket, regression

**Rework**:
The repair of a **Defect**, done by the **Team** that made it.
_Avoid_: bugfix, hotfix, patch, reopening, back to dev

**Defect Category**:
How far a **Defect** travelled, told by who found it: A the **Team** that made it, B someone else inside the company, C the **Customer**, D the **Users**.
_Avoid_: severity, criticality, priority, P1 to P4

**Defect Board**:
The one view of a **Team**'s **Defects** by **Defect Category**, with how long each has waited for a **Countermeasure**.
_Avoid_: bug tracker, backlog, dashboard, quality report, incident list

**Recurrence**:
A **Defect** like an earlier one, found after that one's **Countermeasure**.
_Avoid_: regression, duplicate, reopened, repeat offender

**Defect Sheet**:
The five lines a **Team** writes about one **Defect** for the other **Teams**: what happened, why it was made, why it passed, what changed where it was made, what changed where it passed.
_Avoid_: post-mortem, incident report, RCA, A3, kaizen template

**Job**:
One kind of work a **Team** does, with the **Standards** it has agreed for it, for example a **Piece** that touches payments, or running the nightly backups.
_Avoid_: task, role, skill, competency, procedure, process

**Skill Matrix**:
The view of which **Team Member** of a **Team** can do which of its **Jobs**, and how well.
_Avoid_: competency grid, performance review, career ladder, staffing plan

### Who the work is for

**Customer**:
The person or group who asks for a **Demand** and receives its **Pieces**, for example a merchandising department.
_Avoid_: client, stakeholder, requester, sponsor, business

**User**:
Someone who uses a **Product**, for example a shopper on the website.
_Avoid_: end user, customer, consumer, persona, audience

### What comes first

**Demand**:
What a **Customer** asks a **Line** for: a quantity of **Pieces** that changes one **Product**, for example one-click checkout, fourteen **Pieces**.
_Avoid_: feature, epic, project, initiative, request, ticket

**Promise**:
The computed week of a **Demand**, fixed the day it is told to its **Customer**.
_Avoid_: due date, deadline, estimate, commitment, target date, ETA

**Receipt**:
A later week kept beside a **Promise** when the computed week of its **Demand** moved.
_Avoid_: re-estimate, new deadline, reschedule, updated date

**Piece**:
One unit of a **Demand** that crosses the **Line** by itself, for example a user story.
_Avoid_: card, ticket, task, item, story point

**Sequence**:
The single order in which **Pieces** enter a **Line**, decided before the work starts from the **Mix** of its **Products**.
_Avoid_: priority, priorities, ranking, urgency, high/medium/low

### Pace

**Takt Time**:
The available working time divided by the number of **Pieces** asked for in that time; the TPS definition.
_Avoid_: velocity, required rate, throughput, sprint capacity

**Cycle Time**:
The working time between two **Pieces** finished, by a **Team** or by the whole **Line**.
_Avoid_: lead time (one **Piece** from start to end), touch time, velocity, burn-down

### Who does the work

**Team**:
A small group of **Team Members** who do one step of a **Line** together, with one **Team Leader**.
_Avoid_: squad, crew, department, cross-functional team, feature team

**Team Member**:
Someone's place in one **Team**.
_Avoid_: person, worker, user, resource, operator

**Team Leader**:
The **Team Member** who comes when an **Andon** is raised in the **Team**.
_Avoid_: manager, lead, supervisor, dispatcher

**Machine**:
Anything that does part of the work of a **Team** without being a **Team Member**, for example a coding agent or an automated check.
_Avoid_: teammate, AI colleague, digital worker, bot user, agent seat

**Group Leader**:
The one who answers for a **Line**: what its **Demands** are, and whether it delivers them.
_Avoid_: group manager, engineering manager, delivery manager, project manager, scrum master

**Chief Engineer**:
The one who answers for a **Product** to its **Users**, and goes to see its **Line** to do so.
_Avoid_: chief officer, product owner, product manager, CTO, sponsor

**Supplier**:
A **Line** whose **Customers** are other **Lines**, for example the ops **Team** that runs the infrastructure.
_Avoid_: shared service, platform team, support function, enabling team, dependency

**Executive**:
The one or two people who decide between the **Products** of a company, above the **Chief Engineers**.
_Avoid_: CEO, COO, chief officer, management, leadership, sponsor

**Line**:
The ordered chain of **Teams** that a **Piece** crosses from the **Customer**'s **Demand** to the **Customer**'s hands.
_Avoid_: value stream, pipeline, workflow, board, the team

### What is made

**Product**:
The thing its **Users** get, as Toyota means it: a car, a website, a tool, a meal.
_Avoid_: project, app, platform, offer, solution

**Criterion**:
One thing the **Users** of a **Product** judge it on, for example "paying is fast".
_Avoid_: feature, KPI, metric, requirement, axis

**Score**:
The **Chief Engineer**'s judgment of where a **Product** stands on one **Criterion** today; the **Actual** of the **Product**.
_Avoid_: rating, grade, KPI value, measurement

**Observation**:
One dated line that says what the **Chief Engineer** went and saw with **Users** before a **Score** changed.
_Avoid_: justification, comment, evidence file, research report

**Aim**:
The **Criteria** a **Change** sets out to move, named by the **Chief Engineer** when the **Change** is decided, with their **Scores** at that moment.
_Avoid_: value engineering (at Toyota, cost work in money before production), goal, objective, OKR, sprint goal

**Review**:
What the **Chief Engineer** gives when the next **Change** is decided: the **Scores** the **Criteria** of the last **Aim** reached, each with its **Observation**, beside the **Pieces** that **Change** took.
_Avoid_: value analysis (at Toyota, cost work in money on a product in production), retrospective, post-launch review, KPI review, ROI

**Ask**:
What a **Chief Engineer** says a **Product** needs from its **Line**: its **Cadence** and the size of a **Change** in **Pieces**.
_Avoid_: budget request, capacity request, headcount, roadmap, wish list

**Mix**:
The proportion of the **Pieces** of a **Line** that each of its **Products** is given, calculated from their **Asks** before their **Demands** are known.
_Avoid_: allocation, capacity split, budget, stretch, product turn

**Change**:
What the **Users** of one **Product** get at one time: the **Demands** that **Product** finished since its last **Change**.
_Avoid_: release, version, launch, deadline, milestone (that is the outside event)

**Increment**:
The **Pieces** of one **Demand** that one **Change** carries to its **Users**.
_Avoid_: iteration (a repeat of the same work, or a time-box), part, phase, slice, MVP, batch

**Finished**:
The state of a **Piece** when the **Line** has done all its work on it, whether or not its **Users** have it.
_Avoid_: done, completed, deployed, shipped, delivered

**Released**:
The state of a **Piece** when a **Change** has carried it to its **Users**.
_Avoid_: live, launched, shipped, in production, delivered

**Milestone**:
A dated event outside the **Line** that a **Product** must be ready for, for example Black Friday, a trade show or a law coming into force.
_Avoid_: deadline, due date, need date, target date, release date

**Cadence**:
The time between two **Changes** of one **Product**, set by its **Chief Engineer**.
_Avoid_: product takt (takt counts **Pieces**, and Toyota does not use the word for this), release frequency, sprint length, roadmap

**Route**:
The **Teams** of a **Line** that one **Piece** crosses, in **Line** order.
_Avoid_: path, track, swimlane, sub-line

### One person's work

**Assignment**:
The part of a **Piece** that one **Team Member** does.
_Avoid_: task, ticket, to-do, allocation

**Plan**:
The ordered steps a **Team Member** intends to do for one **Assignment**, each with a time.
_Avoid_: estimate, breakdown, checklist, sub-tasks

**Initial Plan**:
The **Plan** as it stood when the work started; the **Team Member**'s own **Standard**, which cannot be changed afterwards.
_Avoid_: baseline, first estimate, original plan

**Execution**:
The single timed pass of a **Team Member** through their **Plan**; its **Actual**.
_Avoid_: run, session, time tracking, timesheet

### Two ways in

**Standalone**:
The use of one tool by itself, by anyone, with every fact typed by hand.
_Avoid_: free tier, lite, demo, trial, personal mode

**Commitment**:
The decision of a whole **Team** to run its work on the platform.
_Avoid_: onboarding, signup, adoption, rollout, subscription

## Relationships

### Gaps and Countermeasures

- A **Gap** has exactly one **Standard** or one **Target**, and one **Actual**; with no **Standard** and no **Target**, there is no **Gap** to see
- A **Gap** has zero or more **Countermeasures**; each one has a date
- A **Gap** has zero or one **Learning**; a **Countermeasure** says what changed, a **Learning** says what the **Team** now knows
- Macroplan shows the three side by side for each **Demand**: the **Gap**, its **Countermeasure** and its **Learning**
- A **Countermeasure** is judged by the **Actuals** that come after it, never by what was written: it worked when the **Gap** does not come back
- The platform shows **Gaps**, **Countermeasures** and the **Actuals** that follow; how a **Team** finds a cause and chooses a **Countermeasure** is its own work, done off the platform
- A **Gap** against a **Standard** is a problem that happened to the **Team**; a **Gap** against a **Target** is a problem the **Team** chose to create
- A **Countermeasure** can point to the **Standard** it added or changed; a **Standard** that changed lately is a sign that a **Team** learns, not that it failed
- Every view shows **Gaps** in one order: **Overburden**, then **Defects**, then pace; a **Line** on time by **Overburden** is not on time

### Andon and Help

- An **Andon** is the call and **Help** is the answer: an **Andon** with no **Help** and **Help** with no **Andon** are both shown, because each hides a **Gap**
- A **Team Member** raises an **Andon** at any time; the platform raises one by itself when a **Piece** has stayed in one **Team** for three times the **Takt Time**; a **Team** can change that factor as one of its **Standards**, and the change is dated and seen by the **Line**
- An **Andon** raised by the platform speaks about the **Piece**, never about the **Team Member** who holds it
- **Help** follows the levels upward and travels downward: the **Team Leader** comes to a **Team Member**, the **Group Leader** to a **Team**, the **Chief Engineer** to a **Line**; the one who helps goes to the work, the work is not sent up
- **Help** never moves an **Assignment**: it stays with the **Team Member** who holds it
- The time from an **Andon** to its **Help** is shown for a **Team**; who helped the most is never shown
- Not every **Gap** raises an **Andon**: only one seen while it happens, which needs someone now
- One event runs in this order: a **Gap**, its **Andon**, **Help**, the work restarts, and a **Countermeasure** when there is something to change
- A **Team Leader** answers **Andons** with **Help** and never pushes work to a **Team Member**
- An **Andon** comes before the next **Piece** of the **Sequence**: a **Team** that has one answers it before it makes more

### Levels and roles

- The platform has four levels, and a **Gap** is seen at each: the **Team Member**, the **Team**, the **Line** and the **Product**
- A **Line** can be a single **Team**; it grows when the **Team** before or after joins, so no **Team** waits for the others to start
- A **Line** is one or more **Teams**; a **Team** treats the next **Team** in the **Line** as it would a **Customer** and never passes a defect on, but the next **Team** is not a **Customer**
- A **Team** has exactly one **Team Leader** and one or more **Team Members**; someone can be a **Team Member** of several **Teams**
- A **Team Leader** is a **Team Member** of the **Team** they lead: someone who cannot do its **Jobs** cannot give **Help**
- The platform records who holds each role and takes no part in choosing them: a company names its **Team Leaders**, **Group Leaders**, **Chief Engineers** and **Executives** its own way
- A **Chief Engineer** sees what the whole **Line** sees: its **Andons**, its **Defects** and **Defect Sheets**, **Takt Time** against **Cycle Time**, **Overburden**, the **Jobs** and their **Standards**, and the **Pieces** that are **Finished** and wait; never a **Team**'s facts of learning or a **Skill Matrix**
- Reading the platform never moves a **Score**: it tells the **Chief Engineer** where to go and see
- Each level has one role that answers for it: a **Team Member** for the **Piece** in their hands, a **Team Leader** for a **Team**, a **Group Leader** for a **Line**, a **Chief Engineer** for a **Product**
- A **Line** has exactly one **Group Leader**; in a **Line** of a single **Team**, the **Team Leader** is also its **Group Leader**
- The **Group Leader** is the one who uses the platform the most; a **Team Leader** uses it to know where to help; the **Chief Engineer** is the one who goes and sees the most, and reads what the **Teams** read, with no view made only for them
- The **Mix** is calculated from the **Asks** and the **Sequence** from the **Mix**; the **Group Leader** says what the **Line** makes, answers for both and can challenge them, and a change made by hand shows as one
- A **Chief Engineer** asks for a share of the **Line** and never sets it; the **Chief Engineer** holds the **Targets** and the **Cadence** of the **Product**
- An **Executive** decides one thing: between **Products**; it settles the **Mix** when the **Asks** exceed what a **Line** makes, and adds or ends a **Product**; it sets no **Sequence**, no **Promise** and no **Standard** of a **Team**
- An **Executive** sees the **Product** level and nothing below: the **Asks**, the shares, what each **Product** received, the **Scores** with their **Observations** and the **Milestones**; never a **Team**'s facts of learning, never a **Skill Matrix**
- A decision of an **Executive** is one dated line, seen by everyone it affects, and judged like a **Countermeasure**: by the **Actuals** that follow it
- A **Product** has exactly one **Chief Engineer**; a **Line** can run with none, and its **Team Leaders** do not wait for one to start

### Customers, Demands and the Sequence

- A **Line** has exactly one **Sequence**; one **Piece** has one position in it
- A **Team** has no order of its own: it repairs first, then takes the **Piece** that has waited longest, so the **Sequence** of the **Line** holds all the way down
- A **Customer** is not, in general, a **User**: a merchandising department asks, shoppers use; one person can be both
- A **Demand** finished in its computed week, complete and with no **Defect**, that its **Users** do not use is no **Gap** for the **Customer** at the **Line** and a **Gap** at the **Product**
- A **Demand** has one or more **Pieces** and changes exactly one **Product**; a **Piece** belongs to exactly one **Demand**
- The **Sequence** orders **Pieces**, never **Demands**, and mixes the **Demands** on purpose (heijunka): no **Demand** waits for another to finish
- A **Customer** asks for a **Demand**, never for a position in the **Sequence**
- The **Chief Engineer** of the **Product** accepts a **Demand** into the **Line**, or refuses it; the **Group Leader** tells its **Promise** to the **Customer**; neither does the other's part
- In a **Line** with no **Chief Engineer**, its **Group Leader** accepts the **Demands** too
- A **Demand** is finished by its last **Piece**; nobody declares it
- Work done out of **Sequence** is a **Gap**: the **Sequence** is a **Standard**

### Products, the Mix and Changes

- A **Product** has one or more **Criteria**; each has one **Target** and one **Score**, and the difference is a **Gap** of the **Chief Engineer**
- A **Score** is a judgment, never a measurement: a **Criterion** is not tied to a number, so what cannot be counted stays on the **Product**
- Every **Change** has one **Aim** and, when the next **Change** of its **Product** is decided, one **Review**; the **Scores** noted in the **Aim** never move afterwards
- A **Review** has three outcomes, all shown: a **Score** rose, with what was seen; it did not, which is a **Gap** of the **Chief Engineer** and a **Learning** for the **Line**; or it was not looked at, which shows as overdue
- A **Review** shows the **Pieces** the **Change** took beside what moved and never divides one by the other; the platform counts no cost in money
- A **Review** feeds the next **Aim**, once per **Cadence**; the **Teams** of the **Line** read both, to see what their **Pieces** bought for the **Users**
- A **Score** that changes carries one **Observation**; a **Score** that moved with none is shown as resting on nothing
- The **Teams** of the **Line** read the **Observations**: they say what a **Change** did for the **Users**
- A **Line** makes one or more **Products**; a **Product** is made by exactly one **Line**
- A **Line** holds every **Team** that works only for its **Products**; a **Piece** takes a **Route** through the **Teams** its **Product** needs and goes straight past the others
- A **Team** belongs to exactly one **Line**; a **Team** that serves several **Lines** is a **Supplier**, a **Line** of its own
- What a **Line** needs from a **Supplier** is a **Demand**: the **Group Leader** of the asking **Line** is its **Customer** and is told its **Promise**
- A **Demand** that waits on a **Supplier** is not **Finished** until the **Supplier**'s **Demand** is: its computed week includes the **Supplier**'s **Promise**, and a **Receipt** on one gives a **Receipt** on the other
- A **Line** shows how much of its waiting comes from its **Suppliers**
- Every **Product** of a **Line** has a share in its **Mix** and its own **Cadence**, so no **Product** is forgotten while another takes all the **Line**
- The **Mix** is a share, never a stretch: the **Line** works on all its **Products** all the time, and no **Product** waits for another's turn
- The **Sequence** follows the **Mix**: it repeats the smallest pattern that gives each **Product** its share
- A **Change** changes exactly one **Product** and comes at its **Cadence**; no **Demand** is promised to a **Change**
- The **Chief Engineer** decides what each **Change** carries, down to one **Increment** of a **Demand**: they are the one who sees the **Product** from every side, with all its constraints
- That decision follows a discussion in which the trade-offs are shown to all: what is **Finished**, what waits, what the **Promise** and the **Milestone** say; the discussion is shared and the decision is the **Chief Engineer**'s
- A **Demand** has one or more **Increments**, each **Released** in exactly one **Change**; its **Promise** still covers all its **Pieces**
- An **Increment** is of use to the **Users** by itself: this is the test the **Chief Engineer** applies when deciding what a **Change** carries
- The **Line** answers for a **Piece** being **Finished** and the **Chief Engineer** for it being **Released**; the wait between the two is shown for the **Product**, with the **Pieces** that wait
- The share of a **Product** is its **Ask**: the size of a **Change** over its **Cadence**; neither the **Demands** waiting nor the **Pieces** it received before change it
- Every **Product** has exactly one **Ask**, so a new **Product** has a share from its first day and a starved one keeps its share
- What a **Product** received is its **Actual**, compared with its share and never fed back into it
- Every **Ask** and every share is seen by all: each **Chief Engineer** sees the others'
- When the **Asks** add up to more than the **Line** makes, the **Executive** decides between the **Products**, above the **Chief Engineers**
- A **Product** whose **Changes** keep coming in smaller than its **Ask** is a **Gap** of its **Chief Engineer**
- A **Product** with a share and no **Demand** to fill it is a **Gap** of its **Chief Engineer**
- A **Milestone** belongs to one **Product**; a **Demand** points at zero or one **Milestone**
- A **Demand** that points at a **Milestone** must ride the last **Change** of its **Product** before that **Milestone**; a computed week later than that **Change** is a **Gap**, seen the day the **Demand** is asked
- Only the **Chief Engineer** puts a **Milestone** on a **Product**, and only for an event nobody on the **Line** can move, one that would exist if the **Line** did not: Christmas, Halloween, an iPhone keynote; a **Customer** proposes one and never creates it
- A **Milestone** never sets the **Sequence** by itself: its **Gap** is answered by fewer **Pieces**, by the **Product** giving up other **Demands**, or by the **Group Leader** changing the **Mix** by hand
- A **Product** that receives less than its share of the **Mix** is a **Gap**: the **Mix** is a **Standard**
- The week a **Demand** will be finished is computed from the **Mix** and the **Demands** ahead of it, not negotiated; until it is told to the **Customer** it can move freely
- A **Demand** has zero or one **Promise** and zero or more **Receipts**; a **Promise** never moves, and every later week is a **Receipt** beside it
- The **Promise** is the **Standard** of a **Demand** and the week of its last **Piece** is its **Actual**: late and on time are judged against the **Promise**, never against a **Receipt**
- A **Promise** is the week the **Line** will have **Finished** the **Demand**; when its **Users** get it is the **Chief Engineer**'s decision, shown beside it
- A **Promise** is a week, not a **Change**: no **Demand** is promised to a **Change**, and a **Demand** that points at a **Milestone** has that **Milestone** as a second **Standard**
- The quantity of a **Demand** follows its **Customer**; the **Targets** and the **Cadence** of a **Product** follow its **Users**
- Shares that add up to more than the **Line** makes are a **Gap**, seen before any work starts; this is where the **Group Leader** challenges
- In a **Line** with no **Chief Engineer**, its **Group Leader** holds the **Milestones**

### Pace and load

- The **Working Calendar** is a **Standard** that the **Team** sets itself and nobody above it can set; **Takt Time** is computed from it
- A change to a **Working Calendar** is dated and seen by the whole **Line**, like a change to any **Standard**
- A longer **Working Calendar** removes **Overburden** and raises what the **Line** is asked to make: the **Asks** are checked against the larger figure, so the price of the change falls on the **Team** that made it
- A **Working Calendar** that grows under load reaches the **Group Leader** as **Overburden** does: it is the same signal in another form
- **Overburden** is a **Gap** read from when **Pieces** move, with nothing to fill in; it is shown for a **Team**, never for a **Team Member**
- **Overburden** is the **Group Leader**'s **Gap** before it is the **Team**'s: a **Team** that holds its **Takt Time** outside its **Working Calendar** has a **Takt Time** or a **Mix** that is wrong
- **Overburden** shows where help is needed; it is never a measure of effort
- **Takt Time** is a **Standard** and **Cycle Time** is its **Actual**: a **Cycle Time** longer than the **Takt Time** is a **Gap**, and a shorter one is overproduction, not a better result
- The **Pieces** asked of a **Line** are the sum of the shares of its **Products**, so its **Takt Time** follows the **Cadences**
- A **Line** shows its **Takt Time** and its **Cycle Time** over time on one chart, with each **Countermeasure** at its date

### Defects

- A **Piece** that leaves a **Team** needs no **Rework** later: this is a **Standard** of every **Team**, so every **Defect** of **Defect Category** B, C or D is a **Gap** of the **Team** that made it; a **Defect** of **Defect Category** A was caught in time and is the result to aim for
- Quality comes before pace: a **Defect** is shown ahead of **Takt Time** and **Cycle Time** in every view, and a **Line** on its **Takt Time** that passes **Defects** on is not on pace
- Anyone signed in to the platform records a **Defect** in one line, against the work of any **Line**, their own or another: what was found and where; on the platform nobody records one without signing in
- **Standalone**, a **Defect Board** is reached by a link that only its **Team** has, with no sign-in: whoever holds the link reads and records
- Recording a **Defect** never asks who made it; the finder says what they saw of the work
- Someone with no access, for example a shopper, reaches the platform through a person who has it: whoever received the complaint records the **Defect**
- A **Defect** whose maker is not known belongs to the **Group Leader** of the **Line** it was found in, until the **Team** that made it is named; no **Defect** is ever nobody's
- A **Defect** has exactly one **Defect Category**, from A to D; the further it travelled, the worse, and the aim is to find **Defects** earlier, not to count fewer
- The **Defect Category** follows from who found the **Defect**, which the finder always knows; nobody has to judge it
- A **Team** has exactly one **Defect Board**; it shows where **Defects** are found and how long they wait, never a score and never a person
- A **Defect** can be linked to one earlier **Defect** like it; when the earlier one already had a **Countermeasure**, the later one is a **Recurrence**, and that **Countermeasure** did not hold
- A **Defect** has zero or one **Defect Sheet**: expected for **Defect Category** C and D, offered for A and B, where one line of **Countermeasure** is enough
- Every **Team** of the **Line** reads a **Defect Sheet**; the **Group Leader** passes it to another **Line** when it applies there
- A **Defect Sheet** names **Teams** and steps, never a **Team Member**
- The platform asks for writing only when someone else will act on what is written; the proof stays a fact: whether a **Defect** like it came back, in this **Team** or in another
- A **Defect** has two causes and can take a **Countermeasure** for each: why the **Team** made it, and why each **Team** it crossed let it pass
- The platform shows of a **Defect** only facts: where it was made, where it was found, the time from its finding to its **Countermeasure**, and whether one like it came back

### Jobs, Standards and the Skill Matrix

- A **Team** has one or more **Jobs**; a **Job** has zero or more **Standards**, one line each, with the date it last changed
- A **Job** covers work that makes **Pieces** and work that keeps something running, which nobody asks for and which never finishes; running work with no **Standard** has no **Gap** to see
- A **Job** and a **Machine** always belong to exactly one **Team**: when a **Team** ends, each of its **Jobs** and **Machines** goes to another **Team** by name, and the **Group Leader** answers for it
- Only the **Team** writes, changes and removes the **Standards** of its **Jobs**; nobody above it adds a line
- The **Jobs** of a **Team** and their **Standards** are seen by its whole **Line**: they are what the next **Team** can count on
- A **Gap** questions the **Standard** before anyone: was there one, was it known and trained, could it be followed in the **Takt Time**
- A **Team** has its own figures (**Defects**, **Rework**, **Cycle Time**, **Overburden**), seen by the **Team** and by its **Group Leader**; they are never broken down by **Team Member**: no view, chart or export splits them per person
- A **Team** of one or two is a **Team** like any other: its figures are shown the same way, to itself and to its **Group Leader**
- The **Jobs** of a **Team** are the columns of its **Skill Matrix**: when a **Standard** of a **Job** changes, the **Team Leader** sees who is to be trained on it
- A **Standard** is shared out of respect for the **Team Member**'s time: it tells them how the **Team** knows to do the thing, so they do not have to find it again
- A **Team** has exactly one **Skill Matrix**; only its **Team Members** see it, and it never leaves the **Team**: no **Group Leader**, no **Chief Engineer**, no review, no pay
- A **Skill Matrix** holds no times: what a **Team Member** records at their own level stays theirs
- A level in a **Skill Matrix** is agreed between the **Team Leader** and the **Team Member**, on four levels: learning, can do with help, can do alone, can teach; the facts of the **Line** sit beside it and never set it
- The level a **Team Member** sets out to reach is a **Target**; the **Gap** to it is the **Team Leader**'s as much as the **Team Member**'s

### One person's work

- An **Assignment** is always held by a **Team Member**, never by a **Machine**; a **Defect** in what a **Machine** made is a **Gap** of the **Team**, like any other
- A **Machine** has no place in a **Skill Matrix**; how well a **Team Member** works with one on a **Job** is part of their level on that **Job**
- A **Machine** is measured freely: the **Pieces** it touched and the **Defects** among them; the rule that figures are never broken down per person protects **Team Members** only
- A **Machine** that meets something abnormal stops and raises an **Andon**; a **Team Member** comes
- How a **Team** uses a **Machine** on a **Job** is a **Standard** of that **Job**
- When a **Team Member** plans an **Assignment**, the **Standards** of its **Job** are shown beside the **Plan**, never put into it, and nothing says whether the **Plan** covers them
- An **Assignment** has one **Plan** and at most one **Execution** for each **Team Member** who holds it; the **Gap** between the **Initial Plan** and the **Execution** is seen by that **Team Member** only
- A **Team Member** who finds in their **Execution** that a **Standard** is unclear or cannot be followed may bring it to the **Team**; nobody can ask them to

### Learning and who sees it

- A company is the **Teams** among which a learning can travel; it owns nothing on the platform
- The number of **Countermeasures**, **Defect Sheets** or **Standards** written is never a sign of learning
- The facts of learning of a **Team** are shown to that **Team** and to the **Group Leader** of its **Line**, who answers for helping it; **Teams** are never ranked or compared by them
- The **Group Leader** sees three of the four facts: a **Team Member**'s level stays in the **Skill Matrix**, inside the **Team**
- Whoever manages access to the platform sees no **Team**'s facts by that right alone
- Learning is seen by four facts and no other: a **Standard** changed and its **Gap** did not come back; a **Team**'s **Defects** move from **Defect Category** D toward A; a **Team Member** reached a **Target** level on a **Job**; a **Defect Sheet** from one **Team** changed a **Standard** in another

### Standalone and Commitment

- Seven tools can be used **Standalone**: Line, Macroplan, Product Radar, Fail Well, the **Skill Matrix** with its **Jobs** and **Standards**, the list of **Defects** with their **Defect Categories** and **Defect Sheets**, and the Burndown Chart; nobody needs the platform to use one
- The Burndown Chart exists only **Standalone**: at a **Commitment** its history migrates and the **Line** shows **Takt Time** against **Cycle Time** instead
- The platform is joined by a whole **Team**, never by one person: a **Commitment** covers every **Team Member**
- What someone did **Standalone** migrates to the platform at the **Commitment** of their **Team**
- A **Line** on the platform grows one **Commitment** at a time
- A **Commitment** is a **Commitment** to the **Line**: the **Team** runs its **Demands**, its **Pieces** and its **Sequence** on the platform, and every measured **Actual** comes from there
- On the platform there are levels, not tools to pick: the **Product** level appears when a **Chief Engineer** exists, and the **Team Member** level is each person's own choice, never part of a **Commitment**
- What a **Team Member** records at their own level is theirs; nobody else reads it

## Example dialogue

> **Dev:** "Four **Customers** each say their **Demand** is the priority. Which label do I give them?"
> **Domain expert:** "None. Their **Pieces** are mixed in one **Sequence**, at the **Mix** of their **Products**. Only one **Piece** is first."
>
> **Dev:** "Nine of the fourteen checkout **Pieces** are **Finished**. Is checkout late?"
> **Domain expert:** "Not yet: its **Promise** is week 49 and covers all fourteen. Whether those nine are **Released** in the week 46 **Change** as a first **Increment** is the **Chief Engineer**'s decision, and until then they show as waiting."
>
> **Dev:** "Léo's payment **Piece** has not moved since yesterday and he has asked for nothing. Do I reassign it?"
> **Domain expert:** "No. At three times the **Takt Time** the platform raised an **Andon** on the **Piece**, so Ana comes. That is **Help**: the **Assignment** stays Léo's."
>
> **Dev:** "We said checkout would land in week 14 and it landed in week 16. Is that a missed **Target**?"
> **Domain expert:** "No, week 14 was a promise, so it is a **Standard**, and those two weeks are a **Gap**. A **Target** is a level we have never reached, like a search score of 4 when we stand at 2."

## Flagged ambiguities

- "priority" was used to mean a label, an order and a choice of a few — resolved: TPS has no priority. What comes next is the **Sequence**, an order; labels are refused.
- "team" was used for both the people of one step and the whole cross-functional group that delivers to a client — resolved: the first is a **Team**, the second is a **Line** of several **Teams**. Product, design, development and test working on one product are a **Line**, with handovers that the platform shows.
- Two **Products** made by the same people (a shop website and a mobile app) — resolved: one **Line**, not two that overlap. Each **Product**'s work takes its own **Route**, and the one **Sequence** of the **Line** says which comes first this morning.
- "company" — resolved: not a glossary term and it owns nothing. It is the **Teams** among which a learning can travel; a learning company is the purpose of the platform.
- "feature" for what a **Customer** asks — resolved: **Demand**, the TPS word, which also fits work that is not software.
- "Checkout before refund" as an order between two **Demands** — resolved: refused. Finishing one **Demand** before starting the next is a batch; the **Sequence** mixes their **Pieces**.
- "customer" was used for who asks, who uses, and the next process — resolved: who asks is the **Customer**, who uses is the **User**, and the next **Team** has no word, only a rule.
- A date on the **Demand** ("before Black Friday") — resolved: a **Demand** has no date of its own. Its week is computed from the **Mix** and the queue, and a **Change** comes at its **Cadence** with whatever is finished. A date that exists in the world is a **Milestone** of the **Product**, which the **Demand** points at. A week told to a **Customer** is a **Promise**: computed, then fixed, with every slip kept as a **Receipt**.
- Time given to a **Product** as a stretch (six weeks on the website, then four on the app) — resolved: refused, it is a batch. The time is a share, the **Mix**.
- "chief officer" as the perfect user of the platform — resolved: a title, not a role. The role is the **Chief Engineer**, who goes and sees; the heaviest user is the **Group Leader**.
- "group manager" and "plant" — resolved: the **Group Leader** and the **Line**. A group of **Teams** is a **Line**, so no word is needed for the group.
- The **Mix** calculated from the **Demands** waiting — resolved: refused. It gives the **Line** to the loudest **Product**; the **Mix** follows the **Asks**.
- The **Mix** calculated from the **Pieces** a **Product** received before — resolved: refused. A starved **Product** would get less each time and a new one nothing; what was received is an **Actual**.
- A tool for the steps of a kaizen — resolved: refused. A **Team** runs its kaizen its own way; the platform must show the change by the facts, not by a template that was filled. The **Defect Sheet** is the one frame, because other **Teams** read it to avoid the same **Defect**.
- **Defect Category** letters — resolved: A to D as in Nomura's Dantotsu (in-process, internally found, externally found, market), read as who found it: the **Team**, someone else inside, the **Customer**, the **Users**. An earlier wording had C as "after delivery, by the **Line** itself" and D as "**Customer** or **Users**"; that merged Nomura's C and D. A five-stage A to E version for software splits A in two.
- "finished" in the definition of **Defect** — resolved: "handed it on". **Finished** is the state of a **Piece** the **Line** has done all its work on.
- A **Defect** as a **Piece** only — resolved: something a **Team** made or runs. A failed backup is a **Defect** and no **Piece**, and a **Team** with no **Line** has **Defects** too.
- "learn from them" in the promise — resolved: the platform holds two lines beside a **Gap**, its **Countermeasure** and its **Learning**, and no method; whether the **Team** learned is shown by whether the **Gap** came back.
- "independent tools" and "a whole platform" — resolved: two ways in, not one with options. A tool is used **Standalone** by anyone; the platform starts at the **Commitment** of a whole **Team**.
- "Bluebin" was the name of the tool that runs a **Line** — resolved: Bluebin is the platform. The tool that runs a **Line** is called Line, by what it runs; "Kanban" is refused as its name, because a kanban is one signal inside a **Line** and the word reads as a board of cards.
- A burndown chart on the platform — resolved: not a tool there. The **Line** counts its own **Pieces**, and its chart is **Takt Time** against **Cycle Time** over time, not **Pieces** left against a date.
- "bug" — resolved: a **Defect**, which is one kind of **Gap**; its repair is a **Rework**.
- **Standard** as a promise or a number only — resolved: it is first a **Team**'s agreed way of doing a **Job**, Toyota's first meaning; a week, a pace and a share are **Standards** too.
- Articles as part of the platform — resolved: out. The platform is the tools; articles have no term and no rule here.
- "admin" — resolved: the **Group Leader**, who sees a **Team**'s learning because they answer for helping it. Managing access is a separate right and reads nothing.
- A coding agent as a member of the team — resolved: a **Machine** of the **Team**. Responsibility and learning belong to people; the second half of jidoka separates what a **Machine** does from what a person does.
- The **Actual** of a **Product** as a fact or an opinion — resolved: a **Score** is the **Chief Engineer**'s judgment, and the fact is the **Observation** it rests on.
- Tool names — resolved: Macroplan, Fail Well and Product Radar keep their names; only the tool that runs a **Line** is renamed, to Line.
- "Product Takt" — resolved: **Cadence**. The words are from lean product development writers, not Toyota's, and takt keeps its one meaning: time available over **Pieces** asked.
- "the CEO and the COO" — resolved: one role, the **Executive**, held by one or two people; the titles vary from one company to another.
- The business part of a company (sales, marketing, finance) — resolved: out of scope. The platform covers the people who make the **Products**; the business appears only as **Customers**.
- "done" — resolved: two states. **Finished** is the **Line**'s, **Released** is the **Chief Engineer**'s, and work that is **Finished** and not **Released** is shown as waiting.
- A **Team** needed by every **Product** (ops, security) — resolved: a **Supplier**, not a step of every **Line**; otherwise one shared **Team** would merge a whole company into one **Line**.
- Work that keeps something running (backups, patching, on call) — resolved: a **Job** with **Standards**, not a **Demand**; its failure is a **Defect**.
- "Value Engineering" and "Value Analysis" for the two moments of a **Change** — resolved: **Aim** and **Review**. At Toyota both are cost work in money, with function as the constraint; the words stay free for the day the platform counts cost against a target ([research](https://artefacts.apoena.dev/toyota-va-ve-3plfupa)).
- A problem found by someone outside the **Line** — resolved: they record the **Defect** themselves, in one line, signed in. A long form that names a person is why such problems go unreported.
- "Nothing is ever counted for one **Team Member**" — resolved: too absolute. A **Team** has figures, and a **Team** of one has them too; what is refused is breaking a **Team**'s figures down by person.
- "organise" as the promise of the platform — resolved: dropped. A tool belongs when it shows a **Gap**, not when it arranges work.

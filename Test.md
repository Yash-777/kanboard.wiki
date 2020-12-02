```
Kanban Fundamentals - 8
Kanban boards       - 4
Understanding reports in kanban - 7
Metrix in Kanban    - 7
```

---

#### Metrix in Kanban
 
> what is the cycle time for each transaction for an online retail app which can service a 1000 customers transactions in one hour?

[Parts per Time Period Cycle Time Formula](https://www.sensrtrx.com/cycle-time-formula-2/)
```
Total Parts Produced / Production Run Time = Actual Cycle Time (parts/min)
10 parts/min = 1,200 parts / 120 minutes

Cycle Time = Work In Progress / Throughput work in progress = (Backlog – Done)
Work in progress = No. of work items in progress
Lead time = Waiting time + Completion time
Avg. throughput = Work in progress / Avg. lead time
Throughput = Work In Progress/ No.of tickets
```
Ans: 1000/60 = 16.667 min

Cycle time = Net production time / Produced units<br />
After working for 2 hours every day, for six days, you've made ten pieces of jewelry.<br />
Cycle time = 2h * 6 / 10 = 72 minutes / one piece of jewelry

Example: Consider a manufacturing facility, which is producing 100 units of product per 40 hour week. The average throughput rate is 1 unit per 0.4 hours, which is one unit every 24 minutes. Therefore the cycle time is 24 minutes on average.<br />
Cycle time = 40hPerDay * 6Day / 100 = 2400 min/ 100 units = 24 minutes

> Team following kanban has 42 cards in process and a throughput of 1.25 cards/day. what is the cycle time?

Ans: Cycle Time = Work In Progress / Throughput work in progress = 42 / 1.25 = 33.6 days


> [Cycle/Flow efficiency](https://getnave.com/blog/flow-efficiency/)

To calculate your flow efficiency percentage, simply divide the time you actively spend working with your total cycle time and multiply the result with a hundred.

`Process Cycle Efficiency [%] = Value Added Time / Cycle Time * 100`

<img src="https://getnave.com/blog/wp-content/uploads/2019/03/kanban-board-with-flow-efficiency.jpg" width="741px" height="440px" />

Let’s suppose your team needed 10 days to deliver a feature, but has only spent two days working on it. The flow efficiency of that feature would be 20%.

2/10 x 100% = 20%

> Lead Time

`Lead Time: The time difference between the point of time at which request received and the time at shich it was deliered`

The time difference between the point of time at which request was made by the customer for a task and the task outcome was delivered to the customer, sums up the lead time. It includes the process time and the wait time spent by the work items in the queues of different workstages.

The time difference involved in a work item traveling from one workstage to another workstage in the workflow is referred to as the cycle time.

`cycle time:  The time difference between the point of time at which service request started and the time at shich it was deliered`


> Consider the following statistics for the team following kanban


| Work item # | Day # in<br/>ready queue | # of days taken for<br/>completion (cycle time) | Lead time | Completion rate |
| :--: | :--: | :--: | :--: | :--: |
| A1 |  0 | 4 |  |  |
| A2 |  1 | 5 |  |  |
| A3 |  2 | 7 |  |  |
| A4 |  3 | 12 |  |  |

NOTE: The table indicates that on Day1 we have [A1, A2], D2[A1, A2, A3],  and so on.

`8.5 days, 8 days, 6 days, 4 days`

> Request Received, Finish work =  Y and Start Work, Finish Work = X.

X is the Cycle time and Y is the lead time. Cycle time begins at the moment when the new arraival enters "in progress" stage and a team member is actually working on it. Lead time is the total time taken by awork item to move through the entire workflow.

> Consider the follwoing metris for a project adopting kanbab. The lead time for a user story is 2 days.THe number of user stories in porgress is 20 on an average. what is the throughput?

`Avg. throughput = Work in progress / Avg. lead time = 20/2 = 10 user stories`

---

#### Kanban Fundamentals

> Manufacturing principles:

 * The work is split into multiple stages
 * Minimize idle inventory for lack of warehouse space
 * On demand production (as mentioned above)
 
> Scrum vs Knaban

Metrics:: Scrum: Velocity, Knaban: cycle time
Time-box:: Scrum: Limited by sprints, Knaban: Limited by WIP
Changes cannot happen during the sprint where as it can be made anytime in kanban

> Kanban

 * It is a pull based method(pull work rather than push work): Downsteam wokstage pulls form upstream on need basis
 * Defects are never passed on to the next stages
 * Production is leveled throughout the system to prevent the bottlenecks. Inventory and lead times are reduced through Heijunka (leveling of production)
 <br />
 Equally important, Toyota has built up a system of respect for people ingrained in the TPS concept. It puts emphasis on the points as follows:
   * Elimination of waste movements by workers
   * Consideration for workers safety and
   * Self-display of workers capabilities by entrusting them with greater responsibility and authority
 * There is continous fine-tuning of produciton process
   
   Toyota Production System (TPS)- [link](https://kanbanzone.com/resources/lean/toyota-production-system/)

  ![](https://kanbanzone.com/wp-content/uploads/2018/01/toyota-production-system-600x317.gif)
  
Toyota has six rules for the effective application of Kanban:

 * Never pass on defective products
 * Take only what is needed
 * Produce the exact quantity required
 * **Level the production**
 * **Fine-tune production**
 * Stabilize and rationalize the process
 
> Agile approach of Software development

 * Respond to changes quickly with quality: WIP: Changes are easier to make even after initial planning, Scrum: No change within sprints.
 * Tesing in each Iteartion/Sprint ensures bugs are cought early
 * [Wrong: Final product slight vary with initial requirements] The final product is completely aligned to the initial requirements - Final product can be very different than originally intended. Welcome changing requirements, even late in development. Final product can be very different: The initial Agile project might not have a definitive
 * [Agile prospective wrong, Waterfall model write] All-at-once delivery ensures that all the requirements that were signed off are delivered
 
> Keywords

Scrum: Velocity, Cross Functional Team
Kanban: Cycle Time, CFD(Cumilative Flow Diagram)

> Kanban Principle "Start with what you do now" `Start with what you have – the existing process`
 
 * Kanban focusses on only the existing process. Organisations do not need to reengineer existing process and maintain a stable status quo
 
Start with what you are doing now: The Kanban Method (hereafter referred to as just Kanban) strongly emphasizes not making any change to your existing setup/ process right away. Kanban must be applied directly to current workflow. Any changes needed can occur gradually over a period of time at a pace the team is comfortable with.

> Kanban

SWIM Lanes:

When there are different typed work items flowing across a Kanban board, the significance and hence the urgency of work items would also vary. Hence it is mandatory for the team to be able to segregate inflowing work items, prioritize it and handle it accordingly inside the Kanban board.

 * Continuous Flow of work. Continuous inFlow of work.

Kanban is useful when incoming work is continuous, teams need to respond extremely quickly to changes and tasks are very dynamically prioritized

 * Respond to changes quickly. There is a need to respond to changes.
 
Provides lightweight process which aids a support activity

 * Need light weight process
 
 * [Not applied] Projects where scope may evolve and teams can expect changes
 
Kanban is **not applicable** in the following scemarios:

 * Task completion requires some research work (unknown requirement) or in cases where task effort cannot be estimated
 * **Tasks evolve and scope is not defined**
 * Too much dependency between tasks
 * If all the items across workstages need to be collated, then only deployed
 
> Kanban Benefits of Implementing

 * Helps in Identification and elimination of bottlenecks
 * Helps in Visualizing the workflow for various kinds of work.
 
 Not Appicable
 
 - Helps to work in environment where tasks evolve and scope is not defined
 - Helps in environments where the work item is new to the team
 

---

#### Kanban boards


#### Understanding reports in kanban

[Understanding the data on a CFD Chart](https://kanbanize.com/kanban-resources/kanban-analytics/cumulative-flow-diagram)

> The Bands are Progressing in Parallel. (CFD processing parallel over a period of Time.)

<img src="https://kanbanize.com/wp-content/uploads/website-images/kanban-resources/stable-cumulative-flow.png" width="500px" height="250px">


**This means that your throughput is stable, and new tasks are entering your workflow in parallel to those that are leaving it.** This is the ideal outcome and shows that you can focus your efforts on shortening your assignments' cycle times.

> A Band is Rapidly Narrowing. (CFD Rapidly Narrowing over a period of Time.)

<img src="https://kanbanize.com/wp-content/uploads/website-images/kanban-resources/unused-capacity-cumulative-flow.png" width="500px" height="250px">


**The number of cards that enter the corresponding stage on the Kanban board is higher than the number of assignments leaving it.**

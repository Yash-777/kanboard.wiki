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
 

#### Kanban boards


#### Understnding reports in kanban

[Understanding the data on a CFD Chart](https://kanbanize.com/kanban-resources/kanban-analytics/cumulative-flow-diagram)

> The Bands are Progressing in Parallel. (CFD processing parallel over a period of Time.)

<img src="https://kanbanize.com/wp-content/uploads/website-images/kanban-resources/stable-cumulative-flow.png" width="500px" height="250px">


**This means that your throughput is stable, and new tasks are entering your workflow in parallel to those that are leaving it.** This is the ideal outcome and shows that you can focus your efforts on shortening your assignments' cycle times.

> A Band is Rapidly Narrowing. (CFD Rapidly Narrowing over a period of Time.)

<img src="https://kanbanize.com/wp-content/uploads/website-images/kanban-resources/unused-capacity-cumulative-flow.png" width="500px" height="250px">


**The number of cards that enter the corresponding stage on the Kanban board is higher than the number of assignments leaving it.**

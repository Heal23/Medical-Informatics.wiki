# Introduction (Chapter 1)
## Current Situation and Challenges
Software is essential, expensive: as operation and maintenance costs may increase development costs. Software development is risky: high failure, cancelation rate, budget problems, delays, security etc.
**Top risks are**:
* Schedule (time estimation)
* Budget (e.g. Cost overrun)
* Operational and Management (resource planning)
* Technical (change of requirements)
* External (Government rule change)
![image](https://user-images.githubusercontent.com/92038788/176163182-4b5f7761-9fa5-4a36-aeab-ad9cf5aa3505.png)
### Standish Group report
Research at the Standish Group also indicates that smaller time frames, with delivery of software components early and often, will increase the success rate. Shorter time frames result in an iterative process of design, prototype, develop, test and deploy small elements. This process is known as growing software, as opposed to the old concept of developing software. Growing software engages the user earlier, each component has an owner or a small set of owners, and expectations are realistically set.
## Taking a closer look
![image](https://user-images.githubusercontent.com/92038788/176163868-38579fd3-bb8b-42ad-87e8-f245bd78596b.png)
* **Software Requirements**: elicitation, negotiation, analysis, specification, and validation,
* **Software Design**: definition of the architecture, components, interfaces,
* **Software construction**: detailed design, coding, unit testing, integration testing, debugging, verification and tools,
* **Software Testing**: fundamentals of software testing; testing techniques; human computer user interface testing and evaluation; test-related measures
* **Software Maintenance**: program comprehension, re-engineering, reverse engineering, refactoring, software retirement; disaster recovery techniques, tools
* **Software Engineering Professional Practice**: standards, codes of ethics; group dynamics (working in teams, cognitive problem complexity, interacting with stakeholders, dealing with uncertainty and ambiguity, dealing with multicultural environments); communication skills
* **Software Engineering Economics**: cost-benefit analysis, optimization, risk analysis, estimation, decision making
* **Software Configuration Management**: identification, control, status accounting, auditing; software release management and delivery, tools
* **Software Engineering Management**: process planning, estimation of effort, cost, and schedule, resource allocation, risk analysis, planning for quality; product acceptance; review and analysis of project performance; project closure; tools
* **Software Engineering Process**: software life cycle models, process assessment, tools
* **Software Engineering Methods**: modeling, analysis
* **Software quality**: verification, validation, reviews, audits, tools
### Software Application Types
No size fits all: appropriate engineering methods and techniques depend on the type of application:
1. Stand-alone applications
2. Interactive transaction-based applications
3. Embedded control systems
4. Batch processing systems
5. Entertainment systems
6. Systems for modeling and simulation
7. Data collection and analysis systems
8. Systems of systems
# Project Planning
This section covers methods that allow to control a project
The following 4 project baselines should be considered:
* Quality
* Schedule
* Scope
* Budget
Results:
* Cost plan: Creating budget / offer.
* Time plan: Define activities, deadlines and milestones.
* Employee plan: Nomination of people and their working time.
* Organization plan: Agreement of team structure, nomination of responsible persons.
* Quality plan: Compilation of documents, tools and methods to ensure quality.
* Project monitor plan: Agreement of actions to control the project and if needed how to change the plans.
* Configuration management plan: Agreement of actions to control changes in documents, code or data (or any other resources).
* Education plan: Definition of education for internal (project team) and external people (users, operating stuff).
* Risk management plan: Agreement of actions to avoid or mitigate risks.
## Classical Project Planning
1. Arrange agreement: Define the project scope with a high level time schedule, point in time of deliverables, definition of mile stones
2. Breakdown requirements: Breakdown the requirements into work packages according to the defined deliverables, create WBS (work breakdown structure). Recommended time for one work package is 4-6 weeks.
3. Estimate effort: Estimate effort for each package based on a value which could be measured. For software components, this could be LOC (lines of code). The LOC value could be used to get the amount of time needed for that component.
4. Define resources: Assign people to activities with respect of their availability, qualification (education) and demand. The best way to do that is the usage of a model with roles and responsibilities.
5. Analyse risks: Identify and prioritize potential risks and possible actions.
6. Define schedule: Description of all work packages and their time dependencies. When is the final point in time to deliver a package, are there any dependencies to other packages? This is typically done with a gantt chart or network diagram.
## Agile Project Planning
_Software development is a constant dialog between What is possible and What is needed._
* Planning: only plan for the next iteration, version. Not more!
* Responsibility will be taken over, not assigned
* Estimates: the responsible persons define the effort and duration
* Priorities define the order, 
_The business side (Product Owner) decides_
* MVP: Minimal viable product. How should the problem be solved to bring additional value. What is to much, what is not enough?
* Priority: Which tasks should be executed first?
* Release: Which pieces should be part in the next release?
* Delivery: Which timeframe is available to be successful?
_The developers have the freedom to take over responsibility and decide for_
* Effort: how long will it take to implement a specific feature?
* Consequences: what are the consequences for a taken approach?
* Process: what is the structure for the work and the team?
* Planning: when will the features be delivered
## Cost Estimation
The total costs of software projects contains
* Software-Cost: software, licenses
* Hardware-Cost: infrastructure (own hardware, cloud-based systems)
* Personal-Cost: Salary, Expenses
![image](https://user-images.githubusercontent.com/92038788/176179634-9ac950aa-ad69-4a7b-81e4-bf407c65ae13.png)
Influencing factors to estimate the costs:
* Size: Lines of code, classes, methods
* Complexity: Dependency between the modules, is it possible to build modules?, HW/SW environment
* Experience: Number of similar executed projects
* Reliability: error rate, system stability
## Methods to estimate the cost
* Empiric estimation methods
  * Expert judgment
  * Delphi method
* Algorithmic estimation methods
  * Function point analysis
  * Widget point analysis
  * Line of code
* Other methods
  * Pricing to win
  * Pain threshold method
  * Parkinson law
## Timeplan
### Project schedule plan
![image](https://user-images.githubusercontent.com/92038788/176181024-d6f2ab24-bb0e-45f6-9240-13835aaeb77c.png)
### Critical path method / Critical path analysis
The critical path method (CPM), or critical path analysis (CPA), is an algorithm for scheduling a set of project activities. It is commonly used in conjunction with the program evaluation and review technique (PERT). A critical path is determined by identifying the longest stretch of dependent activities and measuring the time required to complete them from start to finish.
![image](https://user-images.githubusercontent.com/92038788/176182895-b14c4d9d-dea8-4c1a-957f-4fb72bcde502.png)
### Gantt-Chart
![image](https://user-images.githubusercontent.com/92038788/176182974-a5982286-acb8-4f68-84e3-41671c02ff56.png)
## Risk Management
![image](https://user-images.githubusercontent.com/92038788/176183719-cededcbf-c32c-4580-b9ed-fc8734c94c0d.png)
There are 5 primary ways to manage your project risks:
1. Avoidance Although often not possible, this is the easiest way of removing risk from a project. It involves the removal of the tasks that contain the risk from the project.
2. Acceptance On the other end of the spectrum, acceptance involves planning the risk into the project. If a better response strategy cannot be identified, accepting the risk might be sufficient to proceed with the project.
3. Monitor and Prepare Similar to accepting the risk, this response can be used for major risks that carry a high probability and/or severity, but must be accepted by the project. It involves the following two things:
* Creating plans for monitoring the triggers that activate the risk.
* Building action plans that can be immediately mobilized upon occurrence of the risk.
4. Mitigation Since risk is a function of probability and severity, both of these factors can be crutinized to reduce the risk of project failure.
* Probability of occurrence: Take measures to reduce the likelihood of a risk occurring. This is usually a more preferable option than reducing the severity because it’s better not to experience the risk occurrence in the first place.
* Severity: Reduce the impact of the risk on the critical success factors of the project.
5. Transference Finally, you can transfer the risk onto another party. Naturally, this will usually require some form of trade-off (or cost). Shifting the consequence of a risk to a third party is not always easy but is often overlooked.
## Measurements and Metric
![image](https://user-images.githubusercontent.com/92038788/176184804-52e5dd56-8b2b-4474-81dc-2706855e1e47.png)
# Software Life Cycle Models









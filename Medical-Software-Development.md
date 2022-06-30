# Introduction 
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
Build and fix model also known as an Ad Hoc model. The software is developed without any specification or design, an initial product is built and then modified till the user is satisfied. The functions are checked by the user and the software is modified if needed. 

![image](https://user-images.githubusercontent.com/92038788/176268999-fbebd6af-d62c-40c2-bf74-f210ad864c7c.png)

A development/procedure model represents a development plan for conception, production, and maintenance of software products or systems which defines the procedure of software development by using defined phases, activties, and tools. Selecting the appropriate development model is crucial for IT projects‘ success and quality and for meeting time and cost restrictions (magic triangle).

![image](https://user-images.githubusercontent.com/92038788/176269188-804e025c-2575-4680-898b-99c4fdc1cb78.png)

## Waterfall model
Also referred to as linear sequential life cycle model, which is not adaptive

![image](https://user-images.githubusercontent.com/92038788/176269325-5997669c-a4ca-4c32-b9c6-6883b873b561.png)

### Waterfall Model Phases
* Requirement Gathering and analysis − All possible requirements of the system to be developed are captured in this phase and documented in a requirement specification document.
* System Design − The requirement specifications from first phase are studied in this phase and the system design is prepared. This system design helps in specifying hardware and system requirements and helps in defining the overall system architecture.
* Implementation − With inputs from the system design, the system is first developed in small programs called units, which are integrated in the next phase. Each unit is developed and tested for its functionality, which is referred to as Unit Testing.
* Integration and Testing − All the units developed in the implementation phase are integrated into a system after testing of each unit. Post integration the entire system is tested for any faults and failures.
* Deployment of system − Once the functional and non-functional testing is done, the product is deployed in the customer environment or released into the market.
* Maintenance − There are some issues which come up in the client environment. To fix those issues, patches are released. Also to enhance the product some better versions are released. Maintenance is done to deliver these changes in the customer environment.

Applying the waterfall model would make sense if, 
* requirements are well documented, clear and fixed
* Product definition is stable.
* Technology is understood and is not dynamic.
* There are no ambiguous requirements.
* Ample resources with required expertise are available to support the product.
* The project is short.

## Spiral Model
The spiral model combines the idea of iterative development with the systematic, controlled aspects of the waterfall model. This Spiral model is a combination of iterative development process model and sequential linear development model i.e. the waterfall model with a very high emphasis on risk analysis. It allows incremental releases of the product or incremental refinement through each iteration around the spiral.

![image](https://user-images.githubusercontent.com/92038788/176270018-8ccb4356-726e-499c-8a5c-783888e92161.png)

The Spiral Model is widely used in the software industry as it is in sync with the natural development process of any product, i.e. learning with maturity which involves minimum risk for the customer as well as the development firms.
* When there is a budget constraint and risk evaluation is important.
* For medium to high-risk projects.
* Long-term project commitment because of potential changes to economic priorities as the requirements change with time.
* Customer is not sure of their requirements which is usually the case.
* Requirements are complex and need evaluation to get clarity.
* New product line which should be released in phases to get enough customer feedback.
* Significant changes are expected in the product during the development cycle.

## V-Model
The V-Model is an extension of the waterfall model and is based on the association of a testing phase for each corresponding development stage. This means that for every single phase in the development cycle, there is a directly associated testing phase. This is a highly-disciplined model and the next phase starts only after completion of the previous phase. Under the V-Model, the corresponding testing phase of the development phase is planned in parallel. So, there are Verification phases on one side of the ‘V’ and Validation phases on the other side. The Coding Phase joins the two sides of the V-Model.

![image](https://user-images.githubusercontent.com/92038788/176271001-a34900c4-e963-4077-858b-091e8fa4012d.png)

Advantages of the V-Model method:
* This is a highly-disciplined model and Phases are completed one at a time.
* Works well for smaller projects where requirements are very well understood.
* Simple and easy to understand and use.
* Easy to manage due to the rigidity of the model. Each phase has specific deliverables and a review process.

The disadvantages of the V-Model method are as follows:
* High risk and uncertainty.
* Not a good model for complex and object-oriented projects.
* Poor model for long and ongoing projects.
* Not suitable for the projects where requirements are at a moderate to high risk of changing.
* Once an application is in the testing stage, it is difficult to go back and change a functionality.
* No working software is produced until late during the life cycle.

## Rational Unified Process Model

The Rational Unified Process (RUP) Model is based on sound software engineering principles such as taking an iterative, requirements driven, and architecture-centric approach to software development. It provides several mechanisms, such as relatively short-term iterations with well-defined goals and go/nogo decision points at the end of each phase, to provide management visibility into the development process.

![image](https://user-images.githubusercontent.com/92038788/176271760-07108614-5580-46c7-9079-0c06f187e4ab.png)

![image](https://user-images.githubusercontent.com/92038788/176272035-6e9bcd85-3a57-4899-87ea-34811831316a.png)

The advantage of this model are:
* Allows for the adaptive capability to deal with changing requirements throughout the development life cycle, whether they be from customers or from within the project itself.
* Emphasizes the need (and proper implementation of) accurate documentation.
* Diffuses potential integration headaches by forcing integration to occur throughout development, specifically within the construction phase where all other coding and development is taking place.

The disadvantages are:
* Heavily relies on proficient and expert team members, since assignment of activities to individual workers should produce tangible, pre-planned results in the form of artifacts.
* Given the emphasis on integration throughout the development process, this can also be detrimental during testing or other phases, where integrations are conflicting and getting in the way of other, more fundamental activities.
* Arguably, rup is a fairly complicated model. Given the assortment of the components involved, including best practices, phases, building blocks, milestone criteria, iterations, and workflows, often proper implementation and use of the Rational Unified Process can be challenging for many organizations, particularly for smaller teams or projects.

## Manifesto of Agile Software Deveelopment

![image](https://user-images.githubusercontent.com/92038788/176272378-47bfc44a-171d-4bf1-aa3b-f49c3286d6b3.png)

## Extreme Programming

![image](https://user-images.githubusercontent.com/92038788/176272673-b686576b-e447-432a-99b2-ed403293aabc.png)

XP Advantages
* Extreme programming methodologies emphasis on customer involvement
* This model helps to establish rational plans and schedules and to get the developers personally committed to their schedules which are surely a big advantage in the XP model
* This model is consistent with most modern development methods so, developers are able to produce quality software

XP Disadvantages
* This methodology is only as effective as the people involved; Agile does not solve this issue
* This kind of software development model requires meetings at frequent intervals at enormous expense to customers
* It requires too much development changes which are really very difficult to adopt every time for the software developer
* In this methodology, it tends to impossible to be known exact estimates of work effort needed to provide a quote, because at the starting of the project nobody aware about the entire scope and requirements of the project

# SCRUM

![image](https://user-images.githubusercontent.com/92038788/176489970-70231d9f-d96d-4bb5-96e3-2e8e79cf86bb.png)

Scrum - Advantages
* Scrum can help teams complete project deliverables quickly and efficiently
* Scrum ensures effective use of time and money
* Large projects are divided into easily manageable sprints
* Developments are coded and tested during the sprint review
* Works well for fast-moving development projects
* The team gets clear visibility through scrum meetings
* Scrum, being agile, adopts feedback from customers and stakeholders
* Short sprints enable changes based on feedback a lot more easily
* The individual effort of each team member is visible during daily scrum meetings

Scrum - Disadvantages

Nothing is perfect, and the Scrum methodology is no exception. In some cases, Scrum is combined with other project management techniques that can help resolve some of these drawbacks:
* Scrum often leads to scope creep, due to the lack of a definite end-date
* The chances of project failure are high if individuals aren't very committed or cooperative
* Adopting the Scrum framework in large teams is challenging
* The framework can be successful only with experienced team members
* Daily meetings sometimes frustrate team members
* If any team member leaves in the middle of a project, it can have a huge negative impact on the project
* Quality is hard to implement until the team goes through an aggressive testing process

Traditional vs AGILE Software Development Method:

* The agile software development method uses an iterative and team-based approach
* The agile method requires more customer involvement
* The traditional method has a more formal documentation and review process

Criteria:
• the speed of completion
• the size of the system
• the level of collaboration and interaction that is possible among the software development team members.

# Selecting Appropriate Models

![image](https://user-images.githubusercontent.com/92038788/176619765-18773458-5e65-405e-99c9-bffe4322a818.png)

# Software Testing
Software testing is defined as an activity to check whether the actual results match the expected results and to ensure that the software system is defect free. Software testing also helps to identify errors, gaps or missing requirements in contrary to the actual requirements. It can be either done manually or using automated tools. 

### Software testing principles
* Do not perform tests solely by yourself on the software you have developed yourself
* Define test results in advance
* Tests are required during each and every development phase
* Check results seriously
* Prepare test data even for invalid or unexpected input
* Avoid random data testing
* Do not setup disposable tests

### Software Testing 
* Failure (exception, crash, impact)
  * The inability of a system or component to perform its required functions within specified performance requirements 
* Fault (bug, defect, failure state)
  * The cause of a failure
* Error (deviation)
  * Amount by which the result is incorrect
* Mistake (Wrong action)
  * A human action that produces an incorrect result
 
### Types of Software testing and Software testing life cycle

![image](https://user-images.githubusercontent.com/92038788/176624870-c6f996e5-1cf5-4819-aa55-df347c082640.png)

![image](https://user-images.githubusercontent.com/92038788/176625302-0dbf8919-c6aa-40e7-ab35-61ad8524d531.png)

### Software Test Methods
* Black-Box test           Data-driven I/O testing the functionality according to specification
* White-Box test           Logical test; all program paths have to be walked through at least once
* Code Inspection          Joint defect analysis according to formal criteria
* Walkthrough              (Pier)-Review of documents and code
* Pier rating              Joint review of code
* Unit test                Test of single/isolated functions oder code modules/units (classes)
* Integration test         (Incremental) test of merged parts of an application
* Function test            Testing functional requirements
* System test              Test of entire system under realistic conditions


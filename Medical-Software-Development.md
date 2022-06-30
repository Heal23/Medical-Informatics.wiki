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

### White box testing
is testing of a software solution's internal structure, design, and coding. In this type of testing, the code is visible to the tester. It focuses primarily on verifying the flow of inputs and outputs through the application, improving design and usability, strengthening security. White box testing is also known as Clear Box testing, Open Box testing, Structural testing, Transparent Box testing, Code-Based testing, and Glass Box testing. It is usually performed by developers.

### Black box testing
is defined as a testing technique in which functionality of the Application Under Test (AUT) is tested without looking at the internal code structure, implementation details and knowledge of internal paths of the software. This type of testing is based entirely on software requirements and specifications. In BlackBox Testing we just focus on inputs and output of the software system without bothering about internal knowledge of the software program.

# Software Maintenance
Software maintenance is widely accepted part of Software Development Life Cycle (SDLC). It stands for all the modifications and updates done after the delivery and introduction of a software product.

Activities
* Develop maintenance strategy (including schedule and resource planning)
* Provide maintenance constraints as inputs to requirements
* Report the need for corrective design changes
* Record failure and lifetime data

Reasons for modifications
* Market Conditions - Policies, which changes over the time, such as taxation and newly introduced constraints like, how to maintain bookkeeping
* Client Requirements - Over the time, customer may ask for new features or functions in the software
* Host Modifications - If any of the hardware and/or platform (such as operating system) of the target host changes, software changes are needed to keep adaptability
* Organization Changes - If there is any business level change at client end, such as reduction of organization strength, acquiring another company, organization venturing into new business
* Software Quality - If defects or bugs occur

## Software Maintenance Types
* Corrective Maintenance - This includes modifications and updates done in order to correct or fix problems, which are either discovered by user or concluded by user error reports
* Adaptive Maintenance - This includes modifications and updates applied to keep the software product up-to date and tuned to the ever changing world of technology and business environment
* Perfective Maintenance - This includes modifications and updates done in order to keep the software usable over long period of time. It includes new features, new user requirements for refining the software and improve its reliability and performance
* Preventive (Predictive) Maintenance - This includes modifications and updates to prevent future problems of the software. It aims to attend problems, which are not significant at this moment but may cause serious issues in future

### Software maintenance maintainability characteristics
* adaptability
* changeability
* stability
* testability
* modularity
* reusability

### Maintenance costs:
* The standard age of any software is considered up to 10 to 15 years
* Older software, which is meant to work on slow machines with less memory and storage capacity cannot keep itself challenging against newly coming enhanced software on modern hardware
* As technology advances, it becomes costly to maintain old software
* Most maintenance engineers are newbie and use trial and error method to rectify problem
* Often, changes made can easily hurt the original structure of the software, making it hard for any subsequent changes
* Changes are often left undocumented which may cause more conflicts in future

![image](https://user-images.githubusercontent.com/92038788/176671830-232256ac-5c1d-4e14-9e36-fe0c4b6059a6.png)

![image](https://user-images.githubusercontent.com/92038788/176671877-e61b73a9-0875-4b74-ad64-ff6582ff62a8.png)

### Service Level Agreement SLA
* Set of services (release changes, upgrades, bugfixes, hotline/helpdesk, training, …)
* Responsibilities (service provider & customer)
* Availability, performance, schedule
* Standards & regulations
* Service level indicators („KPI“)
* Priorities & escalation management
* Prices, consequences / penalties

### Test automation
* Create test-cases (test data and scripts)
* Perform tests
* Analyze test results
* Document test results
* Test management

TEST TOOLS
* Selenium – Web App Testing
* Appium – Mobile App Testing
* Selendroid – Android Testing
* Cucumber – BDD Testing (BDD Behaviour Driven Development)
* JMeter – Load Testing
* The Grinder – Load Testing
* BATS – Bash Testing
* Linux Desktop Testing Project – GUI Testing
* Bugzilla – Bug Tracker
* QMetry Automation Framework – Test management

## IT Risk Management

![image](https://user-images.githubusercontent.com/92038788/176672451-98d5dd85-881a-4090-8569-3ca033be56fc.png)

![image](https://user-images.githubusercontent.com/92038788/176672522-ddd7095f-67e3-4be3-b608-fc5668c9a980.png)

# Requirements Engineering 
* Elicitation: build an understanding of the problem that the software is required to solve. It is fundamentally a human activity and is where the stakeholders are identified and relationships established between the development team and the customer.
* Analysis: detect and resolve conflicts between requirements, discover the bounds of the software and how it must interact with its organizational and operational environment, elaborate system requirements to derive software requirements.
* Architectural Design: the system structure with its components, their connections and interfaces. Specification: create a document that can be systematically reviewed, evaluated, and approved.
  * Stakeholder Requirements Specification
  * System Requirements Specification
  * Software Requirements Specification
* Validation: verify that a requirements document conforms to company standards and that it is understandable, consistent, and complete

Questions
* Who is involved? (User profiles, Stakeholders, Responsibilities, Organization)
* What is the current state? (Business processes, problems, weaknesses, opportunities)
* When must the system be operational? (Timeline, milestones)
* Where will the system be installed? (Hardware and Software environment)
* Why is it necessary to develop a new system? (goals, benefits, risks)
* What functions and performance should the system provide? (use cases, user stories, data size, concurrent access)
* Which restrictions have to be considered? (programming languages, availability, response time, storage etc.)

## Functional requirements
Functional requirements describe the functions that the software is to execute.
* Inputs (Events, Triggers)
* Outputs (responses, results)
* Preconditions (additional information needed)
* Actions
* Postconditions
* Side effects

## Non Functional Requirements
Nonfunctional requirements (NFR) describe restrictions and limitations that need to be considered for the system development:
* usability, error handling
* documentation (installing, maintaining, using)
* portability, compatibility (hardware, operating systems, software interfaces)
* performance, scalability (response times, concurrent users, workload)
* safety, security (access permissions, protection against damage, attacks)
* reliability, availability, maintainability

## SRS software requirement specification

![image](https://user-images.githubusercontent.com/92038788/176676864-649ff170-6d98-457f-a5fa-7e7e437a969a.png)

# Software Version Control
Version control (also known as revision control, source control, or source code management) is a class of systems responsible for managing changes to computer programs, documents, web sites, or other collections of information. Version control is a component of software configuration management.

A version control system serves the following purposes, among others:
1. Version control gives access to historical versions of your project.
2. You can reproduce and understand a bug report on a past version of your software.
3. Version control enables multiple people to simultaneously work on a single project. Each person edits his or her own copy of the files and chooses when to share those changes with the rest of the team.

## Centralized
![image](https://user-images.githubusercontent.com/92038788/176677041-de8a0a85-b36e-4b21-8589-1f5f566721cc.png)

## Distributed
In distributed version control, each user gets his or her own repository and working copy. After you commit, others have no access to your changes until you push your changes to the central repository. A pull needs to be executed to get new data into your local repository.

![image](https://user-images.githubusercontent.com/92038788/176677305-f51b70fa-5f61-4309-bc19-81ac190eaffb.png)

For others to see your changes, 3 things must happen: You commit, You push, They pull (fetch)
Typical systems are: GNU Arch, Bazaar-NG, BitKeeper, Git, Monotone, Mercurial

# Software Build process (scrtipt)

# Apache Maven
Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project’s build, reporting and documentation from a central piece of information. Maven’s primary goal is to allow a developer to comprehend the complete state of a development effort in the shortest period of time. In order to attain this goal, Maven deals with several areas of concern:

* Making the build process easy While using Maven doesn’t eliminate the need to know about the underlying mechanisms, Maven does shield developers from many details. Medical Software Development R. Tanner, D.Herzig
* Providing a uniform build system Maven builds a project using its project object model (POM) and a set of plugins. Once you familiarize yourself with one Maven project, you know how all Maven projects build. This saves time when navigating many projects.
* Providing quality project information Maven provides useful project information that is in part taken from your POM and in part generated from your project’s sources. For example, Maven can provide:
  * Change log created directly from source control
  * Cross referenced sources
  * Mailing lists managed by the project
  * Dependencies used by the project
  * Unit test reports including coverage

Maven accepts third party plugins too encourage better development. Maven also assists in project workflow such as release and issue management.
The pom.xml is the core of a project configuration

The most important information is:
* General information: Project information, Package …
* Dependencies: Dependencies to external libraries,
* Build: information for the build process (plugins),
* Properties: project specific properties (e.g. Java version),
* Profile: Build variants (e.g. PROD, DEV, TST),
* Repositories: 3rd party repositories
* Reporting: Documentation
All information is stored in a file called pom.xml, General information will be described in the following way (groupID, ArtifactID, Version, Packaging, Name, URL)
The BUILD Process in Maven contains (compile, test, package, integration test, install, deploy, clean, site

# API Development
An application programming interface (API) is an interface that defines interactions between multiple software applications or mixed hardware-software intermediaries. It defines the kinds of calls or requests that can be made, how to make them, the data formats that should be used, the conventions to follow, etc. It can also provide extension mechanisms so that users can extend existing functionality in various ways and to varying degrees. An API can be entirely custom, specific to a component, or designed based on an industry-standard to ensure interoperability. Through information hiding, APIs enable modular programming, allowing users to use the interface independently of the implementation.

FAIR data are data which meet principles of fundability, accessibility, interoperability, and reusability. The acronym and principles were defined in a March 2016 paper in the journal Scientific Data by a consortium of scientists and organizations. The FAIR (Findable, Accessible, Interopable, Reusable) principles emphasize machine-actionability (i.e., the capacity of computational systems to find, access, interoperate, and reuse data with none or minimal human intervention) because humans increasingly rely on computational support to deal with data as a result of the increase in volume, complexity, and creation speed of data.

REST API and GraphQL are the common technologies used to develop API

# Testing tools

* Unit-Test-Framework supports the creation and execution of unit tests
* Automatic execution After defnition and implementation of a set of test cases, these test cases could be repeated in an automatic fashion, without having any user interaction (repeat/playback).
* Source code analysis Monitoring complexity and compliance with coding conventions.
* Coverage reports Create a report with the information about how much of the code is covered with a unit test.
* Memory analysis Analyzing the memory usage of the software.
* Load test Analyze the behavior of the system with a diferent number of simultaneous executed operations (load/performance test).
* Web tests Checking functionality, usability, security, compatibility and performance of web application.
* Management and documentation Test planning and documentation

Source code analysis (checkstyle for Java as example) is one of the most thorough methods available for auditing software. A scanner is used to fnd potential trouble spots in source code, and then these spots are manually audited for security concerns.
Typical categories are:
* Compliance with coding guidelines (code conventions)
* Object comparison
* Equals / hashcode issues
* Performance issues
* Unused local variables, methods, parameters
* Duplicated code

## HTML Unit
HtmlUnit is a UI-Less browser for Java programs. It models HTML documents and provides an API that allows you to invoke pages, fill out forms, click links, etc... just like you do in your normal browser. It is typically used for testing purposes or to retrieve information from web sites.

## Selenium
Selenium is a free (open-source) automated testing framework used to validate web applications across different browsers and platforms. Selenium could be used with multiple programming languages like Java, C#, Python etc to create Selenium Test Scripts. Testing done using the Selenium testing tool is usually referred to as Selenium Testing. Selenium Software is not just a single tool but a suite of software, each piece catering to different Selenium QA testing needs of an organization. Here is the list of tools
* Selenium Integrated Development Environment (IDE)
* Selenium Remote Control (RC)
* WebDriver
* Selenium Grid

![image](https://user-images.githubusercontent.com/92038788/176753976-7867f1a8-045c-44a8-8855-ef309fb926cb.png)

Here are the basic steps which needs to be performed when writing a Selenium test script:
1. Create a WebDriver instance.
2. Navigate to a webpage.
3. Locate a web element on the webpage via locators in selenium.
4. Perform one or more user actions on the element.
5. Preload the expected output/browser response to the action.
6. Run test.
7. Record results and compare results from them to the expected output.

## Documentation
A software project could contain several ways of documentation:
* Requirements (e.g. user stories, use cases)
* System architecture, design document
* Code documentation
* Operation guidelines
* User guide
* API description

The first contact to a software project is in many cases the source repository. Each repository should contain a README file which contains the. most important information about the project.
* General project information
* Interaction with other systems?
* Which credentials are used?
* How to build?
* How to execute the tests?

Javadoc is a documentation generator for the Java language for generating API documentation in HTML format from Java source code. The HTML format is used for adding the convenience of being able to hyperlink related documents together.

## Security
There are the following type of threats:
* Confidentiality
Protect data from un-authorized access
* Integrity
Protect data from being deleted or modified
* Availability
Keep the system (and available data) up and running

![image](https://user-images.githubusercontent.com/92038788/176754842-31eee285-be52-4128-868b-b8c6d5f33592.png)

Depending on the software system and the underlying infrastructure the following topics needs to be considered:
* Authentication/Authorization
* Backup
* Attack monitoring
* System infrastructure management
* Data encryption

Many types may affect a software system. they depend on a lot of different factor
* Injection attacks
* Cross site scripting attacks
* Session hijacking attack
* DoS attacks
* Bruteforce attacks

Encryption:
* Symmetric encryption
* Asymmetric Encryption

Web Application
Apache Tomcat is one of the most popular web servers in the Java community. It ships as a servlet container capable of serving Web Archives with the WAR extension.

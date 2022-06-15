# Introduction

**Business intelligence** is the ability to apprehend the interpretation of **present facts (data)** in such a way as to guide action towards a desired goal  (Hans Peter Luhn), BI focuses on analytical (decision making and insights) processing and not transaction (execution of business processes) processing.  
![image](https://user-images.githubusercontent.com/92038788/173407705-73ecf004-9537-4420-8ed4-6a10de475822.png)

**Hindsight** («old school» business performance management):
* Prerequisite: we know that goals have not been reached (hindsight)
and understand why (insight)
* Intervention: we remove general problems (e.g. change
maintenance interval for a certain type of machine)

**Foresight**:
* Prerequisite: we know the risks / opportunities and build predictive
models + optimisation strategies
* Intervention: completely automated decisions (e.g. on maintenance
for individual machines)

## Fact Based Decision Making

Decision making = The action of selecting among alternatives to achieve a goal
* each alternative leads to a different future
* what is needed is the ability to predict the futures
Options:
1.** predict based on intuition** / **gut feeling**
● cheap in the first place
● risk of low-quality decisions
2. **Experiment with real system** (try out)
● too risky
● too time-consuming (only one set of conditions at a time)
3. **Predict based on data describing past experience** (insight or foresight):
● Data collection is time-consuming
● difficult to determine when to stop and make a decision
● Too little or too much information

Decision can be long term (Strategic goal achievement is measured via
Key Performance Indicators) or Shorter term (Operative example: planning a marketing
campaign)

## Why Introduce BI
Drive company strategy

* being able to connect strategising/planning to measuring of impact
(do not manage «blindly»)

Growth and competitiveness:

* anticipate market trends and adapt R&D accordingly
* better customer relationships through better-targeted offers
* better leverage of customer potential (cross-/up-selling)

Single point of truth

* no by-pass reporting, consistent data

Cost reduction

* faster access to information
* automation of reports, self-service BI

BI may Fail if there is a conflict of objective

## Requirements for BI tools
**Data driven** (we have data) vs **business driven** (we have questions) BI

**Analytical questions** = ones that can be answered
directly based on data and where answers
* help humans or machines to make a concrete decision / act OR
* help humans to understand why a goal was not achieved

**General requirements for BI tools – front-end**

1. strategic:

* support definition of KPIs and their connection to data (BSC tools)
* offer possibilities to monitor status of indicators (dashboard reports)
* offer a possibility for drill-down, e.g. when indicators are off-target, to understand cause for deviation (OLAP)

2. operative:

* support ad-hoc aggregation of numbers e.g. to make
decisions about a particular product, customer, supplier 
or sales rep (OLAP)
* support queries for particular facts, needed to make
decisions in core business processes (Query tools)
* predict (mainly) customer behaviour to optimise sales
and marketing strategies, find patterns (data mining)

**Specific requirements**

When analysing requirements for a certain company’s future BI
solution, usually at least the following need to be fixed:
* Which are the strategic goals → which are our KPIs?
  e.g. revenue, delivery time, profitability, …
* By which criteria should KPI values be grouped and/or filtered?
  e.g. by customer, by sales rep, by region, by date, …
* Which drill-down paths should be possible?
  e.g. date: year → quarter → month → …
  e.g. region: country → region → city

**Specific requirements for BI tools – backend**

When analysing the requirements for a BI solution, the following
back-end issues should be derived from the general analysis
requirements:
* What is the deepest level of granularity that needs to be reported?
* How often does the data need to be updated (real-time?)?
* How will the data be used?
e.g. just for regular reports → performance not so critical
e.g. for detailed ad hoc analyses (OLAP) → performance is critical
* What is the time horizon of historical analyses? How often will they be
performed? Do they need a good performance?
* Who will use the data (how many people, which kind of people)?
e.g. management only → fewer and rarer queries

![image](https://user-images.githubusercontent.com/92038788/173414232-076a5aa5-f6b1-4baf-89ab-d4e75d5f3139.png)

# Business Performance Management
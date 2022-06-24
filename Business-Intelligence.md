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
BPM processes are best illustrated with a simple cycle: Strategize -> Plan -> Monitor and Analyze -> Take corrective action 
* The Strategize step identifies the most important objectives that the organisation wants to achieve.
* Plan step, top-level objectives may be broken down into more manageable strategic goals and a preliminary plan of initiatives and budgets allocated to them is derived.
* Metrics are derived to measure the achievement of each strategic goal.
* Take corrective action to make sure that goals are better achieved in the future.

## Balanced Scorecards

### Perspectives
The perspectives are balanced in multiple respects: they comprise financial as well as non-financial indicators, they represent internal (“Internal Business Process” and “Learning and Growth”) as well as external views (“Financial” and “Customer”). And finally, they combine hard and soft factors.
![image](https://user-images.githubusercontent.com/92038788/175081022-217989ce-4d10-4d15-ba2a-2a7f74a5a7a4.png)

### Dependencies
* Adding dependencies to a BSC helps everyone to understand how goals from different perspectives contribute to the top-level objectives
* Establishing links between goals (as in Figure 4) is more reasonable than links between measures (as in Figure 3) because relationships between goals (“if we achieve X, it helps us to achieve Y”) are more easily understood than those between measures.

### Creation process
![image](https://user-images.githubusercontent.com/92038788/175082176-400b4d1d-4f6e-4118-89c4-ca1e9d0106c6.png)
ADOScore software for success factor and cause and effect model

### Lifecycle
1. Translating the vision, i.e. translate vision and strategy statements into an “integrated set of objectives and measures”. This corresponds to the BS creation process from the previous section.
2. Communicating and linking, i.e. ensure “that all levels of the organisation understand the long-term strategy” and align departmental and individual objectives with it
3. Business planning, i.e. focus on those initiatives that contribute most to reaching long-term strategic objectives. This may very well imply stopping existing initiatives that do not contribute to those objectives (see step 3A in Figure 8)!
4. Feedback and learning, i.e. monitor results in all perspectives and re-iterate the process from either step 3 if targets have not been reached or even from step 1 if some objectives appear to be obsolete.

## Key Performance Indicators
### Definition and purpose

In order to thoroughly define a KPI, the following ingredients are usually necessary:
* A formula that defines how the measure results from business data
* The unit of measurement (e.g. CHF or hours)
* Whether the value of the KPI should be maximised (e.g. profit) or minimised (e.g. cost) or whether the value should be in a certain range (e.g. number of hierarchy levels)
* The periodicity of measurement, e.g. daily, monthly, quarterly or yearly
* A target value that defines when the corresponding strategic goal is reached. Often, KPI dashboards use a traffic light system – in such cases, two values are needed, one that defines the transition from acceptable (often green) to critical (often yellow) and another that defines the transition from critical to failed (often red).

OLAP reporting BI Tech to support decision making based on Data

### Weaknesses and traps
* Undesired behavior as a result of holding employees accountable AND tying rewards to KPI outcomes
* Wrong conclusions can result
  * Chosen KPI does not cover all aspects of strategic goal
  * Hard to find right measure
  * Faulty formula

# Reporting and Dashboarding (Statistics primer)
## Individuals, variables and distributions
* The individuals are objects of interest in the data. 
* Individuals are described by variables also called attributes or features
* A measurement is obtaining a value of a variable for an individual
* Two types of variables
  * categorical variables (also called qualitative or nominal), best representation are with frequency tables, pie charts, bar charts, Mode)
  * numerical variables (also called quantitative variables) (histogram, Median, Mean,)

## Important types of distributions
### Normal distribution
Is symmetric around the mean
* The mean µ of the distribution around which the bell shape of the histogram is centered
* The standard deviation σ of the distribution that determines the breadth of the bell curve
![image](https://user-images.githubusercontent.com/92038788/175101449-08c0df54-8e56-4121-84c8-4915cdf13409.png)
A pizza delivery service has achieved the targeted mean delivery time of 30 minutes. The distribution of delivery times is normally distributed. But the variability is still large: since the standard deviation of the delivery times is 10 minutes, we know that only 68% of deliveries arrive between 20 and 40 minutes. The remaining 32% arrive either earlier or later – because of the symmetry of the normal distribution, we know that 16% of deliveries are after more than 40 minutes. This might not be acceptable – a solution is to reduce the variability.

### Power law distributions
* The power law distribution is a heavily right-skewed distribution 
* When plotting the observations with both the horizontal axis (values of the numerical variable) and the vertical axis (frequency of observation) scaled logarithmically, one sees a straight line. This can be explained by applying a logarithm to both sides of the above equation: logP(x) = 17 logc − k · logx. This allows to determine the value of k (gradient of the line) and of logc (intercept). Figure 16 shows an example.
* Because it is so heavily right-skewed, a power law distributed variable has a mean that is typically much higher than its median. Indeed, both measures make little sense for such a variable since there is no “centre” that one could recognize in the histogram (see Figure 15). Similarly, the value of a standard deviation has little or no meaning for power-law distributed data.

A special case of power law distribution the Pareto distribution is connected with the so called Pareto principle (80-20 rule, 80% of observations come from 20% of outcomes)

## Diagnostics: Identifying variables in information needs
The following approach can help to design appropriate reports for a given set of information needs:
1. Identify the individuals and the variables in the information needs statements
2. Categorise the identified variables into numerical and categorical variables
3. For the given combination of variables, identify possible summaries and visualisations (see the sections above)
4. If required, analyse the distribution of the involved variables
5. Choose the representation that will best help to answer the information need. That decision should be based (among other things) on the results of the previous analysis step – e.g. for a power-law distributed numerical variable, using an arithmetic mean to summarise the distribution is not appropriate
6. Draw a sketch of that representation and discuss with the stakeholder whether it will answer her question(s).

Example: A head of sales might state: “I would like to know how successful our sales reps are in retaining customers (i.e. in avoiding that they cancel their contracts) – based on the customer segment that they are responsible for.” The analysis of this information nee might proceed as follows:

* In this case, each sales rep is an individual. They are characterised by a customer segment that they are responsible for and we want to measure retention of customers for each sales rep – or, alternatively, failure to retain, via the number of cancelled contracts.
* Hence, for each sales rep, we have a categorical variable (customer segment) and a numerical one (number of cancelled contracts)
* We should analyse the distribution of cancelled contracts per sales rep. Let us assume that it is normally distributed. We could also compare the distributions within the segments, e.g. we might find that the variability is similar in all segments
* It seems that the head of sales wants to make a comparison between customer segments. If the number of sales reps is very different for the various segments, plotting the sum of contract cancellations over all sales reps responsible for a segment is unfair. But since variability is similar and the data is roughly normally distributed, we could create a bar chart where we plot the customer segment against the average number of contract cancellations within the segment. If we find that the standard deviations are much different between the segments, we might also choose to use side-by-side box plots where each box plot summarises the distribution of contract cancellations within a given segment.

## Avoid misleading representation

The following mistakes should be avoided:
* Cutting axes: in a bar chart, when the vertical axis does not start at 0, differences between bars might seem large although they are negligible when compared to the true magnitude of the bars. This causes a reade to over-interpret differences between the bars.
* Using absolute numbers when the underlying number of observations differs: when you create e.g. a bar chart where the height of bars represents
the sum of the values of a numerical variable and the categories on the horizontal axis have a widely different number of individuals in them, you create wrong interpretations. In the above example of sales reps: of course a segment with many clients and hence sales reps has more contract cancellations than a small segment.
* Using differently sized bins in histograms: this can cause the wrong impression that the bins that cover a large value range are predominant – but of course the larger range increases the probability of individuals falling into it.
* Using pie charts when the frequencies of the categories do not add up to the number of individuals: this might be because you selected a sample of individuals (e.g. the top 10 customers) or because individuals can fall into more than one category. In both cases, the size of pie slices are inaccurate.
* Using a line chart for very few data points: line charts always evoke the impression of a trend – and implicitly people tend to extrapolate the trend to the future. But when you create a line through only two or three points, the extrapolation can become widely inaccurate.

## IBCS standards 
Formerly known under the acronym SUCCESS, the IBCS standard can be broken down into seven categories of advice as follows:
(Say, Unify, Condense Check, Enable, Simplify, Structure)

# Multidimensional analyses
## Purpose
A multidimensional model helps to answer questions. It supports analytical processing, which opposed to transactional, does not need to create, or manipulate data records, but is based on reading data.

_Criteria's for "Good data models" _
* Precision: reflect reality accurately
* Granularity: as detailed as necessary for it's purpose
* Complexity: as easy to understand and as easy as possible 
* Efficiency: the model should guarantee efficiency in terms of
  * query throughput
  * transaction throughput
  * Disk space consumption
* Consistency: should easily keep data consistent in any scenario

## Supported analyses
How do we construct a model
### Typical analytical questions
Broadly speaking, analytical questions may come from two sides:
* Business performance management: business stakeholders want to monitor the achievement of strategic company goals and understand where deviations come from.
* Operational decisions: the execution of business processes involves decisions.

### Online analytical processing (OLAP)
![image](https://user-images.githubusercontent.com/92038788/175256282-ba32fcfb-6fd6-4307-9707-10d644fee1e6.png)

OLAP is interactive since it lets users easily change what is diplayed in rows, columns and inner cells of the table. This happens through a few simple operations that can be described as follows:

* Drill down/roll up
* Slice
* Dice
* Split / merge
* Drill through

## Construction
The following step should be followed to construct a multidimensional model
1. Select the business process.
2. Declare the grain.
3. Identify the dimensions.
4. Identify the facts.

## Modeling languages
Having gone through the four steps of Kimball’s process, we have identified facts, measures, dimensions and their hierarchies. In order to document these, it is good practice to use a graphical modeling language 
### ME/R
ME/R is used to create very simple models – where attributes of dimensions cannot be modeled. That is, ME/R trades expressiveness for simplicity. 
* A cube symbol: the cube denotes what the facts are.
* Hierarchy levels: These are denoted by boxes with a hierarchy symbol inside. 
* An arrow for hierarchical relations

### mUML
mUML is more expressive than ME/R, but also results in significantly more complex models.
![image](https://user-images.githubusercontent.com/92038788/175263803-d4479990-aa2c-4012-b180-8f091d60e1b1.png)

## Physical storage
### Relational storage
It is called a snowflake schema. In a snowflake schema, there is one table that contains the facts. Via foreign keys the fact table links to further tables which contain the lowest level of each dimension hierarchy. In a snowflake schema, each hierarchy level has its own table – each level links to the next level via foreign keys.
![image](https://user-images.githubusercontent.com/92038788/175269912-e2e38a67-b2df-46ae-878f-e396db06dade.png)

### Physically multidimensional storage
Some vendors of BI systems have developed proprietary databases that are optimised for querying multidimensional data. To this end, data is stored in so-called cubes which are essentially multidimensional arrays.
![image](https://user-images.githubusercontent.com/92038788/175270195-5f0a03f1-56a1-4bbd-871d-722fd96ebc15.png)

## Hybrid storage and querying (HOLAP)
### ROLAP vs MOLAP
* ROLAP stores multidimensional models in relational databases; data retrieval is based on star joins. In most cases, ROLAP implementations do not precompute aggregates, i.e. aggregation is done on the fly at runtime when requested by users.
* MOLAP uses multidimensional arrays to store models, where dimensions are used to address the cells, which contain the values of fact measures. This storage requires that all possible aggregates (cuboids) for all combinations of dimensions and their hierarchy levels are precomputed and stored physically in the array. This means that querying at runtime simply fetches values that are already computed in advance.
![image](https://user-images.githubusercontent.com/92038788/175270704-3e93f944-33b8-47cf-8fd3-48fa8fb4d233.png)
### HOLAP approaches to partitioning
* Vertical partitioning: stores aggregations in the multidimensional array for fast access, and fine-grained/detailed data in the relational database. This approach is based on the insight that users usually query aggregated data and drill-throughs or drill-downs to the lowest level of dimension hierarchies are rare. This approach also has the advantage that one can choose only higher levels of dimension hierarchies for building the MOLAP cube and thus ensure scalability by reducing the number of cuboids.
* Horizontal partitioning: stores often-queried slices or dices of data in the multidimensional arrays and the rest in a relational database.A very popular dimension for dicing data in horizontal partitioning is the time dimension: recent data is put into the array and older data into the relational database. This often works well because old data is not queried that often. However, with this approach scalability can remain an issue because it does not reduce the number of dimensions/cuboids to be dealt with by the MOLAP cube.

# Predictive analytics

# Text Mining
## BIO Notation
* B-PER indicates that the word is at the beginning of a person PER entity mention.
* I-PER indicates a word that appears inside of an entity mention
* ORG organization
* LOC location




# Table of Contents
[The Path to Ready](#the-path-to-ready)  
[Metrics](#metrics)  
[Backlog Management](#backlog-management)  
[](#)  
[](#)  
[](#)  

# The Path to Ready
## Minimum and Maximum Definition of What
Before bringing a new problem to solve to the team, the Product Owner must define at least the following:

1. What is the problem the business is trying to solve?
1. Why is solving this problem valuable to the business?
1. How does solving this problem tie into the larger product strategy?
1. How do competitors solve for this problem?
1. How are we going to measure the value of the work?
1. What are the big unknowns that we need to test?
1. What is out of scope?

At this stage, none of the how should be defined. This includes:

1. Design mocks ups
1. Architecture decisions

## Frameworks for assistance
Here are some frameworks that can be used to define the what:

[Opportunity Assessment](https://dl.dropboxusercontent.com/u/3786270/Example%20Assessment.pdf) - Good for new features on existing product

# Metrics
Metrics is what we use to determine our success on quickly delivering customer value. There are several layers of metrics. From the domain team out to the business level. These metrics will be readily and easily available to all teams via dashboards. Defining the metrics are also part of the work in making a user story ready.
### Some tools
[Data-Driven Storytelling with Datadog’s New Metric Notebooks](http://thenewstack.io/data-driven-storytelling-metric-notebooks/)

## Measuring Service Readiness
- DNS/Host Mapping (where and what environments)
- Repo/Code Location
- Health Check
- Logs and Log Location
- Build and Deploy Jobs (URL)
- Monitoring & On Call
- Test and Quality Coverage
- Performance Coverage
- API Docs
- Team information

## Functional Domain Metrics
At the domain level there are metrics specific to the domain that measure the customer value is being delivered successfully. For example in a "App Components" domain we might measure how fast it is for a novice to create a new form, and how fast can someone fill out a form. Or for a Billing team, time it takes to make a payment or time it takes to generate N sample billing statements.


## Cross Team Metrics/All Team Metrics
These metrics provide information about the service the domain team is providing to other teams who depend on it. For example a Identity domain might have a SLA for the service and current health metric other teams who are it's internal customers can check.

All teams keep these metrics (as applicable) which can feed into an overview of the success of the broader organization as a whole.

Some examples of these type of metrics might be uptime/SLA, lead time, cycle time
![cycle time](https://github.com/bdemirjian/apbr2/blob/main/images/cycletime.png?raw=true)
Quality Coverage, API usage stats, NPS for the team, How well the feature scales, Number of releases to production, the time since last customer demo, amount of open issues, ease of support/documentation.


## Business Metrics
These metrics though more removed from the individual teams are important to determining the product/services as a whole is delivering customer value. Some examples are Retention Rate, Conversion Rate, NPS/Customer satisfaction, Trends for Number of apps/users active.


# Backlog Management
Backlogs
Product Backlogs
The Product Backlog is an ordered list of everything that might be needed in the product and is the single source of requirements for any changes to be made to the product.

A Product Backlog is never complete, it is dynamic and evolves as we get feedback and as the environment changes.

The Product Backlog lists all features, functions, requirements, enhancements, and fixes that constitute the changes to be made to the product in future releases. Product Backlog items have the attributes of a description, order, estimate and value.

## Sprint Backlog
The Sprint Backlog is the set of Product Backlog items selected for the Sprint, plus a plan for delivering the product Increment and realizing the Sprint Goal. The Sprint Backlog makes visible all of the work that the Development Team identifies as necessary to meet the Sprint Goal.

The Product Owner cannot add to the scope of the work being done during the Sprint.

## Backlog Grooming process
### Goal of grooming
Product Backlog refinement is the goal of Backlog grooming. It is the act of adding detail, order (and optionally estimates) to items in the Product Backlog. If there is one root cause that most commonly creates dysfunction on agile teams it is a lack of clearly documented user stories. Grooming is an ongoing process in which the Product Owner and the Developers collaborate on the details of Product Backlog items. During Product Backlog refinement, items are reviewed and revised. Product Backlog items that will occupy the Development Team for the upcoming Sprint are refined so that any one item can reasonably be “Done” within the Sprint time-box.

Good user stories meet the INVEST criteria:

A good user story should be:

- "I" ndependent (of all others)
- "N" egotiable (not a specific contract for features)
- "V" aluable (or vertical)
- "E" stimable (to a good approximation)
- "S" mall (so as to fit within an iteration)
- "T" estable (in principle, even if there isn't a test for it yet)

## Grooming Sessions
The Scrum Team decides how and when refinement is done. Refinement usually consumes no more than 10% of the capacity of the Development Team. Often happens once a week. The grooming meeting doesn't not require all developers attendance but some and the Product owner support maybe necessary to clarify any items. The Scrum master should enforce that the Product owner is there to provide any additional information not to prescribe how a story will be completed. The team may determine that a story needs more offline work to make the story 'ready' and can convene a smaller grooming huddle session to make the story more specific, discuss approaches and breakdown tasks.

## Ready
The higher ordered Product Backlog items are usually clearer and more detailed than lower ordered ones.

"Ready" stories :

- should have clearly defined done criteria
- must be immediately actionable
- must be clear what is needed to demonstrate that the story is complete.
- have a clear statement of the resulting business value that that allows the Product Owner to prioritize.
- must be free of external dependencies (nothing beyond teams control)
Teams may choose to distinguish ready stories from non-ready stories, for example have a 'Ready' list or flag for stories that are groomed but not yet pulled into a sprint or a 'Not-Ready' list or flag for stories that need refinement before being ready for a sprint.

## Definition of Done
The definition of done is decided on beforehand by the team. It can be a standard across a group of common stories, or define specifically for unique ones.

Done means the feature has been developed, tested and meets all the required acceptance tests.

Ideally, Done means the feature could be shipped to a customer.

Product Owner officially "Accepts" Done features back from the team at the sprint review.

## Tech Debt and Bugs
Teams must define their process for including Tech debt items and P2 and lower bugs in the backlog regularly.

Some successful options for policies:
- Have one tech debt story every sprint
- 25% of the work for a sprint is tech dept
- Every 3 sprints we have a sprint focused on paying down tech debt and bugs

## Incidents
Major incidents (P0 bugs) which interrupt a sprint will have a time boxed effort to determine the scope of the work to address it quickly and potentially a longer term story to correct the issue is added to the next sprint.

Resources:
- http://www.hugeinc.com/ideas/perspective/the-next-sprint
- http://www.leanagiletraining.com/lean/high-interrupt-work-in-scrum/
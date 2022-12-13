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
iamge here
Quality Coverage, API usage stats, NPS for the team, How well the feature scales, Number of releases to production, the time since last customer demo, amount of open issues, ease of support/documentation.


# Business Metrics
These metrics though more removed from the individual teams are important to determining the product/services as a whole is delivering customer value. Some examples are Retention Rate, Conversion Rate, NPS/Customer satisfaction, Trends for Number of apps/users active.

# Data-Driven Storytelling with Datadog’s New Metric Notebooks


## Measuring Service Readiness
## Functional Domain Metrics
## Cross Team Metrics/All Team Metrics
## Business Metrics
# Backlog Management
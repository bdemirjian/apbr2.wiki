# Team Working Patterns
The following are some basics of the Product Organizations culture and how we work.

## Teams
- Teams are autonomous, empowered, accountable, loosely coupled and tightly aligned Teams decide what to build, how to build it and how to work together. The team has a mission, an overall product strategy and short term goals. Autonomy is motivating, and motivated people build better stuff. When each team owns their own services it's easy to make changes and coordination costs are low. see [Conway's Law](http://www.melconway.com/Home/Conways_Law.html)
- Favor face-to-face conversations over rainbow i.e. avoid talking to the common higher-up and the higher-up then sharing the information to other person or team. Go direct.
- Reduce hand offs
- Some redundancy is OK. DRY within a domain, but GARY (Go Ahead, Repeat Yourself) across them. Sharing exposes stress points, coordination costs increase. We end up needing to add features to existing services and any changes cascade to service contracts.
### Idea/Story Flow
- Using design thinking and getting a story ready to inform the delivery sprint, narrow the level of uncertainty in the design and validate things learned in the delivery and then feed back the new uncertainty to the design an ongoing ebb & flow rather than serialized events. The goal is getting to early validation in discovery or production validation in delivery.
- Software developers need to move towards being product developers, learn what people’s needs are and validate.
- Rules are a good start then break them to optimize as needed.

### XD work ahead of PD
- Plan in a fluid manner, the entire team incorporating everyone needs to support/follow identical principles, speak the same language, and use the same terminology. Provide a basic overview of Scrum to all UX team members at the beginning of a project.
- Use Story mapping to break down "what" needs to happen into "how" the team understands how they'll go about solving the work. The goal being working together to determine the "Discovery", "Definition", "Design", "Deliver" work that's needed.
- Schedule the UX deliverables such as design briefs, journey maps, wireframes, and visual design assets at least one or two sprints in advance to align the team's dependencies into the sprint schedule.
- Involve the entire team in the review of UX deliverables.
- Use collaboration tools to facilitate the Scrum team’s work (e.g. Sketch, Box, HipChat, etc.)
- Communicate face to face whenever possible
- Include the UX team in feature demos and reviews.

## Scrum of Scrums
Scrum of Scrums is technique that scales Scrum beyond small two-pizza teams by facilitating communication between multiple Scrum teams.

This is done by having each team designate an ambassador that participates in the Scrum of Scrum meeting. During the meeting each ambassador does a standup on behalf of their team.

The purpose of the meeting is to keep other teams informed about what is going on, what is coming up, and bring up impediments that are blocking progress.

### Scrum of Scrum Questions
- What has your team done since we last met?
- What will your team do before we meet again?
- Is anything slowing your team down or getting in their way?
- Are you about to put something in another team’s way?

## Tactical Scrum Teams
Sometimes, there are research spikes that involve multiple people and take a sprint to answer the question. When this happens, it is best to form a tactical scrum team who is accountable for delivering on the outcomes of the spike. For clarity, the tactical team isn’t a “virtual Scrum team” since they would be dedicated completely to achieving the outcomes of the research spikes and not part of another team in parallel. This group should be given enough context up front such that they don't need direct involvement from other team members or Architects.

While anyone can suggest the formation of a tactical scrum team, it is up to the Architect to recommend a cross-functional group of no more than 5 people across the impacted teams who can provide relevant and diverse perspectives. The Engineering Managers and Product Owners have final say on whether to form this group and who is included, and they empower the group to own the outcomes of the research spikes.

At the end of the sprint, the POs should have enough information to make a decision. If the PO decides to follow through on the work, then there should be enough information from the research spike for the teams to plan the work and execute on it. The team will probably have a recommendation on how they want to organize to do the work, i.e. farm it out to a single team, keep the tactical Scrum team going through delivery of the feature, etc., and the POs and Engineering Managers have the final say on this like they did on the formation of the scrum team.

The Architects are consulted as needed by the team during implementation, and given the Architects’ deep understanding of the customer and technology they are involved enough to lightly nudge the team when they are diverting from the intent of the outcomes during implementation. The team is accountable for execution of their plan, and the Architects are responsible for the outcomes of this broader technical decision since they should have set the right context, guidelines, and influenced the outcomes up front.

## Finish Work in Flight First
Not all work in a sprint is equal and some stories will be completed before others. When this happens team members should first see if they can pitch in on other in-progress work before pulling in another story. At the end of a sprint it's better to have fewer features completed then all the features partially completed.

### Other Considerations
- Pairing up on work is a great opportunity to learn from each other and pick up new skills.
- While it's not always practical to divide the work, pair programming can make the process much quicker.

## Continuous Integration, Delivery, and Feedback
As an Agile organization we optimize for small and frequent releases with quick customer feedback. By doing this we don't waste time finding out that we did something wrong and we can quickly respond the changes in the market.

As part of this working pattern teams should think about how they will measure the impact of their work before they begin. They should then use the impact metrics as a guiding light when they have to make tough decisions.

## Two Day Rule of Thumb
We are not a feature factory. A team of omniscient Product Managers, UX Unicorns, and Genius Builders working on a factory line will never turn out a world-class low-code app building platform in a factory line fashion. It doesn't matter how much magic pixie dust they have at their disposal, it's not going to happen.

We are an agile shop that enables the people closest to the work to make decisions and fail fast. That means showing each other our work as often as possible.

In most cases, if you haven't shared your work with someone in two days then you are missing valuable opportunities to get feedback. You don't have to hold formal feedback meetings, just make sure someone is seeing it. Here are some low-key ways to get feedback:

- Post an image of what you're designing to our chat app, ask people to stop by your desk if they have thoughts
- Push a branch to our source control and email a link directly asking for thoughts. Even better, open a pull request and ask for comments
- Push your work to a test environment and let the team play with it.

## Two Hours Every Six Weeks
We're an organization focused on delivering value to customers. In order to do that we need to understand what they're trying to do and the frustrations they have with our product.

Jared Spool has done some research and found that teams that had a minimum of two hours of customer exposure time every six weeks build great products because they are "tuned in" with what their customers want.

Exposure time doesn't have to be field visits with customers, it can be as simple as attending usability test sessions of customer interviews. That said, everyone on the team needs this exposure time in order to get the benefits that come with it.

For more details read Jared Spools article [User Exposure Hours](https://articles.uie.com/user_exposure_hours/).






































































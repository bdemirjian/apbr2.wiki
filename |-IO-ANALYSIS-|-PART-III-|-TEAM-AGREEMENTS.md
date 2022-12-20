# Definition of Ready
<table style="width:100%">
  <tr>
    <th colspan="3">Definition of Ready</th>
 </tr>
 <tr>
<td colspan="3">
<b>Purpose</b>:  
A team-generated set of guidelines for PBIs to be considered or accepted into the sprint backlog<br />
<b>Who Participates</b>:  
Whole Team<br /> 
</td>
 </tr>
 <tr>
    <th>Inputs</th>    <th>Activites</th>    <th>Outputs</th>
 </tr>
 <tr>
    <td>
Product Backlog Items<br /> 
Relevant retro action items<br /> 
Refinement<br /> 
User stories<br /> 
    </td>
    <td>
Refinement<br /> 
Newly formed teams may use the first refinement session to outline what information would be useful to be able to work on an increment<br /> 
Write their ideas down and make it visible<br /> 
For subsequent refinements, the team uses their Definition of Ready guideline to assess the content of the ticket <br /> 
Add or modify the team definition of ready as needed<br /> 
<b>Retrospective</b><br />
Teams may take some time in their retro when it's timely, to assess their definition of ready by asking questions like:<br />
Is it working for us?<br /> 
How did the guideline help our team?<br />
Did the guideline harm or hinder the sprint?<br />
Were we still able to practice concurrent engineering?<br />
Is the content in our sprint backlog items "just enough"?<br />
Evaluate recently completed stories by asking, is this statement true? "I had just enough information to begin the work and anymore would have been wasteful."<br />
Adjust your Definition of Ready accordingly<br />
    </td>
    <td>
A visible and regularly used Definition of Ready<br />
Product Backlog Items (updated)<br />
    </td>
 </tr>
 <tr>
    <th>Tools & Templates</th>    <th>Success Tips</th>    <th>Learn More</th>
 </tr>
 <tr>
    <td>
Jira<br />
<br />
    </td>
    <td>
Avoid using the Definition of Ready as a stage-gate. Keep in mind it's a guideline that can be useful for teams to seek clarification on a particular increment. It's up to the team's discretion if a certain guideline is not needful to have prior to pulling it into a sprint. If they were wrong, then use that as a learning opportunity for the team to carefully consider the Definition of Ready next time.  <br /> 
It may be useful to add an automation to your JIRA project that will pre-fill your JIRA tickets on creation with your team's definition of Ready<br />
<b>Common Definition of Ready guidelines*:</b><br />
User story or description of business value<br />
Acceptance criteria or conditions of satisfaction<br />
UX/UI prototypes<br />
Assumptions<br />
Technical comments<br />
Relative sizing estimates or Story Points<br />
Testing guidance<br />
Generally follows the INVEST criteria<br />
Replication steps (for bugs/defects)<br />
Expected outcome (usually for bugs/defects)<br />
Keep it simple and select a few things (e.g. understood by team, has acceptance criteria, has been sized)<br />
*Note: these are just the ones I've encountered, feel free to add to this list <br />
    </td>
    <td>
Scrum Inc: Definition of Ready<br />
Mike Cohn's caution regarding Definition of Ready<br />
Scrum.org: Definition of Ready<br />
Scrum Alliance webinar: Making your User Stories Ready<br />
    </td>
  </tr>
</table>

## Links  

* [Scrum Inc: Definition of Ready](https://www.scruminc.com/definition-of-ready/)
* [Mike Cohn's caution regarding Definition of Ready](https://www.mountaingoatsoftware.com/blog/the-dangers-of-a-definition-of-ready)
* [ Scrum.org: Definition of Ready](https://www.scrum.org/resources/blog/walking-through-definition-ready)
* [Scrum Alliance Webinar: Defining Done, Ready, and NO](https://resources.scrumalliance.org/Collection/agile-scrum-webinar-replays)
* [Scrum Alliance webinar: Making your User Stories Ready](https://resources.scrumalliance.org/Collection/agile-scrum-webinar-replays)



# Definition of Done
<table style="width:100%">
  <tr>
    <th colspan="3">Definition of Done</th>
 </tr>
 <tr>
<td colspan="3">
<b>Purpose</b>:  
The team agrees on, and displays prominently somewhere in the team room, a list of criteria which must be met before a product increment “often a user story” is considered “done”. Failure to meet these criteria at the end of a sprint normally implies that the work should not be counted toward that sprint’s velocity.<br />
<b>Who Participates</b>:  
Whole Team<br /> 

</td>
 </tr>
 <tr>
    <th>Inputs</th>    <th>Activites</th>    <th>Outputs</th>
 </tr>
 <tr>
    <td>
Facilitator (Scrum Master/Agile Coach) suggested guidelines for Definition of Done<br /> 
Team generated guidelines for Definition of Done<br /> 
    </td>
    <td>
The best way to come up with a Definition of Done for your team is to sit together as a team and come up with a checklist that the whole team agrees upon.<br /> 
1. Ask the questions, "What tasks would we always want to do?" and "What kind of checks would we always make?" before pushing code to real customers ("pushing to production").<br /> 
2. Consider any previous times that some team members referred to work as "done" but other team members felt that it was "not done." What were the differences? Are those items that should be added to your Definition of Done?<br /> 
3. If you have a dedicated Quality Assurance (QA) team that does all the testing of your products before release, what do they consider as important?<br /> 
4. Many teams write automated checks (or tests) on their codebase so that they know if some new code breaks any of the logic of the old code. If you have automated tests that run on your codebase, you will probably want to include that "no new code breaks any old code." All tests should pass!<br /> 
5. Do you have any automated systems that run on your code? Some tools like Code Climate can even provide you with a quality score and can scan your code for bad practices, such as repeated chunks of code! If you have such tools, they can be incorporated into your Definition of Done.<br /> 
    </td>
    <td>
Definition of Done<br />
Post them on a wall where everyone can see them<br />
Team holds each other accountable to adhere to the Definition of Done<br />
    </td>
 </tr>
 <tr>
    <th>Tools & Templates</th>    <th>Success Tips</th>    <th>Learn More</th>
 </tr>
 <tr>
    <td>
Canvas<br />
Large sheet of post-it paper<br />
Markers & Post-it notes<br />
    </td>
    <td>
<b>Expected Benefits</b><br /> 
The Definition of Done provides a checklist which usefully guides pre-implementation activities: discussion, estimation, design<br />
The Definition of Done limits the cost of rework once a feature has been accepted as “done”<br />
having an explicit contract limits the risk of misunderstanding and conflict between the development team and the customer or product owner<br />
<b>Common Pitfalls</b><br />
Obsessing over the list of criteria can be counter-productive; the list needs to define the minimum work generally required to get a product increment to the “done” state<br />
Individual features or user stories may have specific “done” criteria in addition to the ones that apply to work in general<br />
If the definition of done is merely a shared understanding, rather than spelled out and displayed on a wall, it may lose much of its effectiveness; a good part of its value lies in being an explicit contract known to all members of the team<br />
    </td>
    <td>
An Exercise for Defining Done<br />
    </td>
  </tr>
</table>

## Links

* [An Exercise for Defining Done](https://apetro.ghost.io/exercise-for-defining-done/)



# Team Working Agreement
<table style="width:100%">
  <tr>
    <th colspan="3">Team Working Agreement</th>
 </tr>
 <tr>
<td colspan="3">
<b>Purpose</b>:  
Any group structure needs to define how they will work together and what's expected. They can be assumed or learned through trial-and-error. The most effective approach is to set time to purposely draft desired positive behaviors in the working agreement as a team. <br />
<b>Who Participates</b>:  
Scrum Team<br /> 

</td>
 </tr>
 <tr>
    <th>Inputs</th>    <th>Activites</th>    <th>Outputs</th>
 </tr>
 <tr>
    <td>
Facilitator suggested guidelines for working effectively<br /> 
Team generated guidelines for working effectively<br /> 
List of behaviors that are ok and not okay on the team (generally keeping positive is helpful, but if there is a strong boundary it's okay to make it explicit)<br /> 
<b>Considerations:</b><br /> 
Do we want to establish core hours? If so, what would they be?<br />
When is our daily standup? What happens if you can't make it?<br /> 
Cellphones and meetings, what's respectful for the team?<br /> 
What's our definition of done?<br /> 
How will we make decisions? Majority-rules? Consensus?<br />
What happens when we disagree? How will we resolve it?<br /> 
How can we show each other respect?<br /> 
What if we're feeling unheard? How can we get help?<br /> 
    </td>
    <td>
<b>Team working agreement creation</b><br /> 
Creation method will depend on how familiar the team is with working agreements<br /> 
If the team has no experience with creating a working agreement, you may need to generate general guidelines and have them choose the ones they'd like to enforce on the team (if they're really into it they may rewrite them to fit their context!)<br /> 
If the team has some experience but is having a hard time coming up with a solid list, you may need to "prime the pump" by bringing in some suggested agreements (don't worry if they don't want to add them to the agreement, it's theirs not yours)<br /> 
If the team has a lot of experience with creating a working agreement, try something new template or method, like the working agreement canvas. This may generate some new or specific agreements they haven't previously considered.<br /> 
<b>Updates to working agreement</b><br />
When a change happens on the team, whether you gained or lost teammates or the team learned something new – update the team agreement<br />
It's meant to be a living document – refer to it frequently and update it as needed<br /> 
    </td>
    <td>
Post them on a wall where everyone can see them<br />
Hold teammates accountable for the behaviors they committed to do<br />
    </td>
 </tr>
 <tr>
    <th>Tools & Templates</th>    <th>Success Tips</th>    <th>Learn More</th>
 </tr>
 <tr>
    <td>
Link Scrum Inc Working Agreement canvas<br />
Large sheet of post-it paper<br />
Markers<br />
Post-it notes<br />
    </td>
    <td>
Working agreements provide value to the team if they are referred to frequently and expected<br /> 
The agreement needs to be public and visible to the team: put it on the wall, print it out on a card, link it on the dashboard, whatever will help your team keep it visible<br />
The Scrum values are a great foundation to base your agreements on<br />
    </td>
    <td>
How to Guide<br />
    </td>
  </tr>
</table>

## Links

* [How to Guide](http://www.payton-consulting.com/agile-team-working-agreements-guide/)
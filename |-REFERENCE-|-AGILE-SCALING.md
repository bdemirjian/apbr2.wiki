# Agile Scaling Model Review
My review and analysis of the scaling models I have been exposed to and used.
![test](white)
# Scaling factors
There are few sources on this. These are what I have found useful.

| Scott Ambler’s Agile Software Development At Scale | Atlassian |
|----|----|
| • Team size <br /> • Geographical distribution <br /> • Entrenched culture <br /> • System complexity <br /> • Legacy systems <br /> • Regulatory compliance <br /> • Organizational distribution <br /> • Degree of governance <br /> • Enterprise focus <br /> • Project or Product?* | • Defined roles and organizational structure changes <br /> • Customer-centric organization and development <br /> • Agile/scrum practices and cadence <br /> • Adoption maturity (Take time to change) <br /> • Dependency improvements <br /> • Bottom-up & top-down buy-in (Actually change) <br /> • People, Lean, and systems thinking |

Here is an early image from his 2007 report on scaling factors.
![scott ibm scaling factors](https://cdn.ttgtmedia.com/rms/misc/ScottAmblerQA.jpg)  

And this is the Scrum Scaling model he produced.
![scott scrum scaling](https://www.mytechiebits.com/static/aa5c729b50959021a0b306dd50a3acc2/be17c/Agile-Architecture2.png)  

---
# Introduction
This image serves as a kinda road map through time and space as to where these "frameworks" have grown and spawned new ideas, and some dead-ends (this [article](https://medium.com/tech-sojourna/7-things-wrong-with-deloittes-agile-tube-map-641192e20068) does a great job highlighting these)

This is the typical subway map used to manifest the agile landscape.
![agile landscape](https://github.com/bdemirjian/apbr2/blob/main/images/deloitte%20agile%20landscape%20v3.jpg)

As you will note from the article above, this image has numerous issues.
Such as this
![subway mess1](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*XwAiDKNBKHZCwogNWv8w2w.png)
and this...
![subway mess2](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*stpF0JK2j6DfOZygTLURGw.png)

That said, this image with all of its warts does seem to capture much of the landscape as the article states.

---
# Safe | Structured Agile Framework
Per structural agile frameworks...
![test](https://scaledagile.com/wp-content/uploads/2021/01/SAFe_5.1_Full_SAFe_WEB.png)

## Note  

This image is dated as of April 2023 Safe 6.0 has been generally available.

[More info on Safe](https://scaledagileframework.com/)

---
# Scrum @ Scale
![scrum at scale cycle](https://www.scrumatscale.com/wp-content/uploads/2020/08/ScrumAtScale-Loop-W.png)


## Scrum @ Scale Notes  
This model relies heavily on the Scrum of Scrum as a scaling tool, notice the SoSes..

![scrum of scrums](https://scrumatscale.com/wp-content/uploads/2020/06/1-1024x512-1.png)

and scaling it a bit...

![scrum of scrums2](https://scrumatscale.com/wp-content/uploads/2020/06/2-1024x512-1.png)

Here we can see how this model can scale to fit organizational needs.

![scaling it](https://scrumatscale.com/wp-content/uploads/2020/06/4-1024x512-1.png)

And scaling it up to double digit count of teams...

![scaling it2](https://scrumatscale.com/wp-content/uploads/2020/06/5-1024x512-1.png)

[More on Scrum@Scale](https://www.scrumatscale.com/scrum-at-scale-guide-online/)

---
# LESS | Large Scale Scrum 

![less base](https://less.works/img/framework/xwhy-less-framework.png.pagespeed.ic.VsjqK3Rglz.png)
Less roles explained
![less roles](https://less.works/img/management/less-role-responsibilities.png)
notes
and expanded
![less "HUGE"](https://less.works/img/less-huge/less-huge-framework.png.pagespeed.ce.CBhvvKAwAV.png)

[More information on LESS](https://less.works/)

---
# Spotify

![test](https://github.com/bdemirjian/apbr2/blob/main/images/spotify%20model.png)

download the story in this [pdf](https://blog.crisp.se/wp-content/uploads/2012/11/SpotifyScaling.pdf).

---
# DSDM | Dynamic Systems Dynamic Methods


This approach is more prevalent in on the European Continent.
![dsdm image](https://image.slidesharecdn.com/introduction-to-dsdm-1197069944578741-3/95/slide-14-1024.jpg)

[For more information on DSDM](https://www.agilebusiness.org/dsdm-project-framework.html)

---
# Kanban
Kanban is a popular framework used to implement agile and DevOps software development. It requires real-time communication of capacity and full transparency of work. Work items are represented visually on a kanban board, allowing team members to see the state of every piece of work at any time.

![kanban overview](https://github.com/bdemirjian/apbr2/blob/main/images/kanban_overview.png)
[More info on kanban](https://github.com/bdemirjian/apbr2/wiki/%7C-IO-ANALYSIS-%7C-PART-I-%7C-KANBAN)

Nice callout to hazards and controls.
![kanbahn visualize](https://resources.kanban.university/wp-content/uploads/2021/02/kan-bahn5-scaled.jpg)

[Kanban University for more info](https://kanban.university/)


---
# Trade off Analysis
| Scaling Method | Pros | Cons|
|:---|:---|:---|
|SAFe | Uses #people (50-125) <br /> Lots of traction <br /> Government is now adopting it <br /> Architecture <br /> Training materials | Most expensive<br /> Inflexible <br /> Not customizable<br /> Overkill for most <br /> Government is now adopting it |
| Scrum@Scale | It truly does scale <br /> SoS, PO Sync <br /> | Not every team can operate with sprint boundaries |
| Large Scale Scrum (LeSS) | Simple <br /> Good info on website | Not much adoption <br /> Missing portfolio management |
| Spotify | Gets rid of middle management fast | Missing Architecture & Infrastructure <br /> CI/CD pipelines |
| DSDM | Strong adoption in Europe <br /> Iteration cycles for <br /> • discovery <br /> • development <br /> • implementation | Not well known in U.S. <br /> Missing portfolio management <br /> Common mode of operation not possible |
| Kanban | It scales easily<br /> Easy to learn <br /> Business can adopt <br /> Common mode of operation possible | Analysis paralysis |
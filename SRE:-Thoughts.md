## What is the opportunity for SRE?

- Making changes that directly effect the organizations and teams you serve.  If you love hearing "Wow, that really helped!" then SRE is for you.
- Engaging in activities that require forethought, leadership, depth and breadth of knowledge... but don't take FOREVER to actually bear fruit (see: Solutions Architecture).  If you get bored in less than a year, SRE is for you.
- Engaging in a wide variety of solutions.  It might be delivering training, hands-on-keyboard engineering, process definition, problem analysis... if you like to do lots of different things, SRE is for you.

## What is the job of an SRE?

To make it easier for DevOps teams to perform the "Ops" part of their job.  There's lots of other good side-effects, but bottom line, if you do what's necessary to make software operations EASY for devops teams you will by definition improve a host of other metrics.

This is primarily accomplished through:

- Advising on engineering practices that lead to stability
- Educating teams on a variety of topics related to software operations
- Identifying opportunities for automation
- Implementing automation solutions
- Identifying required improvements to existing systems that either aren't implemented effectively or aren't utilized effectively
- Identifying measurements that will help identify and quantify the most impactful issues and track improvement

## What is the challenge

The breadth of places for issues to hide.  Could be software quality, testing quality, process adherence, lack of documentation, lack of onboarding, poor logging, poor monitoring, poor implementation of solutions meant to help ("we already do that and it doesn't help").  You need to be broad enough to look at business process as well as engineering quality as well as tooling as well as influence structures and people problems while being deep enough to actually advise in those areas.

## What should an SRE know?

A good SRE has direct experience with what can go wrong in a software system, in a product organization, in a technical organization, and in a business.  

## What are the soft skills required?

- Communication is king.  You need to be able to clearly describe complex issues, solutions to those issues, and the impact of those solutions on both technology organizations and the wider business.
- Empathy.  You must be able to put yourself into someone else's shoes.  RARELY are folks behaving maliciously.  USUALLY they're behaving in a way that makes sense when all the factors are taken into account.  YOUR job is to gather information until all the factors are known.
- Process & Culture expertise. You need to be able to understand an organization's process and culture to actually affect any change.  Just telling people what's wrong isn't enough; you have to tell the write people at the right time in the right way, and then know how to write it down and turn your ideas into work on a backlog that will actually get picked up.

## What are the hard skills required?

- Knowledge of modern architecture, application design and implementation, hardware, CI/CD tools and procedures, testing, logging, monitoring, SDLCs, antipatterns, common issues, solution patterns.
- Engineering experience; you really need to have built and operated software, ideally as a full stack engineer, to have a full grasp of the issues and the ability to communicate effectively with the teams you support.

## SRE Troubles

Frequently we end up at a place where we've recommended and implemented some SRE patterns and practices, but things still aren't improving.  SRE has a way of revealing deeper issues at a client; it's hard to improve exception logging when applications swallow all exceptions under a general Exception handler; it's hard to implement processes when nobody is supervising process compliance; it's hard to implement a standardized monitoring solution when many different groups own the technical infrastructure.

The inability to **implement** SRE patterns effectively typically indicates underlying **solution quality** issues.

The inability to **execute on the output** of SRE activities typically indicates underlying **process and cultural** issues.

- Logging is useless if the solution doesn't handle exceptions granularly
- Logging is useless if the solution doesn't include necessary context about what was going on when the issue occurred
- Monitoring is useless if nobody knows it's there
- Monitoring is useless if nobody knows what to do when the alarms go off
- Monitoring is useless if nobody has time to react to the alarms or if the go off so much that they're ignored
- Unit tests are useless if they don't prevent a build from deploying
- Regression tests are useless if their results never see the light of day
- Regression tests are useless if automation engineers just rewrite them when they fail without informing the team
- Repeatable procedures are useless if teams don't have the necessary supervision and accountability to maintain their execution
- Repeatable procedures are useless if teams are too overburdened to carry them out consistently

### TL;DR:
Team-level SLO accountability in organizations with siloed application ownership leads to situations wherein a team is **accountable** for an objective that is determined by the performance of an application over which the team has no **authority**.

### Example
Team One owns a user interface.  Team Two owns a service that returns user data.  The distributed transaction that occurs when the user interface owned by Team One is rendered ultimately generates a request to the user data service owned by Team Two.

Team One has an SLO that states: "The median load time for the user interface shall not be longer than two seconds over any one-hour period".

The user data service typically responds in 50 milliseconds, but from time to time gets into a state where it takes two seconds to respond.  That state only lasts for about five minutes before the system recovers.  The downstream effect of this is an SLO violation for Team One, leading to intermittent automated alerts.

Team One does root cause analysis and discovers that the user data service is causing the slow page load times.  Team Two just lost two engineers, has a huge product backlog, and has mandates from the tech organization to perform some critical updates.  They aren't going to be able to investigate this issue any time soon.

What's Team One to do?

### Outcome One
Members of Team One get desensitized to the automated alert.  One by one they create an inbox rule that files that alert away.  A long time goes by.  Eventually, some production incident makes the VP of Very Important Things start asking questions about performance.  "Didn't we do a bunch of work on SLOs to prevent this kind of thing? Didn't we pay that fancy consulting firm a bunch of money to fix this?  What's goin on?"

Team One eventually has to cop to the fact that they've been ignoring the SLOs.  They argue that the root cause wasn't in their app and point fingers at Team Two.  Team Two argues that THEY'RE not accountable for that SLO, and they've been slammed by other priorities; what were they supposed to do?

Ultimately it all blows over, maybe some work gets done to fix that specific bug, but ultimately the SLOs didn't really provide any value.   

### Outcome Two
Members of Team One want to be proactive about this thing.  They go to leadership, who does their best to help, but ultimately priorities are what they are.  Team One isn't satisfied.  They don't want to be on the hook for this later.

Team One creates a log where they can track compromised SLOs.  They write down the root cause, when it started happening, etc, and proactively turn off the SLO alert.  Team One periodically adds to and reviews this log and re-communicates the state of things to teams and leaders.

At this point, the SLOs STILL aren't providing much value, and a ton of chores have been put onto Team One's plate for the sake of CYA.

### Problems Observed
- SLOs aren't providing value
- Teams either violate their own agreements, or do a bunch of meaningless chores
- There's no consistency amongst teams; everyone is tackling this problem in a different way

### A Better Way
Instead of **team** accountability for SLOs, there needs to be **organizational** accountability and the authority to boot.  Organizational authority and coordination, often accomplished by an SRE team reporting to a senior leader, provides:

- A consistent way to handle prioritization of issues when they arise
- A top-level view of all SLOs and their status, leading to more clearly understood risk
- A way for teams to avoid being accountable for problems they can't fix
- A way to avoid alert fatigue in a standardized manner

The root cause of MOST issues in development organizations is accountability without authority.  Team level accountability for SLOs doesn't work if the team lacks the authority to prioritize resolution of violations.  Moving the accountability UP is the best way to effectively understand and prioritize SLO resolution work against all the other priorities of the organization.
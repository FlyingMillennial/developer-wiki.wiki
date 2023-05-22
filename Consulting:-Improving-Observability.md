## Observability issue breakdown
A typical goal of organizations pursuing operational maturity is to be able to:

1. Notify the right resources the moment something goes wrong 
1. Allow those resources to quickly understand the issues at hand 
1. Address those issues promptly

The first two items in that list are frequently lumped into the category of "observability".  Teams struggle to set up monitoring and alerting systems to know when something is going off the rails, and they struggle even more when trying to figure out exactly what's going wrong.  While it's tempting to just implement as many monitoring tools and dashboards as possible in the hope that things get better, understanding the root causes of difficulties in these areas and addressing them directly will produce more effective results.

### Application issues
The biggest fallacy out there is "we have high quality applications, we just have observability issues."  This typically isn't the case, and there are specific improvements to the apps themselves that will pave the way for improved observability.  For observability tooling to function properly, applications need to tell the outside world when something is going wrong and clearly articulate what the issue is.  Common problems include:

- Inadequate logging
- Exceptions swallowed or obfuscated by overly general `catch` logic
- APIs not replying with adequate information
- Network infrastructure / quiet middleware that fails with general errors
- Incorrect HTTP response codes
- Lack of design patterns for resilience lead to lower-level issues like memory and CPU starvation
- Applications that teams are afraid to touch because of inadequate test coverage

### Tooling issues
The tools get all the attention, but often implementation issues and inconsistencies make good tools all but impossible to use effectively.  Common problems include:

- Inconsistent implementation across infrastructure / gaps in coverage
- Overreliance on dashboards that don't answer important questions
- Missing critical non-application visibility, often network infrstructure (load balancer status, gateway status, etc.)
- Not using the full feature set included in observability tools
- Overly aggressive data obfuscation

### Organizational issues
Organizational issues typically hamper the "figure it out" phase of addressing production problems.  The tools don't matter if we can't get the attention of right teams, and that looks like:

- Not in my backyard anti-pattern - nobody really looks at the issue, just whether it's "theirs"
- Game of telephone anti-pattern - an actor in a distributed transaction just passes the issue to the next actor in the chain
- Inconsistent processes for raising issues with teams
- Opaque organizational structure ("I know what's wrong, but who do I contact?")
- Accountability without authority; the teams responsible for fixing the issues aren't empowered prioritize and address root causes.

### Team skill issues
Just having the right tools doesn't matter much if teams don't know how to use them properly.

- Teams lacking the skills to use the tools they have; many modern tools have incredibly deep feature sets that require training and practice to master. 
- Using the wrong tool for the job; "What happened with this specific transaction?" and "Is everything okay right now?" are very different questions that require different tool sets.
- Not understanding the architecture; the best observability tools are useless if you don't have some knowledge of the infrastructure.
- Not knowing when to bring in more resources; who else in the organization can I reach out to for help?
- Lack of network, deployment, and lower-level VM knowledge; modern DevOps teams have shouldered network and sys-admin responsibilities that they're often not ready for.

### Team access issues
Often teams with adequate skills, tools, and processes are locked out of the systems and conversations they need to do their jobs.

- Lack of access to logs from production systems
- Lack of access to the production systems themselves in a manner that resembles actual users
- Lack of access to actual users.  Talking to the person actually having the issue dramatically reduces churn and poor communication
- Lack of access to systems necessary to troubleshoot / experiment.  Often specialized teams own systems for performance and load testing, preventing teams from quickly running tests to confirm suspicions about ongoing issues.
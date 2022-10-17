Modern development teams are asked to do a lot more than they were ten years ago.  You used to have a development team that did feature development, with separate teams responsible for:

- Automated and manual regression testing
- Systems administration
- Release management
- P1 support

...but the modern dev team needs to do all of this themselves so a greater or lesser degree, usually only engaging a specialized team when they get stuck.

When assessing whether a team is actually ready for these responsibilities, we need to look at:

- Tooling
   - Does the team have access to information about how their apps are performing in production?
   - Does the team have access to testing output?
   - Does the team have access to all the information they need to understand production issues?
- Skills
   - Can the team write good automated regression tests?
   - Does the team understand the deployment architecture their apps run on?
   - Does the team understand common issues in that architecture?
- Procedures
   - Does the team have testing written into their definition of done?
   - Does the team have a procedure for assessing reported issues?
   - Does the team have monitoring and alerting set up to proactively know when something is wrong?
- Implementation
   - Are the apps the team is supporting built with good contextual logging?
   - Are the apps and APIs the team is supporting well documented?
   - Do the apps the team is supporting follow best practices, whether they be user interfaces, APIs, persistence layers, or other tools?

Teams that have good fundamental application development skills but struggle with the "Ops" portion of DevOps typically need to address one or more of these areas.
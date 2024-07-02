## Keep your data as data for as long as possible. 

What I mean by that is that your data's structure should be oriented towards what the data IS (what the data describes in the real world) and should only be re-oriented to how it's going to be USED (a user interface, an event stream, a log, etc) at the last possible moment before that specific use case.

Introducing display structure early in the process leads to challenging coupling scenarios. Inevitably, somewhere in the chain, someone is going to use your display-oriented structure for non-display concerns.  This calcifies the structure and makes it more difficult to change later.  UI in particular suffers from this because the changes to UI requirements tend to be more granular, more frequent, and more capricious than requirements changes for other data-driven concerns.

## Staying flexible and anticipating change
A reasonable reply would be "product and design folks need to make up their minds sooner", but that's not going to happen in the real world.  A VP-of-very-important-things is going to have an opinion on the UI, late in development, that's a showstopper.  We should engineer our solutions to support that reality instead of just griping about the changes when they inevitably arrive.

## Don't get too DRY
The tradeoff is that sometimes you do work twice.  A structure that gets created in the UI layer might be identical to a structure that is necessary for an event stream, so it's tempting to make that change upstream of both the UI and the eventing utility.  This keeps us DRY in the short term, but shared code is only a virtue if all the parties who share that code are expected to maintain uniformity.  That's rarely the case with UI, and so you end up with a challenging coupling scenario that requires multiple skill sets and coordination to refactor.

Instead, it's better to re-write that logic, knowing that concerns will remain separated down the line when changes come up.
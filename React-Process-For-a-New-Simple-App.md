This is a process for getting started on a new simple React UI.

1. Draw a simple wireframe of your application, noting functionality.
1. Decide what state you'll need, being careful to consider the derived state anti-pattern.
1. Start by just putting that state in the app component as use-state; we can refactor more nuanced patterns if we need them later.
1. Mock any API information you need; right now we're just worried about the components themselves
1. Rough in your visual components without functionality so that you can put the right code in the right place as you refine.
1. Proceed to make your functional components... functional, by themselves, based on your apps needs.
1. Add any data fetching utilities you need at this point so they're available when we put it all together.
1. Wire together your functional components and data utilities to produce the experience you're looking for.  This is a time to pay close attention to re-render cycles, hook re-run triggers, effects, etc.  Carefully consider what happens when state and props change and what the best way to handle that is.
1. Refactor throughout this process when complexity or difficulty warrant, avoiding premature optimization.
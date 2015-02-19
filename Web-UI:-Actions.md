This page delves more into the Action API and the interaction of actions with various views such as Entity Masters and Centres. A central subject of this discussion is the execution context for actions: how does it get determined and provided for the actions to run. Another very important part of the discussion pertains to a mechanism that is responsible for interaction between the callee of an action and the results of action execution.


# Actions with View

A high level activity diagram of an action with view is presented below. It describes what happens when an action gets triggered, which could be a result of some user activity such as button tap or a programmatic call.

The first thing that happens is the execution of a pre-action if it was specified. Pre-action might be represented by some confirmation dialog. Depending on the nature of the confirmation and user's decision, the actual action execution might be skipped all together. However, it could also be something more trivial such as enabling a blocking pane or disabling some UI elements, which does not effect the action execution process.

Next up is the step where two things should happen asynchronously:

 *  A specific to the functional entity behind the action (action entity) view (UI) gets obtained.
    
    This would initially result in a `GET` request to a corresponding UI resource (e.g. `EntityMasterResource`). However, subsequently an already loaded web-component that represents that UI would be used instead of making a server request.

 * In parallel to obtaining a view, a separate `GET` request goes to a corresponding functional entity web-resources, which returns a new functional entity. An appropriate `EntityProducer` could be associated with a functional entity to provide server-side initialisation.

   It is important to understand that the process of getting an instance of a functional entity does not have to be server driven. Where applicable it could be created and initialised purely at the client side. This, however, would require some support at the Java API level to clearly specify the rules for such JavaScrip driven entity creation.

 

[[web_api/high-level-action-execution.png]]
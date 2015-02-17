# Container View

There is a need to have a view independent of any specific entity (unlike entity master views) that would server as a container for layouting its components. The components in this case could be anything including entity masters and centres.

Some most essential characteristics of container views are:

 * Can be integrated into a menu.

 * May contain other container views and simple masters (even several if needed).

 * There should be an API for programatic interaction with embedded components. For example, there should be a way to list the embedded simple master view and query check their state.

The last item about suggests that like simple entity masters, container view should also have explicit support for `EDIT` and `VIEW` states. However, in case of container views the state should be calculated by interrogating its embedded components. If at least one component is in state `EDIT` then the container should also report state `EDIT`. Otherwise, state `VIEW`.

Container's support for state makes it well suited for integration with a menu where navigation between menu items should be governed by the state of the current view. If it is `EDIT` then switching to any other menu item should be prohibited. The user should be informed of the reason for not being able to switch by a [toast](https://www.polymer-project.org/docs/elements/paper-elements.html#paper-toast) with a relevant message. 
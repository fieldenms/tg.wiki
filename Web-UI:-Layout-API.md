# Layout API

This page describes layouting technic for Web UI, which includes general concepts, layout examples and the use of Layout API in the Java language.

## TG Flex Layout

TG Flex Layout -- it is a layout manager (similar to layout managers in Swing like Flow Layout, Mig Layout etc.). But TG Flex Layout is developed for WebUI. This layout manager is based on CSS Flex Box layout (more information here: [A Complete Guide to Flexbox](http://css-tricks.com/snippets/css/a-guide-to-flexbox/)) and polymer's layout attributes (more information here: [Polymer layout attributes](https://www.polymer-project.org/docs/polymer/layout-attrs.html)). At the same time TG Flex Layout provides API that allows one to specify layout for different type of screens (desktop, tablet and mobile) without the need to set up the list of components for each type of screen. The list of components for TG Flex Layout should be specified just once. The layout specification looks like this:
 
`"['center', 'start-justified', ['margin-left:20px'],[]]"`.

Next paragraph explains what all this brackets and attributes means.

## Layout Specification

Let's take a closer look at the previously mentioned layout specification: 

`"['center', 'start-justified', ['margin-left:20px'],[]]"`.

This specification consists of square brackets: `[.., [], []]` and attributes like: `center, start-justified, margin-left:20px`. Square brackets determine the containers or components and attributes define styles for container or component or some layout behaviour.

### Container and components

As mentioned above square brackets in the layout specification determine the containers or components. Square brackets those have inner opening and closing brackets determine the container. The empty square brackets or square brackets with attributes determine the placeholder for component. Each container by default layouts it's inner container or component vertically or horizontally interchangeably starting from `vertical` layout for the outermost container. This default behavior of the container can be changed by explicitly specifying `vertical` or `horizontal` layout attribute. For example:

**Layout specification:** `"[[[],[]],[[],[]]]"`

**Result:**

[[layout_api/simple_example.png]]

Let's change it's default layout behaviour.

**Layout specification:** `"['horizontal',['vertical',[],[]],['vertical',[],[]]]"`

**Result:**

[[layout_api/layout_changed.png]]

Below is a screenshot that explains the whole idea of brackets in TG Flex Layout:

[[layout_api/explained_specification.png]]
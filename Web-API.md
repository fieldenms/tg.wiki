# Java Web API Guidelines

This page provides an outline of the Java API targeted at creating Web IU. Later it may also include detailed description of specific API with application examples.

## Web API background

Web API is a concept that combines several different APIs that are targeted at specific Web UI construction needs. The main idea behind Web API is to utilise composition and progressive interfaces (aka fluent interfaces) in order to build a Java embedded domain specific language for construction of application UI. This is in contrast to having multiple classes that need to be created in the current Swing UI or similar pure OOP approaches that explicitly rely on the MVC design pattern. 

It is paramount to understand that the proposed Web API is strictly applicable to the TG development model based on the Fractal Objects pattern. The TG model directly influences choices for the building blocks of this API.

## Web API composition

There four main groups within Web API (this may change in the future by introduction of additional groups). 

 * **MainMenu API**

   Provides a way to specify the main application menu that is accessible via FAB (Floating Action Button). Main menu items can be provided with a title, an image and a corresponding view that gets activated upon item selection. Some of the menu items are provided out-of-the-box, such as `Logout`.

 * **View API**
 * **Layout API**
 * **Action API**


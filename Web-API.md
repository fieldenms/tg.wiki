# Java Web API Guidelines

This page provides an outline of the Java API targeted at creating Web IU. Later it may also include detailed description of specific API with application examples.

## Web API composition

Web API is a concept that combines several different APIs that are targeted at specific Web UI construction needs. The main idea behind Web API is to utilise composition and progressive interfaces (aka fluent interfaces) in order to build a Java embedded domain specific language for construction of application UI. This is in contrast to having multiple classes that need to be created in the current Swing UI or similar pure OOP approaches that explicitly rely on the MVC design pattern. 

It is paramount to understand that the proposed Web API is strictly applicable to the TG development model based on the Fractal Objects pattern. The TG model directly influences choices for the building blocks of this API.
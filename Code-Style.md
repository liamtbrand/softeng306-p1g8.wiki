# Code Style

For the most part just use common sense, I trust you guys to not be idiots. For the times when it is not clear-cut follow these guidelines.

## KISS - Keep it simple stupid
Don't add any unnecessary complexity. If it needs to be an interface or an abstract class make it one. Making something an interface for the sake of being an interface is a waste of time and adds more units for us to understand.

Use the smallest class hierarchy that works sensibly. It is far easier to add complexity than it is to remove it.

## Final
Immutability, final classes, and final fields are a good thing. They make code easier to understand and enforce design constraints. Final parameters are usually not needed.

## Access to fields
The only time fields are allowed to be public is in small immutable objects. These objects should be declared final, but do not have to be. If they are not declared final extension should only be used to add fields or functionality, not change existing functionality of these objects.

## Packages
Use packages to hide components from each other. Always use the lowest access modifier that works.

## Tabs / Underscores
Use tabs, no exceptions. Any form of Hungarian notation or unnecessary prefixes are discouraged, they make code harder to read and are not meaningful to the compiler. e.g. strFlag could actually be a Stream for all we know.

## @Override
When overriding a method by class extension or interface implementation the @Override annotation must be used.

## Imports
Remove all unused imports and do not use the * wildcard in your imports.
# Abstract
()

## Pre-requisites
Concepts and terms that you should know very well: OOP (Object-Oriented Programming), Inheritance, Composition, Polymorphism, Class, Object, Interface, Method, Member, Scope: private / protected / public, Model, Controller, Service...

## Rules
Code must be typed in English, including comments.

### 1. Editor config
* Indentation: 4 spaces

### 2. Naming
* _Clases, interfaces, types and other high-level structures_: start with name, written in strict `UpperCaseCamelCase` convention.
* _Methods and/or functions_: start with verb, written in `camelCase` convention.
* _Variables_: written in strict `camelCase` convention.
* _Constants_: written in strict `SCREAMING_SNEAK_CASE` convention
* _Booleans_: methods, variables and constants of boolean flags, start with 'is' or 'has' prefix; e.g. `isEnabled`, `hasPages()`...

### 3. Elements in order
When writing a class or a module, the order from top to bottom should be:
1. Inner type declarations (e.g. classes, enums, etc), following the same rules below.
2. Constants.
3. Static variables.
4. Variables in order of visibility: public, protected, private.
5. Constructor.
6. Abstract methods.
7. Methods or functions in order of visibility: public, protected, private. Methods or functions with annotations (e.g. @Override, @Controller) go before others with no annotations when same level of visibility.

### 4. Code readability
1. Use constants with descriptive names. No harcoded values!
2. Visibility of class members should be always declared explicitly.
3. Class members (methods and variables) should have the minimum possible visibility (e.g. always private if possible).
4. Use a single return point in any method/function.
5. There should be the minimum number of class members possible (e.g. use local variables instead of member variables, when possible).
6. When writing an “if”, the first block should handle the main use case, the “else” should handle the unlikely case (e.g. error handling).
7. Quotes should be consistent: use the same type (single or double) in the project.
8. Don’t comment out code, remove it. Remember you can always go back to previous versions of the code in the version control system (e.g. git).


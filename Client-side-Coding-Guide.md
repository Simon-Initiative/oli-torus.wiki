This document outlines the rules and guidelines for client-side code development in Torus. 

Client-side code here refers to any code written by Torus developers that runs client-side in the browser.  This includes complete standalone React applications and small snippets of code that run in the context of a server-rendered page. 

Each item here is categorized as either a rule (required) or a guideline (recommended but not absolutely required). Guidelines recognize that there are always unique circumstances where it makes sense to depart from the recommendation. 

### Core language

Rule: All client-side code must be written in Typescript as opposed to being written directly in JavaScript. 

Guideline: Code should be written leveraging immutable data structures and techniques as must as possible.  Legacy Echo code that ports Immutable.js code can stay as-is, but new code should be written using Immer.js.  It is also fine to use the `Object.assign({}, current, update)` pattern as well. 

### UI library/framework

Rule: User interfaces must be built using React


Guideline: 
# Publication Model

## Overview

Torus employs a publication model that is designed to support: 

- The ability to track changes across revisions of a project resource
- The ability to migrate changes for resources across different projects
- The ability to allow forward development for an author without interferring with student and instructor visible content
- The ability to allow instructors to preview and opt-in to using newly published content

## Data Model

The primary components and their relationships are as follows:

[[/images/pub-er.png]]

A `Resource` in a course project can be a page (graded or ungraded), 
container (e.g. Unit, Module), an activity, or learning objective. A course
project consists of a collection of resources.  This relationship is
a many-to-many relationship to allow multiple course projects to share
the same resource.  That is a key aspect of Torus design to allow families
of related course projects to exist in which content and changes of a 
shared resource can migrate from course to course within the course project
family.



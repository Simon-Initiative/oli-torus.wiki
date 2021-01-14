# Document Locking Approach

## Overview

Torus authoring is designed to support only one user editing a document at a time. To
enforce this, the system requires than an exclusive write-lock must be obtained prior to
editing a document. 

The Torus authoring framework implementation handles obtaining and releasing the write-lock
for a set of documents.  This implicit locking approach, as opposed to an explicit approach, 
simplifies an activity implemenation since the activity implementation does not need to concern
itself with obtaining and releasing locks.







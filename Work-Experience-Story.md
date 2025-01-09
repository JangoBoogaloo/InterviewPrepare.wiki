# Lucky VR

## Certificate Pinning

### Problem
* Tight deadline: 1 week implementation and test
* Dangerous behavior: quit game for player

### Resolve
* Diagnostic and telemetry: tracking user behavior
* Backend control fallback: disable feature
* Hotfix after identified the problem

### Data
* Large amount of user from europe or asia region face problem
* Not more problem after hot fix

# Unity

## Project Unlink Throw Error

### Problem
* Many Unity Gaming Services require game developer to link project to function
* Link project can help company track how service is use
* Manager level want to throw error to user if project unlink, lead game developer to link

### Resolve
* Some service don't require link project
* Build should not fail
* We pop up a warning notification for project unlink and log error message, instead of of throw an exception

### Data
* Large amount of user complain about the project link error.

## Scheduler

### Problem
* Estimate and work on task, with only minimum analysis on functional requirement
* PR receive above 100 comments and feedback
* Difficult to resolve, hard to complete within deadline

### Resolve
* Talk with PM and reviewer, confirm functional requirement and non-functional requirement
* Break down to tasks
* Sort priority
* Break PR into smaller PRs to resolve each task
* Documentation limitations and use case

# Epson

## Ground Truth System

### Problem
* Measure object tracking accuracy of epson smart glasses
* Different environment (lighting, background, occlusion)
* Before was using paper marker around object, but not allowed now

### Resolve
* Motion tracking system, put marker on smart glasses instead of tracking object
* Sync time between motion tracking system and smart glasses: high frequency display and QR code timestamp.
* Get the smart glasses camera location (extrinsic), use gaussian newton algorithm, capture a large amount of data, then evenly distributed filter.
* Ico-sphere guidance on the even distribution.

## Mentor Intern Student, create a demo

### Problem
* AR demo our Epson smart glasses SDK
* Graphic, tracking, hide problem
* Create it with intern
* Brain storm, UX, requirement and limitation
* Company image and branding
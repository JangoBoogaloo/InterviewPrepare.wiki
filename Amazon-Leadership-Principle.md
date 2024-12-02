# Customer Obsession - User First

### Situation
Unity Service each service develop their own API and UI. Very difficult for user to develop service. SDK failed a lot due to dependency.

### Task
Instead of let user resolve dependency across services. Our team need to centralize service communication, interaction and dependency.

### Action
Base on a dependency injection framework develop by principle developers. 
* I communicated with `15 different service` teams. Guide them onboard to the injection framework.
* Design API interface for them base on use case they provided (runtime, editor). 
* I implemented telemetry to track user usage data, measure how user `15 service team` API. 
* I set up mono repo CI/CD to support service team SDK unit testing/integration testing and daily release.

### Result
* With telemetry and dashboard I implemented. I can see more than `10k` different game titles start using our new SDK and gaming service.
* Identify service bottleneck, improve the  and P99.9 with `service init time < 1 seconds`.

# Ownership
* Initially we design a framework for Unity Gaming Services Command Line Interface.
* We started to realize user's request and needs for automation.
* Instead of letting every service team responsible for their own command behavior. 
* We `define guideline for the UX`, use `framework to ensure` each command module follow the fundamental guideline.

# Invent and Simplify

### Situation
Epson Smart glasses AR SDK Scene tracking. Needs a marker for reference. But marker does not represent actual use case. Only 90 degree tracking and measure.

### Tasks
I need to invent a solution to measure scene tracking accuracy without using marker.

### Action
1. Use motion tracking marker on glasses instead of in scene.
2. Calibrate different coordinate system between motion tracking and AR SDK tracking. Gaussian newton algorithm.
3. High frequency display motion tracking time with QR code, glass camera captures the QR code images and be able to sync time.

### Result
* Accuracy `95%` compare with original marker. Visually seems more accurate.
* Cover `360` degree full scene measure compare with orgin `90` degree. 4 times more range.
* 2 times distance accuracy measure.

# Are Right, A lot - Best Idea Wins
* Unity Gaming Service core team. Link project. Set service ID for the game to auth service.
* Initially can detect the error at build time and fail build
* Talk with build team, some builds take long time and using build service takes money.
* Service fail does not mean Game fail. Game developer might still want the game for test and run.
* Still have a warning message in build service. So game developer is aware what is wrong.

# Learn and Be Curious
* Epson AR Glasses (compute performance?) 
* AMD (GPU accelerate, scaling) (3D CG World)
* Unity Game Engine - game service 
* Layoff - Apply My knowledge to build an actual game - Company growing and complexity increase
* Amazon Company Scalable

# Insist on the Highest Standards
Unity Gaming Services CLI have serializable output (JSON output).
* Centralize the JSON output is complicated.
* Different service team have different output content.
* Long discussion.
* Insist and make it part of the framework.
* User's output always serializable

# Bias For Action - Decision Revertible
Lucky VR - Replace Legacy Input Code with New Input System
* 1 line switch between legacy and new code.
* Remove legacy after stable for a couple version

# Earn Trust - Fail and Prove again
* 1st time join - a PR with over 100 feedback
* Honest, carefully review and execute
* Reach to promotion recommendation

# Dive Deep - Hands On

* Modify a 3rd party Existing Mock Server. Make it extendible for our testing requirements.
* Discuss and define the UX with UX designer

# Disagree and Commit
UGS window and build error for unlink

# Deliver Results
Unity Gaming Services
* Daily Release
* Usage tracking
* Analyze story and understand the pros/cons


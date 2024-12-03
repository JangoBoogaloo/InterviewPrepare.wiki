# Customer Obsession - User First

### Situation
Unity Service each service develop their own API and UI. Very difficult for user to develop service. SDK failed a lot due to dependency.

### Task
Instead of let user resolve dependency across services. Our team need to centralize service communication, interaction and dependency.

### Action
Base on a dependency injection framework develop by principle developers. 
* I communicated with `15 different service` teams. Guide them onboard to the injection framework.
* Design API interface for them base on use case they provided (runtime, editor). 
* I implemented telemetry to track user usage data, measure how user use the `15 service team` API. 
* I implemented diagnostic feature, 15 service team only need to call the feature with the package and service already labeled and sorted.
* I set up mono repo CI/CD to support service team SDK unit testing/integration testing and daily release.

### Result
* With telemetry and dashboard I implemented. I can see more than `10k` different game titles start using our new SDK and gaming service.
* Identify service bottleneck, improve the  and P99.9 with `service init time < 1 seconds`.

# Ownership
### Situation
Unity gaming service, each service have their own SDK and own work flow. Each team service configuration is different. User (game developers) have adapt to different configuration, manage by themselves.

### Task
Design CLI tool to support different service configuration automation.

### Action
* I drive the standard of CLI UX requirement, define the UX with UX designer and 7 different teams.
* I implemented a CLI framework such that each team can implement the framework and have standardize input argument for CLI, and output format.
* Telemetry implemented. To track user use CLI behavior and analyze CLI UX.
* Onboard 7 different teams, code review, audit, manage release schedule.


### Result
* `7` different team onboarded to CLI, using my CLI framework. Development time shorten to within 1 week to support their CLI.
* CLI released and we identifed `100` different game companies using CLI and identify usage pattern.
* Base on user data, define configuration as code concept. Batch process configuration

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

### Situation
Unity Gaming Service require linking game project with service. Without linking project, 60% of the service will not work.

### Task
As a service core team. We need to implemented the linking feature, and if the feature is not linked, give user error message. 

### Action
Initially our team and leadership believes we should always show error for linking. 
To confirm this implementation. I schedule the meeting with different service team and discuss this behaviour. Ended it is not the case.
* Some service does not require linking.
* show error might fail the build. Game might be able to operate without gaming service.

Given the user impact and discuss with UX. I push back the idea but leader insist. I decided to not directly throw an error, but log error messages to notify user.

### Result
* From user data analytics we see over `1000` game team hit this error. Even log error messages getting complain from users. 
* They don't want that. Eventually we reverted back this feature.

# Learn and Be Curious

### Situation
Unity Gaming Service each service team have their own development, API difficult to use. Errors & bugs

### Task
Centralize

### Action
* Mono repo
* unity package standard
* CI/CD
* UX discuss with UX designer
* User analytics discuss with BI team.
* Javascript and Rust

### Result
* 10k games, with usage analytics showing our new SDK and tools widely used.
* CI/CD shows SDK with high quality.

# Insist on the Highest Standards

### Situation
Unity Gaming Service SDK and CLI both requires a mono repo to let different service team collaborate and develop.

### Task
Setup the mono repo with necessary feature to ensure standard.

### Action
1. I setup code style guard. Not following the defined code style will fail to compile
2. CI automate testing. With test coverage 80%. Lower than that will fail.
3. Integration testing, test should pass when new feature added.
4. Acceptance testing before release.
5. Telemetry Diagnostic log to notify service team.

### Result
* `15` service team product onboard to our mono repo.
* At beginning 80% of them fail our test, package standard, code standard, coverage.
* After month, all test passed. New team onboarding go through the standard testing process.
* `10k` game companies run our service SDK and error logs help service team to identify error.

# Bias For Action - Revertible

### Situation
Lucky VR - Legacy input code highly decoupled and very difficult to upgrade or replace input SDK.

### Task
Replace input code to use a event driven adaptor pattern.

### Action
After replace, have 1 line switch to switch between legacy code and new pattern. Control through backend. Tested.

### Result
* In some corner case, bug exist for new pattern code. Diagnostic report shows 100 user impacted.
* Switch back to legacy code, user issue resolved.
* Fix bugs for following iteration, after 1 year, remove legacy code.

# Earn Trust - Fail and Prove again

### Situation
Unity Gaming service requires a centralize task scheduler. So each service task can be scheduled and behave consistently.

### Task
Write scheduler but initially my PR receive over 100 feedback.

### Action
1. Carefully read and understand those feedbacks.
2. Accept and fix the issue in my code. 
3. Provide opinion for optimization, plan it in different PRs.
4. Iteratively improve and get team approval.

### Result
* Scheduler is widely used in 15 different services without any bug report. 
* Easily modify and extend to support future requirement (multi-thread).

# Dive Deep - Hands On

### Situation
Unity Cloud Code service onboard to UGS CLI. Their service API is barebone. 
* Set require a full javascript text and a full JSON text as input.
* Get will return a single text stream with both.

### Task
Resolve the UX problem for cloud code without changing cloud code service API.

### Action
I dive deep in to learn cloud code service. Understand these javascript and JSON is evaluated. 
Implemented an evaluation script in CLI using different javaScript runtime.
NodeJS, Rust (Deno).


### Result
1. User only need to provide a single Javascript file for configuration, following the same file format as UGS web dashboard.
2. From user analytics we identified over 100 games using this CLI feature.

# Backbone - Disagree and Commit
UGS window and build error for unlink

# Deliver Results
Unity Gaming Services
* Daily Release
* Usage tracking
* Analyze story and understand the pros/cons


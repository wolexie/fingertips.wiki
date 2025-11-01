# Software Development Standards #
&nbsp;
## Introduction ##
### Why do we need standards? ###

Standards allow us to work more consistently, which in turn allows us to more readily pick up each other’s work and provide consistently high-quality software.  These standards are not about project methodologies, specific technologies or frameworks that change relatively often, but the fundamentals of building software.
We recognise there are exceptions to the rule, but these will be at the discretion of the Development Manager/Lead.

### Requirements ###
Whilst not a key part of defined standards, requirements are the key input to software development.  They take form as a requirements document or via [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development "External: Read more about behaviour driven development in wikipedia"), with clearly defined [_**ACs**_](# "Acceptance Criteria -  the conditions that a product, feature, or user story must meet to be considered complete and acceptable to stakeholders").  It should be acknowledged that sometimes there are no formal requirements provided, in this instance we will need to work to ensure that the requirements (as we understand them) are still documented in the project documentation area usually stored in the wiki.

---

## Estimation ##

### Official Estimates ###
All project-related work will require an estimate. Larger, [_**BAU**_](# "Business as Usual") activities may also benefit from a formal estimate using an agreed template as will all [_**RAD**_](# "Rapid Application Development") engagements.
It is understood that sometimes a very high-level, ballpark figure estimate is required (usually in support of a business case). 
Development time spent on individual incident tickets in support of operations will not need to be estimated before work can commence.
Additionally, any time-boxed activities, such as a [_**POC**_](# "Proof of Concept") or Feasibility Study will not need to be estimated.  Should the decision subsequently be taken to proceed off the back of a successful [_**POC**_](# "Proof of Concept")/Feasibility Study then an estimate for the follow-on work is expected.
It is acknowledged that for complex projects the estimation process can take some time and should be allowed for within the project timescales.
It may be agreed that a project estimate is not required but this will be at the discretion of the Development Manager/Lead.  

Estimates given at the very start of a project when only high-level objectives are known should be refined as more details come to light.  Estimation is a technique that should be iteratively applied as the project progresses to home in the accuracy.  
Estimates should be in [_**PE**_](# "perfect engineering days refer to a day with no meetings or distractions") days – You should be clear that the time estimated is elapsed.
Please ensure that you provide as many caveats and assumptions as possible especially on initial estimates when you may only know high-level objectives.
Once your estimate is ready it should NOT be provided verbally to the Project Manager/Lead – the assumptions and caveats that go with that will ultimately be lost.  It is recommended that you present the estimate to the Project Manager to make sure it is clear what is meant by [_**PE**_](# "perfect engineering days refer to a day with no meetings or distractions") days and to explain the rationale behind the assumptions & caveats.

### User Stories/Requirement Estimates ###
Projects are expected to follow [SCRUM](https://en.wikipedia.org/wiki/Scrum_(software_development) "External: Read more about SCRUM methodology in wikipedia") methodology and will require individual user stories/requirements to be sized.  The guidelines on sizing may be Project specific, but as a rule they should be made by the team member(s) responsible for delivering on the requirement and should relate to the total number of hours expected to deliver the requirement (including Dev, Test, Prod & Ops time).
There is value in providing estimates on individual requirements for [_**BAU**_](# "Business as Usual") releases or non-Agile work as well.  This may very well have been done as part of the work to gather the initial estimate.

---

## Design ##
Complex projects require design documentation that cover as a minimum the following:
- **Scope**
- **Architectural Component Diagram**
- **Scalability & Performance**
- **Integrations**
- **Data Feeds**
- **Security**
- **Environments**
- **Test Considerations - approach to designing testable code**

The built-in wiki application in the github project site is suggested to be used to document and visualise the software architecture as well as all other documentation.
As a rule of thumb, a design document should be produced for all projects. Exceptions to this rule would be for very small-scale projects where the effort of producing the design document would outweigh the benefit.  The design (documented or not) of all new project work should be presented to the development team for discussion at the scheduled team meeting.
It is recommended that performance is considered during the design stage.

### Design Board ###
A software development design board will sit to:
- _*Review the early design approach of initiatives. The lead developer should present the key aspects of the design document.*_
- _*Help ensure consistent application of the standards*_

The spirit of the board is that of advisory rather than formal approval.  
The lead developer should alert the board Development Manager/Lead of upcoming design and then a meeting can be scheduled. No formal documentation is required – the intent is to ‘discuss’ and maybe influence design approach.

### Architectural Review ###
This board sits to:
- _*Review the early design approach of initiatives. The lead developer should present the key aspects of the design document.*_

This board convenes in the following circumstances:
- _*When a completely new initiative is being developed*_
- _*If a new technology is being proposed for use in development*_

The lead developer should advise the board of the need to present after which architecture review processes take over.

### Operational Review ###
This board sits to:
- _*Review operational matters.  It is the primary board responsible to the service delivery group.*_
- _*Approve "Go Live" or "Abort Go Live" decisions*_
- _*Approving sign off of transition to service activities.*_

This board convenes in the following circumstances:
- _*At the onset of a completely new initiative being developed*_
- _*A new technology is being proposed for use in development*_

The lead developer should advise the service management team of the need to present to board after operational review processes take over.

---

## Automated Build and Release ##
Automated Build & Release will enabled and setup in every project by default (Exceptions to this do exist but will be at the discretion of the Development Manager/Lead).

---

## Source Control ##
Our default repository for all source code is within a Github project.
> [!Tip]
> Familiarity with git is essential

### Repository Structure ###
When working on code you should store it in repos\project-name directory and use git to control your changes/commits.

The following Repository structure is recommended but is not enforced:

| Directory | Description |
| :---  | :--- |
| / | Root directory of project and may contain solution file, nuget config |
| /src | Contains all development projects |
| /tests | Contains all unit/integration test projects |
| /tests/automated | Contains all automated Test projects with the exception of Unit Tests |
| /docs | Contains additional documentation |
| /packages | Automatically created directory where nuget/node packages are stored |
| /scripts | Contains any powerShell scripts |
| /libs | Downloaded (non-nuget) libraries should be added into a sub-folder per library |
| /pipeline | Contain all bicep for infrastructure and pipeline definition |
| /pipeline/infrastructure | Contains infrastructure definition for project |
| /pipeline/pipeline | Containn pipeline definition for project |

It may be useful to consider cloning the project repository once setup from Github first.  This approach ensures that all relevant structures have been created including the `ReadMe.md` and `.gitignore` files.
For .net solutions you may want to consider starting a blank solution.  This will create the `sln` file in the root folder and then you can add projects more easily to the `/src` folder as you need them.
Also, consider adding a developer user guide to the project which would contain how to run the project by anyone unfamiliar with the project. It should contain all dependencies to ensure it can be followed to successfully launch and run the project.

### Versioning ###
Code needs to be versioned so that we have deployable safe milestones.

### Version Number format ###
Version numbers have meaning, they imply the intended functionality and a unique reference to each attempt to get it right!

> _*[Major].[Minor].[Build].[Revision]*_ e.g `1.23.4567.12`. <br>
> `_*[Year:yy].[DayOfYear][Rev:.rr]*_` may be added to the versioning process.  
> The major number increments when significant functional and infrastructure changes occur.  
> The minor number for lesser changes.  
> The build number is a unique number that auto increments.  
> It distinguishes one build form another and is useful in the Dev/QA cycle for a given release.  

> [!Note]
> Please see [Github Context documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context) for more details.

| Context Code | Description  |
| :---  | :--- |
| _**github.run_id**_ | A unique number for each workflow run within a repository. <br>This number does not change if you re-run the workflow run. |  
| _**github.run_number**_ | A unique number for each run of a particular workflow in a repository. This number begins at 1 for the workflow's first run, and increments with each new run. This number does not change if you re-run the workflow run. |
| _**github.run_attempt**_ | A unique number for each attempt of a particular workflow run in a repository. This number begins at 1 for the workflow run's first attempt, and increments with each re-run. |

### Version Number visibility ###
Software should make it clear to the end user, maybe via an about dialog, and the administrator maybe by way of dll version info, or equivalent, exactly what version of software is being run.
This is useful for the different parties to be crystal clear on what version is being worked on when dealing with QA or Operational issues.

### Branching Strategy ###
The team use Git flow to control branches.  
The following branches are suggested, together with an explanation for their usage:
| Branch | Status | Guidance |
| :--- | :--- | :--- |
| _master_ | _optional_ | This should be used to combine commits into a single release.<br>This is created on project creation and updated at the point you are ready to deliver into test.<br>These are retained as historic records of a release.<br>For new Projects, even if you don’t have any Production releases, the _master_ branch would be empty until you do your first production release.<br>_Exceptions to this standard will need to be discussed, agreed and recorded by the Development Manager/Lead._ |
| _main_ | _*mandatory*_ | This will contain Production Release code only. <br>_You should _**NOT**_ check in directly into the main Branch but should use the Rebase function._ |
| _<feature_branch>_ | _mandatory_ | All feature/release branches should be rebased from main.<br>Each feature branch should be descriptive of the task being carried out. This is mandatory when working in a multi-developer environment. |
| _<hotfix_tag_name>_ | _optional_ | This will contain copy of commits currently in master to apply a hotfix and must be applied to _main_ on completion  |

> Builds should be created from either _main_ / _<feature_branch>_ or _master_ branch (dependant on agreed approach) and merged rebased into _master_.
The agreed branching strategy must be documented in the project wiki page

### Release Notes ###
As a team, we commit to providing release notes which provide clarity on what changes have been made in each release and which link back to work items.
The release note must be produced/generated using linked Github issue data. 
For example, by using [PRs](/ "Pull Requests") if necessary, you should provide additional information in the release notes section.
Consider tagging with appropriate context like “Ready for Test” (in addition to any automated build/release functionality) to clearly signal what work items are included in the build and are ready for testing.
The agreed release notes approach must be documented on the project wiki page

### Third-Party Libraries ###
It is recommended to use libraries and frameworks that are still being actively maintained and that have a good development community around them (i.e. consider vulnerability of third party products avoid abandonware).

---

## Tooling ##
Whilst we favour the Microsoft technology stack, we are not constrained to using MS tools when developing and should consider the best language, methodology or framework for delivering the solution.

Should a low-code solution be required, a conversation should be had with the Development Manager/Lead.

---

## Coding Conventions ##
Code reviews are _**MANDATORY**_. 
Please see [Coding Standards](Coding-Standards) for more details on best practices and expectations

### Code Reviews ###
The level of detail applied to the code review is, however, discretionary and is based on view of the lead developer.  Code reviews can encompass the following (the top 2 are mandatory):
- **Have agreed Unit Tests been written?**
- **Has the code been associated with work items in Azure DevOps?**
- Is the code legible & maintainable?
- Are there any obvious logic errors in the code?
- Does the code conform to Development Standards?

Developers should consider code reviews and/or pair programming if there is any question/concern around the approach to be taken.
_Exceptions to this standard will need to be discussed, agreed and recorded by the Development Manager/Lead._

> Use stylecop, eslint, Sonarqube etc to assist in with code quality by applying a consistent style.

---

## Performance ##
Some form of performance analysis/consideration is strongly encouraged but this will be more or less important depending on the product and technology stack involved. The right approach could be as simple as a quick stop watch test, or it might involve detailed profiling and analysis.
It is important to consider performance throughout the software lifecycle, both architecturally (using an appropriate design pattern/code structure) and also at a lower level (optimising code/queries/caching etc).

> [!Tip]
> Recommendations<br>
> - Make performance testing part of your unit tests.  This way you can see how each of your changes affect performance during development.<br>
> - If possible, profile your application - ideally after any major change.<br>
> - Before making changes, consider if it is the performance which is the issue, or if its just the UX<br>
> - Focus on performance from the user's perspective.  Not just numbers, but does it feel slow, and where?  Find the places where performance matters most.<br>
> - Finally, consider performance from developer perspective.  A slow build or slow unit tests are a problem as they have a direct impact on productivity.<br>


> [!Note]
> Recommended Tools
> - JetBrains dotTrace profiler 
> - Visual Studio Diagnostic Tools / Profiler

---

## Security ##
Our default methods are being determined.  Any deviations from this will need to be risk assessed with the information security board or development manager/lead.

> [!Tip]
> ### Common Checks
> - Use of **HTTPS** is mandatory. If your code is in control of the TLS versions and ciphers used, then it should be TLS1.2+ and a “secure” set of ciphers.<br>
> - Guard against SQL injection <br>
> - Guard against cross site scripting <br>
> - **DO NOT STORE** account passwords/access credentials in config files<br>


> [!Caution]
> ### Sensitive Data <br>
> The general policy is that we should not expose sensitive data about client/user information available internally – in other systems, applications, tools, wiki pages etc.<br>We should also be mindful of any sensitive data in logs.  For example, don’t log BASIC authentication headers, don’t log API keys etc.<br>Sensitive client/user information, or “sensitive data” as it is any information about the client that may be used to identify the client/user which includes name, addresses, emails and documents related to the client/user.

---

## Configuration ##
Config tends to fall into:<br>
- Application settings (settings that admins can configure)<br>
- User settings/preferences (that a user can change via a UI).<br>

Consideration should be given as to whether configuration is local or global. Often it is desirable to have the best of both worlds. A default global config that may be locally overridden, or at least parts of the config overridden. This may be say for local debug on a user’s machine, or even for online/offline design.

_Local config options_:
- web.config app config on each web server
- machine registry for client app config
- local profile for user settings

_Global config options_:
- Central database
- Central file server
- User roaming profile (user preference settings)

### Sensitive Config ###
Connection strings, user/access credentials often end up in config to reflect the environment they run in. If this is required, then credentials must stored in a secure repository such as an azure key vault or github secrets.

### Environments ###
Applications usually have a set of configs for each environment; dev/test/prod etc.

> [!Caution]
> - Don’t access the configuration directly. Wrap the configuration in a class It that implements the Strategy pattern.<br>This removes a hard dependency on the configuration file and consequently simplifies the writing of unit tests.<br>Failing to do this makes the testing of different configuration options practically impossible.<br> 
> - Only make variables configurable if it is likely that they will need to be changed during or after release.

### Feature Toggling ###
Feature toggling is a convenient mechanism to toggle functionality at runtime. This can help at build time by sometimes reducing the need to branch when an isolated feature can be toggled. It is also useful when deploying a change, but the exact switch date is unknown and may require a rollback.

---

## Logging ##

### General
Log to text files on the local filesystem before considering other destinations. All other loggings in the deployment environments will be to app insights. For services, also log to the Windows event log.

### Exception logging
All apps and services should provide some level of logging. The logging level should provide a verbose level for debug purposes 
> imagine you are trying to debug your app solely based on this data. Reading your logs during development is a good way to check you are outputting useful information.<br>Remember if your log is shared that you need to log the username

Verbose logging is useful in development but not practical in production, filling storage space with too much info. Error logging should aim to concisely describe the problem and where it occurred.<br>

### Telemetrics
Telemetrics is a positive form of logging – tracking what happens when things go as planned instead of exceptions.<br>
Tracking what features of an application are used is extremely useful.<br>

From such data you can
- Justify removing, improving or highlighting unused features. 
- Track abuse or penetration/attack attempts
- Monitor the performance of operations

Both Telemetrics and exception logging should provide the following fields
- Datetime [dd mmm yyyy hh:mm:ss]
- Anonymise User login name as per security policy
- Method name where exception occurred if applicable
- Severity Level (Critical, Error, Warning, Information, Verbose)
- Exception text or Operation performed for telemetrics
- Performance: time to complete operation in milli-seconds

Log data should be stored in either a log file or a database and/or in application insights.
> More information on how to set up App Insights will be included in a separate document.

### External Logging
Cloud based applications stored on App Services should also have:
 
As mandatory:
Options in app service logs settings that should be enabled:
- [x] Application logging(Filesystem)
- [x] Level set to _Error_
- [x] Retention Period set to 7 (Days)
- [x] Web server logging set to filesystem
- [x] Quota set to 35-50(MB)
- [x] Retention Period set to 7 (Days)
- [x] Detailed error messages

> [!Caution]
> ### Application Insights
> Alert Rules on resources(App Service)<br>
> - Logging to external providers such as Application insights on Microsoft Azure brings some additional considerations to what should be logged. We should be mindful of sensitive information being logged externally.
> - Storing logging messages with corporate information is much the same as storing data in databases.

---

## Testing ##

### Unit & Integration Tests
The scope & level of unit/integration tests is discretionary and is determined by the lead developer (for some domains the effort to run unit/integration test may outweigh the benefit). Consider unit/integration tests for the critical path of the application and/or any areas which cannot be tested any other way.<br>
An extensive suite of unit/integration tests should not be considered a replacement for a proper QA strategy.  There are several objectives behind unit/integration testing.  Primarily they allow a developer to refactor code with a high level of confidence that their changes will not introduce regressions (bugs in existing code). Code that has been written to be amenable to unit/integration testing tends to be more modular, exhibits less cohesion, is easier to understand and maintain.

### Effective unit/integration tests

> [!Tip]
> - A unit test does not access external services such as a database, web service or file server. An integration test on the other hand may access an external service or database.  External resources should be considered fragile for the purposes of unit testing.<br>
> - Another reason for not accessing external services is the need to ensure tests are fast, accessing external resources will slow them down and may not be available – thus making the tests fragile.<br>
> - Unit tests should be configured to run as part of the build, failing tests should fail the build. If there is a need to force a build through use the [Ignore] attribute in C#, other languages have similar capabilities. ‘Ignored’ tests are recorded in the tests results.<br>Only ignore tests in extreme circumstances and do not leave ignored tests in the suite but rather fix them as a matter of urgency.<br>A test suite littered with ignored or ‘commented out’ tests is a symptom of a rotting code base.<br>
> - Most, if not all, programming languages support unit testing. When a bug is reported write a failing test to prove the existence of the bug then fix it. You will know the bug is fixed when the test does not fail.

---

## Managing Work
All projects should contain a `ReadMe.md` text file aimed at developers who may wish to edit the project. It should be written as if the developer reading it knows nothing about the project and should not contain any assumptions. It must include the following points as a minimum:
- Purpose of project (e.g. to extract matter data from SAP and import it”
- How to build / deploy
- Technologies used
- Environmental information
- Name of Dev Lead
- Roadmap for Maintenance – (e.g. intended period before system will be reviewed for technical debt).
- Author details (e.g. name and email address)

### Updating Work Portfolio
Whilst the specific project for your engagement may contain a good level of detail about what you are working on, we still need to have a wider picture of what the development team is working on as a whole.
It is everyone’s responsibility to ensure that a Milestone is added for any distinct work package they are engaged on. All Developers are required to ensure that they update their Work Board milestones every sprint (7-10 days as a minimum) and they should ensure that all fields in the “Development” area/group on the Epic have been populated.
Please note – these Work Board Epics may be shared between more than 1 developer and/or with the Test Team.

### Suggested Tags for Work Items

| Name | Description | Usage |
| :--- | :--- | :--- |
| _proposed_ | New or potential items of work. |  |
| _planned_ | Items of work which will be starting soon or in the backlog. |  |
| _designing_ | Items of work in the design phase. |  |
| _waiting to start_ | Items of work which are understood but where dev hasn’t yet started. |  |
| _in progress_ | Items of work which are in Development. |  |
| _in test_ | Items of work which are have been reviewed and are being tested |  |
| _ready_ | Items of work which are available for release |  |
| _releasing_ | Items of work which are being released. |  |
| _closed_ | Items of work where the release has completed successfully. |  |
| _maintain_ | Items of work where _**Closed**_ and in Warranty period. |  |
| _rejected_ | Items of work which were rejected |  |
---

[Back to Home](.)
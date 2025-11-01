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
Version numbers have meanings, they imply the intended functionality and a unique reference to each attempt to get it right!

_*[Major].[Minor].[Build].[Revision]*_ e.g `1.23.4567.12`
_$(Year:yy)$(DayOfYear)$(Rev:.rr)_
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



---

[Back to Home](.)
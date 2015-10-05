# GitSubmit
Title: GitSubmit

Team Members: Tristan Duckworth, Spencer Hawkins, Son Pham, Konrad Ryce

Abstract:
Students often make it through their entire 4 years of undergrad CS without learning how to use source control tools. One possible reason this happens is that the workflow that comes with available revision control tools and platforms do not mesh well with the workflow of academia: professors need ways to keep students accountable that don’t fit into the corporate world and use cases.

GitSubmit provides a solution for tracking and submitting source code that relates to school projects and assignments. GitSubmit provides many of the functions that exist in other platforms such as GitHub, GitLab and BitBucket, but with a focus on academic use cases, such as supporting deadlines and in-line source code grade feedback, all while teach students how to use Source Control technologies they will use every day in their professions.

## Table of Contents Here

## 0. Executive Summary

GitSubmit aims to solve the problem that Computer Science undergrad students often manage to graduate without ever having been exposed to source control tools or concepts. Most available options currently solve the issue of source control in business environments, and therefore have little or no motivation to modify their platforms in order to support education environments. These options include: 

- GitHub
- GitLab
- BitBucket (Stash)
- GitBlit
- Kallithea

Many of these solutions are brilliant implementations of a git frontend, but completely fail to support any sort of academic use cases. For example, GitHub's Education "platform" only consists of a few documents detailing how to use Git, and the recently released GitHub Classroom fails to address the core issues of using Git in a classroom--in fact, they point out exactly those issues as caveats of using their platform [1]. 

## 2. Discussion and Functional Requirements

### Methods and Tools

GitSubmit shall be created in two parts:

1. An API
1. A "frontend" that consumes the API

The API shall be created using Python and Flask [2] to create a RESTful-like programming over HTTP.

The frontend shall be created using HTML5, and Angular.js [3].

### Functional Requirements

(insert contents of https://github.com/gitsubmit/gitsubmit-backend/wiki/Functional-Requirements/_edit )

## 3. Resources

GitSubmit will utilize the following resources:

### People

Four team members:
- Tristan Duckworth
- Spencer Hawkins
- Son Pham
- Konrad Ryce

### Development machines

Members will use their personal machines for the development of GitSubmit.

### Computing

GitSubmit will be "hosted" on a Digital Ocean droplet, with 1GB of memory and 30GB SSD Disk.

GitSubmit static resources will be served from GitHub pages.

GitSubmit will reside at the domain "gitsubmit.com" which will be purchased from name.com .

### Software

The development of GitSubmit requires no specialized software. Any software used by contributors that require licensing (IDE's, text editors, etc) shall use educational or personal licenses.

## 4. Key Roles

The team will follow an agile approach and use more fluid team roles, so that each of us gets a chance to learn about a field we may not have experience in, and also get a chance to mentor another in a rigor that we are experienced in. This means that in general, tasks will be distributed fairly evenly with regard to the area of expertise; however, the following key roles have been defined to generally note who will "advise" on what areas:

Spencer Hawkins - Lead software design, Team management, Handler of all things bureaucratic
- Defining tasks to be completed each week
- Creating and submitting any class documents
- Handling any resources required by the team (including GitHub repositories, VPS'es, etc)
- General programming and development

Tristan Duckworth - Lead database and server / backend developer
- Designing and implementing database schemas, accesses
- Designing and implementing user authentication methods
- General programming and development

Son Pham - Lead frontend, Materialize, and JS developer
- Designing frontend resources
- Implementing calls to API with Angular
- General programming and development

Konrad Ryce - Lead python / Flask developer
- Designing flask / API resources
- Implementing API's
- General programming and development

## 5. Communication Plan

### Code Management

All code shall be "hosted" in GitHub repositories.

### Task management

Tasks shall be defined as GitHub issues in the https://github.com/gitsubmit/gitsubmit-backend repository. They shall be organized into containers of "milestones," and inherit those milestones' due dates. Tickets shall be assigned to a particular member, and given tags that describe what tools or skills are necessary to complete them.

Members shall divide tasks in each milestone every week during the team meeting.

### Communication Guidelines

Members shall attempt to limit digital communication to a single Slack channel. This makes communication easily organized and searchable by all members.

## 6. Risk Analysis/Contingency Plan

Because of the team style, it will be simpler for the team to react in the event of something going wrong. For example, if a team member becomes unable to contribute, the other team members would simply reassign their tickets during the division of tickets each week.

Furthermore, because this project is a proof-of-concept and has no concrete "business value," failure is considered non-critical, both in terms of revenue and in terms of life. The risks associated with this project are very non-critical.

## 7. Costs

Costs for this project are negligible, but follow:

- Domain: $10 (yearly fee)
- DigitalOcean VPS: $30 (monthly fee of $5)

## 8. Timetable

### Phase 1: Complete API

All API endpoints should be defined and developed

Due by: 10/13/15
Est. work value: 40%

### Phase 2: Complete Frontend Design and resources

All frontend resources and assets (html, css, design) should be completed and live on CDN

Due by: 10/27/15
Est. work value: 40%

### Phase 3: All frontend elements connected to API

All frontend resources and assets should interact with API to complete functionality

Due by: 11/10/15
Est. work value: 15%

### Phase 4: Functional testing

All requirements should be covered by a functional robot test with similar phrasing. Extra credit: find an example classroom to attempt to use GitSubmit for a project.

Due by: 11/17/15 (however, ongoing)
Est. work value: 5%

## 9. Conclusion

GitSubmit creates the potential for students to learn about and get real experience with source control tools and concepts, without sacrificing the features that professors require in order to safely manage student work. GitSubmit also raises important questions about why students are not learning these concepts in undergraduate programs, and why corporate git solutions do not offer better support to universities and class environments.

Although GitSubmit may never reach full "scale," it is very plausible that it could be used in even some UTD classrooms. Ideally, this project will alert big players in the source control as a service industries, like GitHub and Atlassian, and in the end result in better tools for professors and students, and result in students being more prepared for their professional lives that will follow their academic ones.

## 10. Contact Information

Spencer Hawkins: sxh112430@utdallas.edu

Tristan Duckworth: txd123130@utdallas.edu

Konrad Ryce: kxr122130@utdallas.edu

Son Pham: sxp115030@utdallas.edu

## 11. Evaluation

The development of GitSubmit will only be considered successful if the tool itself is functionally usable at the end of development.

GitSubmit will be considered a successful project if the concept of providing academic features around the tool git, which is created for the corporate world, can be proven and usable. The highest form of success would be convincing major platforms such as GitHub Education and Atlassian that these features are worth implementing. However, another good measure of success would be having a small class utilize the tool for it's management of class projects and assignments.

Test plans will be developed in-line with the tool, however, their functionality will be based heavily on the requirements listed in section 2.

## 12. Appendix

[1] https://education.github.com/guide/assignments

[2] http://flask.pocoo.org/

[3] https://angularjs.org/

## 13. Signatures

In accordance with the process of the UTD Senior Design, the following members do sign this agreement:

Spencer Hawkins

Tristan Duckworth

Son Pham

Konrad Ryce

And the following faculty mentor:

Dr. Razo

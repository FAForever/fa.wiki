# Mission statement

Every team in the FAF community is required to have a mission statement. This was made mandatory at the general meeting of the 6th of March, 2022 when the `Governance structure` proposal was accepted. The mission statement the game development team describes:
 - The roles of the team
 - How someone can attain a role
 - How the team operates
 - What the responsibilities of each role is
 - How the administrator is chosen

Before we continue describing the roles it is important to understand that any contributor of any form or shape must agree and act in accordance with the [Code of Conduct](https://forum.faforever.com/topic/2051/faf-code-of-conduct/1) of our community. This includes, but is not limited to:
 - Be open
 - Be empathetic*, welcoming, friendly, and patient
 - Be collaborative
 - Be inquisitive
 - Be careful in the words that we choose
 - Be concise
 - Step down considerately

## Roles and attaining them

The game development team consists of the following roles:
 - Administrator
 - Maintainer
 - Associate 
 - Tester

In the game repository there is a clear distinction between UI and simulation related code. They both require a different approach and are, from a code-perspective, unrelated to each other. It is important to understand that a contributor may not be equally equipped to solve each type of problem. We use the tags `area: sim` and `area: ui` to make this distinction for issues and pull requests. 

The roles are tightly coupled with the interactions and permissions in the repository:
 - Administrator `->` Admin role on Github
 - Maintainer `->` Maintain role on Github
 - Associate `->` Write or Triage role on Github, part of the [contributors list](https://github.com/FAForever/fa/graphs/contributors)
 - Tester `->`Triage role on Github

We'll now discuss each role and describe how someone can attain a role.

### Administrator

The administrator is responsible for the repository and the game development team as a whole:
 - (1) Create and manage the work surrounding a release
 - (2) Create and manage the projects that help guide contributors on what they can work
 - (3) Be pro-active towards contributors to discuss their contributions
 - (4) Be accessible towards other teams

(1) The administrator understands how Git and Github works, how we distribute the files to our users and what the consequences are of a release that is unstable. Unstable means anything that breaks the game or the immersion of the game towards the user. The administrator will do his best efforts to guarantee a stable release. An unstable release can damage the project.

(2) The administrator provides a clear vision to guide the contributions of the project. All projects requires some form of guidance - a common goal that we are trying to achieve. It allows for  This creates a more stable development environment and allows for productive discussions. 

(3) The administrator pro-actively responses to issues, pull requests and general questions of both contributors and the community in general. This is important to create an open and interactive development environment. There is nothing worse for a contributor than seeing his or her contribution being ignored for weeks on end.

(4) This is relevant for all teams, but the interactions between the Balance team and the Game development team is particularly critical. We share the same repository. The administrator is responsible to create and manage the work surrounding their release too. 

And last but not least: the administrator has the ultimate veto on what pull requests are accepted, even if that would involve a revert of a previously accepted pull request. 

Due to the required mindset, skillset and the burden of responsibilities the administrator is not elected in a democratic vote of the whole team, nor is its position restricted to a limited period of time. The administrator can be replaced with a constructive vote of no confidence. This requires:
 - An appointed successor by the person who initiated the vote of no confidence
 - Approval of 1/2 of the maintainers, including the administrator

Should the administrator resign then it is expected to be accompanied by a proposal for a new administrator. This can only be overruled by the same rules as a constructive vote of no confidence.

Should there be no successor the maintainers have to elect one from themselves with an absolute majority. If an absolute majority is not achieved in the first ballot, a run-off election is held.

### Maintainer

A maintainer 
A maintainer For each contribution it is important to weigh the following aspects:
 - (1) Backwards compatibility with (legacy) mods
 - (2) Documentation
 - (3) Testability
 - (4) Code quality
 - (5) Code performance


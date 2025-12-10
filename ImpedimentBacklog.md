# Impediments

Documentation of problems that have been identified in Sprint Retrospectives and suggestions for respective solutions

## Sprint 3
- Missing Communication makes it hard to split the workload
  - Daily messages on progress

## Sprint 2
- Branches for PBIs (User stories) caused merge conflicts and delayed the availability of features to others
  - Use feature branches and pull directly into sprint branch
- Github CI contingent depleted before end of month
  - use [local ci based on makefile](https://github.com/FelixBronnhuber/RenderBaby/blob/master/Makefile): Not only errors, but also linting, format
  - [automated git hooks](https://github.com/FelixBronnhuber/RenderBaby/tree/sprint-02/ci) perform ci and automated formatting
  - reviewers should check the branch out locally

- combining code leads to long merge resolves

- **same as sprint 1:**
  - dependency between teams -> communication not there or too slow

- sprint planning meeting notes not communicated clear enough with assignees

- eplane has too few devs
  - too much workload from feature goals

- cplane has too many devs
  - too much overhead -> distributing tiny tasks amongst 3 people

- Scrum items weren't updates often enough
  - no accurate depiction of current status for each team/user

## Sprint 1

- Dependencies between teams slow down the development

  - Scrum master pays attention to tasks in progress and task dependencies
  - Prioritize tasks that other teams might depend on
  - Communicate with other teams: Give estimates and updates on results and delays
  - Offer interfaces early and implement hidden changes
  - when changes occur to interface: adjust other planes (shared code ownership) or paircode with someone from the other team

- Too many developers try to push their code on the last evening of the sprint

  - introduce a code freeze 24h before sprint review
  - use leftover time for documentation, planning ...

- Developers do not work full time on the project. Small delays can mean that features are ready multiple days later

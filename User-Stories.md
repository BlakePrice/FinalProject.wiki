User Stories and Prioritization
(Your stories should be sorted by their priority.
For example, all priority 1 stories need to be ranked top.
The order does not matter within the same priority.)
===============================
1: 
Title: Creating new branches
Priority: 1
Units (Story Points): 3
The user can create new branches for the project.

2:
Title: Duplicate branches
Priority: 3
Units (Story Points): 1
Branches can be duplicated and edited so that updated versions of a code can exist when only minor changes are made.

3:
Title: Automatically build new branches
Priority: 3
Units (Story Points): 1
When a new branch is created, it is built automatically.

4:
Title: Build all branches.
Priority: 2
Units (Story Points): 2
All branches can be built so that the efficiency or different branches can be compared.

5:
Title: Successful builds.
Priority: 1
Units (Story Points): 3
Keeps a list of all branch builds that succeeded.

6:
Title: Failed builds. 
Priority: 1
Units (Story Points): 3
Keeps a list of all branch builds that failed.

7:
Title: Mainline Tree.
Priority: 1
Units (Story Points): 3
All branches are added to a tree like structure of the mainline. Newer branches are connected to their direct predecessors.

8:
Title: Selective building.
Priority: 2
Units (Story Points): 2
A group of branches selected by the user can be built together.

9:
Title: Active/Inactive branches.
Priority: 1
Units (Story Points): 3
Branches can be made inactive or active.

10:
Title: One project
Priority: 2
Units (Story Points): 2
New branches do not get created as projects.

11:
Title: Adding multiple branches.
Priority: 2
Units (Story Points): 2
Multiple branches can be added to the project at once.

12:
Title: Build test cases for branches.
Priority: 3
Units (Story Points): 1
Generate test cases for branches.


Iterations
==========

Hours per Unit: <Hours per Unit>
Hours per Week: <Hours per Week (choose a number between 20-40)>

* Iteration 1:

** Week 1:
<User Story Name (User Story Number)>
<User Story Name (User Story Number)>
...
<User Story Name (User Story Number)>

** Week 2:
<User Story Name (User Story Number)>
<User Story Name (User Story Number)>
...
<User Story Name (User Story Number)>

* Iteration 2:

** Week 3:
<User Story Name (User Story Number)>
<User Story Name (User Story Number)>
...
<User Story Name (User Story Number)>

** Week 4:
<User Story Name (User Story Number)>
<User Story Name (User Story Number)>
...
<User Story Name (User Story Number)>

...
* Iteration N (if needed):
...


Breaking the Most Complex User Story into at Least 3 Tasks
==========================================================

<User Story Name (User Story Number)>
Task A: <title>
<details>
Task B: <title>
<details>
Task C: <title>
<details>
...
Task X: <title>
<details>

Project 10: Making Jenkins understand branches of a project. Imagine a project with many branches, created at different times in the past. Currently, managing this in Jenkins is not a very straightforward process. Jenkins users usually have to duplicate each branch as a separate project in Jenkins. This project aims to fix this problem by integrating knowledge of branching structure into Jenkins so that Jenkins can automatically manage them. It should also be possible to mark branches as active/inactive.
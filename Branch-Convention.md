# Branch Convention

## Quick Legend
<table>
  <thead>
    <tr>
      <th>Branch Type</th>
      <th>Branch</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Code Flow</td>
      <td>master</td>
      <td>This is the main branch for production.</td>
    </tr>
    <tr>
      <td></td>
      <td>develop</td>
      <td>Base branch should always be master </td>
    </tr>
    <tr>
      <td>Temporary</td>
      <td>feature</td>
      <td>Base branch should always be develop.</td>
    </tr>
    <tr>
      <td></td>
      <td>release</td>
      <td>Base branch should always be develop.</td>
    </tr>
    <tr>
      <td></td>
      <td>hotfix</td>
      <td>Base branch should be master.</td>
    </tr>
  </tbody>
</table>

## Branching

In any software, every day many branches are created and pushed to the GitHub repository. Having a manageable code repository is important and mandatory when working with a team.

### Code Flow Branches
These branches which we expect to be permanently available on the repository follow the flow of code changes starting from development until the production.

#### 1. Develop
All new pull requests related to features and bug fixes shoulb be merged into this branch after code reviews. Resolving developer codes conflicts should be done as early as here.

#### 2. Master
This is the main branch for production. Nothing should be directly pushed into this branch except for the hot-fix errors and the develop branch after the complete testing of the issues or bug fixes.
<br>

### Temporary Branches
As the name implies, these are disposable branches that can be created and deleted by need of the developer or deployer.
#### 1. Feature
Any code changes for a new module or use case should be done on a feature branch. This branch is created based on the current development branch. When all changes are Done, a Pull Request/Merge Request is needed to put all of these to the development branch.

Examples:
- feature/30-dark-theme

#### 2. Release
  
This branch is used to prepare for the release and is utilized during the QA period just before the release.

Examples:
- release/21-mail-not-sending

#### 3. Hot Fix
If there is an issue in the master branch then it needs to be  fixed immediately, then that issue should be created as a Hotfix. The hotfix branch should be pulled from the master branch.

Examples:
- hotfix/44-0disable-endpoint-zero-day-exploit
- hotfix/10-increase-scaling-threshold
<br>

# Commit Convention

## Commit Rules

- Each commit represents a single unit of work.
- Avoid splitting a single task into multiple commits.
- Do not include multiple tasks in a single commit.
<br>

## Commit Message

Commit messages are written explicitly to describe what work has been done.

```
 
 [Type] #ISSUE_NUMBER - Subject

 Body (optional)

 Footnote (optional)
 
```

```
 
 [DOCS] #5 - Create Git Convention

 - Branch Convention
 - Commit Convention

 See Also : #100, #120
 
```
<br>

### Type
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BUG</td>
      <td>Bug or error resolution.</td>
    </tr>
    <tr>
      <td>TEST</td>
      <td>Addition of test code. </td>
    </tr>
    <tr>
      <td>FEAT</td>
      <td>Implementation of new features.. </td>
    </tr>
    <tr>
      <td>DOCS</td>
      <td>Revisions to documentation such as README or wiki. </td>
    </tr>
    <tr>
      <td>UI</td>
      <td>Screen operations of a service or product used by the users. </td>
    </tr>
    <tr>
      <td>REFACTOR</td>
      <td>Refactoring that improves existing code without altering internal logic. </td>
    </tr>
    <tr>
      <td>DEPLOY</td>
      <td>The task of deploying the developed program source code to the system for integration. </td>
    </tr>
    <tr>
      <td>CI/CD</td>
      <td>Automating the application development stages to deliver applications to customers at shorter intervals. </td>
    </tr>
    <tr>
      <td>HOTFIX</td>
      <td>Patch programs that are urgently deployed for bug fixes, vulnerability enhancements, or performance improvements occurring during product usage. </td>
    </tr>
  </tbody>
</table>
<br>

### Subject
- describe the content of the commit.

### Body
-   Provide a more detailed explanation of the commit's content when necessary.
-   Use the Body when the description may be ambiguous based on the Subject.
<br>

# Pull Request

-   When developing new features, Picker creates a feature branch from the develop branch, and once the development is completed, sends a Pull Request for merging.
-   Furthermore, all Pull Requests are requested based on the associated issues.
<br>

```
 
 [#ISSUE_NUMBER] [ISSUE_TITLE]

 Body (Pull Request Template)

 Footnote (optional)
 
```


```
 
 #5 Create Git Convention

 🎯 Related issue

 - Issue Create Git Convention #5

🛠 Implementation

🔍️ summary

 - Create Git Convention

📌 tasks 

- [X] Branch Convention 
- [X] Commit Convention


 Close #5
 
```
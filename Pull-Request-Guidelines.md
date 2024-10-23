## Request Guidelines
### 1. Use Pull Request template for the first comment
``` 
## Title: [Brief description of the changes]

### Description
- **What have you done? Should be clear and easy to understand** e.g. Restrict edit activity to host
  - Provide a concise overview of what changes have been made and why.
  - e.g. Add permission class for ActivityDetail PUT request method handler, so that only the host can edit an activity
  - etc.
- Major Work or Features
  - detail ...
  - detail ...

### Functional Acceptance Criteria
- The given Functional Acceptance Criteria must work. The topic can be broad, e.g. Edit feature works properly
  - Then specify the detail(s) if needed
  - e.g. If the host edits, the information will be updated.
  - e.g. If anyone else edits, show an error message and the information won't be updated.
- Functional Acceptance Criteria
  - detail ...
  - detail ...

### Checklist
- [ ] I have performed a self-review of my code.
- [ ] I have added tests to cover my changes.
- [ ] I have updated the documentation, if applicable.
- [ ] My code follows the Coding Guidelines.

### Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Other (please specify)

### Additional Information
- **Does this PR introduce a breaking change?** (Yes/No)
  - If yes, describe what users need to do to adapt.
  - e.g. .env change ...
  
- **Other information:** 
  - Include any other context or information relevant to the PR.
  - e.g. only works for backend
```
### 2. Review request
Tag specific team members if you want particular people to review. If anyone can review it, consider requesting no one or everyone.

### 3. Notify changes
If you have made changes in the PR, make sure to:
  - Write a brief comment on the changes
  - Edit the first comment (that uses PR template) if the changes affect anything

## Review Guidelines
### 1. Review request
If you have a request or the PR still has a spot for a reviewer, then review it. Otherwise, if you want to review the PR, consider contacting the PR author, maybe there is a reason for requesting other team members.
### 2. What to review
 - Pull Request
    + Make sense
    + Correct
    + Not conflict with requirements
    + All changes are acceptable
 - Functionality
    + The functional acceptance criteria are correct
    + The code passes functional acceptance criteria as stated in the PR
 - Code Quality (Check for all changes that you have enough knowledge to review)
    + Readability: Ensure that the code is easy to read and understand. Check for clear naming conventions and logical structure.
    + Style Consistency: Verify adherence to the project's coding standards and style guides.
    + Efficiency: Look for opportunities to optimize the code for performance without sacrificing readability.
### 3. Change request
if found something to improve or change (i.e. you not allow it to merge), the change request
### 4. Comments
if have question, but not necessary have to change the code
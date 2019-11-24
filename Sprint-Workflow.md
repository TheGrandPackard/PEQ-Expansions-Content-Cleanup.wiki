## Issue Created
Issues will be created either through github.com or through the #issue command in the game client. These issues will be templated and provide a baseline of information for validation and cleanup.
## Validation
All issues need to be validated by maintainers, with this step being a discussion if necessary. After the initial pass is completed, justification needs to be provided for the reported issue with a comparison of the existing and desired content. Once the issue has been validated and determined to need a cleanup, it will move to To Do. If the cleanup cannot be justified or reproduced, it will be moved to Closed.
## To Do
Once an issue has been validated and given direction, it will be staged here until a contributor picks it up, in which it should be moved to In Progress.
## In Progress
Once a contributor picks up an issue to work on, a content cleanup query or queries will be written to implement the cleanup. A branch should be made for each issue, and a Pull Request will be used to track the code changes for the cleanup. When the changes have been written and tested (ideally in a local environment), the pull request should be moved to code review for a maintainer to code review.
## Code Review
A maintainer of the project will look through code issues at this step and review the code changes. Pull requests here should be reviewed for correction of addressing the intended changes, as well as code quality and ensuring that more content is not affected than that which is in the scope of the issue. Once the code review is complete, the pull request will be merged in and the issue moved to Needs Testing.
## Needs Testing
Weekly, or at some other patching interval, the contents of the master branch will be applied to the server. At this point, the content cleanup needs to be verified in the actual environment. Once the content has been validated, the issue can be closed.
## Closed
After an issue has been invalidated or tested successfully, the issue will be marked closed. If the content cleanup is later determined to be incorrect, a new issue should be opened and link to the old issue instead of re-opening the old issue.
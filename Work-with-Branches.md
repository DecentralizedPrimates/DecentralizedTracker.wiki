# Issue Branches
Each issue that requires writing code MUST be implemented in a separate branch. Such branch MUST be named as "iN", where N is the index of the issue. For example, if the branch is created for resolving issue #3, then its name must be "i3".

The branches can branch off from the "dev" branch or another issue branch. They preferably should be merged into the branch from which it has been branched off.
# Dev Branch
The "dev" branch is used for development purposes and reflects its current state. Merging into the "Dev" branch is allowed only via Pull Requests that must be reviewed by at least one another person.
# Main Branch
The "main" branch is used for releasing new stable versions. The branch can be modified only via merging pull requests from the "dev" branch that must be reviewed by at least one another person.

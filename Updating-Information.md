# Git Practices for Updating Information

## Contributing

For minor edits, singular articles, and similarly short contributions, we recommend forking this project and creating a pull request once you have finished your work so that it may be reviewed before adding it to our documentation.

If you, or a CCSS committee you work with, are intending to add or amend a large amount of documentation to this project then it may be appropriate to request to become a contributor to this project. If approved you will remain a contributor for the activity of your work.

## Branches

* `master` - branch the documentation is served from on our ReadtheDocs instance. Do not commit directly to this branch. Approved changes and amendments will be merged in from `staging`

* `staging` - branch where articles and changes that are intended to be published as-is may be merged to.  Commits here will be reviewed for approval. Again, do not commit directly to this branch.

When you work with this project or in a fork, it is highly recommended that you create a local working branch (from `staging`) to create, self-review, and compile your articles, changes, fixes, etc.

When you believe your work to be ready for publishing review on staging, *rebase* your working branch to make its commits as atomic, small, and relevant as possible for the history of the project (ie. squash 'spelling fix' commits unless that was the purpose of the edit). The purpose is to have the working branch a representation of complete single-file edits as commits so that each article may be reviewed and merged separately (if necessary).

Merge your local working branch into your local copy of `staging` and push those changes upstream for review.

## Merging

When merging or submitting a pull request, do so on the Github website to allow for discussion on the proposed changes to our documentation.
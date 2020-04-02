## Creating an Issue

Each new issue should have 4 status labels, a project and a milestone.

Issue labels are grouped into the following 4 categories: area, status, priority and type. A new issue will have 4 labels, one from each category.

If the area label is one of api, client or importer, associate the issue to the `backend` project. If the area label is frontend, associate it to the `frontend` project, and associate infrastructure issues to the `infrastructure` project. 

New issues may be added to current sprint milestone or a subsequent sprint depending on level of effort and available resources. If you're not sure which milestone to assign an issue, check with the sprint captain or leave it unassigned.   

## Tracking Issue Status

Status labels will be used to track the status of an issue as it moves from creation through development, QE and release. Throughout its lifecycle a given issue will have a single status label that gets updated by the person starting each phase of work.

The following list shows the progression of the status label through each phase of work:

1. `status/new` - Added at issue creation. Indicates development has not started. 
2. `status/in-progress` - Added by developer when work has started. Replaces `status/new`.
3. `status/QE-ready` - Added by developer after a PR has been reviewed and ready for the QE team to review. Replaces `status/in-progress`.
5. `status/ready-for-release` - Added by QE engineer. Indicates automated testing is in place and green. Replaces `status/QE-ready`.

## Closing an Issue

To help the team track the status of work throughout a sprint, issues should generally only be closed by the sprint captain. This especially applies to issues requiring a PR, in which case the issue should not be automatically closed when a PR is merged.
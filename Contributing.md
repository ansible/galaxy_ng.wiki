# Contributing to GalaxyNG

To contribute to the ``galaxy_ng`` project, we ask that you follow these steps:

1. Clone the GitHub repo
2. Make a change
3. Make sure all tests pass
4. Add a a change log file to the `CHANGES` directory.
5. Commit changes to your `galaxy_ng` clone
6. Make a pull request from your clone against the master branch

## Coding Style

This project follows [PEP8](https://www.python.org/dev/peps/pep-0008/) style guide.

The maximum line length for python source code is **100** characters.

## Preparing pull requests

1. Each commit message must include at least one reference to an [Automation Hub Jira project](https://issues.redhat.com/projects/AAH/issues/) issue, using the following format:
    ```
    {Label}: AAH-{number}
    ```

    The following labels are allowed:

    * `Closes-Bug`
    * `Closes-Issue`
    * `Partial-Bug`
    * `Partial-Issue`
    * `Implements`
    * `Partial-Implements`
    * `Issue`
    * `Partial-Issue`
    * `Related`
    * `Related-Bug`
    * `Related-Issue`

    In rare cases when a commit does not reference an issue, you may put `No-Issue` in the commit message.

2. Commit that references one or multiple issues must have a change log record for each issue number referenced in the commit message:

    ```
    CHANGES/{issue}.{suffix}
    ```

   A change log record is required for any label present in the commit message, except `Related`, `Related-Bug`, `Related-Issue`.

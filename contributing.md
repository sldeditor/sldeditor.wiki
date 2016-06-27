This guide is based on the OpenLayers project's contribution guide.

# Asking Questions

When you want to get involved and discuss new features or changes, please use the [mailing list](https://groups.google.com/forum/#!forum/sld-editor-dev).

# Submitting Bug Reports
Please use the [GitHub issue tracker](https://github.com/robward-scisys/sldeditor/issues). Before creating a new issue, do a quick search to see if the problem has been reported already.

# Contributing Code
See [SLD Editor Developers Guide](https://github.com/robward-scisys/sldeditor/wiki/devguide) to learn how to get started developing.

Our preferred means of receiving contributions is through pull requests. Make sure that your pull request follows our pull request guidelines below before submitting it.

This page describes what you need to know to contribute code to SLD Editor as a developer.

## Contributor License Agreement

Before accepting a contribution, we ask that you provide us a Contributor License Agreement. If you are making your contribution as part of work for your employer, please follow the guidelines on submitting a Corporate Contributor License Agreement. If you are making your contribution as an individual, you can submit a digital Individual Contributor License Agreement.

## Pull request guidelines

Before working on a pull request, create an issue explaining what you want to contribute. This ensures that your pull request won't go unnoticed, and that you are not contributing something that is not suitable for the project. Once a core developer has set the pull request accepted label on the issue, you can submit a pull request. The pull request description should reference the original issue.

Your pull request must:

* Follow SLD Editor's coding style.

* Pass the integration tests run automatically by the Travis Continuous Integration system.

* Address a single issue or add a single item of functionality.

* Contain a clean history of small, incremental, logically separate commits, with no merge commits.

* Use clear commit messages.

* Be possible to merge automatically.

### Follow SLD Editor's coding style

The SLD Editor's coding style is specified in the [Eclipse code format file](https://github.com/robward-scisys/sldeditor/blob/master/build/eclipse/formatter.xml)

### Pass integration tests
When uploading source code to the GitHub repository a Travis build will be initiated.  Travis will build the application and run the unit tests, reporting whether the build passed or failed.

### Address a single issue or add a single item of functionality

Please submit separate pull requests for separate issues.  This allows each to be reviewed on its own merits.

### Contain a clean history of small, incremental, logically separate commits, with no merge commits

The commit history explains to the reviewer the series of modifications to the code that you have made and breaks the overall contribution into a series of
easily-understandable chunks.  Any individual commit should not add more than one new class or one new function.  Do not submit commits that change thousands of lines or that contain more than one distinct logical change.  Trivial commits, e.g. to fix lint errors, should be merged into the commit that
introduced the error.  See the [Atomic Commit Convention on Wikipedia](http://en.wikipedia.org/wiki/Atomic_commit#Atomic_Commit_Convention) for more detail.

`git apply --patch` and `git rebase` can help you create a clean commit history.

### Use clear commit messages

Commit messages should be short, begin with a verb in the imperative, and contain no trailing punctuation. We follow
(http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)[http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html] for the formatting of commit messages.

Git commit message should look like:

    Header line: explaining the commit in one line

    Body of commit message is a few lines of text, explaining things
    in more detail, possibly giving some background about the issue
    being fixed, etc etc.

    The body of the commit message can be several paragraphs, and
    please do proper word-wrap and keep columns shorter than about
    74 characters or so. That way "git log" will show things
    nicely even when it's indented.

    Further paragraphs come after blank lines.

Please keep the header line short, no more than 50 characters.

### Try and make it possible to merge automatically

Occasionally other changes to `master` might mean that your pull request cannot be merged automatically.  In this case you may need to rebase your branch on a more recent `master`, resolve any conflicts, and `git push --force` to update your branch so that it can be merged automatically.
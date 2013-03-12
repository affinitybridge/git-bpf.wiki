Start a new project
-------------------

    $ git init
    (master)$ git add [<filepattern>...]
    (master)$ git commit -m 'First commit'
    (master)$ git remote add origin <remote_url>
    (master)$ git push origin master


Start a development cycle
---------------------------------
    // Make sure your local repo has a snapshot of the latest remote state.
    (...)$ git fetch origin --tags
    (...)$ git checkout master
    (master)$ git pull origin master

    // Create integration branch off of master or the last release tag (they should be the same).
    (master)$ git checkout -b develop master
    (develop)$ git push origin develop --force

    // Create QA branch off of master or the last release tag (they should be the same).
    (...)$ git checkout -b QA master
    (QA)$ git push origin QA --force

Starting a new feature
----------------------------------
    // Make sure your local repo has a snapshot of the latest remote state.
    (...)$ git fetch origin --tags
    // Create feature branch from master or last release (they should be the same).
    (...)$ git checkout -b f-<ticket_num>_<short_description> origin/master

    … do some work

    (F.B.)$ git add [<filepattern>...]
    (...)$ git commit -m 'refs #<ticket_num> - <description>'
    // Push feature branch to origin
    (...)$ git push origin f-<ticket_num>_<short_description>

    // Integrate
    (...)$ git checkout develop
    (develop)$ git merge f-<ticket_num>_<short_description> [--no-edit]

    … resolve any conflicts

    // Push changes for continuous integration testing.
    (...)$ git push origin develop
    /// Back to work.
    (...)$ git checkout f-<ticket_num>_<short_description>

    … do more work and repeat steps until the feature is complete
    
TravisCI always checks integration branch
-----------------------------------------
Any time there is a push to the integration branch, Travis will run it's tests and send report (via email, or chat notification). If the build breaks the team figures out what is wrong and fixes it.

Theory: A "running" QA branch
---------------------
During a sprint cycle a QA branch should exist. Its purpose is to collect all completed features that are flagged for inclusion in the next release.

At the beginning of a sprint, the QA branch should be created off the latest release:

    $ git checkout -b QA <latest release tag>
    $ git push origin QA [--force]

_If you use ```--force```, git will replace the remote's version of the branch with your local version instead of merging it._
    
The QA branch can exist in two states:
  - stable: Matches the latest release or the last feature merged passed QA.
  - broken: The last feature merged failed QA.

Once a developer considers their feature to be complete it should be merged into the QA branch. Before this can happen a stable QA branch must first be created with the following steps:
  
  1. Ensure local QA is up to date. ```(QA)$ git reset --hard origin/QA```
  2. Rename existing QA branch to OLD_QA. ```(QA)$ git branch -m QA OLD_QA```
  3. Create a new QA branch. ```$ git checkout -b QA <latest release tag>```
  4. Starting from the root of the OLD_QA branch, step through the merge history and merge each feature that has passed QA testing into the new QA branch.
  5. Delete OLD_QA ```$ git branch -D OLD_QA```

The purpose of this is:
 - The new QA branch contains only completed features that have passed QA testing.
 - The features get merged in the order they were previously merged which ensures that recorded conflict resolutions apply.

_Ideally this process will be simplified with a script. The syntax could look like this:_

    (QA)$ git recreate-branch [--exclude <feature_failed_testing> …]

With a stable QA branch, the developer can now merge their feature. Unresolved conflicts are less likely to occur due to frequent merges with the integration branch (develop) during the feature's development. Any that do occur need to be resolved by the developer.

    (QA)$ git merge --no-ff f-1_short_desc
    … resolve any conflicts
    (QA)$ git push origin QA

After merging, QA testing (automated and/or manual) will determine whether feature is complete. If it fails, the next developer to recreate QA will ensure it's excluded from the branch.

Prepare a release
-----------------

    // Grab any sprint cycle tags you may not have and confirm your QA branch is up-to-date.
    (…)$ git fetch --tags
    (…)$ git checkout QA
    (QA)$ git pull origin QA

    // If we want to exclude a feature from the release.
    (QA)$ git recreate_branch --exclude f-1_short_desc

    // Release cycle 1 work
    (QA)$ git checkout master
    (master)$ git merge QA
   
    // This is where updating any VERSION.txt would take place, make sure to commit it.

    // Create a tag on our production ready code.
    (master)$ git tag -a 0.0.1 -m 'first release!'

    // Push the updates to master and the tag.
    (master)$ git push origin master --tags

    // Checkout that tag on sites we need to deploy to.

After we successfully deploy we need to prepare the new sprint cycle.

Start a new sprint cycle
------------------------

    // Create new sprint cycle tag
    $ git checkout master
    $ git pull origin master
    $ git tag -a sp-2 -m 'Start of sprint cycle 2'
    // tag sp-2 is ready for deployment!

    // Make the integration branch base off of the newest tag.
    $ git checkout develop
    $ git reset --hard sp-2
    $ git push origin develop --force

    // Everything QA'd has been released so we update the QA branch too.
    $ git checkout QA
    $ git reset --hard sp-2
    $ git push origin QA --force

Unreleased features are rebased onto sprint cycle tags
------------------------------------------------------

    $ git checkout f-2_short_desc
    // Is this right?
    $ git rebase sp-2
    … continue as normal

New features are now started from tag sp-2

We are hoping that a developers existing local integration branch can safely be pushed/pulled to the new remote integration branch.
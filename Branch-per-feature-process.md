Start a new project
-------------------

    $ git init
    $ git add .
    $ git commit -m 'First commit'
    $ git push origin master


Start the first development cycle
---------------------------------
   
    $ git checkout master
    $ git tag -a sp-1 -m 'Start of sprint cycle 1'
    $ git push --tags
    // Create integration branch off off the sprint cycle branch
    $ git checkout -b develop sp-1
    $ git push origin develop
    // Create QA branch off off the sprint cycle branch
    $ git checkout -b QA sp-1
    $ git push origin QA

Developer 1 works on a new feature
----------------------------------
    // Grab the integration branch for the first time
    $ git checkout -b develop origin/develop
    // Grab the sprint cycle tags
    $ git fetch --tags
    // Create feature branch
    $ git checkout -b f-1_short_desc sp-1
    // Push feature branch to origin
    $ git push origin f-1_short_desc
    … do some work
    $ git add .
    $ git commit -m 'Some stuff'
    // Push feature branch to origin
    $ git push origin f-1_short_desc
    // Integrate
    $ git checkout develop
    $ git merge f-1_short_desc
    // If everything went smoothly
    $ git push origin develop
    … do more work and continue till feature is done

Developer 2 works on a new feature
----------------------------------
    // Grab the integration branch for the first time
    $ git checkout -b develop origin/develop
    // Grab the sprint cycle tags
    $ git fetch --tags
    // Create feature branch
    $ git checkout -b f-2_short_desc sp-1
    // Push feature branch to origin
    $ git push origin f-2_short_desc
    … do some work
    $ git add .
    $ git commit -m 'Some stuff'
    // Push feature branch to origin
    $ git push origin f-2_short_desc
    // Integrate
    $ git checkout develop
    $ git merge f-2_short_desc
    // If everything went smoothly
    $ git push origin develop
    // May not be able to push, in which case…
    $ git pull origin develop
    // Might need to fix conflicts, when done… 
    $ git push origin develop
    … do more work and continue till feature is done
    
TravisCI always checks integration branch
-----------------------------------------

Any time there is a push to the integration branch, Travis will run it's tests and send report (via email, or chat notification). If the build breaks the team figures out what is wrong and fixes it.

A "running" QA branch
---------------------
During a sprint cycle a QA branch should exist. Its purpose is to collect all completed features that are flagged for inclusion in the next release.

At the beginning of a sprint, the QA branch should be created off the latest release:

    $ git checkout -b QA <latest release tag>
    $ git push origin QA [--force]
    
The QA branch can exist in two states:
  - stable: Matches the latest release or the last feature merged passed QA.
  - broken: The last feature merged failed QA.

Once a developer considers their feature to be complete it should be merged into the QA branch. Before this can happen a stable QA branch must first be created with the following steps:
  
  1. Ensure local QA is up to date. ```$ git pull origin QA```
  2. Rename existing QA branch to OLD_QA. ```$ git branch -m QA OLD_QA```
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

QA gets ready for a release near the end of the release cycle
-------------------------------------------------------------

    // Grab the sprint cycle tags
    (…)$ git fetch --tags
    (…)$ git checkout QA
    (QA)$ git pull origin QA
    // QA decides this next release shouldn't include Feature 1 or Feature 2
    (QA)$ git recreate_branch --exclude f-1_short_desc f-2_short_desc
    // Release cycle 1 work
    (QA)$ git checkout master
    (master)$ git merge QA
    (master)$ git tag -a v0.0.1 -m 'first release!'
    (master)$ git push origin master
    (master)$ git push --tags

Start the next sprint cycle
---------------------------

    // Create new sprint cycle tag
    $ git checkout master
    $ git pull origin master
    $ git tag -a sp-2 -m 'Start of sprint cycle 2'
    // Delete integration branch
    $ git branch -D develop
    // Delete remote integration branch
    $ git push origin :develop
    // Create new integration branch
    $ git checkout -b develop sp-2
    $ git push origin develop
    // Delete QA branch
    $ git branch -D QA
    // Delete remote QA branch
    $ git push origin :QA
    // Create new QA branch
    $ git checkout -b QA sp-2
    $ git push origin QA

Unreleased features are rebased onto sprint cycle tags
------------------------------------------------------

    $ git checkout f-2_short_desc
    // Is this right?
    $ git rebase sp-2
    … continue as normal

New features are now started from tag sp-2

We are hoping that a developers existing local integration branch can safely be pushed/pulled to the new remote integration branch.
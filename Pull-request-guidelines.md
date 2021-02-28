# Guiles for Pull Request

The aim of this procedure is to reduce merge conflicts or detected them as earlier as possible.
as well as maintaining a clear, linear history in the master branch.

In general, one branch per feature, local clean up your branch with rebase creating before Pull Request.
[why rebase instead of merge](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)


**Tutorial Video**
[Step-by-Step Video](https://jcesweden-my.sharepoint.com/:v:/g/personal/jocu_lendify_se/EcWMSW1UzhlNrDaJIAxK3woBx0U28XM9XlZjFsSs3_qJ1Q?e=SDacaV)


# Before creating the Pull Request

1. Make sure your branch has the latest master as a base.

        git fetch --all
        git log --oneline --graph

1. Rebase if needed with the following commands

        git checkout master
        git pull
        git checkout FeautreBranch
        git rebase master
        git push -f

1. Deploy the code in **lendifyde1000** to check that it works

        python Patch/deploy_patch.py --Deploy=1

1. Check that the changes new changes will reflect in SRC,
all the files that suppose to be copied are in SRC,
but some files may be excluded like a drop, backup, truancies. etc.

        python Patch/deploy_patch.py --CopyMode=1

    **Don't commit the changes!**

# Create the Pull Request

1. Go to the repository in DevOps and create a new Pull Request 

1. dd a short description of the code and the link to a card in DevOps.
 
1. if needed, add a note to create a view in authorize_bi_views 

1. Go to the files, make sure the Patch files are there.

1. Add a peer as an Optional reviewer.

1. Add deployer user as a required reviewer, @<Jay Thananjayan Chinnaswamy> 

# Before completing the Pull Request

1. After the pull request is approved and changes deployed

1. check that the changes have been implemented in BQ.

1. Run some test queries but point to the new objects 

1. Customer test with the actual data and new objects

1. Make sure your branch has the latest master as a base.

        git checkout master
        git pull
        git checkout FeautreBranch
        git rebase master
        git push -f

1. Move the patch files to SRC.

       python Patch/deploy_patch.py --CopyMode=1

1. Stage changes and commit. message: add to SRC

1. Rename the patch subfolder with the actual deployed.

1. Move the patch subfolder to Patch_done 

1. Stage changes and commit: message: Patch done

1. Push your changes:

        git push

# Complete Pull Request: Squash Commit

1. In DevOps, go to the Pull Request.

1. Complete Pull Request: Squash Commit

# After Pull Request is Completed


1. Delete your local “FeautreBranch”  

1. Clean the origin to prune (untrack deleted branches)

        git remote prune origin

1. From master branch Git pull (This will get the master latest changes)

        git checkout master
        git pull

1. Rebase all your other branches to the master 

# Improvements

- [ ]  Automatize the creation of authorized_bi_views (20210225).
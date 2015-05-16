Work with EGit:

1. commit code changes into local reposiroty 

2. do Pull
pull fetches the code from remote repository and merges it with the HEAD (in local repository)
(do NOT do Fetch from Upstream, it works weird)

3. resolve merging conflicts. It is better to do manually.

4. In "Git Staging" view select conflicting file(s) and in context menu select "Add to Git Index"
Then press "Commit" button.
Now resolved conflicts are stored in local repository

5. Do "Push to upstream"
Now your changes will be uploaded into remote repository
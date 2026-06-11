# Interview CICD

## What is it the difference between continuos delivery and continuous deployment

R: The continuous delivery automates the pipeline but requires manual human approval to push the code to production.
Continuous deployment takes it a step further by automating this final step entirely, pushing every validated change directly to end-users without human intervention.

## What is the blue-green deployment?

R: It's involves having two or more versions of your application in production and slowly moving your users from an older version to a newer version. This means that when you need to update a new version of an application, 
it goes to an "unused" production environment and you can slowly move your users across safely. The benefit of this you can quickly roll back any changes by redirecting users to another prod environment. 
It also leads to drastically reduced downtime while you're deploying a new application version.

## git revert id and git reset id

git revert: Revert the changes of commit id (by creating a new commit)
undo commits, up to commits id by deleting commits

## Trunk-based development

It's a strategy version control where all developers integer small changes often in a only main branch. (trunk/main)
Then, when the trunk is in optimus status, its make the realease.

## Git flow

Isolate the development work in specific branchs. (main/develop)
Support branchs: feature/* - release/* - hotfix/*
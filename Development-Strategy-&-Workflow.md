## Overview:
Developing in SalesForce is fundamentally different from traditional custom application development in a number of ways, but the biggest differences with the advent of SalesForce DX unlocked packages is that the deployable asset that we now move between environments across our SalesForce org is now a SalesForce DX package.  Rather than manually tracking changes and migrating them manually (change-set style deployment) we can now build smaller focused components as a standalone SalesForce DX project, which we can version and package, that contains all of the code, data and metadata needed for a successful deployment.  This is all good stuff, but what does it mean for our developers?  How do they navigate this new model?  The purpose of this document is to outline how we anticipate handling this new paradigm and give some insight as to what parts of the process are automated and what will involve intervention from the developers and team leads.

## Developer Machine Setup:
This has been outlined here for more information:
[VS Code Setup](https://github.com/ECFMG/salesforce-unlocked-packages-guide/wiki/Configuring-VS-Code-for-SFDX)

## Work Initiation:
At the start of any project (feature development), there should be a kick-off meeting where the developers get the chance to question the business analysts and project managers about the work being requested.  There will be some high level design needed to understand and assess what SalesForce DX package(s) will be affected by the business request and then an impact analysis and rough estimate can be given.  Being as we are agile, we should then create a backlog of all of the work required to deliver the requested feature and prioritize the work items for our initial few sprints.  As part of a "sprint 0" effort, there are a few "scaffolding" type steps we need to get in place before the work can begin - these are as follows:
1. New SFDX Project Development:
   * Creation of the initial AzureDevOps repository for the SFDX project along with the required branches.
     * TBD: Roles, who can do this?
     * TODO: Detail steps - Mike
   * Creation of initial SalesForce DX project for the component.
     * TBD: Who should do this?  Does it matter?
       * Developer Teams can delegate this job to someone. It's all up to the dev teams
     * TODO: Detail steps to create new project OR link to SalesForce for more information - Valerie
       * sfdx force:auth:web:login -d -a myhuborg
       * sfdx force:project:create --projectname mywork --defaultpackagedir myapp
       * https://github.com/sfdx-isv/sfdx-falcon-template - good template to use, instructions in link
   * Creation of initial CI/CD AzureDevOps pipeline.
     * TBD: Roles, who can do this? 
     * TODO: Detail steps to create new CI/CD pipeline - Dhaval
1. All SFDX Project Development:
   * Creation of a feature branch off of development for the newly defined effort.
     *TODO: Detail what and how - Mike
      * Data design session: Assuming we will be needing data for a given feature, we should first look into how we will need to structure the data to support it. Out of this session, we will deliver the following:
	* Data structure impact analysis: Impacts to existing data types & detail any new data types.
	* Initial data scripts to populate the data for test purposes.
	  * NOTE: This may be deferred to a later sprint as we may not know all of the static / test data needed at the outset, but we should at least log the effort - as it will be needed to get the work to a test environment and this work should be captured.
		

## Development Process:
Once we've done the initial setup to enable the work (code repository & branches, project scaffolding, and any relevant data scripts), you'll now have all you need in place to begin developing your SFDX project feature.  To help illustrate the steps you'll need to do, as a developer, in your day-to-day routine - we'll walk you through a sample scenario below:
1. As you start your day, you open up AzureBoards and review the open tasks for your current sprint.  You pick one off of the stack, read the details of what's required and make a personal branch off of the feature branch (because this should already exist as part of Sprint 0) for the current project your on (all of this information should be readily available from your team / project lead).
1. Once you have created your personal branch, you can begin development against the code & author your unit tests.  You will write whatever classes you need and use the SFDX CLI to deploy your changes to your own personal scratch org to test the changes out.
1. Once your changes work properly in your scratch org, and your code is committed to your personal branch, your unit tests are written (to the agreed upon test coverage amount), have whatever static test data needed added to your data script, and think it's good enough to submit for testing - create a pull request to merge the changes in your personal branch into the feature branch.
1. Your team lead (TODO: We need to define who can merge in PRs, leads or peers - Patrick) will then review your pull request locally, test in their own personal scratch org, and if things check out, they'll merge your change into the Feature branch for others to now see - if there's an issue with your pull request, the team lead will comment on it in the pull request and provide direction as to how to correct any issues preventing the pull request from being merged; you'll then correct those and re-submit the pull request which should now be correct and ready to merge.
1. At a milestone to be determined between your development lead and QA, there will be a new package made for release to QA / Testing.  The process of creating a package isn't terribly difficult, but to streamline the process we have created a script to encapsulate the steps and provide a more consistent package creation process.  The script is available here: (TODO: Script to be created and linked here - Val / Dhaval) 
1. Once the new package is created, it should be committed to the package branch for the specific feature you are creating.  From this point, the CI/CD pipeline in AzureDevOps will pick up the change in the package and use this package to deploy to our QA environment automatically.
1. The AzureDevOps pipeline will run all of the unit tests and a security scan via PMD https://pmd.github.io/latest/pmd_userdocs_installation.html to ensure that what it is attempting to deploy to QA is not introducing any security risks or breaking any pre-existing (or new) unit tests so that we have a fair confidence that will not break the environment as part of this automated deployment - our goal here is to keep all environments, even QA, as stable as possible.
1. Assuming the deployment runs successfully and the SFDX package is deployed to the QA org, testing of the new feature can now begin.  From here, as issues are identified, the development & issue resolution cycle begins and is simply a repeat of the steps to get to this point (add feature / fix issue, commit code, submit & review pull request, merge, package, CI/CD automated build, QA test, etc.)
1. After we have formal sign off on the stability and completeness of the package released to QA, we may now migrate this package to UAT / Pre-Prod for final testing.  This is done by (TODO: DHAVAL TO DETAIL THESE STEPS… DHAVAL SUGGESTS TAG)
1. Finally, after we have formal sign off on the UAT / Pre-Prod environment, we move the package to our production org by (TODO: DHAVAL TO DETAIL THESE STEPS… DHAVAL SUGGESTS A MERGE TO MASTER MASTER + TAG TRIGGERS A RELEASE WHICH THEN NEEDS TO BE APPROVED… DISCUSS WITH PATRICK) 

	
	

 

## Project Overview: 

### Goals

This wiki details a strategy for Salesforce development and testing involving multiple unlocked packages with guidance on versioning, branching and CI/CD all enabled through SFDX.

### Who is this for?
This approach is not for every Salesforce implementation, and should be carefully considered before undertaking the guidance provided. 

Martin Fowler has explored the [MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html) approach, and for many Salesforce implementations may be sufficient.

This guide is for the 20% of Salesforce implementations, to support larger teams looking to stand up and support a more complex Salesforce project.

### How can I contribute?
The authors of this guide are welcome to feedback and have built this from a lack of guidance available.

Please feel free to add issues or send updates via pull requests.

## Technical Considerations

Guidance in this document provides details on some products that the team who developed are familiar with, but the approach would be the same irregardless of the tools used.
* [Azure Pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/?view=azure-devops) -  Continuous integration and continuous delivery (CI/CD) that works with any language, platform, and cloud.
* [Azure Repos](https://docs.microsoft.com/en-us/azure/devops/repos/index?view=azure-devops) - Unlimited cloud-hosted private Git and Team Foundation Version Control (TFVC) reports for your project.
* Azure Boards -  Work tracking with boards, backlogs, team dashboards, and custom reporting.
* Azure Test Plans -  All-in-one planned and exploratory testing solution.
* Visual Studio Code - IDE used in tandem with Salesforce DX plugin to write edit, and deploy code into the repos.

### Collaborators
* [Valerie Belova](https://github.com/valbelova)
* Dhaval Heruwala
* Mike Mocarski
* [Patrick Gidich](https://github.com/gidich)
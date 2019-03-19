Salesforce supports three development models, each places a different focus on the source of truth.

* Org Development Model
  * Source of Truth = **Production Org**
* Change Set Development Model
  * Source of Truth = **Combination of Metadata in the environment and last build of the change set**
* Package Development Model
  * Source of Truth =  **Metadata in the Package Project (VCS)**

For larger and more complex Salesforce development efforts, an approach to support well-established software development best practices is needed and is only supported by the **Package Development Model**. Some of these best practices include modular packages and continuous integration and continuous deployment (CI/CD). Guidance for the support of the Package Development Model will be explored in this wiki.

# Resources

Trailhead Modules:
* [Org Developement Model](https://trailhead.salesforce.com/en/content/learn/modules/org-development-model)
* [Change Set Development Model](https://trailhead.salesforce.com/en/content/learn/modules/declarative-change-set-development)
* [Package Development Model](https://trailhead.salesforce.com/en/content/learn/modules/sfdx_dev_model)
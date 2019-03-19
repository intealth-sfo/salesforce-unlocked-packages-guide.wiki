# Introduction

Unlocked Packages unlock the ability to divide a Salesforce org into components that can be versioned and deployed independently. Unlocked packages include metadata (both code and configuration).

> Unlocked Packages enable "Source Code as the Source of Truth"

There is a balance that needs to be defined between making package sizes small enough that changes can move quickly through the development process, but not so small that any change requires multiple packages to need to change.

The following guidance details an approach to structuring packages in a manner that best strikes this balance.

## Package Categorization

***Breaking up your "Happy Soup"***

The following provides guidance on how to organize the org into SFDX Packages:

### "Base" packages
Base packages can be thought of as holding custom objects, and provide data that other packages may depend on. It's important to know that packages can have dependencies, so common functionality should be pushed downwards into these base packages to promote reuse.
* Common interfaces
* Responsible for standard Salesforce SObjects
* Focused on holding all the object-level metadata
* UI Libraries (including common Lightning Components)

### Custom Packages
These represent the edges of functionality in the org, and other packages should not reference these as dependencies. Custom packages will often rely on one or more **Base Packages**.

## Package Decomposition



### Breaking Down Metadata Across Objects
* A group of related code and customization
* Can be tested independently from other components in your org
* Able to be released independently
* Source components can only live In one project at a time

**Things that don't work**
* Shared metadata
* Shared Objects
Use dependencies instead



***
For Questions and Collaboration: [Chatter Page](https://success.salesforce.com/ProfileView?u=0053A00000EDjmFQAT)

# Resources

Salesforce Trailhead:
* [Quick Start: Unlocked Packages](https://trailhead.salesforce.com/en/content/learn/projects/quick-start-unlocked-packages)

-- Valerie Belova
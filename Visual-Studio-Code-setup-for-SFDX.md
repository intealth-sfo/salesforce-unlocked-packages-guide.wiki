# Why

Visual Studio Code is the preferred editor for editing code with SFDX. Visual Studio Code is a free editor and offers many plugins.

When working with SFDX you'll do development in a Scratch Org which is an empty Salesforce Environment, unlike a sandbox, the Scratch Org will have no data in it, so you'll want to script that in. 

Visual Studio Code will be used by both developers and QA staff.

# Configuration
1. Setup [Dev Hub](https://developer.salesforce.com/docs/atlas.en-us.216.0.sfdx_setup.meta/sfdx_setup/sfdx_setup_enable_devhub.htm) and G2P in your Salesforce edition
   1. Navigate to Setup > Settings > Development > Dev Hub
   1. Move the slider to enable Dev Hub and G2P Packaging
1. Download and Install Visual Studio Code
   * https://code.visualstudio.com/download
1. Install the official [Salesforce Extension Pack](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode#overview) into Visual Studio Code.
1.  From a command prompt in Visual Studio Code issue `sfdx force:auth:web:login` to log into the Dev Hub using the CLI, which will authorize you to create scratch orgs. 


# Resources


**Note:** A good template to use when making a project from scratch: https://github.com/sfdx-isv/sfdx-falcon-template

* [Salesforce Visual Studio Code Extensions Home Page](https://developer.salesforce.com/tools/extension_vscode)

-- Valerie Belova
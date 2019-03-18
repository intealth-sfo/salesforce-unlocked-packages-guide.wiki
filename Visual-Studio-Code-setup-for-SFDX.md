# Why

Visual Studio Code is the preferred editor for editing code with SFDX. Visual Studio Code is a free editor and offers many plugins. 

Visual Studio Code will be used by both developers and QA staff.

# Configuration
1. Setup [Dev Hub](https://developer.salesforce.com/docs/atlas.en-us.216.0.sfdx_setup.meta/sfdx_setup/sfdx_setup_enable_devhub.htm) and G2P in your Salesforce edition
   1. Navigate to Setup > Settings > Development > Dev Hub
   1. Move the slider to enable Dev Hub and G2P Packaging
1. Download and Install Visual Studio Code
   * https://code.visualstudio.com/download
1. One it has been installed, and setup, navigate to Extensions and download and install the official [Salesforce Extension Pack](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode#overview).
1. Log into the Dev Hub using the CLI, so you’re authorized to create scratch orgs. You can use `sfdx force:auth:web:login` to log in to various orgs


# Resources


**Note:** A good template to use when making a project from scratch: https://github.com/sfdx-isv/sfdx-falcon-template

* [Salesforce Visual Studio Code Extensions Home Page](https://developer.salesforce.com/tools/extension_vscode)

-- Valerie Belova
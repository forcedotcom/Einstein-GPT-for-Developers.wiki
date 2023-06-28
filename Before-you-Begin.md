## User Permissions
For the pilot, Einstein GPT for Developers perms are activated for you in a given Sandbox org or Dev Hub org and your team has been added to a customer GitHub repository. This is the repo from where you can download the latest version of the Einstein GPT for Developers extension, and where you can give us feedback in the form of GitHub issues. If you’re seeing this, your GitHub team has been added to the repo.

## Install Visual Studio Code
Skip this section if you already have Visual Studio Code installed on your desktop. If not, go to [code.visualstudio.com](https://code.visualstudio.com/), follow the instructions for your operating system and install VS Code.

**NOTE**: VS Code releases a new version each month with new features and important bug fixes. You must be on VS Code Version 1.76 or higher to run the Einstein GPT for Developers extension. You can manually check for updates from **Help** **> Check for Updates** on Linux and Windows or **Code > Check for Updates** on macOS.

## Install Salesforce CLI
Skip this section if you already have Salesforce CLI installed on your desktop. If not, go to [Salesforce CLI](https://developer.salesforce.com/tools/sfdxcli), follow the instructions for your operating system and install Salesforce CLI.

## Install Einstein GPT for Developers Extensions
Einstein GPT for Developers can be downloaded as three VS Code extension files, available from a private GitHub repository. If you’re seeing this, your GitHub team has been added to the repo. During this pilot, you can download the latest versions of these extensions from [here](https://github.com/forcedotcom/Einstein-GPT-for-Developers/releases/latest). 

Download and install all 3 of these files:

`* salesforcedx-einstein-gpt-<version>.vsix `

`* salesforcedx-vscode-core-<version>.vsix and`

`* salesforcedx-vscode-apex-<version>.vsix`


**Note**: If you don’t have a GitHub account, it’s easy (and free) to [sign up for one](https://github.com/join?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home).

To install the extensions:

1. Launch Visual Studio Code.
2. Run the **Install from VSIX…** command in the Extensions view command dropdown, or the **Extensions: Install from VSIX** command in the Command Palette and install each .vsix file.

<img width="1349" alt="install_from_vsix_1" src="https://github.com/forcedotcom/Einstein-GPT-for-Developers/assets/57969266/7b90e767-3750-40dd-8fed-c70f49781893">



<img width="1349" alt="install_from_vsix" src="https://github.com/forcedotcom/Einstein-GPT-for-Developers/assets/57969266/2995b772-99ea-4f7f-8b36-4c2fe21fe746">

## Project Setup
Einstein GPT for Developers tool is run in the context of a Salesforce org, in Salesforce DX project. To use this tool: 

1. Open an existing Salesforce DX project in VS Code [or set up a new project](https://docs.google.com/document/d/1vIDx5d6COEdqW-cT1-OL79G4wga0UazcmqmIhRM49b0/edit#heading=h.nq5m8jj9zim1).

2. Run the **SFDX: Authorize an Org** command to connect to a Salesforce sandbox org or scratch org. You’ll be working on Einstein GPT for Developers within this environment. 

If you are using scratch orgs, activate Einstein GPT for Developers by turning on an add-on scratch org feature:

Edit and save the `config/project-scratch-def.json` file in your DX project to add the “`EinsteinGPTForDevelopers`” feature to your existing feature list. 

For example:
`{`

`"orgName": "Acme Company",`

`"edition": "Developer",`

`"features":[“Communities”, “ServiceCloud”, "**EinsteinGPTForDevelopers**"]`

`}`

## Show Einstein GPT Feedback Console View
Before you start Apex code generation, run View: Show GPT Prompt History from the Command Palette  to open the Feedback console. Once opened, you can view a running history of your prompts and associated responses. Use 👍, 👎and comments for each response to provide us feedback about the quality of the generated code. Your feedback during this pilot is key to helping us improve our product.


<img width="1389" alt="feedback" src="https://github.com/forcedotcom/Einstein-GPT-for-Developers/assets/57969266/e7dbdb03-5abd-45ed-bd74-337146929a6f">

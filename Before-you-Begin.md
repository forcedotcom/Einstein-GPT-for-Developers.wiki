## User Permissions
For the pilot, Einstein GPT for Developers permissions are activated for you in a given sandbox or Dev Hub org. Your team has been added to this GitHub repository, which is where you can download the latest version of the Einstein GPT for Developers extension, and where you can give us feedback through Github Issues and Discussions.

## Install Visual Studio Code
Skip this section if you already have Visual Studio Code installed on your desktop. If not, go to [code.visualstudio.com](https://code.visualstudio.com/), follow the instructions for your operating system, and install VS Code.

**NOTE:** VS Code releases a new version each month with new features and important bug fixes. You must be on VS Code Version 1.76 or higher to run the Einstein GPT for Developers extension. You can manually check for updates from **Help** **> Check for Updates** on Linux and Windows or **Code > Check for Updates** on macOS.

## Install Salesforce CLI
Skip this section if you already have Salesforce CLI installed on your desktop. If not, go to [Salesforce CLI](https://developer.salesforce.com/tools/sfdxcli), follow the instructions for your operating system and install Salesforce CLI.

## Install Einstein GPT for Developers Extensions
Einstein GPT for Developers can be downloaded as three VS Code extension files, available from this private GitHub repository. If you see this repo, your GitHub team has been added to it. During this pilot, you can download the latest versions of these extensions from [this GitHub repo](https://github.com/forcedotcom/Einstein-GPT-for-Developers/releases/latest). To see the vsixes, scroll down to **Assets**.

Download and install these three files.

`* salesforcedx-vscode-core-<version>.vsix`

`* salesforcedx-vscode-apex-<version>.vsix` and

`* salesforcedx-einstein-gpt-<version>.vsix `

**Note:** If you don’t have a GitHub account, it’s easy (and free) to [sign up for one](https://github.com/join?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home).

To install the extensions:

1. Launch Visual Studio Code.
2. Run the **Install from VSIX…** command in the Extensions view command dropdown, or run the **Extensions: Install from VSIX** command in the Command Palette, and install each .vsix file.

![vsix command location](https://github.com/forcedotcom/Einstein-GPT-for-Developers/blob/main/images/install_from_vsix_1.png)

![vsix command location](https://github.com/forcedotcom/Einstein-GPT-for-Developers/blob/main/images/install_from_vsix.png)


3. Confirm that the extension is installed.

![vsix command location](https://github.com/forcedotcom/Einstein-GPT-for-Developers/blob/main/images/installed_from_vsix.png)


**Note:** To get the best performance from the pilot version of the Einstein GPT for Developers extension, we recommend that you uninstall the Salesforce Extension Pack. This will improve extension performance and improve latency issues that you might otherwise encounter.



## Project Setup
The Einstein GPT for Developers tool is run in the context of a Salesforce org, in Salesforce DX project. To use this tool: 

1. Go to **File** > **Open Folder** in the menu and open an existing Salesforce DX project in VS Code, [or set up a new project](https://github.com/forcedotcom/Einstein-GPT-for-Developers/wiki/Create-a-New-Salesforce-DX-Project-for-GPT-Development).

2. Run the **SFDX: Authorize an Org** command to connect to a Salesforce sandbox org or scratch org. You work on Einstein GPT for Developers in this environment. 

If you're using scratch orgs, activate Einstein GPT for Developers by turning on an add-on scratch org feature.

Edit and save the `config/project-scratch-def.json` file in your DX project to add the “`EinsteinGPTForDevelopers`” feature to your existing feature list. 

For example:
`{`

`"orgName": "Acme Company",`

`"edition": "Developer",`

`"features":[“Communities”, “ServiceCloud”, "EinsteinGPTForDevelopers"]`

`}`

## Show Einstein GPT Feedback Console View
Run **SFDX: Show GPT Prompt History** from the Command Palette to open the Feedback console. When opened, you can view a running history of your prompts and associated responses. Use 👍, 👎, and comments for each response to provide us feedback about the quality of the generated code. Your feedback during this pilot is key to helping us improve AI model quality and overall product.


![feedback panel](https://github.com/forcedotcom/Einstein-GPT-for-Developers/blob/main/images/feedback.png)

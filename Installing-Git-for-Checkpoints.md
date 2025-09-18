# Installing Git for Checkpoints

Dev Agent uses Git under the hood to create checkpoints of your workspace throughout tasks. Every time Dev Agent makes changes to your files, it automatically creates a Git commit, allowing you to track and revert changes if needed. Follow the instructions below to install Git for your operating system.

## macOS
If you don't have Homebrew installed, [install it first](https://brew.sh/)
Install Git using Homebrew:
brew install git
Quit and re-open VSCode. Dev Agent will automatically detect Git and enable checkpoints.
## Windows
Download and run the official Git installer from [git-scm.com](https://git-scm.com/downloads/win)
Quit and re-open VSCode. Dev Agent will automatically detect Git and enable checkpoints.
## Linux
### Ubuntu/Debian
Open Terminal and update your package index:
sudo apt update
Install Git:
sudo apt install git
Quit and re-open VSCode. Dev Agent will automatically detect Git and enable checkpoints.
## Support
If you've followed these steps and are still experiencing problems, please:

Check the [Agentforce for Developers GitHub Issues](https://github.com/forcedotcom/Einstein-GPT-for-Developers/issues) to see if others have reported similar problems
If not, create a new issue with details about your operating system, VSCode/Cursor version, and the steps you've tried.
### How to add to Agentforce Vibes safe commands

👉 Reference: [Set Up Agentforce Vibes Extension | Agentforce Vibes Extension | Salesforce Developers](https://developer.salesforce.com/docs/platform/einstein-for-devs/guide/einstein-setup.html#add-to-agentforce-vibes-safe-commands)

Agentforce Vibes safe commands are a list of commands that can be automatically run by the Agent without prompting user for approval. The list of safe commands are user controlled. Be cautious of prompt injection or other security risks before adding commands to this list. 

#### How it works
- Every safe command should be added as a separate line to the `a4d_safe_commands` file.
- Lines starting with `#` are ignored as comments.
- An exact string match is performed with the commands in the `a4d_safe_commands` file. 
  - User will be prompted to approve if the exact match fails. 
  - We will continue to make enhancements to this approach in our future releases.

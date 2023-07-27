
**What is Einstein GPT for Developers?**

Einstein GPT for Developers is an AI-assisted tooling that is available as an easy-to-install VS Code extension built using Einstein GPT, Salesforce’s secure, custom AI model.

**What data has Einstein GPT for Developers been trained on?**

Einstein GPT for Developers uses Salesforce’s trusted generative AI, CodeGen, to assist you through Salesforce development. CodeGen uses expertise that’s learned from anonymized code patterns.

**Where can I learn more about Einstein GPT for Developers Privacy and Data Protection?**

See [Salesforce’s Trusted AI](https://www.salesforceairesearch.com/trusted-ai).

**I'm unable to use the Einstein GPT for Developers extension in the IDE**

Make sure that you followed the [Install Einstein GPT for Developers Extensions](https://github.com/forcedotcom/Einstein-GPT-for-Developers/wiki/Before-you-Begin#install-einstein-gpt-for-developers-extensions). If you still need help, log an [issue](https://github.com/forcedotcom/Einstein-GPT-for-Developers/issues). 

**Will my code ever be shared outside of my development environment?**

In short, no! Salesforce treats your code as confidential information under your Main Service Agreement (MSA) and doesn't disclose it to other Salesforce customers or anyone outside of Salesforce. Your code and entity schema may be used to improve Einstein GPT for Developers and train CodeGen. Due to the nature of machine learning, Einstein GPT for Devs can generate output that resembles code that was used to train the model.

**I still have some security concerns, what if my code contains proprietary info?**

Before using any code to label or build models, the research team scrubs all personally identifiable information (PII) and secrets info from the code. This information includes names, company names, phone numbers, address, and hard-coded API tokens. The data is encrypted at rest using customer-managed encryption keys. For more information see [Customer-managed encryption keys (CMEK)](https://cloud.google.com/kms/docs/cmek). We also ensure that only Salesforce employees handle your code, and not contractors.
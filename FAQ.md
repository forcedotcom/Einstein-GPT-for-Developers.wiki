
**What is Einstein GPT for Developers?**

Einstein GPT for Developers is an AI assisted tooling that is available as an easy-to-install VS Code extension built using Einstein GPT, Salesforce’s secure, custom AI model.

**What data has Einstein GPT for Developers been trained on?**

Einstein GPT for Developers uses Salesforce's trusted, generative AI, CodeGen, to assist you through Salesforce development using expertise that’s learned from anonymized code patterns.

**Where can I learn more about Einstein GPT for Developers Privacy and Data Protection?**

Great Question! Please see [Salesforce’s Trusted AI](https://www.salesforceairesearch.com/trusted-ai) for more information.

**I am unable to use the Einstein GPT for Developers extension in the IDE**

Make sure you followed the [Install Einstein GPT for Developers Extensions](https://docs.google.com/document/d/1vIDx5d6COEdqW-cT1-OL79G4wga0UazcmqmIhRM49b0/edit#heading=h.o6puyj63rdm3). Log an [issue](https://github.com/forcedotcom/Einstein-GPT-for-Developers/issues) if you still need help. 

**Will my code ever be shared outside of my development environment?**

In short, no! Salesforce treats your code as Confidential Information under your MSA and won’t disclose it to other Salesforce customers or outside of Salesforce. We’ll use your code and entity schema to develop and train Einstein GPT for Developers. Due to the nature of machine learning, Einstein GPT for Devs might generate output that resembles code used to train the model.

**I still have some security concerns, what if my code contains proprietary info?**

Before using any code to label or build models, the research team scrubs all PII and secrets info from the code. This includes names, company names, phone numbers, address, hard-coded API tokens etc. The data is encrypted at rest using customer-managed encryption keys -[ more info here](https://cloud.google.com/kms/docs/cmek). We also ensure that only Salesforce employees and not contractors handle your code.
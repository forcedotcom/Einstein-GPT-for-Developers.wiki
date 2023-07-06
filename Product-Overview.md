Einstein GPT for Developers is an AI-powered developer tool that is available as an easy-to-install VS Code extension built using Einstein GPT, Salesforce’s secure, custom AI model. Use the tool to enhance developer productivity by quickly generating code using natural language instructions.


Einstein GPT for Developers uses Salesforce’s trusted, generative AI, CodeGen, to assist you through Salesforce development using expertise that’s learned from anonymized code patterns. It’s designed to increase productivity and provide helpful assistance for complex coding tasks. 

The long-term goal of AI-assisted tooling is to enforce development best practices by providing just-in-time code completion while improving developer productivity. AI-assisted tooling also makes it easier for new developers to onboard to the Salesforce Platform.

The initial release of this pilot is focused on natural language to Apex code generation. We plan to follow up with LWC code generation and inline code completion in the coming months. In this release, a new command in the VS Code Command Palette generates code from text right inside your editor. This feature, used along with Intellisense, makes Apex development tooling in Visual Studio Code even richer. Familiarity with Visual Studio Code is assumed.

This guide shows you how to set up the Einstein GPT extension in Visual Studio Code, and generate your first lines of code using AI. We’ll also walk you through some sample prompts and responses and share some troubleshooting tips.

## About Trusted Generative AI at Salesforce
Salesforce’s Einstein GPT solutions are designed, developed, and delivered based on five principles for trusted generative AI.

**Accuracy**: We prioritize accuracy, precision, and recall in our models, and we back our model outputs up with explanations and sources whenever possible. We recommend that a human check model output before sharing with end users. 

**Safety**: We work to mitigate bias, toxicity, and harmful outputs in our models using industry-leading techniques. We protect the privacy of personally identifiable information (PII) in our data by adding guardrails around this data. 

**Honesty**: We ensure that the data we use in our models respects data provenance and we have consent to use the data.  

**Empowerment**: Whenever possible, we design models to include human involvement as part of the workflow. 

**Sustainability**: We strive towards building right-sized models that prioritize accuracy and reducing our carbon footprint.  

Learn more at [Salesforce AI Research: Trusted AI](https://www.salesforceairesearch.com/trusted-ai).

## About the CodeGen Model
CodeGen is a powerful language model capable of generating text and code. The release of CodeGen 1.0 as an open-source project in 2022 could generate code in six different programming languages. Since then, the CodeGen model, integrated into DeveloperGPT and FlowGPT, has been re-trained and fine-tuned to address specific Salesforce use cases, including Apex and LWC. This refinement significantly enhances the model’s ability to customize and tailor Salesforce solutions.



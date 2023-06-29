
## Generate Apex Code

Einstein GPT for Developers runs in an Apex file in the VS Code Editor:

1. Open an existing Apex (`.cls`) file or create one by running the **SFDX: Create Apex Class** command from the Command Palette. You can also use the Org Browser to retrieve an Apex class from your org. 
2. Place your cursor on the line in the file where you want the generated code to be placed. 
3. From the Command Palette run **SFDX:Generate Code with Einstein GPT**.
4. For your query enter text that describes the code you want to generate. For example “_Write a method that takes an account as a parameter and returns all contacts associated with that account_”. 
5. **Accept**, **Try Again**, or **Clear** the code that Einstein GPT generates.

You’ve successfully received your first code suggestion, but that's just the beginning! Use our example prompts to exercise your code generation muscle and learn how to get the most out of the generative AI tool. 

**Note**: See [Create a New Salesforce DX Project for GPT Development](https://github.com/forcedotcom/Einstein-GPT-for-Developers/wiki/Create-a-New-Salesforce-DX-Project-for-GPT-Development) if you’d like more information on setting up Einstein GPT in a brand new Salesforce DX project.

## Example Prompts and Responses
Key to quality code generation is prompt writing. Here’s some tips for improved prompt writing and a selection of sample prompts to start you on your generative AI code assistance journey.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-15e24666-7fff-e697-6d52-6c08de1225b6"><div dir="ltr" style="margin-left:0pt;" align="left">

Original Prompt | Improved Prompt</b>
-- | --
write Apex code that sorts the list of contacts | write Apex code that sorts the list of contacts alphabetically by last name
write a method that adds two numbers | write a method that adds two numbers and returns the result
write an apex method that returns fields for an object. | write an apex method that accepts an SObject and returns a list of its fields.
</div>

### Generate Apex code that returns field values for a list of SObjects
**Prompt**:  “Write an apex method that accepts a List of SObjects and a field name and returns a List of the field values“.

**Response**:

```
public List<Object> myMethod(List<SObject> records, String fieldName) {
List<Object> results = new List<Object>();

for (SObject record : records) {
   results.add(record.get(fieldName));
}
   return results;
}

```
### Generate Apex code that creates an @invocableMethod that serializes SObject Input
**Prompt**: “Create an @invocableMethod that JSON serializes each input for. Inputs are SObjects.“

**Response**:
```
@InvocableMethod(label='JSON Serialize Request')
public static List<String> jsonSerialize(List<SObject> inputs) {
List<String> output = new List<String>();
for (SObject input : inputs) {
   output.add(JSON.serialize(input));
}
   return output;
}


```
### Generate Apex code that returns orderItems for a given productName

**Prompt**: “Write an apex method that accepts product name as input and retrieves orderitems filtered on product name”.

**Response**:
```
public List<OrderItem> getOrderItemsByProductName(String productName) {
List<OrderItem> orderItems = [SELECT Description FROM OrderItem WHERE ProductCode = :productName LIMIT 50];
return orderItems;
}

```


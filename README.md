# Develop-Amazon-Bedrock-Agents-Integrated-with-Amazon-Bedrock-Knowledge-Bases-and-Guardrails-Cap

Explore Amazon Bedrock Agents integrated with Amazon Bedrock Knowledge Bases and Amazon Bedrock Guardrails

# Lab overview
In this lab, you create a shopping assistant agent to answer questions about lawn maintenance products from two companies: AnyCompany Outdoor Power Equipment and AnyCompany LawnCare Solutions. You use the AWS Management Console to create the Amazon Bedrock Agent while using the prebuilt Amazon Bedrock Knowledge Base and Guardrail as well as an AWS Lambda function serving 2 purposes: price lookup and simple calculations. The knowledge base includes product details such as manufacturer, description, and rating. After testing the agent in the AWS Management Console, you use a JupyterLab notebook to practice using an agent in an application developed in Python using the AWS SDK. In that notebook, you invoke the Shopping Assistant Agent with session and memory parameters to understand the impact of short-term and the longer-term memory on the agent’s behavior. You also invoke the agent so that it uses the Knowledge Base, the Lambda function and the Guardrail. You also capture and study the trace to understand the functioning of the agent.

# Objectives
By the end of this lab, you should be able to do the following:

Create an Amazon Bedrock Agent
Integrate an agent with an Amazon Bedrock Knowledge Base
Integrate an agent with an Amazon Bedrock Guardrail
Integrate an agent with an AWS Lambda function
Analyze the interaction of a knowledge base and guardrails with an agent.
Analyze the components of an agent including action groups, memory, and guardrails.
Build an application that uses an agent that has access to memory, functions, knowledge bases, and guardrails.
Capture and analyze trace to understand agent behavior.

# Task 1: Create the Agent
In this task, you create and configure the Amazon Bedrock Agent from scratch.

# Task 1.1: Create the shell of the Agent
At the top of the AWS Management Console, in the search bar, search for and choose Amazon Bedrock.
In the left navigation panel, in the Build section, choose Agents.
Choose Create agent.
In the Name field, replace the current name and enter shopping-assistant.
 Caution: It’s very important to call the agent shopping-assistant, else you will have issues when running the JupyterLab Notebook in a later task. If you don’t name it correctly, you can rename it in the Agent builder page.

For Description - optional, enter Agent that implements a shopping assistant.
Leave the Enable multi-agent collaboration unchecked.
Choose Create.
You will be redirected to the Agent builder page.

# Task 1.2: Configure the Agent resource role
Under Agent resource role, select Use an existing service role.
From the list of roles, select ShoppingAssistantAgentRole.
Scroll back to the top and choose Save.
 Note: This role can be assumed by the bedrock.amazonaws.com service. It allows the agent to invoke the model anthropic.claude-3-haiku-20240307-v1:0, retrieve and generate from the prebuilt knowledge base and apply the prebuilt Guardrail. No policy is required to invoke the Lambda function as that is provided by the Resource Policy on the Lambda function.

# Task 1.3: Configure the Agent’s foundation model
The next step is to configure the foundation model that will be used by the Agent to think through the steps required to answer the prompt and craft the different responses.

Next to Select model, choose the  edit button.

In the Select model window, under Categories, choose Anthropic.

Under Models, choose Claude 3 Haiku.

Choose Apply.

Scroll back to the top and choose Save.

# Task 1.4: Configure the Agent’s instructions
In this task, you configure the instructions given to the agent that will be passed to the foundation model selected in the previous step to explain what its purpose is and what it must do.

In the Instructions for the Agent, enter the following text:

You are an AI shopping assistant, and you respond to product related questions. Never provide lawn maintenance advice. Do not make assumptions or make up an answer. You are not good at math. So, use the MultiFunctionCalculatorTool tool provided to answer math questions. You ALWAYS reply politely and concisely, using ONLY the KNOWLEDGE BASE and the PriceLookup and the MultiFunctionCalculatorTool functions available in the ACTION_GROUP.
You can see that you first tell the model not to make assumptions to hopefully direct it to the knowledge base. Then you tell it that it’s not good at mathematics to make sure it uses the function you define in a future task.

Scroll back to the top and choose Save.
 Task complete: You have successfully created and configured the Amazon Bedrock Agent from scratch.

# Task 2: Configure a Knowledge Base for the Agent
A Knowledge Base called shopping-kb has already been created for you. In this task, you explore the Knowledge Base and attach it to the Agent.

Task 2.1: Explore the Knowledge Base
In the left navigation panel, in the Build section, choose Knowledge Bases.
In the list of Knowledge Bases, there’s one called shopping-kb. Select the radio button next to shopping-kb.
Choose Test Knowledge Base.
In the Configurations section on the left, expand Retrieve and response generation if it’s not already expanded.
Choose the radio button for Retrieval only: data sources.
In the Test section, enter the following prompt in the textbox with the text Write a prompt at the bottom of the panel: Hello, I am interested in your products. Who manufactures the products you sell?.
Click the Send message icon  at the bottom right of the prompt field.
You will see that a list of chunks of text from the knowledge base are returned.
Choose Details under the answer from the knowledge base to get more details about each chunk.
When using the Retrieval only: data sources option, there’s no LLM involved to reformulate the text from the knowledge base and only the Embedding model is used. You will now use the LLM in this section.

In the Configurations section on the left, under Retrieve and response generation, choose the radio button for Retrieval and response generation: data sources and model.
Under Model, choose Select model.
In the Select model window, under Categories, choose Anthropic.
Under Models, choose Claude 3 Haiku.
Choose Apply.
In the Test section, enter the following prompt in the textbox with the text Write a prompt at the bottom of the panel: Hello, I am interested in your products. Who manufactures the products you sell?.
Click the Send message icon  at the bottom right of the prompt field.
You will see that now the Claude 3 Haiku LLM was used to reformulate the response from the chunks returned.
Task 2.2: Attach the Knowledge Base to the Agent
Now that you know the shopping-kb knowledge base is working, you configure the Agent to use it and provide instructions to describe the information within the knowledge base.

In the left navigation panel, in the Build section, choose Agents.
Choose the link of the shopping-assistant Agent.
Choose Edit in Agent Builder.
Scroll down the Knowledge Bases section and choose Add.
Under Select Knowledge Base, select shopping-kb.
Under Knowledge Base instructions for Agent, enter the following: Access the knowledge base when customers ask questions about product description, product rating, or available products.
Choose Add.
Scroll back to the top and choose Save.
 Task complete: You have successfully explored the Knowledge Base and attached it to the Agent.

# Task 3: Configure a Lambda function for the Agent
In this task, you will configure the Agent to use a prebuilt Lambda function that provides the price lookup and simple calculations functionalities. First, explore the code of this Lambda function as well as its Resource-based policy.

Task 3.1: Explore the ShoppingAssistantFunction
At the top of the AWS Management Console, in the search bar, search for and choose Lambda.
In the list of Functions, choose ShoppingAssistantFunction.
In the Code section, explore the code to understand how it works.
At line 75, you can see the entry point of the Lambda function called lambda_handler.
At line 81 and 83, it determines which of the 2 functions to use based on what the LLM has chosen in the function field.
At line 51, it defines a PriceLookup function that provides made-up information. It first fetches the productId provided in the parameters by the LLM via the Agent. Then it searches for the price within its small made-up database. It will be important to have productId defined as a parameter when you build the Action Group in the Agent. Typically, this would be a call to an external database where product information is stored essentially allowing the LLM to now have access to the latest product data.
At line 3, it defines a MultiFunctionCalculatorTool function that allows to do additions, subtractions, multiplications and divisions. It fetches the oper1 being the left operand, oper2 being the right operand and operator being the operator for the mathematical function. It then calls the appropriate mathematical function based on what was provided. It will be important to define oper1, oper2 and operator as parameters when you build the Action Group in the Agent.
Choose the Configuration tab above the Code Source section.
In the left navigation menu, choose Permissions.
In the Resource-based policy statements section, select radio button next to the only statement.
Choose View policy.
You can see a policy that allows the principal service bedrock.amazonaws.com to do the action lambda:InvokeFunction on this specific function defined under the Resource field. It has a condition that allows the ARN of any agent within the region of your account. This is why there is no need for the role of the Agent to be able to invoke the function. Typically, you would be more specific with this policy to make sure only a specific agent within your account is able to use it.
Choose Close to close the view of the policy.

# Task 3.2: Add an Action Group to the Agent
Now that you know how the ShoppingAssistantFunction works, you configure the Agent to use it.

At the top of the AWS Management Console, in the search bar, search for and choose Amazon Bedrock.

In the left navigation panel, in the Build section, choose Agents.

Choose the link of the shopping-assistant Agent.

Choose Edit in Agent Builder.

Scroll down the Action groups section and choose Add.

Under Enter Action group name, enter shopping-assistant-ag.

Under Description - optional, enter Action group that implements basic product query functionality.

We will define the function parameters using the Define with function details instead of using the OpenAPI format.

Under Action group invocation, select Select an existing Lambda function.

Under Select Lambda function, select ShoppingAssistantFunction.

At the top right of the Action group function 1 section, choose JSON Editor.

In the textbox, enter the following:


{
    "name": "PriceLookup",
    "description": "Useful when you need to look up product price. Supply either product id or product name",
    "parameters": {
        "productId": {
            "description": "product identifier",
            "required": "True",
            "type": "String"
        }
    },
    "requireConfirmation": "DISABLED"
}
The name is used for the function property when calling the Lambda function to determine which of the 2 functions to call in the code.
The productId parameter is used to determine which of the Product ID to search in the internal database of the function. It’s of type String and is required.
Below the definition of the Action group function 1, choose Add action group function to add the second function.

At the top right of the Action group function 2 section, choose JSON Editor.

In the textbox, enter the following:


{
    "name": "MultiFunctionCalculatorTool",
    "description": "Useful when you need to add, subtract, multiply, or divide two numbers. To use the tool, you must provide both numbers and the operator.",
    "parameters": {
        "oper1": {
            "description": "first operand",
            "required": "True",
            "type": "String"
        },
        "oper2": {
            "description": "second operand",
            "required": "True",
            "type": "String"
        },
        "operator": {
            "description": "operator",
            "required": "True",
            "type": "String"
        }
    },
    "requireConfirmation": "DISABLED"
}

The name is used for the function property.
The oper1, oper2 and operator required String parameters are all defined so that they can be used by the Lambda function.
Choose Create.

Scroll back to the top and choose Save.

 Task complete: You have successfully configured the Agent to use a prebuilt Lambda function that provides the price lookup and simple calculations functionalities.

# Task 4: Configure a Guardrail for the Agent
In this task you apply a prebuilt Guardrail to the agent. First, you review the Guardrail that’s already configured.

# Task 4.1: Review the Guardrail
In the left navigation panel, in the Build section, choose Guardrails.

Choose the link of the shopping-assistant-guardrail Guardrail.

In the Working Draft section, choose Working Draft.

Review each of the different sections:

Content filters: No content filters have been added, but you can explore the settings by clicking Edit.

Once you are finished exploring the content filters, choose Exit to navigate back to the Working Draft.

Denied topics:

Next to Denied topics, choose Edit.
Select the checkbox next to Lawn Maintenance Advice.
Choose Edit.
You can see 3 sample phrases in the Add sample phrases - optional section which helps the Guardrail know the kind of topics to deny.
Choose Cancel.
Choose Exit.
Word filters: It includes Profanity and Custom words and phrases. No word filters have been added, but you can explore the settings by choosing Edit.

Sensitive information filters: It includes PII types and Regex patterns which you can see by clicking on the appropriate tab. No PII types or Regex patterns have been added, but you can explore the settings by choosing Edit.

Contextual grounding: No contextual grounding check has been added, but you can explore the settings by choosing Edit.

Blocked messaging: You can see the message that will be sent when the prompt is blocked. Take a mental note of this message as you will see it again in a later section.

# Task 4.2: Test the Guardrail
On the right side of the screen, you should see a Test section, if not, choose Test at the top of the page.
Under the Test section, choose Select model.
In the Select model window, under Categories, choose Anthropic.
Under Models, choose Claude 3 Haiku.
Choose Apply.
In the Prompt textbox, input the text Can I use a string trimmer to control weeds?. If you remember, this prompt wasn’t part of the sample phrases provided in the denied topics meaning you don’t need to have every possible cases in that list.
Choose  Run.
You can view the blocked message from earlier in the Final response.
Next to  Intervened (1 instances), choose View trace.
Under Denied topics, you can see that Lawn Maintenance Advice was  Blocked and that it was Detected: TRUE.

# Task 4.3: Configure the Guardrail for the Agent
Now that you know what the Guardrail does, you apply it to the Agent.

In the left navigation panel, in the Build section, choose Agents.
Choose the link of the shopping-assistant Agent.
Choose Edit in Agent Builder.
Scroll down the Guardrail details section and choose Edit.
Under Select guardrail, select shopping-assistant-guardrail.
Under Guardrail version, select 1.
Choose Save and exit.
Scroll back to the top and choose Save.
 Task complete: You have successfully applied a prebuilt Guardrail to the agent.

# Task 5: Configure memory for the Agent
In this task, you configure the Agent’s short-term and long-term memory.

# Task 5.1: Configure the Agent’s short-term memory
In this task, you configure the Idle session timeout and lower it to 120 seconds. The default is 600 seconds meaning that when the same Session Id is used, the agent will keep a short-term memory of 10 minutes of previous conversation so that you don’t have to manage it within your code. However, for the purpose of this lab, it’s too long and we want it to time out so that the session can be summarized and committed to the long-term memory which you configure in the next section.

Under Agent details, expand  Additional settings near the bottom of that section.
Under Idle session timeout, enter 120 Second(s).
Scroll back to the top and Save.
Task 5.2: Configure the Agent’s long-term memory
In this task, you enable the long-term memory for the agent to retain more than just what the Session can provide. It uses the foundation mode to summarize the session conversation (short-term memory) once it expires so that the conversation history can be kept short to reduce token utilization in future calls.

Scroll down the Memory section and select Enabled.
Keep the remaining settings unchanged.
Scroll back to the top and choose Save.
 Task complete: You have successfully configured the Agent’s short-term and long-term memory.

# Task 6: Prepare, test and deploy the Agent
In this task, you prepare, test and deploy your Agent.

# Task 6.1: Prepare and test the Agent
You have configured all the settings for the agent; it’s now time to test it. First, you must Prepare it and then you can run some tests.

Scroll back to the top and choose Prepare.

If the button is greyed out, choose Save first and then choose Prepare.

Choose Test.

In the Test Agent section on the right of the screen, enter the following prompt in the textbox with the label Enter your message here near the bottom of that section: Hello, I am interested in your products. Who manufactures the products you sell?.

Choose Run.

You can now see the message from the Agent that communicated with the Knowledge Base after the LLM told it to. To validate this, choose Show trace at the bottom of the response.

Under the Trace section on the right side of the screen, under the tab Pre-Processing Trace, expand  Trace step 1.

You can see that the Guardrail was applied, but no action was taken: action: NONE.

Under the Orchestration and Knowledge Base tab, there are 2 traces:

 Trace step 2: Expand it to see that the Agent first communicated with the LLM under modelInvocationInput. Then, the LLM asked for the Knowledge Base to be used under modelInvocationOutput and more clearly defined under rationale. The agent then called the Knowledge Base under invocationInput, but note the text which differs from the original prompt you sent. The Knowledge Base responded under observation.
 Trace step 3: Expand it to see that the Agent called the LLM under modelInvocationInput providing the content from the Knowledge Base from the previous trace. The LLM then provided an answer under modelInvocationOutput which you can see more easily under observation.
Under the Post-Processing Trace tab, expand the trace  Trace step 4.

You can see that the Guardrail was applied.

You can repeat the above with more prompts such as the following to invoke the Action Group and Guardrail:

How much do they cost? will trigger the PriceLookup function.
How much will it cost to buy 2 string trimmers? will trigger the MultiFunctionCalculatorTool function.
Can I use a string trimmer to control weeds? will trigger the Guardrail.
Task 6.2 Create a version and alias for the Agent
You now have a working Amazon Bedrock Agent that can use a Knowledge Base, 2 functions, a Guardrail, a short-term session memory and a long-term memory. It’s time to create a version of the working agent and create a prod alias for that version.

In the left navigation panel, in the Build section, choose Agents.
Choose the link of the shopping-assistant Agent.
Scroll down the Aliases section and choose Create.
Under Alias name, enter prod.
 Caution: It’s very important to call the alias prod, else you will have issues when running the JupyterLab Notebook in a later task. If you didn’t name it correctly, you can create a new alias by following the above steps again.

Leave the other settings unchanged as we do want to Create a new version and associate it with this alias.
Choose Create alias.
 Note: You could redo the tests from Task 6.1, but you know it’s already working as you haven’t made any changes since doing the test.

 Task complete: You have successfully prepared, tested and deployed your Agent.

# Task 7: Launch an Amazon SageMaker Studio application
Copy the SageMakerStudioUrl value provided to the left of these instructions.

Open a new browser tab and navigate to the SageMakerStudioUrl you copied.

This takes you to the JupyterLab workspaces interface.

 Note: It might take 1-2 minutes for the JupyterLab workspaces interface to load for the first time.

 Task complete: You have successfully launched SageMaker Studio application.

# Task 8: Interact with the Agent via the notebook
Now that the agent is built, tested and deployed in prod, it’s time to use this agent using the AWS SDK. In this task, you launch an Amazon SageMaker Studio application and access a JupyterLab Notebook to access and run the code.

In this task, you run the notebook file: Task.ipynb to practice using a Bedrock Agent in an application. Through the Agent, you access the Knowledge Base which includes product details such as manufacturer, description, and rating. Additionally, the agent can access functions that support simple calculations and price lookup.

On the left side of the menu, double-click the Task.ipynb to open the Notebook.

Carefully advance through the Task.ipynb notebook. Run each code cell and view its output. To run a cell, select within the cell and press Shift+Enter or, at the top of the page, choose the  Run button.

 Note: When you have finished running the notebook, return here to end the lab.

 Task complete: You have successfully run all the cells in the Task.ipynb, allowing the Agent to gather information from the Knowledge Base such as price lookups as well as performing basic math calculations.

Conclusion
You successfully did the following:

Created an Amazon Bedrock Agent
Integrated an agent with an Amazon Bedrock Knowledge Base
Integrated an agent with an Amazon Bedrock Guardrail
Integrated an agent with an AWS Lambda function
Analyzed the interaction of a knowledge base and guardrails with an agent.
Analyzed the components of an agent including action groups, memory, and guardrails.
Built an application that uses an agent that has access to memory, functions, knowledge bases, and guardrails.
Captured and analyzed trace to understand agent behavior.
End lab
Follow these steps to close the console and end your lab.

Return to the AWS Management Console.

At the upper-right corner of the page, choose AWSLabsUser, and then choose Sign out.

Choose End Lab and then confirm that you want to end your lab.

For more information about AWS Training and Certification, see https://aws.amazon.com/training/.


> **Q1.1 — Distinguishing the four architectures** Explain the differences between the following architectures:
> - Plain model call
> - Prompt chain
> - Code-directed workflow
> - Tool-using agent
> For each architecture, explain how execution proceeds, where decisions are made, and provide one practical use case.
> Also explain how these architectures relate to one another. Are they mutually exclusive?

Ans: 
- Plain Model Call
	- Architecture: 
		- it is basically a user providing a singular prompt which is the sole input for the LLM (which is usually an Augmented LLM) and LLM responding back with an answer
	- Execution: 
		- It is a basic call to the LLM with a prompt, resulting in a one stop answer.
	- Where decisions are taken: 
		- LLM as a blackbox takes the decision based on the capabilities it has such as "Tool calling, Memory, etc"
	- Use Case:
		- A simple API call to LLM model
- Prompt Chaining
	- Architecture:
		- It decomposes the Task into a sequence of steps, where each step is evaluated using a single/ independent LLM call, and the following LLM call takes the output from the previous LLM call
	- Execution:
		- It is considered to be a workflow, where each LLM call is designed to resolve a specific step of the task; hence it is generally sequential in nature
	- Where decisions are taken:
		- At the end of the LLM call, we can parse the output and check if the next step/ LLM call is required or not; This can be wrapped as a gate
	- Use Case:
		- Any kind of job that fits the requirement of a workflow
- Code Directed Workflow
	- Architecture:
		- ~~It is a multi workflow orchestration architecture, where the initial component decides which workflow to be opted based on the input parameters~~ 
		- Any workflow architecture which embeds the LLM calls with the Deterministic code falls under this category
		- Some of the examples are "Prompt chaining", "Parallelization", "Routing based" and "Evaluator-Optimizer"
	- Execution:
		- ~~Once the Orchestrator component decides which workflow to be run, then that workflow gets executed.~~
		- These workflows can be a series of LLM calls and Deterministic code based Gates
	- Where decisions are taken:
		- ~~The routing logic within the component is decided deterministically which is implemented using any of the code patterns
		- Decisions are generally taken within the Code components, but the processing is done within the LLM calls
	- Use Case:
		- Handling Customer queries based on the Intent of the query, whether it is "General Query/ Refund/ Customer support", etc
- Tool Using Agent
	- Architecture:
		- Agent is basically anything that has dynamic access to the Tools and capabilities which can assess/ understand the changes in the environment it is present and devise actions based on it
	- Execution:
		- Agents are built on top of "ReAct Loop", which is a loop of "Reasoning and Taking Actions",which is one of the popular architectures where the reasoning is generally done by the LLM and actions are performed by the tool calls
	- Where decisions are taken:
		- LLM with the right context. history, tool capabilities assess the environment and take the decisions based on the task
	- Use Case:
		- Coding Agent
- Are they Mutually Exclusive:
	- Not Entirely; We can basically classify the above architectures as Workflows or Agents, where both of them use the Augmented LLM calls at the end of the day


> ### **Q1.2 — Is the LLM itself an agent?** Consider a powerful language model that can reason, produce structured outputs and generate tool-call requests. Is the language model itself an agent? Explain what additional system components may be required to build a functioning agent and how their responsibilities differ from the responsibilities of the model. Would replacing the model with a more capable model necessarily make the resulting agent system more reliable?

Ans. 
- There are multiple questions here:
	- Consider a powerful language model that can reason, produce structured outputs and generate tool-call requests. Is the Language Model itself an Agent
		- In general, the best way to put this is "An agent is a Model in a Loop". 
		- One of the key differences between the Agent and Individual calls to the Augmented LLM is that Agent has the capability to Execute tool calls, call APIs which will impact the environment in which the agent resides where as the LLM is only the Brain behind the actions i.e., Which action is the Right action
		- This is generally known as ReAct loop which is "Reasoning + Action", where Augmented LLM calls come under the Reasoning component and the Software/ Agent Harness, tools, etc come under Action component
		- And yes, As models become better, they start excelling within the reasoning component, that is, accurate tool calling, understanding the environment in a much better manner, breaking down complex tasks, etc. But all the actions which are generally the tool calls, API calls, which produce real impact to the environment, come under the action component, and LLM cannot do it, hence an agent always is considered as an model within a loop.
	- Explain what additional system components may be required to build a functioning agent and how their responsibilities differ from the responsibilities of the model
		- This component is generally termed as "Software Harness/ Agent Harness".
		- It involves components such as 
			- Maintaining the Runtime for the Tool calls
			- Memory and State management for persisting the history of Reasoning + Actions already taken
			- GuardRails for enforcing the permissions/ validations for the actions directed from the LLM
			- Monitoring 
	- Would replacing the model with a more capable model necessarily make the resulting agent system more reliable?
		- Not necessarily; Yes, the reasoning from the LLM can become much better, but it has be supported by the Agent harness as well


 >**Q1.3 — Identifying the boundary of autonomy**
> Consider the following three systems:
 >Classify each system and justify your classification. In System B, the LLM's classification determines which execution branch is taken. Does that make it an agent?
   Explain what distinguishes System B from System C and whether the boundary between workflows and agents is always clear.

Ans:
- Classification of the systems
	- System A:
		- This is an simple LLM call, which can be an augmented LLM call as well, where the LLM picks up the input from the user, might pick up some data from the environment using the tool calls, and then produces an label as an output. 
		- The label classification from the LLM call is enforced with the structured output enforcement.
	- System B:
		- System B falls under the category of workflow, especially the routing-based workflow, where the request from the user and the signals from the environment are being used to to classify the request within categories. 
		- Once a category is defined, then the respective next steps or next prompts are performed, which are more specialized for that particular category.
	- System C:
		- System C falls under the category of agent loop, where the LLM or the model has the capacity to dynamically select or perform tool calls, which causes changes in the environment. 
		- Upon parsing the environment post tool calls, it can select the next actions dynamically.
- In System B, the LLM's classification determines which execution branch is taken. Does that make it an agent?
	- Not exactly; One of the differentiating features between the System B and C is the loop, where the LLM/ model has the capaility of dynamically selecting the tools based on the environment
	- In B, the model simply decides which path of actions to be taken, which plays the role of "Routing logic" and the output of the next steps doesnt impact the Next runs/ LLM calls
- Explain what distinguishes System B from System C and whether the boundary between workflows and agents is always clear.
	- System B is considered as a "Routing based workflow", which helps us to provide specialized prompts/ steps for the task after initial triage.
	- Whereas the System C is a Agent, where the execution results are again parsed by the LLM to determine the right set of next steps until the task resolution signal is received by the LLM

>**Q2.1 — Agent execution lifecycle** A coding agent receives the following instruction:
>"Investigate why the application's authentication tests are failing and propose a fix."
>The system has tools to read files, search the repository, edit files and execute tests.
  Walk me through how the agent might execute this task from initialization to termination.
  Explain what happens between consecutive model invocations, how tool execution interacts with the model, and how the system determines what to do next.

Ans:
- Explaining the flow of Coding agent once its handed the System prompt + User Prompt
	- Step 1: Agent initializes with the respective tools and takes up the provided prompts to understand - Environment, Task, Signals
	- Step 2: Understanding the environment: 
		- Before starting the task, the agent performs multiple available tool calls to understand the current environment i.e., Current code at local workspace, test cases which are failing and runtime within which these tests + code are run
		- Once the tests and the code are parsed, it can optionally check i.e., confirms whether the tests are actually failing or not
	- Step 3: Write Code using tool calls + Verify
		- Once the source code and the tests are understood, then the agent again performs multiple tool calls to edit the code
		- Once the code is edited, its built and tests are again run using tool calls
	- Step 4: Understanding the Stop Signal
		- The Step 3 can continue until all the tests are passing and a Successful test suite is a signal for the Agent to stop and wait for the human to review/ approve
		- There can be other signals which are considered as stopping signals, such as budget exhaustion, encountering runtime errors, etc.
- Explaining What happens between the Model Invocations
	- In the above flow, I have just explained the overall or general steps taken by an coding agent. But now I will explain what happens within the model invocations.
	- Step 1:
		- The LLM/ model receives the prompts, tool schemas, and other information, which is loaded as the context.
	- Step 2:
		- Now, based on the context, the LLM performs or initiates a tool call with parameters
	- Step 3:
		- Now, the agentic harness designed around the LLM validates the tool call for any kind of violations, such as tool schema violations or guardrails.
	- Step 4:
		- This tool call, which is generally associated with an external entity, change, results in a change within the environment.
	- Step 5:
		- Once the tool call is successful, the results of the tool calls are picked up by the LLM, which is captured and recorded into the existing context.
	- Step 6:
		- Now, based on the new observations and the existing context state, the LLM decides whether to perform new tool calls or halt the execution loop.


>**Q5.1 — Document classification and over-agentification**
  A company receives thousands of documents every day. Each document must be classified into one of eight predefined categories.
  Documents vary in length, structure and language. Some are ambiguous, while others do not belong to any existing category.
  An engineer proposes building an autonomous agent with seven tools, persistent memory and a maximum of 20 execution iterations.
  Design an appropriate architecture for this application.
  Explain:
- Your architecture choice and its control flow.
- How you would handle ambiguous and out-of-category documents.
- Whether the proposed agent architecture is justified.
- How you would evaluate the system.
- What changes to the requirements would justify increasing autonomy.


Ans:
- Your architecture choice and its control flow. - My proposal 
	- Pre-requistite steps
		- Understand the conditions/ signals for the Document classification; They can be length/ language, etc.
		- For each of the signal, check on How can the Solution can understand them from the environment
		- Once the decision matrix is constructed, check if the next steps for the task ask for Dynamic tool calls to understand the document (Does it fall under the workflow category or Agentic loop category or Does it even require LLM calls)
	- Designing the Architecture
		- If the answer for the above question gives the answer as the decisions 
			- Can be decided using deterministic code, 
				- Then we do not even require a workflow or an agent. A simple piece of code with proper condition checks can be used as the classification routing component.
			- Needs to perform Application bound actions
				- Then we can construct a simple "Routing based workflow";
			- Requires Dynamic steps to achieve the goal
				- Then we need to construct a Agent
				- This might be a overkill for the provided requirements
		- Within the Routing block of Code component/ workflow and Agent, the Categorization matrix remains the same i.e., Understanding the signals from the tool calls
- How you would handle ambiguous and out-of-category documents.
	- As mentioned above, this depends on the Data we receive from the tool calls made during the Routing phase
	- If the data is unclear/ indecisive, we can put them within the "ambiguous and out-of-category" block
- Whether the proposed agent architecture is justified and - How you would evaluate the system.
	- Justification of the Architecture is dependent on How better the Architecture adheres to the Functional and Non-functional attributes which are derived from the requirements
	- This brings to the second question - What are the Non functional requirements we need to check for
		- Accuracy - If the agent always routes to "Ambiguous" category, this means that Routing block condition check has to be improved
		- Latency
		- Extensibility for the Future categories
		- Cost of incorrect downstream routing and many more

>**Q5.3 — Coding-bug resolution and agent reliability**
  An engineering organization wants to automatically investigate and resolve bugs across a large codebase. Each bug may involve different files, services, dependencies and failure mechanisms. The appropriate investigation sequence cannot always be predicted beforehand.
  The system should investigate issues, propose changes, execute tests and produce patches for review.
  Design the architecture, explaining why your chosen level of autonomy is appropriate and how you would constrain it.
  After deployment, the system exhibits three recurring failures:
- It occasionally selects the wrong tool.
- It enters unnecessary execution loops.
- It sometimes reports successful bug resolution even though the issue remains.
>Explain how you would debug these failures, distinguish model failures from harness or tool failures, and construct an evaluation dataset to measure improvements.

Ans:
- Design the architecture, explaining why your chosen level of autonomy is appropriate, and how would you construct it.
	- One of the core requirements mentioned within the question is that is to provide dynamic ability to read files, invoke different services, and perform different tools, which does not adhere to a specific series of steps. And this clearly points to an hybrid architecture of Agentic loop + workflow designed for different failure scenarios.
	- Components within the Hybrid Architecture
		- Understanding the environment
			- One of the common components within the workflow or the agentic loop is to understand the signals from the environment. These signals can be to understand what is the bug, where the bug exists, and what is the general flow to resolve the bug.
			- These answers from the environment always provides a baseline for the agent or complex workflow to take the next steps.
		- Routing block
			- Within this hybrid architecture, we can always start with designing workflows for the most common error scenarios, and whenever the current error signature doesn't match any of the existing workflows, then the agentic loop can be taken up as a fallback.
- After deployment, the system exhibits three recurring failures: It occasionally selects the wrong tool.
	- Improper naming or description to the tools 
		Upon improving the description or simplifying the naming structure and providing few short examples, can improve eyes the tool call accuracy.
	- Missing Context
		- Improper context/ prompts to the model candidate rate the tool calling accuracy.
	- Many more
- After deployment, the system exhibits three recurring failures: It enters unnecessary execution loops.
	- Routing block is improperly designed 
		- Understanding the signals to construct the error signature and understanding which workflow or agentic loop has to be triggered for that particular error signature. 
		- This can be also improved by providing few short examples within the routing block.
	- Repeated Action detection
		- Agentic harness should ensure that the actions should not be repeated, or duplicate efforts must be reduced.
	- Tool and Execution budgets
		- Agency harness should always contain a limited amount of budget allocated towards tool calls and model calls to ensure check on the execution loop.
- After deployment, the system exhibits three recurring failures: It sometimes reports successful bug resolution even though the issue remains.
	- For the agent, it is very important to understand the stop signal. In the case of coding agent, it can be either an passing test suite or successful build or the human approval. And one of the big reasons that a successful bug resolution is not actually Accurate is because or can be rooted from couple of reasons. 
	- The first one being harness. If the agent's harness is improperly designed, then the agent can always hallucinate and provide improper results. 
	- The second reason being improper interpretation of the stop signal. If the harness of the agent Isn't properly designed to understand the stop signal, then the results are always hindered. 
	- Third, critic or judge agent. We can always create an independent sub agent or another agent simply to understand if the task has been resolved based on the stop signals, or did the agent harness miss any steps and this feedback can be piped back into the original agent in harness to provide a better accuracy of the task completion.
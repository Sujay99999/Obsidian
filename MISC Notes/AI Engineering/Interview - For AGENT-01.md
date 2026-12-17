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
		- A simple ask to the chatgpt/ claude models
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
		- It is a multi workflow orchestration architecture, where the initial component decides which workflow to be opted based on the input parameters 
	- Execution:
		- Once the Orchestrator component decides which workflow to be run, then that workflow gets executed.
	- Where decisions are taken:
		- The routing logic within the component is decided deterministically which is implemented using any of the code patterns
	- Use Case:
		- Handling Customer queries based on the Intent of the query, whether it is "General Query/ Refund/ Customer support", etc
- Tool Using Agent
	- Architecture:
		- Agent is basically anything that has dynamic access to the Tools and capabilities which can assess/ understand the changes in the environment it is present and devise actions based on it
	- Execution:
		- Agents are built on top of "ReAct Loop", which is a loop of "Reasoning and Taking Actions", where the reasoning is generally done by the LLM and actions are performed by the tool calls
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
		- And yes, 
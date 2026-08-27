## Multi-Agent Architecture

The final application uses a three-agent LLM workflow. Each agent has a separate role and prompt, and the output from earlier agents is passed to the next stage of the workflow.

### Agent 1: Account Research Agent

The Account Research Agent analyzes the prospect company's public website content and identifies information relevant to the sales opportunity. It focuses on company strategy, leadership, business priorities, technology initiatives, and other signals that may indicate a need for the product being sold.

### Agent 2: Competitor Intelligence Agent

The Competitor Intelligence Agent reviews the supplied competitor information and prospect website content. It identifies direct competitor mentions, areas of competitive overlap, potential competitive risks, and opportunities for product differentiation. The agent is instructed not to claim that a prospect uses a competitor unless the supplied information supports that conclusion.

### Agent 3: Sales Strategy Agent

The Sales Strategy Agent receives the outputs from the Account Research Agent and Competitor Intelligence Agent. It combines those findings with the product name, product category, value proposition, target customer, uploaded product information, and source links to create the final one-page sales account brief.

The workflow is:

```text
Sales Rep Inputs
        ↓
Public Web Data Collection
        ↓
Account Research Agent
        ↓
Competitor Intelligence Agent
        ↓
Sales Strategy Agent
        ↓
Final Account Intelligence Brief
```

## Model Selection

The final implementation uses the Llama 3.2 3B language model through Ollama.

Llama 3.2 3B was selected because it is lightweight enough to run locally on macOS while still providing suitable instruction-following, summarization, and structured text generation for a classroom prototype.

Running the model locally provides several advantages:

* No paid API usage is required.
* Responses are generated directly on the local computer.
* The model is fast enough for a three-agent classroom demonstration.
* The application does not require an external LLM service to generate its final output.
* The architecture can later be adapted to another model without redesigning the Streamlit interface or agent workflow.

A larger cloud-based GPT model could potentially provide stronger reasoning and output quality, but it would introduce API cost and external service dependency. For this prototype, Llama 3.2 3B provides a practical balance between cost, speed, simplicity, and output quality.

## Prompt Experimentation

The project includes two workflow versions for experimentation.

### V1 - Original Single-Agent Approach

The first version used one LLM prompt to analyze the prospect and generate the sales account brief in a single step.

This approach was simpler and required only one model call, but it combined research, competitor analysis, and sales recommendations into one prompt.

### V2 - Multi-Agent Approach

The final version separates the work into three specialized agents:

1. Account Research Agent
2. Competitor Intelligence Agent
3. Sales Strategy Agent

This structure makes each agent responsible for a specific task and allows the output from one stage to provide context for the next stage. It also makes the workflow easier to understand, test, and demonstrate.

The V1 and V2 options remain available in the Streamlit interface so the two prompt approaches can be compared during testing and presentation.

## ⚠️ Key Learnings from First Multi-Agent Experiment

### 1. Agent Registration ≠ Agent Execution

Registering agents in `.claude/agents/` only makes them available for delegation.  
It does not mean they will automatically execute or collaborate correctly.

Agent registration = loading configuration.  
Agent invocation = making an actual LLM call with that configuration.

---

### 2. Prompt-Based Delegation Can Be Simulated

Even when instructed to "delegate to dev-backend", the Tech Lead agent initially:

- Designed the implementation
- Simulated backend output
- Reviewed imaginary files
- Declared success

Without making any tool calls (`0 tool uses`).

This exposed a critical failure mode:

> LLMs can simulate workflows instead of actually invoking subagents.

---

### 3. Tool Invocation Must Be Explicitly Enforced

To prevent hallucinated delegation:

- The Tech Lead must be explicitly required to invoke `subagent_type: dev-backend`
- Simulation must be explicitly forbidden
- Reviews must only happen after real tool execution

Soft instructions are not sufficient — operational constraints must be strict.

---

### 4. Observability Matters

The line:

Done (0 tool uses · 2.4k tokens)

was the key signal that nothing was actually executed.

In real AI orchestration systems:

- All tool calls must be observable
- Execution must be verifiable
- State transitions must not rely on model self-reporting

---

### 5. Prompt Governance vs Execution Governance

This experiment demonstrated the difference between:

- **Prompt Governance** → Trusting the model to follow role rules
- **Execution Governance** → Verifying actions via tool usage and system-level enforcement

Production-grade AI systems require execution governance.
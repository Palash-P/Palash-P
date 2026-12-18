![Palash Pingale — AI Engineer and Software Engineer. Retrieval, agents and evaluation.](assets/palash-signal.svg)

I build AI tools for engineers. My favorite question to ask an agent is **“What made you say that?”**

In [OpsAtlas](https://github.com/Palash-P/opsatlas), I can trace an answer back to a passage, check which version of the document it came from, and test when the system should say “I don’t know.”

## You’re on call

> `PAY-503` · A payment request failed. A teammate suggests retrying it immediately. What would you check first?

<details>
<summary><strong>Open the runbook and make the call</strong></summary>

First, check whether retrying the request could charge the customer twice. The error code alone can’t tell you whether the operation is safe to repeat.

1. Check the payment service’s health endpoint.
2. Compare the error spike with recent deployments.
3. Check the downstream gateway and look for an exhausted connection pool.
4. Use the request ID and timestamp to trace the failure in the logs.

This is a fictional incident from my OpsAtlas test set. The evaluation checks whether the answer covers all four steps and cites the right runbook.

[Read the source passage](https://github.com/Palash-P/opsatlas/blob/master/evals/corpus/synthetic_v1/runbooks/payment-errors.md) · [Inspect the evaluation cases](https://github.com/Palash-P/opsatlas/blob/master/evals/datasets/answer_eval_v1.jsonl)

</details>

## What happens after the incident?

| Question | What I built |
| :--- | :--- |
| Have we seen this error before? | [**IncidentIQ**](https://github.com/Palash-P/incidentiq) searches past incidents for similar failures and drafts a postmortem from the logs. |
| Can I look up the fix from my phone? | [**Nexus**](https://github.com/Palash-P/nexus) answers questions with citations from team documents. I built the [Flutter client](https://github.com/Palash-P/nexus_app) too. |
| What should an assistant remember tomorrow? | [**Memory in LLMs**](https://github.com/Palash-P/memory-in-llms) walks through trimming chat history, saving user facts and restoring sessions with PostgreSQL. |

<details>
<summary><strong>Inside my toolkit</strong></summary>

- **AI and retrieval** · LangGraph, Google ADK, Gemini, pgvector, MongoDB Atlas Vector Search
- **Backend** · Python, Django, FastAPI, PostgreSQL, Redis, Celery
- **Mobile** · Flutter, Dart, Firebase. My earlier work includes PlottingWala, VyapariApp, DMFU and Attendsync.

</details>

<details>
<summary><strong>How the ASCII portrait was made</strong></summary>

[My Python script](scripts/generate_portrait.py) turns a photo into rows of characters. Here’s the original animated version.

<img src="generated/portrait.svg" alt="Animated ASCII portrait of Palash Pingale" width="340">

</details>

<br>

<img src="generated/stats.svg" alt="GitHub contributions over the past year" width="760">

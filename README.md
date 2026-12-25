# drug-safety-agent

An LLM agent that answers questions about drug side effects from public FDA data, with a test set that shows how often it is right.

**Status:** just started. Nothing here runs yet. The checklist below shows what works.

## Why

A language model will answer almost any question about a drug, and a wrong answer looks just like a right one. So the test set comes first here. Every question has an answer computed directly from the data, which means accuracy can be measured instead of guessed.

## How it will work

1. **Data.** Side-effect reports and labels from [openFDA](https://open.fda.gov/), plus drug and target data from [Open Targets](https://platform.opentargets.org/), stored in PostgreSQL and served through a FastAPI service.
2. **Test set.** 60 to 100 questions with answers computed by SQL. A model with no tools answers them first, to give a baseline.
3. **Agent.** A LangGraph agent looks things up through an MCP server. One interface covers OpenAI, Anthropic and Gemini models, so the same test runs on each.
4. **Human check.** When the agent matches everyday words to a standard medical term, a person confirms the match before it is used.

## Checklist

- [ ] Load one drug's reports into PostgreSQL
- [ ] First 60 questions, with answers computed by SQL
- [ ] Baseline score for a model with no tools
- [ ] Agent answers with tools, scored on the same questions
- [ ] Same test on all three model providers
- [ ] Test set runs automatically on every push
- [ ] Dashboard for accuracy, response time and cost

## What it will report

- Accuracy with tools and without
- How often an answer contains a number that is not in the data
- Response time, tokens used and cost per correct answer

## Limits

- Side-effect reports do not prove that a drug caused the effect. Anyone can file one, and many have missing details.
- This is not medical advice.
- Standard side-effect terms come from MedDRA, which is licensed. This repository does not include its term list.


# Microsoft-Decision-1 

<p align="center"><img src="https://commandline.microsoft.com/wp-content/uploads/2026/10/introducing-microsoft-decision-1-our-model-for-fast-decision-making-hero.png" alt="Microsoft Decision 1" width="50%" style="box-sizing:border-box;border-right:5px solid #d0d7de;"><img src="https://commandline.microsoft.com/wp-content/uploads/2026/11/microsoft-decision-1-1-is-now-generally-available-for-fast-low-cost-decision-making-hero-2.png" alt="Microsoft Decision 1.1" width="50%"></p>

[Microsoft-Decision-1](https://ai.azure.com/catalog/models/Microsoft-Decision-1) is Microsoft's first decision-scoring model post-trained on Alibaba's open-weight Qwen3.5-9B. 

It's followed by [Microsoft-Decision-1.1](https://commandline.microsoft.com/microsoft-decision-model-ga) that is built on Googles's open-weight Gemma 4 26B-A4B. In the roadmap there're also plans to rebase on other models, including MAI and OpenAI. [Microsoft-Decision-1](https://ai.azure.com/catalog/models/Microsoft-Decision-1) and 
[Microsoft-Decision-1.1](https://ai.azure.com/catalog/models/Microsoft-Decision-1.1) are both available through Foundry. 
 

Unlike a generative large language model (LLM), Microsoft-Decision models don't generate a free-form response or written rationale. It makes a focused judgment about text, JSON, or images and returns a typed, numerical decision. This approach is useful when your application needs a predictable response shape and probabilities that it can threshold or rank. 


### Key model capabilities
- **Calibrated decision scoring:** Returns a calibrated probability score for every supplied answer option.
- **Flexible question formats:** Supports yes/no, multiple-choice, rating, classification, and rubric-based questions.
- **AI and agent evaluation:** Grades AI responses and proposed agent actions against supplied criteria or rubrics.

### Key Use cases
- **AI-output evaluation:** Grade AI-generated responses against a defined rubric or evaluate whether a response is grounded in supplied evidence.
- **Classification and routing:** Classify requests, evaluate relevance, route requests, and triage workflow items.
- **Agent guardrails:** Evaluate proposed agent actions or tool calls before an integrating application permits execution.



### Out of scope use cases
**Microsoft-Decision-1 is not** designed for text generation, open-ended question answering, conversation, translation, or summarization. It is not intended for tasks that do not provide a closed question and a defined set of answer options, or for tasks that require knowledge not present in the input.

**Microsoft-Decision-1 is not** designed or evaluated for use as the sole automated decision-maker in consequential decisions about people. It should not be used as the sole basis for decisions involving credit, employment, housing, insurance, education, healthcare, legal rights, or similarly consequential domains.


### LABS

- [00-azure-setup.md](notebooks/00-az-setup.md)
- [01-intro-lab.ipynb](notebooks/01-intro-lab.ipynb)
- [02-basic-comparisons-lab.ipynb](notebooks/02-basic-comparison-lab.ipynb)
- [03-complex-comparisons-lab.ipynb](notebooks/03-complex-comparisons-lab.ipynb)

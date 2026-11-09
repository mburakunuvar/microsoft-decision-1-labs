
# Microsoft-Decision-1 

<p align="center"><img src="https://commandline.microsoft.com/wp-content/uploads/2026/10/introducing-microsoft-decision-1-our-model-for-fast-decision-making-hero.png" alt="Microsoft Decision 1" width="50%"></p>

[Microsoft-Decision-1](https://ai.azure.com/catalog/models/Microsoft-Decision-1) is a decision-scoring model: given a situation and a question with a fixed set of answer options, it returns a calibrated probability for each option instead of generated text. It is built on Alibaba's open-weight Qwen3.5-9B and post-trained by Microsoft.  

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

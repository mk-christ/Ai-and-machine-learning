# African SLM Tool-Calling Hackathon

## 1. Project Description

This project explores the fine-tuning of a small language model to convert natural-language requests into structured tool calls.

It was developed for the African SLM Tool-Calling Hackathon organized by AI Research Foundations.

The task involves interpreting requests expressed in everyday language and translating them into valid JSON representations of the actions an assistant should perform.

For example, a request to send money should be translated into the appropriate tool name and its associated parameters, such as recipient, amount, currency and provider.

The challenge involves ten tools covering tasks such as:

- Sending money.
- Buying airtime and mobile data.
- Checking account balances.
- Purchasing electricity tokens.
- Reporting power outages.
- Retrieving crop prices.
- Checking weather information.
- Converting currencies.
- Setting reminders.

The main objective is to build a model capable of producing accurate, structurally valid tool calls while respecting the constraints of the request. This includes identifying missing information, handling multiple requested actions and avoiding unsupported assumptions.

### Approach

The project uses Qwen2.5-1.5B-Instruct as the base language model. The implementation uses Quantized Low-Rank Adaptation (QLoRA), combining 4-bit quantization with LoRA adapters to make training more accessible on limited GPU resources.

The training pipeline also incorporates a synthetic data generation component to increase the diversity of training examples.

An additional design consideration is generalization to unseen locations. The validation split is constructed by holding out entire cities , reducing the likelihood that the model simply memorizes locations from the training set.

### What this project covers

- Understanding and normalizing structured tool-calling datasets.
- Designing synthetic training data.
- Prompt engineering for structured JSON generation.
- Fine-tuning an instruction-tuned language model.
- 4-bit quantization and QLoRA.
- LoRA adapter configuration.
- Tokenization and causal language model training.
- Validation on geographically unseen examples.
- Structured output validation and error handling.
- Checkpoint management and training recovery.
- Batch inference and competition submission preparation.

### Skills and competencies developed

This project provides practical experience in:

- Large Language Model (LLM) fine-tuning.
- Parameter-efficient fine-tuning (PEFT).
- Quantization and memory-efficient model training.
- Synthetic dataset generation.
- Structured prediction and JSON generation.
- Tool calling and function-call representations.
- Prompt construction and target masking.
- Hugging Face Transformers and PEFT.
- Experiment management under GPU constraints.
- Building validation and inference pipelines for LLM applications.

## 2. Experimental Environment and Reproducibility

### Dataset

The project uses the hackathon data repository:

https://github.com/aims-ai-research-foundations/airf-slm-tool-calling-hackathon

The main dataset files are:

- `train.jsonl` – Labelled natural-language requests and their expected tool calls.
- `test.jsonl` – Requests and available tools for which predictions must be generated.(https://www.codabench.org/competitions/18354/#/pages-tab)
- `tools.json` – Tool definitions and parameter specifications.

The training data contains approximately 15,000 labelled examples, as described in the notebook. Each example contains a natural-language request, the tools available to the model and the expected structured response.


### Environment and dependencies

Main libraries:

- PyTorch
- Transformers
- PEFT
- Accelerate
- BitsAndBytes
- Hugging Face Datasets
- Hugging Face Hub
- NumPy

The notebook requires a CUDA-enabled GPU. It explicitly checks GPU availability before proceeding.

The experiments are configured to run in a Kaggle environment.



### Reproducing the experiment

1. Enable a CUDA GPU in Kaggle or Google Colab.
2. Install the required dependencies.
3. Load the official hackathon training data and tool definitions.
4. Provide the competition test file.
5. Configure Hugging Face credentials if remote checkpoint storage is required.
6. Run data normalization and validation splitting.
7. Generate and verify synthetic examples.
8. Tokenize the training and validation datasets.
9. Load Qwen2.5-1.5B-Instruct and configure QLoRA.
10. Train the model, save checkpoints and generate predictions.
11. Inspect the prediction diagnostics and prepare the submission archive.

## 3. Conclusion

This project provided hands-on experience with parameter-efficient LLM fine-tuning, synthetic data generation, structured output generation and the engineering considerations involved in building tool-calling systems.

Our approach got the first place with an exact match accuracy metric of 99.42%

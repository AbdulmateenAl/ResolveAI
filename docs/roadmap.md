# ResolveAI learning roadmap

## Goal and learning approach

Build a banking and fintech customer support system that classifies tickets, detects sentiment, predicts priority, routes complaints and drafts responses for agents to review. The project demonstrates the skills of a junior Python developer with applied NLP and ML experience.

The target schedule is ten weeks at one to two hours per day. Spend additional time on any milestone that requires it. Each lesson follows the same cycle: learn a concept, work through a small example, complete an independent exercise, apply it to ResolveAI, review errors, and document what you learned. You will implement the project incrementally with tutor feedback.

Use the [learning journal](learning-journal.md) to track questions and completed checkpoints. Each week finishes with a working deliverable and a Git commit.

## Week 1 — Python and development foundations

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 1.1 | Interpreters, virtual environments, package management, shell, Git | [Set up the project](lessons/01-01-development-environment.md) and write a small complaint program. |
| 1.2 | Variables, built-in collections, functions, modules, classes, type hints and exceptions | Turn complaints into structured records using Python, validate inputs and serialise records to JSON. |
| 1.3 | NumPy arrays, shapes, slicing, matrices, dot products, broadcasting | Represent short complaints numerically and compute similarity manually and with NumPy. |
| 1.4 | Pandas DataFrames, CSVs, filtering, grouping, missing values and duplicates | Load a small complaint CSV, clean it and calculate complaints per category. |

### What Week 1 is about

Week 1 gives you the practical Python foundation needed before we train a model. You will learn how to run a project reliably, represent customer complaints in code, work with numerical data, and inspect a table of tickets. Every lesson uses the same kind of data that ResolveAI will eventually process.

The lessons build on one another:

```text
Development tools → Python records → numerical arrays → cleaned ticket tables
```

By the end of the week, you should be able to take raw complaint information, represent it safely in Python, inspect it with Pandas, and explain the basic numerical operations used later in NLP.

### Lesson 1.1 — Development environment

This lesson explains the tools that allow the project to run consistently.

- An **interpreter** is the program that reads Python code and executes it. You will learn how to identify which Python executable is running, because two interpreters on the same computer can have different versions and installed packages.
- A **virtual environment** is an isolated project folder containing its own Python executable and packages. ResolveAI will use one so that installing a machine-learning library does not unexpectedly affect another project.
- **Package management** means installing and recording libraries such as NumPy, Pandas and Scikit-learn. You will use `python -m pip` and later keep dependencies in a requirements file so another developer can reproduce the setup.
- The **shell** is the text interface used to move through folders, run programs and inspect files. You will practise PowerShell commands and recognise their Linux equivalents because development and deployment commonly use Linux.
- **Git** records the history of your source code. You will initialise a repository, use `.gitignore`, stage selected files, inspect a diff and create your first commit.

The small complaint program is deliberately simple. It stores one complaint, prints it and measures its length. The purpose is to verify that your interpreter, project folder and Git workflow are working before you add application complexity.

**You should be able to explain:** why a virtual environment is useful, how to verify which interpreter is active, why secrets and generated files belong in `.gitignore`, and the difference between staging and committing.

### Lesson 1.2 — Python foundations for ticket records

This lesson turns plain text into structured data that the application can validate and store.

- **Variables** give names to values such as a complaint's text, category or priority.
- **Built-in collections** provide different ways to hold data. A list can hold many tickets, a dictionary can represent one ticket's fields, a tuple can hold a fixed pair of values, and a set can identify unique categories.
- **Functions** group a task into a reusable operation. You will write functions that clean text, validate a priority and build a ticket record.
- **Modules** split related code into files. This keeps validation, models and the program entry point understandable as the project grows.
- **Classes** group data and behaviour when a ticket needs a clear structure. You will compare a small class with a dictionary and learn when each representation is appropriate.
- **Type hints** document expected inputs and outputs, such as `list[dict[str, str]]`. They help readers and development tools find mistakes, while Python still checks important values at runtime only when you add validation.
- **Exceptions** represent invalid or failed operations. You will raise clear errors for an empty complaint or unsupported priority and handle expected errors without hiding programming bugs.
- **JSON serialisation** converts Python data into a text format that APIs and files can exchange. You will save structured complaint records to JSON and load them again.

The exercise ends with a function that accepts a complaint, validates it, assigns fields such as an identifier and status, and returns a predictable record. This is the first small version of the ticket object that the Flask API will use in Week 7.

**You should be able to explain:** when to use a list or dictionary, why validation belongs near the boundary where data enters the program, what a type hint communicates, and why an exception should contain an actionable message.

### Lesson 1.3 — NumPy and numerical thinking

Machine-learning models cannot consume a sentence directly. They operate on numbers arranged in arrays. NumPy gives Python an efficient way to represent and calculate with those arrays.

- An **array** is a collection of values with a fixed data type and one or more dimensions.
- A **shape** describes the size of each dimension. For example, `(3, 4)` means three rows and four columns.
- **Slicing** selects part of an array without writing a separate loop for every value.
- A **matrix** is a two-dimensional array. It can represent several tickets and their numerical features.
- A **dot product** combines two vectors into one score. We will use it to understand a simple similarity calculation.
- **Broadcasting** lets NumPy apply compatible shapes together, such as subtracting one mean value from every column.

You will first calculate the similarity of two short numeric vectors by hand. Then you will perform the same calculation with NumPy and inspect the array's shape and values. The numbers are intentionally small so you can connect the code to the arithmetic.

This is preparation for text vectorisation. Later, TF-IDF and neural-network embeddings will produce much larger arrays, but the ideas of shape, indexing and vector operations remain the same.

**You should be able to explain:** what an array shape means, how a slice selects values, what a dot product calculates, and why vectorised operations are preferable to repetitive Python loops for numerical work.

### Lesson 1.4 — Pandas and ticket tables

Pandas is used to inspect and transform tabular datasets. A customer-support dataset is usually a table in which each row is a complaint and each column describes something about it.

- A **DataFrame** is a labelled table with rows and columns.
- A **CSV** file is a common plain-text format for exchanging table data. You will load one into a DataFrame and inspect its columns and types.
- **Filtering** selects rows that satisfy a condition, such as tickets with missing categories or high priority.
- **Grouping** combines rows by a column, allowing you to count complaints per category or calculate an average value.
- **Missing values** are blank or unknown fields. You will identify them and choose an explicit treatment instead of allowing them to silently become incorrect model input.
- **Duplicates** are repeated records. You will detect them and decide whether they should be removed based on the ticket identifier and text.

The exercise creates a small, imperfect complaint CSV. You will inspect it, clean the data, calculate category counts and save a processed version. This workflow is the beginning of the data pipeline used in Week 2, where we analyse a real NLP dataset.

**You should be able to explain:** the difference between a row and a column, how filtering differs from grouping, why missing values need a documented policy, and how duplicate tickets can distort model training.

### Week 1 completion check

Complete the [Lesson 1.1 environment exercise](lessons/01-01-development-environment.md), then create one small Python script for each of Lessons 1.2–1.4. Keep the input data, output examples and explanations in your learning journal. Do not move to Week 2 until you can answer the following in your own words:

1. How does a virtual environment protect a project's dependencies?
2. How would you represent one ticket and a collection of tickets in Python?
3. What does the shape `(5, 10)` tell you about a NumPy array?
4. How would you find and handle missing categories in a DataFrame?
5. How do the four lessons transform a complaint from raw text into data that a model can eventually use?

**Checkpoint:** Explain how package isolation works, choose appropriate Python data structures and manipulate tabular data independently.

**Deliverable:** A documented Python complaint-processing program and data exploration exercise.

## Week 2 — NLP and data preparation

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 2.1 | Supervised learning, text classification, features, labels, intent and sentiment | Identify inputs and outputs for ticket classification, sentiment and priority tasks. |
| 2.2 | Dataset loading and exploratory analysis | Inspect Banking77's label definitions, text lengths, class frequencies, missing records and duplicates. Explore public complaint text with CFPB. |
| 2.3 | Tokenisation, casing, punctuation, regular expressions, stop words, stemming and lemmatisation | Compare preprocessing strategies on several real sentences, including negation and banking terminology. |
| 2.4 | Annotation design, ambiguous samples, class imbalance and labelling bias | Write priority label guidelines, manually label a small banking complaint set and document ambiguous cases. |
| 2.5 | Training, validation, test sets, stratification and data leakage | Preserve Banking77's official test split, split its training portion for validation with a recorded seed, and check for duplicated text across partitions. |

Datasets:

- [Banking77](https://huggingface.co/datasets/PolyAI/banking77) for intent classification and the three-model benchmark.
- [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) for exploration of financial complaints and priority annotation candidates.
- [TweetEval](https://huggingface.co/datasets/cardiffnlp/tweet_eval) for sentiment model development, supplemented by locally annotated banking examples for domain evaluation.

Record dataset sources, versions, label definitions, and usage terms. Store downloads outside tracked source code and retain reproducible fetching and preprocessing scripts.

**Checkpoint:** Explain why model fitting and preprocessing must avoid the held-out test data. Describe how noisy labels affect the system.

**Deliverable:** Exploratory notebook, data dictionary, annotation guidelines and reproducible preprocessing pipeline.

## Week 3 — Classical machine learning

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 3.1 | Training and inference, fitted parameters, hyperparameters, loss and generalisation | Describe examples of overfitting and establish a majority-class baseline. |
| 3.2 | Bag of Words, CountVectorizer, TF-IDF, n-grams and sparse matrices | Calculate simple term frequency and inverse document frequency by hand, then compare with a vectorizer. |
| 3.3 | Logistic Regression, Naive Bayes and support vector machines | Train a Scikit-learn pipeline using TF-IDF and Logistic Regression. Evaluate alternatives on validation data. |
| 3.4 | Accuracy, precision, recall, macro F1, weighted F1 and confusion matrices | Produce validation metrics and analyse at least ten errors, including frequently confused banking intents. |
| 3.5 | Serialisation, reproducibility and inference | Save the entire fitted pipeline with Joblib, persist its label mapping and configuration, and predict fresh complaints. |

**Checkpoint:** Explain how text is converted to numeric features, why F1 is relevant and how a classifier generalises to unseen input.

**Deliverable:** A trained traditional classifier with an inference script and saved validation report.

## Week 4 — Neural network foundations

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 4.1 | Neurons, weights, biases and activation functions | Calculate a neuron's output manually and implement a simple forward pass. |
| 4.2 | Loss, gradient descent, backpropagation and optimisers | Train a small Keras network and observe loss across epochs. Explain the effect of learning rate. |
| 4.3 | Embedding vectors, vocabulary, padding and sequence length | Convert example complaints into token sequences and inspect input tensor shapes. |
| 4.4 | RNNs, sequence dependence, vanishing gradients, LSTM and bidirectional LSTM | Explain recurrent memory and sketch how an LSTM reads a complaint. |

**Checkpoint:** Trace input, loss, parameter updates and prediction in a small neural network. Explain the difference between a sparse TF-IDF feature and a learned embedding.

**Deliverable:** Small neural network exercises and a reproducible vectorisation workflow.

## Week 5 — BiLSTM classification

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 5.1 | TextVectorization, embedding and recurrent layers | Build the Banking77 model with vectorisation, embedding, bidirectional LSTM, dropout and classification layers. |
| 5.2 | Epochs, batch size, optimiser and loss configuration | Train the model on the same dataset partitions as the baseline and record the experiment settings. |
| 5.3 | Regularisation, checkpoints and early stopping | Plot training and validation loss, investigate overfitting and refine a small number of hyperparameters. |
| 5.4 | Neural network inference and evaluation | Save the chosen model and evaluate it with the same metrics as the classical models. |

**Checkpoint:** Explain the architecture layer by layer and the evidence behind your final training configuration.

**Deliverable:** Saved BiLSTM classifier, training plots and validation results.

## Week 6 — Transformers and transfer learning

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 6.1 | Attention, contextual representations and transformer encoders | Compare different meanings of the same word in context and describe the role of self-attention. |
| 6.2 | Hugging Face Hub, tokenizers, models and datasets | Tokenize sample complaints with DistilBERT and inspect input IDs, special tokens and masks. |
| 6.3 | Pretraining, fine-tuning, transfer learning and resource requirements | Fine-tune DistilBERT on Banking77's training split, using a cloud notebook if local resources are insufficient. |
| 6.4 | Fair experiments and model selection | Evaluate all frozen model configurations on the common held-out test set. Measure macro F1, accuracy, per-class metrics and inference latency under comparable conditions. |

Select one model for production based on measured results, inference cost and practicality. Keep all three reproducible training workflows and document tradeoffs, including any hardware or dataset limitations.

**Checkpoint:** Explain the distinction between an LSTM classifier and a pretrained transformer, describe what fine-tuning changes and justify the selected model using actual evidence.

**Deliverable:** DistilBERT classifier and a three-model comparison report with confusion matrices.

## Week 7 — Flask backend and PostgreSQL

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 7.1 | HTTP, REST, application factory, blueprints, validation and errors | Build and test a small Flask API, then create the ticket routes. |
| 7.2 | Relational models, keys, transactions, ORM and migrations | Design users, tickets, model predictions, annotations and generated-response tables. Create migrations with SQLAlchemy and Alembic. |
| 7.3 | Model serving, startup and inference contracts | Load the selected trained model once, expose predictions through a service, and persist predicted label, model version and score if available. |
| 7.4 | Ticket CRUD and annotation workflow | Create, list, retrieve and update tickets. Save human corrections as separate records linked to model predictions. |

API surface:

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/tickets` | Create and classify a ticket |
| GET | `/api/tickets` | List tickets |
| GET | `/api/tickets/{id}` | Retrieve ticket detail |
| PATCH | `/api/tickets/{id}` | Change ticket status |
| POST | `/api/tickets/{id}/annotations` | Save a human correction |
| GET | `/api/models/metrics` | Read recorded model metrics |

**Checkpoint:** Trace a request from Flask routing through validation, model inference, database commit and response. Explain how original predictions and corrections support later model evaluation.

**Deliverable:** Flask API, PostgreSQL storage, migrations and initial API tests.

## Week 8 — Sentiment, priority and LLMs

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 8.1 | Multi-class sentiment and domain shift | Train a separate sentiment classifier on labelled data and evaluate it against independently labelled banking complaints. |
| 8.2 | Priority labels, class imbalance and the costs of missed urgent tickets | Label a small complaint set according to guidelines, establish a supervised baseline and implement explicit escalation rules. |
| 8.3 | Business logic and routing | Map banking intents to payment, account, card, security and general support departments. Exercise ambiguous and missing labels. |
| 8.4 | LLM prompts, structured outputs, tokens, latency, cost and prompt injection | Build ticket summary and reply generation, validate responses, handle unavailable providers and save drafts for agent review. |

Add `POST /api/tickets/{id}/responses` for draft generation. No customer response is dispatched automatically. Record provider and generation status, and let ordinary ticket functions work when the generator is unavailable.

**Checkpoint:** Explain the role and limitations of each model, how priority influences routing, and how human review helps manage generated response quality.

**Deliverable:** Ticket intelligence pipeline with all five capabilities and a feedback workflow.

## Week 9 — Next.js dashboard

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 9.1 | React components, TypeScript data types and API requests | Set up the dashboard and integrate the ticket list API. |
| 9.2 | Forms, accessible controls, loading and error states | Submit complaints, search/filter tickets and change ticket status. |
| 9.3 | Detail views and feedback | Inspect prediction results, request a response draft and submit corrected labels. |
| 9.4 | Visualisation and measured metrics | Display comparison results, per-class performance and confusion matrices with clear labels and valid loading states. |

**Checkpoint:** Demonstrate submitting a complaint, reviewing predictions, correcting a label and generating a draft, all through the browser.

**Deliverable:** Working Next.js, TypeScript and Tailwind dashboard.

## Week 10 — Testing, deployment and professional presentation

| Lesson | Topics | Independent exercise and project task |
|---|---|---|
| 10.1 | Pytest, fixtures, unit and integration testing | Test preprocessing, predictions, bad input, database operations, routing, annotations and LLM failure handling. |
| 10.2 | Linux shell, Docker images, containers, networking and database volumes | Run the frontend, backend and PostgreSQL with Docker Compose. Check persistence after restarts. |
| 10.3 | GitHub Actions and automated checks | Run Python tests and frontend checks in CI without remote API calls or private keys. |
| 10.4 | Reproducibility, technical writing and deployment | Write setup instructions, API reference, architecture and model evaluation documentation. Reproduce the project from a clean checkout. |
| 10.5 | Portfolio and interview preparation | Record a walkthrough demonstrating the system and explain architectural decisions, modelling choices, errors and results. Deploy a live demo if practical. |

**Checkpoint:** Demonstrate a complete, reproducible workflow from development to testing and application startup. Explain your own code and measured model performance during a mock interview.

**Deliverable:** A tested and containerised portfolio application with reproducible experiments, documentation and a demonstration.

## Completion criteria

- Three intent classification approaches trained and evaluated on the same held-out dataset, with actual measured results.
- Sentiment classification and priority prediction evaluated and their limitations documented.
- Flask API persists tickets, original model predictions, human annotations and generated response drafts in PostgreSQL.
- Browser dashboard supports the complete ticket review workflow and presents model metrics.
- Tests pass and Docker Compose startup is reproducible.
- Git history, learning journal and README document independently completed work.
- You can explain and defend the system's major ML and engineering decisions in an interview.

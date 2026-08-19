# 🧠 LLMForge

**Learn how Large Language Models work by building one step by step.**

LLMForge is a hands-on **Google Colab-based LLM learning project** that walks through the core components behind modern language models. Instead of only using pre-built APIs, this notebook helps you understand what happens **inside an LLM** by implementing important concepts from scratch with Python and PyTorch.

The learning journey starts with basic text tokenization and gradually moves toward **GPT architecture, training, decoding, pretrained weights, classification fine-tuning, instruction fine-tuning, and evaluation of a fine-tuned LLM.**

---

## 🚀 What This Notebook Covers

The notebook follows a progressive, step-by-step approach:

### 1. 📖 Text Processing

Start with a short story and learn how raw text is prepared for an LLM.

* Reading text data
* Creating tokens
* Creating token IDs
* Building a vocabulary
* Encoding and decoding text
* Handling unknown tokens
* Special context tokens

---

### 2. 🔤 Tokenization

Learn how text is converted into representations that an LLM can process.

* Basic tokenization
* Special tokens
* Byte Pair Encoding (BPE)
* Token IDs
* Text-to-token conversion

---

### 3. 📦 Preparing Training Data

Learn how training data is created for a language model.

* Input-target pairs
* Sliding-window datasets
* Sequence chunking
* DataLoader implementation
* Batch processing

---

### 4. 🧩 Embeddings

Understand how tokens are represented as vectors.

* Token embeddings
* Positional embeddings
* Encoding word positions

---

### 5. 🎯 Attention Mechanism

Build attention step by step to understand one of the most important components of modern LLMs.

* Simplified attention
* Self-attention
* Trainable attention weights
* Query, Key, and Value concepts
* Scaled attention
* Causal attention
* Attention masking
* Dropout
* Multi-head attention

---

### 6. 🤖 Building GPT From Scratch

The notebook progressively implements the components of a GPT-style model.

* GPT model architecture
* Layer normalization
* GELU activation
* Feed-forward networks
* Shortcut connections
* Transformer blocks
* Attention and linear layers
* Complete GPT architecture
* Text generation

---

### 7. 📊 LLM Evaluation

Learn how to evaluate generative language models.

* Cross-entropy loss
* Perplexity
* Training loss
* Validation loss
* Model evaluation
* Text generation quality

---

### 8. 🏋️ Training the LLM

Understand the complete training process.

The training loop covers:

1. Initialize training metrics
2. Start the training loop
3. Reset gradients
4. Calculate loss
5. Calculate gradients
6. Update model weights
7. Evaluate the model
8. Generate sample text

---

### 9. 🎲 Text Generation & Decoding

Learn how different decoding strategies control generated text.

* Temperature scaling
* Top-k sampling
* Temperature + Top-k
* Greedy token selection
* End-of-sequence handling

---

### 10. 💾 Model Weights

Learn how model parameters can be stored and reused.

* Saving model weights
* Loading model weights
* Loading pretrained GPT-2 weights
* Understanding pretrained parameters

---

## 🎯 Fine-Tuning

The notebook then moves from building an LLM to adapting an existing pretrained model.

### Classification Fine-Tuning

Learn how an LLM can be adapted for classification tasks.

* Downloading a dataset
* Creating DataLoaders
* Preparing tokenized inputs
* Loading pretrained weights
* Adding a classification head
* Training on supervised data
* Calculating classification loss
* Calculating accuracy
* Using the LLM as a spam classifier

---

## 🧑‍💻 Instruction Fine-Tuning

The final section focuses on instruction-based training.

You will learn how to:

* Prepare an instruction dataset
* Convert instructions into Alpaca format
* Split data into training, validation, and test sets
* Organize training batches
* Create target token IDs
* Mask target tokens
* Create DataLoaders
* Load a pretrained LLM
* Fine-tune the model on instruction data
* Generate responses
* Save generated responses
* Evaluate the fine-tuned LLM

---

## 📈 Fine-Tuned LLM Evaluation

The notebook includes a final evaluation stage for the fine-tuned model.

The evaluation process includes preparing data, sending model requests, collecting responses, and evaluating the resulting outputs.

This helps connect the entire learning journey:

```text
Raw Text
   ↓
Tokenization
   ↓
Token IDs
   ↓
Embeddings
   ↓
Attention
   ↓
Transformer
   ↓
GPT Architecture
   ↓
Training
   ↓
Text Generation
   ↓
Pretrained Model
   ↓
Classification Fine-Tuning
   ↓
Instruction Fine-Tuning
   ↓
Fine-Tuned LLM
   ↓
Evaluation
```

---

## ☁️ Run It in Google Colab

This project is designed to be used with **Google Colab**.

You can open the notebook and run the cells step by step without needing to configure a complete local development environment.

### Recommended workflow

```text
1. Open the notebook in Google Colab
2. Read the explanation
3. Run the code
4. Observe the output
5. Experiment with the code
6. Modify the parameters
7. Continue to the next section
```

**Don't just run the notebook — understand every step.**

---

## 🛠️ Technologies Used

* 🐍 Python
* 🔥 PyTorch
* 🧠 Large Language Models
* 🤖 GPT Architecture
* 📊 NumPy
* ☁️ Google Colab
* 📝 NLP
* 🔤 Tokenization
* 🎯 Fine-Tuning

---

## 🎓 Who Is This For?

This project is useful for:

* Beginners learning LLMs
* Python developers entering AI/ML
* Students studying Generative AI
* Developers interested in GPT architecture
* Anyone wanting to understand LLMs beyond API usage

Basic Python and machine-learning knowledge will make the notebook easier to follow.

---

## 🌱 Learning Philosophy

LLMForge follows a simple approach:

**Learn → Understand → Code → Experiment → Build**

The goal isn't just to use an LLM.

The goal is to understand **how an LLM is built, trained, fine-tuned, and evaluated.**

---

## ⭐ Support the Project

If this repository helps you learn LLMs, consider giving it a ⭐ on GitHub.

Feel free to experiment with the notebooks, improve the implementations, and build your own LLM projects.

---

## 🚀 What's Next?

After completing this notebook, you can continue exploring:

* Larger language models
* Advanced Transformer architectures
* Efficient fine-tuning
* LoRA and QLoRA
* Retrieval-Augmented Generation (RAG)
* LLM agents
* Model quantization
* LLM deployment
* Building production AI applications

---

### 🧠 LLMForge

**Don't just use LLMs. Understand how they work.**

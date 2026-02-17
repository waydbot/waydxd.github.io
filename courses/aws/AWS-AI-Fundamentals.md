# AWS AIF-C01: AI & ML Fundamentals - Comprehensive Chapter Summary Notes

## 📚 **Chapter 1: AI/ML/DL Fundamentals**

### **AI Hierarchy**
```
AI (Artificial Intelligence)
    └── ML (Machine Learning)
            └── DL (Deep Learning)
                    └── GenAI (Generative AI)
```

### **Key Definitions**
- **AI**: Machines that perform jobs mimicking human intelligence
- **ML**: Machines that get better at a task without explicit programming
- **DL**: Machines with artificial neural networks inspired by the human brain to solve complex problems
- **GenAI**: Subset of AI that generates content (e.g., ChatGPT, BERT, T5)

---

## 📚 **Chapter 2: Natural Language Processing (NLP)**

### **NLP Definition**
Technique to understand the context of a corpus (related text)

### **NLP Applications**
- Analyze and interpret text within documents, emails
- Interpret or contextualize spoken tokens (sentiment analysis)
- Synthesize speech (voice assistants)
- Auto-translate between languages
- Interpret commands and determine appropriate actions

### **NLP Processing Pipeline**
1. **Text Wrangling and Pre-Processing**
  - **Tokenization**: splitting text into tokens (words, subwords, or characters) for analysis.
  - **Sanitization**: cleaning and normalizing text (e.g., lowercasing, removing punctuation/noise).
  - **Stemming**: crude rule-based trimming to reduce words to a base form (e.g., "running" → "run").
  - **Lemmatization**: linguistically-informed normalization to a dictionary base form (e.g., "better" → "good").

2. **Language Understanding (Structure/Syntax)**
  - **Parts of Speech (POS) Tagging**: labeling each token with its grammatical role (noun, verb, adjective, etc.).
  - **Named Entity Recognition (NER)**: identifying and classifying entities (people, locations, organizations, dates).
  - **Chunking**: grouping tokens into higher-level phrase chunks (e.g., noun phrases).
  - **Dependency parsing**: determining grammatical relationships between tokens (subject, object, modifiers).
  - **Constituency parsing**: building a hierarchical phrase-structure tree showing how tokens form constituents.

3. **Processing and Functionality Conversion**
  - **N-gram Identification**: extracting contiguous token sequences of length n to capture local context.
  - **Sentiment Analysis**: detecting opinion or emotional tone (positive/negative/neutral) in text.
  - **Information Extraction**: extracting structured facts or fields (names, dates, relations) from unstructured text.
  - **Information Retrieval**: finding and ranking relevant documents or passages for a given query.
  - **Questions and Answering**: retrieving or generating concise answers from text or knowledge sources.
  - **Topic Modeling**: discovering latent topics/themes across a corpus (unsupervised grouping).

---

## 📚 **Chapter 3: Supervised Learning**

### **Definition**
Using labeled training data to learn a mapping between input examples and target variables.

### **Classification**
**Purpose**: Divide dataset into classes/categories
**Outcome**: Predict category for input data
**Example**: "Will it rain next Saturday?" → Sunny/Rainy

**Classification Algorithms**:
- Logistic Regression
- Decision Tree/Random Forest
- Neural Networks
- Naive Bayes
- K-Nearest Neighbors (K-NN)
- Support Vector Machines (SVM)

### **Regression**
**Purpose**: Correlate labeled dataset into continuous variable/number
**Outcome**: Predict future variable values
**Example**: "What will the temperature be next week?" → 20°C

**Regression Algorithms**:
- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression
- Support Vector Regression
- Decision Tree Regression
- Random Forest Regression

**Error Metrics**:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

---

## 📚 **Chapter 4: Unsupervised Learning**

### **Definition**
Using unlabeled data to describe or extract relationships in data. The model discovers patterns and applies its own labels.

### **Clustering**
**Purpose**: Group unlabeled data based on similarities/differences
**Outcome**: Group data based on similarities
**Example**: Customer segmentation for targeted marketing

**Clustering Algorithms**:
- K-means
- K-medoids
- K-Modes
- DBScan (Density-Based)
- Hierarchical Clustering

### **Association**
**Purpose**: Find relationships between variables through association
**Outcome**: Predict related items
**Example**: "If someone buys bread, suggest butter"

**Association Algorithms**:
- Apriori
- Eclat
- FP-Growth

### **Dimensionality Reduction**
**Purpose**: Reduce amount of data while retaining integrity (pre-processing)
**Outcome**: Help reduce data volume
**Use Case**: Big Data Visualization

**Dimensionality Reduction Algorithms**:
- Principal Component Analysis (PCA)
- Linear Discriminant Analysis (LDA)
- Generalized Discriminant Analysis (GDA)
- Singular Value Decomposition (SVD)
- Latent Dirichlet Allocation (LDA)
- Latent Semantic Analysis (LSA, pLSA, GLSA)
- t-SNE

---

## 📚 **Chapter 5: Types of Machine Learning**

### **Learning Problems**
1. **Supervised Learning**: Uses labeled training data
2. **Unsupervised Learning**: Describes/extraction relationships in unlabeled data
3. **Reinforcement Learning**: Agent learns from environment feedback (real-time decisions, game AI, robot navigation)

### **Hybrid Learning Problems**
- **Semi-Supervised**: Few labeled + many unlabeled examples
- **Self-Supervised**: Framed as supervised to apply supervised algorithms
- **Multi-Instance**: Bags/groups labeled, not individual examples

### **Statistical Inference**
- **Inductive**: Evidence → outcome
- **Deductive**: General rules → specific outcomes
- **Transductive**: Predict specific examples from specific domain

### **Learning Techniques**
- **Multi-Task**: One model addresses multiple related problems
- **Active**: Model queries human to resolve ambiguity
- **Online**: Updates model before prediction/after observation
- **Transfer**: Pre-trained model used as starting point for related task
- **Ensemble**: Multiple models combined for predictions

---

## 📚 **Chapter 6: Neural Networks & Deep Learning**

### **Neural Network Structure**
```
Input Layer → Hidden Layer(s) → Output Layer
```

**Key Components**:
- **Neurons/Nodes**: Represent algorithms
- **Weights**: Connections between neurons
- **Layers**: Organized structure (input, hidden, output)

### **Deep Learning Definition**
Neural network with **3 or more hidden layers**

### **Feed Forward Neural Network (FNN)**
Connections between nodes don't form cycles (always move forward)

### **Backpropagation (BP)**
Moves backwards through network adjusting weights to improve outcomes (how neural nets learn)

### **Loss Function**
Compares ground truth to prediction to determine error rate

### **Layer Types**
- **Dense**: Next layer increases node count
- **Sparse**: Next layer decreases node count

---

## 📚 **Chapter 7: Activation Functions** ⭐

### **Purpose**
Acts as a gate between nodes, determining whether output proceeds to next layer. Determines if node is active/inactive.

### **Activation Process**
1. All arriving input data is summed
2. Activation function is triggered
3. Output range typically: 0 to 1 OR -1 to 1

---

### **Linear Activation Functions** ❌
**Cannot do backpropagation**

#### **Linear**
- Just passes along the data
- No transformation

---

### **Non-Linear Activation Functions** ✅
**Can do backpropagation, can stack multiple layers**

#### **1. Binary Step**
- **Function**: If input > threshold → activate
- **Use Case**: Simple threshold-based activation

#### **2. Sigmoid**
- **Function**: S-shaped curve output between 0 and 1
- **Use Case**: Binary classification
- **Drawback**: Susceptible to vanishing gradient problem

#### **3. Tanh (Hyperbolic Tangent)**
- **Function**: Modified/scaled version of Sigmoid
- **Output Range**: -1 to 1
- **Drawback**: Still susceptible to vanishing gradient problem

#### **4. ReLU (Rectified Linear Unit)** ⭐
- **Function**: f(x) = max(0, x)
- **Behavior**: Treats any negative value as 0
- **Advantage**: Most commonly used activation function
- **Drawback**: Dying ReLU problem (neurons can become inactive)

#### **5. Leaky ReLU**
- **Function**: f(x) = max(αx, x) where α is small (e.g., 0.01)
- **Advantage**: Counters dying ReLU problem with small slope for negative values

#### **6. Parameterised ReLU (PReLU)**
- **Function**: Type of Leaky ReLU where negative slope is fixed at 0.01x
- **Advantage**: Learnable parameter for negative slope

#### **7. Exponential Linear Unit (ELU)**
- **Function**: Similar to ReLU but with exponential curve for negative values
- **Advantages**: 
  - No dying ReLU problem
  - Saturates negative large numbers

#### **8. Swish**
- **Function**: f(x) = x · sigmoid(x)
- **Origin**: Alternative to ReLU by Google Brain Team
- **Advantage**: Smooth, non-monotonic function

#### **9. Maxout**
- **Function**: Chooses output as maximum of inputs
- **Use Case**: Used in maxout layers

#### **10. Softmax** ⭐
- **Function**: Converts outputs to probabilities for multiple classifications
- **Use Case**: Multi-class classification problems
- **Output**: Probability distribution (sums to 1)

---

## 📚 **Chapter 8: Algorithms, Functions & Models**

### **Algorithm**
Set of mathematical/computer instructions to perform specific task. Can be composed of smaller algorithms.

**Example**: K-Nearest Neighbors (K-NN) algorithm
- Distance metrics: Euclidean, Hamming, Minkowski, Manhattan

### **Function**
Way of grouping algorithms together to compute a result.

### **ML Model**
Function that takes data, performs ML algorithm to produce prediction.

**Model Lifecycle**:
```
Training Data → Learning Algorithm → ML Model → Inference → Prediction
(Labeled)      (Training Model)    (Deployed)  (Unlabeled)
```

---

## 📚 **Chapter 9: Features & Parameters**

### **Feature**
Characteristic extracted from unstructured dataset, prepared for ML model ingestion.

**Key Points**:
- ML models generally accept only numerical data
- Data must be encoded into machine-readable format

### **Feature Engineering**
Process of extracting features from provided data sources.

**Pipeline**: Raw Data → Clean & Transform → Features

### **Model Parameter**
- **Definition**: Variable configuring internal state of model
- **Characteristics**: 
  - Value estimated during training
  - Not manually set
  - Used to make predictions
  - Learned output after training

### **Model Hyperparameter**
- **Definition**: Variable external to model
- **Characteristics**:
  - Value cannot be estimated from data
  - Manually set before training
  - Used to estimate model parameters

**Common Hyperparameters**:
- `learning_rate`
- `epochs`
- `batch_size`

---

## 📚 **Chapter 10: Inference**

### **Definition**
Act of requesting and getting a prediction from deployed ML model.

**Process**:
1. Input unlabeled data into deployed ML model
2. Model outputs prediction with confidence score

**Example**:
```
Input: Image of fruit
Output: Class: Yellow Banana, Confidence: 90%
```

---

## 📚 **Chapter 11: Responsible AI** ⭐

### **Definition**
Practice of designing, developing, and using AI technology to maximize benefits and minimize risks.

### **AWS Responsible AI Dimensions**

#### **1. Fairness**
Considering impacts on different groups of stakeholders

#### **2. Explainability**
Understanding and evaluating system outputs

#### **3. Privacy and Security**
Appropriately obtaining, using, and protecting data and models

#### **4. Safety**
Reducing harmful system output and misuse

#### **5. Controllability**
Having mechanisms to monitor and steer AI system behavior

#### **6. Veracity and Robustness**
Achieving correct system outputs, even with unexpected/adversarial inputs

#### **7. Governance**
Incorporating best practices into AI supply chain (providers and deployers)

#### **8. Transparency**
Enabling stakeholders to make informed choices about AI system engagement

---

## 📚 **Chapter 12: Division of Machine Learning**

### **Classical Machine Learning**
- **Supervised**: Simple data, clear features
- **Unsupervised**: Pattern recognition
- **Reinforcement**: Real-time decisions, game AI, learning tasks, robot navigation

### **Ensemble Methods** (When data quality is problematic)
- **Bagging**
- **Boosting**
- **Stacking**

### **Neural Networks & Deep Learning** (When data is complicated/unclear features)
- Convolutional Neural Networks (CNN)
- Recurrent Neural Networks (RNN)
- Generative Adversarial Networks (GAN)
- MultiLayer Perceptron (MLP)
- Auto Encoders

---

## 📚 **Chapter 13: Deep Learning Algorithms**

### **Supervised DL Algorithms**
- Fully-connected Feed Forward (FNN)
- Recurrent Neural Networks (RNN)
- Convolutional Neural Network (CNN)
- Basic Perceptron Network

### **Unsupervised DL Algorithms**
- Deep Belief Networks (DBN)
- Stacked Auto Encoders (SAE)
- Restricted Boltzmann Machines (RBMs)

---

## 📚 **Chapter 14: Basic Perceptron Network**

### **Structure**
- Input layer + Output layer (no hidden layers)
- Each layer contains multiple nodes
- Weighted connections between nodes

### **Input Layer Nodes**
Determined by: Number of dimensions in input vectors
- Example: Vector with X and Y → 2 input nodes
- Input layer is just connection points (doesn't modify data)

### **Output Layer Nodes**
Determined by: Application of neural net
- Yes/No classification → 1 output node
- Output nodes can compute new values based on input

### **Data Flow**
Input data × weights → computation → output
Weights modified during training for better outcomes

---

## 📚 **Study Resources**
**ExamPro**: www.exampro.co/aif-c01
- Cheat sheets
- Practice exams
- Flash cards

---

*These notes are based on AWS AIF-C01 AI & ML Fundamentals curriculum. Use for exam preparation and reference.* 🎯
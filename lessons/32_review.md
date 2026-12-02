# Review
* AI $\supset$ ML $\supset$ Deep Learning
  * Figure 1.2
  * Machine learning uses data to choose a function from a hypothesis space
* Tensors
* Neural networks
  * A dense layer:
    * multiplies the input by a matrix of weights
    * adds a vector of biases
    * applies an activation function
  * Conceptually, each layer transforms its input
  * Gradient descent
    * Loss function
    * Backpropagation
* TensorFlow, PyTorch, JAX, Keras
* Classification vs regression
* Generalization, underfitting, and overfitting
  * Training, test, and validation sets
  * The manifold hypothesis
  * Regularization
    * Weight penalties
    * Simpler models
    * Dropout
    * Early stopping
* Keras
  * Sequential, functional, model subclassing
  * Callbacks
* Image processing
  * Image classification
    * Convolution
    * Pooling
    * Data augmentation
    * Figure 8.12
    * Figure 9.2
    * Interpretation
  * Image segmentation
  * Object detection
* Timeseries forecasting
  * Dense layers and convolution don't seem to work well
  * Recurrent neural networks
    * Long Short-Term Memory
    * Bidirectional RNNs
* Text classification
  * Tokenization
  * Bag-of-words models
  * Word embeddings
    * Figure 14.3
* Language models
  * "A *language model* is a model that, in its simplest form, learns a straightforward but deep probability distribution: `p(token|past tokens)`."
    * Can therefore generate text!
  * Sequence-to-sequence learning
    * Translation
    * Question answering
  * Transformers
    * Attention
    * Figure 15.8
  * Pretraining and fine-tuning
  * Reinforcement learning with human feedback
  * Retrieval augmented generation
  * "Reasoning" models
* Image generation
  * Figure 17.2
  * Autoencoders
  * Diffusion models
* Best practices
  * Hyperparameter optimization
  * Ensembling
  * Distributed training
  * Quantization
* The future
  * Deep learning models interpolate (both points and vector "programs")
  * Symbolic vs connectionist AI
* Architectures
  * Table 6.1 
  * Table 20.1

* Social issues
* Environmental concerns

* Papers
  * AlphaGo
    * Monte Carlo tree search
    * Networks for move suggestion and board evaluation
  * Transformer
  * Protein folding
  * Alignment
    * Helpful, truthful, harmless
    * Humans involved in training
  * Reasoning
    * Emergent behavior

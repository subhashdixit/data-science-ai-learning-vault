# Deep Learning

*Last updated: 27 November 2026 · One note for foundations, architectures, training, workflow and applications.*

Read the diagram, follow the steps, then check the equation or table. Numbers are dummy teaching examples. Small architecture diagrams show the actual information paths; calculations stay editable.

**Contents**

- [01 · Deep learning and its types](#dl-start)
    - [1.1 · Learning type and architecture are different choices](#dl-types)
    - [1.2 · When deep learning helps](#dl-when)
    - [1.3 · The words used throughout this note](#dl-prerequisites)
- [02 · ANN, neurons and forward propagation](#dl-ann)
    - [2.1 · Tensors and shapes](#dl-tensors)
    - [2.2 · One neuron and a dense layer](#dl-neuron)
    - [2.3 · Perceptron, shallow network and deep MLP](#dl-mlp)
    - [2.4 · Activation functions](#dl-activations)
    - [2.5 · Match the output head to the task](#dl-heads)
    - [2.6 · One forward pass, using delivery data](#dl-forward-worked)
- [03 · Loss, backpropagation and the weight update](#dl-backprop)
    - [3.1 · Loss for one example; cost for a batch](#dl-loss)
    - [3.2 · The chain rule and computational graph](#dl-chain-rule)
    - [3.3 · Backward pass through the same delivery example](#dl-gradient-worked)
    - [3.4 · Update, predict again, repeat](#dl-update-worked)
    - [3.5 · Autograd, gradient checks and inference](#dl-autograd)
- [04 · Stable training: optimization, initialization and common problems](#dl-training)
    - [4.1 · Optimizers, batches and learning rates](#dl-optimizers)
    - [4.2 · Initialize weights without breaking learning](#dl-initialization)
    - [4.3 · Vanishing and exploding gradients](#dl-gradient-problems)
    - [4.4 · BatchNorm, LayerNorm and related methods](#dl-normalization)
    - [4.5 · Regularization and generalization](#dl-regularization)
- [05 · RNN, LSTM, GRU and sequence models](#dl-rnn)
    - [5.1 · Read the unrolled RNN](#dl-rnn-process)
    - [5.2 · Backpropagation Through Time (BPTT)](#dl-bptt)
    - [5.3 · LSTM: a controlled memory path](#dl-lstm)
    - [5.4 · GRU: gated state with fewer parts](#dl-gru)
    - [5.5 · Bidirectional and deep recurrent networks](#dl-bidirectional)
    - [5.6 · Seq2seq and attention](#dl-seq2seq)
    - [5.7 · Match the sequence output and evaluation](#dl-rnn-applications)
- [06 · CNNs: filters, feature maps and image architectures](#dl-cnn)
    - [6.1 · How one filter creates a feature map](#dl-convolution)
    - [6.2 · Stride, padding, dilation and receptive field](#dl-cnn-shapes)
    - [6.3 · Follow a complete CNN prediction](#dl-cnn-architecture)
    - [6.4 · Pooling and efficient convolutions](#dl-pooling)
    - [6.5 · CNN architecture families](#dl-classic-cnns)
    - [6.6 · Residual connections and gradient flow](#dl-residual)
- [07 · Attention and Transformers](#dl-transformers)
    - [7.1 · Queries, keys and values](#dl-attention)
    - [7.2 · Self-attention, cross-attention and masks](#dl-masks)
    - [7.3 · Inside a Transformer block](#dl-transformer-block)
    - [7.4 · Encoder, decoder and encoder–decoder](#dl-transformer-variants)
    - [7.5 · Context length, memory and efficient attention](#dl-transformer-cost)
- [08 · Generative models](#dl-generative)
    - [8.1 · Autoencoders: learn a useful code](#dl-autoencoders)
    - [8.2 · VAE: distribution, sampling and loss](#dl-vae)
    - [8.3 · GANs: generator and discriminator](#dl-gans)
    - [8.4 · Diffusion: learn to remove added noise](#dl-diffusion)
    - [8.5 · Flows, autoregressive models and comparison](#dl-flows)
- [09 · End-to-end deep learning workflow](#dl-workflow)
    - [9.1 · Data, labels and split design](#dl-data)
    - [9.2 · Build an experiment in a useful order](#dl-experiment)
    - [9.3 · Reproducibility and checkpointing](#dl-checkpoints)
- [10 · Frameworks, training loops and debugging](#dl-practical)
    - [10.1 · PyTorch, TensorFlow/Keras and JAX](#dl-frameworks)
    - [10.2 · The training loop](#dl-loop)
    - [10.3 · Debug before adding complexity](#dl-debugging)
    - [10.4 · Profile the real bottleneck](#dl-profile)
- [11 · Transfer and representation learning](#dl-transfer)
    - [11.1 · Feature extraction and fine-tuning](#dl-transfer-process)
    - [11.2 · Self-supervised and contrastive learning](#dl-representation)
    - [11.3 · Multi-task, few-shot, continual and federated training](#dl-adaptation)
- [12 · Memory, distributed training and deployment](#dl-efficiency)
    - [12.1 · Mixed precision and memory](#dl-precision)
    - [12.2 · Data, tensor and pipeline parallelism](#dl-distributed)
    - [12.3 · Quantization, pruning and distillation](#dl-compression)
    - [12.4 · Export, inference and monitoring](#dl-serving)
- [13 · Language models: data, training and generation](#dl-language-models)
    - [13.1 · Text data and tokenization](#dl-lm-data)
    - [13.2 · Causal and masked language modeling](#dl-lm-objectives)
    - [13.3 · Full fine-tuning and PEFT](#dl-lm-adaptation)
    - [13.4 · Preference training, RLHF and DPO](#dl-lm-preferences)
    - [13.5 · Decoding and generation](#dl-lm-decoding)
    - [13.6 · Scaling and evaluation](#dl-lm-evaluation)
- [14 · Computer vision: representation, tasks and evaluation](#dl-vision)
    - [14.1 · Image representation and classical vision](#dl-vision-foundations)
    - [14.2 · Classification, detection and segmentation](#dl-vision-tasks)
    - [14.3 · Detection architectures and prediction process](#dl-detection)
    - [14.4 · Segmentation architectures](#dl-segmentation)
    - [14.5 · IoU, detection AP and mask metrics](#dl-vision-metrics)
    - [14.6 · Faces, video, 3D and image generation tasks](#dl-vision-more)
- [15 · Multimodal learning and document understanding](#dl-multimodal)
    - [15.1 · CLIP and dual encoders](#dl-clip)
    - [15.2 · Fusion and vision–language models](#dl-fusion)
    - [15.3 · OCR, document QA and visual grounding](#dl-documents)
- [16 · Speech and audio](#dl-audio)
    - [16.1 · Sampling, waveform, STFT and mel features](#dl-audio-features)
    - [16.2 · Speech recognition and alignment](#dl-asr)
    - [16.3 · Speaker tasks and timestamps](#dl-speakers)
    - [16.4 · Text-to-speech and generated audio](#dl-tts)
    - [16.5 · Streaming and noisy-input evaluation](#dl-streaming-audio)
- [17 · Evaluation, explanations and reliability](#dl-evaluation)
    - [17.1 · Match the metric to the output](#dl-task-metrics)
    - [17.2 · Saliency, integrated gradients and Grad-CAM](#dl-explanations)
    - [17.3 · Calibration, uncertainty and unfamiliar inputs](#dl-confidence)
    - [17.4 · Robustness, fairness and monitoring](#dl-robustness)
- [18 · Additional architectures, comparisons and revision](#dl-advanced)
    - [18.1 · Other neural architecture patterns](#dl-other-architectures)
    - [18.2 · Choose a model from the data structure](#dl-compare)
    - [18.3 · Capacity, learning behavior and research checks](#dl-advanced-concepts)
    - [18.4 · Revision map](#dl-reading-map)

<a id="dl-start"></a>
## 01 · Deep learning and its types

**Deep learning is a part of machine learning that learns useful representations through several layers of a neural network.** A representation is a learned way to describe the data: an image edge, a speech pattern or a token’s context.

<a id="dl-types"></a>
### 1.1 · Learning type and architecture are different choices

| Choice | Types | What it describes |
|---|---|---|
| Learning signal | Supervised, unsupervised, self-supervised, semi-supervised, reinforcement | Where the training signal comes from |
| Architecture | Dense/MLP, RNN, CNN, Transformer, graph network, state-space model | How information moves and combines |
| Depth | Shallow or deep | How many processing layers the model uses; no single universal cutoff |
| Objective | Predict, reconstruct, rank, generate, choose an action | What the model learns to do |

**ANN means Artificial Neural Network.** It is the broad term, not the opposite of CNN or RNN. A dense feedforward ANN is often called an **MLP**. Shallow and deep describe network depth; CNNs and RNNs can also be deep.

![Architecture map separating dense, recurrent, convolutional and attention mechanisms](../images/curriculum/04-Deep-Learning/001-dl-architecture-map.png)

A CNN can learn from class labels, reconstruct images or denoise images for generation. The architecture does not determine the learning type.

<a id="dl-when"></a>
### 1.2 · When deep learning helps

| Useful situation | Reason | Check first |
|---|---|---|
| Images, speech and text | Learned representations can capture complex structure | Data quality and useful pretrained models |
| Many interacting features | Layers learn combinations | Compare with a strong tree or linear baseline |
| Large or repeated prediction workloads | Training cost may be shared across many predictions | Latency, memory and maintenance |
| Small labelled dataset with a relevant pretrained model | Reuse earlier representation learning | Domain mismatch and leakage |

Advantages: flexible representations, end-to-end learning, transfer across related tasks. Limits: data and compute needs, difficult debugging, uncertain behavior outside training coverage and explanations that need care.

More layers do not guarantee better learning. On small tabular data, a simpler model may work better and cost less.

<a id="dl-prerequisites"></a>
### 1.3 · The words used throughout this note

| Word | Simple meaning |
|---|---|
| Feature / independent variable | Information used to predict |
| Target / dependent variable | Answer we want to learn |
| Weight | Learned strength of a connection |
| Bias | Learned offset; different from the bias–variance meaning of bias |
| Activation | Output after applying a function to a weighted sum |
| Logit | Raw classification score before sigmoid/softmax |
| Embedding | Learned numeric vector for an item, token or other input |
| Hidden state | Internal representation; not the true hidden cause of the data |
| Parameter | Value learned by training |
| Hyperparameter | Setting we choose, such as width or learning rate |

Linear algebra describes the calculations. Calculus gives gradients. Probability helps describe losses and uncertainty. The [Machine Learning note](../03-Machine-Learning/Machine-Learning.md) covers the shared ML background.

---

<a id="dl-ann"></a>
## 02 · ANN, neurons and forward propagation

**A neural network combines weighted inputs, applies activation functions and passes the results through layers.** Training changes the weights and biases.

<a id="dl-tensors"></a>
### 2.1 · Tensors and shapes

**A tensor is a numeric array with a stated shape and data type.** The axes tell us what each position means.

| Data | Common shape | Axes |
|---|---|---|
| Tabular batch | [B, F] | Examples, features |
| Images in PyTorch | [B, C, H, W] | Examples, channels, height, width |
| Images in many Keras setups | [B, H, W, C] | Examples, height, width, channels |
| Sequence with batch-first layout | [B, T, F] | Examples, time/token positions, features |
| Token IDs | [B, T] | Integer vocabulary positions, not continuous feature magnitudes |
| Token embeddings | [B, T, D] | Examples, positions, embedding width |

**B** = batch size; **F** = features; **C** = channels; **H/W** = height/width; **T** = sequence length; **D** = representation width. Layout is a convention: check the framework and layer.

Broadcasting reuses an array across compatible axes; it does not automatically mean the operation is correct. A target shaped [B] and prediction shaped [B,1] can accidentally create a [B,B] error array. Assert shapes before training.

<a id="dl-neuron"></a>
### 2.2 · One neuron and a dense layer

$$
z=\sum_{j=1}^{F}w_jx_j+b,\qquad a=\phi(z)
$$

**xⱼ** = feature j; **wⱼ** = its weight; **b** = bias; **z** = weighted sum; **φ** = activation function; **a** = neuron output.

A positive weight raises z when its feature increases, holding the other terms fixed. A negative weight lowers z. Later nonlinear layers can make the final prediction’s effect more complicated.

For one vector, a dense layer is **a = φ(Wx + b)**. If input width is F and output width is M, W has M × F weights and b has M values. Parameters = **FM + M**. Batch libraries may write the same operation as XWᵀ + b.

<a id="dl-mlp"></a>
### 2.3 · Perceptron, shallow network and deep MLP

| Model | Process | Main limit |
|---|---|---|
| Perceptron | Weighted sum → threshold decision | One linear boundary cannot solve every pattern, such as XOR |
| Single-hidden-layer MLP | Input → nonlinear hidden layer → output | Width and training still matter |
| Deep MLP | Repeat weighted sums and nonlinear activations | More capacity, but harder optimization and overfitting risk |

![Dense MLP with learned connections between successive layers](../images/curriculum/04-Deep-Learning/002-mlp-architecture.png)

Read left to right: features → learned combinations → combinations of those combinations → output. Each receiving neuron has a bias. Hidden activations allow nonlinear relationships.

Without nonlinear hidden activations, several ordinary affine layers collapse into one affine transformation. More linear layers alone do not create a nonlinear model.

<a id="dl-activations"></a>
### 2.4 · Activation functions

![Sigmoid, tanh, ReLU, Leaky ReLU, Swish and GELU curves](../images/curriculum/04-Deep-Learning/004-activation-functions.png)

| Function | Rule / behavior | Use / problem |
|---|---|---|
| Sigmoid | σ(z) = 1/(1 + exp(−z)); output 0–1 | Binary probability head and gates; gradients become small at extreme z |
| Tanh | Output −1 to 1 | Recurrent state/candidates; also saturates |
| ReLU | max(0,z) | Simple hidden activation; always-negative inputs can leave a neuron with zero gradient |
| Leaky ReLU | z if positive; az otherwise, with small a > 0 | Keeps a small negative-side gradient |
| ELU | z for z > 0; a(exp(z) − 1) otherwise, with a > 0 | Negative outputs; behavior depends on its setting |
| SELU | Scaled ELU with fixed constants | Self-normalizing behavior needs the intended initialization, architecture and dropout choices |
| GELU | zΦ(z), with Φ the standard normal CDF | Smooth gating; common in Transformers |
| Swish / SiLU | Swish: zσ(βz); SiLU uses β = 1 | Smooth activation; β controls the sigmoid slope |
| Softmax | exp(zₖ) / sum of exp(zⱼ) | A vector of mutually exclusive class probabilities; compute stably |

Softmax values sum to one across the class axis. Separate sigmoids are used when several labels may be true together. A softmax score is not proof that the prediction is correct or that its probability is calibrated.

<a id="dl-heads"></a>
### 2.5 · Match the output head to the task

| Task | Head | Training loss | Main check |
|---|---|---|---|
| Ordinary regression | One linear output per target | MSE, MAE or Huber | Units and large errors |
| Binary classification | One logit | Binary cross-entropy with logits | Class balance, recall, precision, calibration |
| Single-label multiclass | K logits | Multiclass cross-entropy | One correct class per example |
| Multilabel | K independent logits | Binary cross-entropy per label | Several correct labels allowed |
| Positive-valued output | Suitable positive link, such as softplus | Task/distribution-specific | Do not use an arbitrary head that excludes valid answers |
| Segmentation | Class logits at each pixel | Pixel cross-entropy and/or suitable overlap loss | Spatial alignment and ignored pixels |

A logits-based loss usually applies the needed sigmoid/softmax internally. Adding it again can give the wrong objective. Check the API contract.

<a id="dl-forward-worked"></a>
### 2.6 · One forward pass, using delivery data

One dummy order: **20 km → actual delivery time 50 min**. To keep arithmetic short, input x = distance/10 = **2**, target y = minutes/10 = **5**. These fixed unit conversions are for the example.

![One-feature network with a ReLU hidden neuron and a linear output](../images/curriculum/04-Deep-Learning/003-one-neuron-forward-path.png)

| Step | Calculation | Result |
|---|---|---:|
| Hidden weighted sum | z = 0.5 × 2 + 0.1 | 1.1 |
| Hidden activation | a = ReLU(1.1) | 1.1 |
| Linear output | ŷ = 2 × 1.1 + 0.2 | **2.4** |
| Return to minutes | 2.4 × 10 | **24 min** |
| Actual minus predicted | 50 − 24 | **26 min** |

The starting parameters were chosen to show the calculation. This is not a trained delivery model. Next, calculate the loss and use gradients to improve those parameters.

---

<a id="dl-backprop"></a>
## 03 · Loss, backpropagation and the weight update

**Forward propagation calculates the prediction. Backpropagation calculates how each parameter affected the loss. The optimizer uses those gradients to update parameters.** These are three different steps.

<a id="dl-loss"></a>
### 3.1 · Loss for one example; cost for a batch

| Loss | What it encourages | Useful caution |
|---|---|---|
| MSE | Conditional mean prediction; large misses count more | Sensitive to extreme errors |
| MAE | Conditional median prediction | Less smooth; treats error size linearly |
| Huber | Squared loss near zero, linear for large residuals | Transition setting matters |
| Binary cross-entropy | Good binary probabilities | Confident wrong answers cost more |
| Categorical cross-entropy | Probability on the correct class | Mask invalid/padded targets |
| Focal loss | Reduce the influence of already easy classifications | Can emphasize noisy difficult labels |
| Contrastive / triplet loss | Bring suitable pairs closer and separate mismatches | Pair/negative choices matter |
| Reconstruction loss | Recover the input or clean target | A good reconstruction is not automatically a useful representation |

For a batch, **cost** usually means the sum or mean of per-example losses. An **objective** may also include regularization. Check the reduction: sum, mean over examples, mean over tokens or another rule.

For one regression example, use half squared loss to simplify the derivative:

$$
L=\frac12(\hat y-y)^2,\qquad \frac{\partial L}{\partial\hat y}=\hat y-y
$$

**L** = per-example loss; **ŷ** = prediction; **y** = actual target. For the delivery example, L = ½(2.4 − 5)² = **3.38 in squared scaled-time units**. This is not MAE in minutes.

<a id="dl-chain-rule"></a>
### 3.2 · The chain rule and computational graph

**The chain rule combines the derivatives of connected operations.** If a weight affects z, z affects a, and a affects the prediction, follow that path backward.

$$
\frac{\partial L}{\partial w_1}
=\frac{\partial L}{\partial\hat y}
\frac{\partial\hat y}{\partial a}
\frac{\partial a}{\partial z}
\frac{\partial z}{\partial w_1}
$$

The symbol **∂** means a partial derivative: how one quantity changes when one variable changes, holding the relevant others fixed.

![Forward computations and backward derivative flow](../images/curriculum/04-Deep-Learning/005-backprop-computational-graph.png)

A computational graph records operations and their connections. If a parameter affects the loss through several paths, **add** the contributions from those paths. Backpropagation reuses intermediate results instead of recomputing every full derivative separately.

<a id="dl-gradient-worked"></a>
### 3.3 · Backward pass through the same delivery example

The model is z = w₁x + b₁, a = ReLU(z), ŷ = w₂a + b₂. Since z = 1.1 is positive, the local ReLU derivative is **1**.

| Gradient | Calculation from the current forward pass | Result |
|---|---|---:|
| Loss with respect to prediction | ŷ − y | −2.6 |
| Output weight w₂ | (ŷ − y) × a | **−2.86** |
| Output bias b₂ | ŷ − y | **−2.6** |
| Hidden activation a | (ŷ − y) × w₂ | −5.2 |
| Hidden weighted sum z | −5.2 × ReLU′(1.1) | −5.2 |
| Hidden weight w₁ | −5.2 × x | **−10.4** |
| Hidden bias b₁ | −5.2 | **−5.2** |

A negative gradient means a small increase in that parameter lowers the loss **locally**, with other parameters fixed. It is not the size of the parameter itself.

<a id="dl-update-worked"></a>
### 3.4 · Update, predict again, repeat

$$
\theta_{new}=\theta_{old}-\eta\nabla_\theta L
$$

**θ** = a parameter or parameter vector; **η** = learning rate; **∇θL** = loss gradients. Use the old forward pass for every gradient in the update.

| Parameter | Old value | Gradient | New value with η = 0.01 |
|---|---:|---:|---:|
| w₁ | 0.5 | −10.4 | **0.604** |
| b₁ | 0.1 | −5.2 | **0.152** |
| w₂ | 2 | −2.86 | **2.0286** |
| b₂ | 0.2 | −2.6 | **0.226** |

The next forward pass gives **ŷ = 2.984896 → 29.849 min**. Half squared loss falls from **3.38 to 2.030322**. One update improved this one order. Useful generalization still requires many representative examples and honest validation.

<a id="dl-autograd"></a>
### 3.5 · Autograd, gradient checks and inference

| Operation | What it does |
|---|---|
| Build the forward computation | Record the needed operations when gradient tracking is enabled |
| Backward | Calculate gradients of a scalar objective |
| Optimizer step | Change trainable parameters using gradients and optimizer state |
| Clear gradients | Prevent unintended addition to earlier gradients |
| Detach / stop-gradient | End gradient tracking through a chosen path |
| No-grad / inference context | Skip graph storage when derivatives are not needed |

Gradient checking compares backpropagation with a finite-difference approximation: slightly increase/decrease a parameter and compare the loss change. Use a tiny deterministic case and avoid activation kinks such as ReLU at zero.

The worked gradients above were checked with finite differences. Autograd calculates derivatives of the operations written; it cannot know that the wrong target, axis or mask was used.

Reference: [PyTorch automatic differentiation](https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html).

---

<a id="dl-training"></a>
## 04 · Stable training: optimization, initialization and common problems

**Training should reduce useful error without unstable updates or memorizing noise.** Check inputs, gradients and validation together.

<a id="dl-optimizers"></a>
### 4.1 · Optimizers, batches and learning rates

| Method | What changes | Main trade-off |
|---|---|---|
| SGD | Move opposite the current batch gradient | Simple; learning-rate choice matters |
| Momentum | Carry a running update direction | Can speed progress and reduce zigzags |
| AdaGrad | Accumulate squared gradients to scale updates | Useful for some sparse problems; step sizes can become very small |
| RMSprop | Use a moving average of squared gradients | Adapts scale without accumulating forever |
| Adam | Track averages of gradients and squared gradients, then bias-correct them | Useful starting point; not always best |
| AdamW | Decouple weight decay from Adam’s adaptive gradient update | Not identical to adding an L2 term to Adam’s loss |

**Batch** = examples for one update. **Iteration** usually means one update. **Epoch** = one pass through the training examples. Mini-batches balance gradient noise, memory and hardware use.

Learning-rate schedules: step decay, cosine decay, reduce-on-plateau and warmup. Warmup starts with smaller updates; it does not excuse an unsuitable final learning rate.

![Illustrative cosine learning-rate schedule and training versus validation loss](../images/curriculum/04-Deep-Learning/007-training-schedule-validation.png)

Large batches can use hardware efficiently but need more memory and may need different learning-rate settings. Gradient accumulation adds gradients from smaller microbatches before an update; handle loss scaling so the intended average is preserved.

<a id="dl-initialization"></a>
### 4.2 · Initialize weights without breaking learning

| Initialization | Idea | Useful match |
|---|---|---|
| All-zero hidden weights | Neurons start and can remain symmetric | Avoid for ordinary hidden layers; zero biases are often fine |
| Random weights | Give neurons different starting roles | Random scale must still be suitable |
| Xavier / Glorot | Scale variance using fan-in and fan-out | Often useful with tanh or approximately balanced activations |
| He / Kaiming | Scale for rectifier activations | Common with ReLU; account for activation settings |
| LeCun | Scale using fan-in | Used in suitable SELU/self-normalizing setups |
| Orthogonal recurrent initialization | Control properties of recurrent weight maps | Can help recurrent training, but does not solve every gradient problem |

**Fan-in** = incoming units; **fan-out** = outgoing units. Common zero-mean variance choices are **2/(fan-in + fan-out)** for Xavier, **2/fan-in** for He with ordinary ReLU, and **1/fan-in** for LeCun. Distribution, activation gain and implementation conventions still matter.

Good scales help activations and gradients avoid growing or shrinking too much. Pretrained weights are another starting point, not a guarantee of domain fit.

<a id="dl-gradient-problems"></a>
### 4.3 · Vanishing and exploding gradients

**Backpropagation repeatedly multiplies derivatives.** Many small factors can make early gradients tiny; large factors can make them huge.

![Vanishing/exploding gradient magnitudes and gradient norm clipping](../images/curriculum/04-Deep-Learning/006-vanishing-exploding-gradients.png)

| Problem | What we see | What can help |
|---|---|---|
| Vanishing gradient | Early layers change very slowly | Suitable activations/initialization, residual paths, normalization, LSTM/GRU for some sequences |
| Exploding gradient | Huge updates, unstable loss, overflow | Inspect scale and learning rate; norm clipping; suitable initialization |
| Saturated sigmoid/tanh | Activations near flat ends; small derivatives | Check pre-activation scale and architecture |
| Dying ReLU | A unit stays on the zero-gradient side | Check learning rate and inputs; compare Leaky ReLU or another activation |
| Overfitting | Training improves while validation weakens | More representative data, augmentation, regularization, early stopping |
| Underfitting | Both errors stay high | Check implementation/training, useful features and capacity |

For norm clipping, multiply the gradient vector by **min(1, c/‖g‖₂)**. Here **g** is the original gradient and **c** is the maximum norm. This limits its length without changing its direction. It does not repair missing signal from vanishing gradients.

LSTM gates and residual paths improve gradient routes; they do not guarantee that gradients never vanish or explode.

<a id="dl-normalization"></a>
### 4.4 · BatchNorm, LayerNorm and related methods

![Normalization axes for a simple batch-by-feature tensor](../images/curriculum/04-Deep-Learning/008-normalization-axes.png)

For a chosen group of values:

$$
\hat z=\frac{z-\mu}{\sqrt{v+\epsilon}},\qquad y=\gamma\hat z+\beta
$$

**μ/v** = mean/variance over the chosen axes; **ε** = small positive stability constant; **γ/β** = learned scale/offset; **ẑ/y** = normalized/transformed activation. The method determines the axes and which statistics are reused at inference.

| Method | Normalize over | Important detail |
|---|---|---|
| Batch Normalization | For each channel/feature, use batch statistics; CNNs also include spatial positions | Usually running statistics at inference; small/unrepresentative batches can be troublesome |
| Layer Normalization | Chosen feature axes within each example/position | Does not use the other examples in the batch |
| Group Normalization | Groups of channels within an example, usually with spatial axes | Less dependent on batch size |
| Instance Normalization | Each example/channel over spatial positions | Often useful when instance appearance statistics matter |
| RMSNorm | Scale using root mean square, without mean subtraction | A different normalization rule, common in some Transformers |

Normalization can improve optimization, but “it makes every layer normally distributed” is not the definition. Feature scaling before the model and activation normalization inside the model are separate steps.

References: [PyTorch BatchNorm](https://docs.pytorch.org/docs/2.15/generated/torch.nn.BatchNorm2d.html), [Keras LayerNorm](https://keras.io/api/layers/normalization_layers/layer_normalization/).

<a id="dl-regularization"></a>
### 4.5 · Regularization and generalization

| Method | What it does | Check |
|---|---|---|
| L1 / L2 | Penalize selected parameter values | Which parameters, loss reduction and penalty strength? |
| Weight decay | Shrink weights during the update | Optimizer-dependent relation to L2; bias/norm parameters may use different rules |
| Dropout | Randomly remove some activations during training | Disable at ordinary inference; scaling convention matters |
| Early stopping | Restore a checkpoint chosen using validation | Keep the test set out of the stopping decision |
| Data augmentation | Create label-preserving training variations | A transformation can change the answer: rotating a 6 is not always safe |
| Label smoothing | Replace a hard target distribution with a softened one | Changes training targets; can affect confidence and calibration |
| Mixup / CutMix | Mix training examples or image regions with corresponding target rules | Check task and spatial-label consistency |

With inverted dropout and drop probability 0 ≤ p < 1, a kept activation is divided by **1 − p** during training; ordinary inference keeps the full activation. This preserves the activation’s expected value, not the entire network’s exact prediction.

Use augmentation on training data. Evaluation transforms should be fixed and appropriate; report test-time augmentation if used.

---

<a id="dl-rnn"></a>
## 05 · RNN, LSTM, GRU and sequence models

**A Recurrent Neural Network (RNN) processes an ordered sequence by updating a hidden state.** The state carries information from earlier positions. Recurrent weights are shared across positions.

<a id="dl-rnn-process"></a>
### 5.1 · Read the unrolled RNN

![Unrolled recurrent network sharing weights across sensor readings](../images/curriculum/04-Deep-Learning/009-rnn-unrolled-architecture.png)

| Step | Process |
|---|---|
| Start | Initialize the hidden state, often to zero |
| Read | Take the current sensor reading and previous hidden state |
| Combine | Apply input weights, recurrent weights and a bias |
| Activate | Produce the new hidden state |
| Output | Predict at each position or use a selected final/pooled state |
| Repeat | Pass the state to the next position using the same recurrent parameters |

$$
h_t=\tanh(W_xx_t+W_hh_{t-1}+b_h),\qquad \hat y_t=W_oh_t+b_o
$$

**t** = position/time; **xₜ** = current feature vector; **hₜ₋₁/hₜ** = previous/new hidden states; **Wₓ/Wₕ** = input/recurrent weights; **bₕ** = hidden bias; **Wₒ/bₒ** = output-head parameters; **ŷₜ** = numeric output here. Classification uses a suitable classification head.

Dummy temperatures 22°C, 25°C and 21°C become inputs (temperature − 20)/10. With scalar input weight 0.5, recurrent weight 0.8, zero bias and starting state zero:

| Position | Temperature | Scaled input | New hidden state |
|---|---:|---:|---:|
| 1 | 22°C | 0.2 | tanh(0.5 × 0.2) = **0.099668** |
| 2 | 25°C | 0.5 | tanh(0.5 × 0.5 + 0.8 × 0.099668) = **0.318282** |
| 3 | 21°C | 0.1 | tanh(0.5 × 0.1 + 0.8 × 0.318282) = **0.295540** |

The hidden state is a learned representation, not a temperature reading. A separate head converts it to a prediction.

<a id="dl-bptt"></a>
### 5.2 · Backpropagation Through Time (BPTT)

**BPTT applies backpropagation to the RNN unrolled across positions.** A loss at a later position can affect the recurrent weights through many earlier states.

Forward: earlier state → later state → prediction → loss. Backward: loss → later state → earlier states. Because the same weights are reused, add their gradient contributions across the relevant positions.

Long chains can cause vanishing/exploding gradients. **Truncated BPTT** sends gradients back through a limited window. It saves memory but limits how far the loss can directly train earlier states.

When carrying state across batches, preserve the intended sequence order and reset between unrelated sequences. Detach states at the intended truncation boundary; otherwise the graph can grow across batches.

<a id="dl-lstm"></a>
### 5.3 · LSTM: a controlled memory path

**Long Short-Term Memory (LSTM) adds a cell state and gates that control what to keep, write and expose.** It gives information a more direct additive path through time than a plain RNN.

![LSTM cell showing old memory, forget gate, new memory contribution and output gate](../images/curriculum/04-Deep-Learning/010-lstm-cell-architecture.png)

Read the upper path first: **old cell memory → forget some → add selected new information → new cell memory**. The lower branch decides how much of that memory becomes the visible hidden state.

$$
f_t=\sigma(W_f[x_t;h_{t-1}]+b_f),\quad
 i_t=\sigma(W_i[x_t;h_{t-1}]+b_i)
$$

$$
g_t=\tanh(W_g[x_t;h_{t-1}]+b_g),\quad
 o_t=\sigma(W_o[x_t;h_{t-1}]+b_o)
$$

$$
c_t=f_t\odot c_{t-1}+i_t\odot g_t,\qquad
h_t=o_t\odot\tanh(c_t)
$$

| Symbol / gate | Role |
|---|---|
| [xₜ; hₜ₋₁] | Concatenate current input and previous hidden state |
| W, b with gate subscripts | Learned weight matrix and bias for that gate/candidate |
| σ | Sigmoid; gate values between 0 and 1 |
| fₜ, forget gate | Scale how much old cell memory remains |
| iₜ, input gate | Scale how much candidate information is written |
| gₜ, candidate | New proposed memory values; sometimes written c̃ₜ |
| oₜ, output gate | Control how much transformed cell memory is exposed |
| cₜ | Cell state; distinct from hidden state hₜ |
| ⊙ | Element-by-element multiplication |

**A small gate calculation**

| Given scalar values | Memory update | Exposed hidden state |
|---|---|---|
| Old c = 0.8; f = 0.75; i = 0.4; g = 0.5; o = 0.6 | c new = 0.75 × 0.8 + 0.4 × 0.5 = **0.8** | h new = 0.6 × tanh(0.8) = **0.398422** |

The gate values above are given to show the update. In a trained model, weights and inputs produce them. Gates are learned soft controls, not hand-written true/false decisions.

If forget values stay near one, part of the memory gradient can travel more easily. If gates repeatedly close or other derivatives shrink, learning can still be difficult.

Variants: stacked LSTM adds layers; peephole LSTM lets gates use cell-state information; projected LSTM reduces the exposed hidden width. Ordinary LSTM already has a cell and a hidden state; they are not two separate time directions.

Reference: [PyTorch LSTM definition](https://docs.pytorch.org/docs/2.15/generated/torch.nn.LSTM.html).

<a id="dl-gru"></a>
### 5.4 · GRU: gated state with fewer parts

**A Gated Recurrent Unit (GRU) blends an old hidden state with a new candidate.** It has reset and update gates, with no separate cell state.

![GRU old-state and candidate branches combine into a new hidden state](../images/curriculum/04-Deep-Learning/011-gru-cell-architecture.png)

| Part | Process |
|---|---|
| Reset gate r | Control old-state information used to form the candidate |
| Candidate n | Combine current input with reset-controlled earlier information |
| Update gate z | Blend the old state and candidate |
| New state | Pass the blend to the next position and output head |

Using a **keep-old-state** update convention:

$$
h_t=z_t\odot h_{t-1}+(1-z_t)\odot n_t
$$

**zₜ** = learned update gate; **nₜ** = candidate; **hₜ₋₁/hₜ** = old/new state. A large z keeps more old information in this convention. Some texts define z in the opposite way.

One implementation-specific candidate form is:

$$
n_t=\tanh\left(W_xx_t+b_x+r_t\odot(W_hh_{t-1}+b_h)\right)
$$

**Wₓ/Wₕ/bₓ/bₕ** = learned parameters; **rₜ** = sigmoid reset gate. The reset placement differs across GRU formulations. Use the formula that matches the implementation.

GRU often has fewer parameters than a comparable ordinary LSTM. It is not always more accurate or faster in a specific system. Compare both with a valid split and matching resource budget.

Reference: [PyTorch GRU conventions](https://docs.pytorch.org/docs/2.15/generated/torch.nn.GRU.html).

<a id="dl-bidirectional"></a>
### 5.5 · Bidirectional and deep recurrent networks

![Forward and backward states use the two directions of an available sequence](../images/curriculum/04-Deep-Learning/012-bidirectional-sequence.png)

**Bidirectional RNN, BiLSTM and BiGRU read a sequence in both directions and combine the states.** This helps when the full input is available, such as a completed sentence.

For live next-step forecasting, future observations are unavailable. A backward state must not read those future observations. Reading both ways inside a fully observed past window is a different, potentially valid design.

A **stacked/deep RNN** sends one recurrent layer’s outputs into another recurrent layer. Bidirectionality changes directions; stacking changes depth.

<a id="dl-seq2seq"></a>
### 5.6 · Seq2seq and attention

**Sequence-to-sequence models map one sequence to another.** An encoder reads the source; a decoder creates the target. Input/output lengths can differ.

| Method | How the decoder uses the source |
|---|---|
| Fixed-state encoder–decoder | One compressed state summarizes the source |
| Bahdanau / additive attention | A small learned scoring network compares decoder and encoder states |
| Luong / multiplicative attention | Dot/general multiplicative scoring produces source weights |
| Self-attention | Positions attend to positions in the same sequence |

Attention steps: calculate relevance scores → apply the visibility mask → softmax across allowed source positions → take a weighted sum of source value vectors → use the context for the next computation.

During **teacher forcing**, training supplies the correct previous target token to the decoder. At generation time, the decoder often uses its own previous prediction. This mismatch can allow errors to accumulate. Keep future targets out of the decoder’s current input.

<a id="dl-rnn-applications"></a>
### 5.7 · Match the sequence output and evaluation

| Problem | Output | Check |
|---|---|---|
| Next temperature | Linear regression head on an appropriate state | MAE/RMSE, forecast horizon and rolling backtests |
| Fault in a sensor window | Binary/multiclass head | Rare faults, recall, false alerts and label time |
| Label every position | Head at each valid time step | Mask padding; align labels with positions |
| Text classification | Pooled/final state or bidirectional representation | Split by document/source; avoid identity leakage |
| Translation / generated sequence | Decoder token logits | Sequence quality and generation behavior |

LSTM/GRU for time series use past windows; attention-LSTM adds selected temporal context. A stronger model does not make a random future-leaking split valid. Transformers reduce recurrent sequential processing during training, while RNNs offer a compact carried state; long-context cost and actual hardware performance still need measurement.

---

<a id="dl-cnn"></a>
## 06 · CNNs: filters, feature maps and image architectures

**A Convolutional Neural Network (CNN) reuses learned filters across local regions.** This shares parameters and captures repeated spatial patterns.

<a id="dl-convolution"></a>
### 6.1 · How one filter creates a feature map

![A small input patch, a two-by-two filter and its calculated output map](../images/curriculum/04-Deep-Learning/013-convolution-worked-patch.png)

| Step | Process |
|---|---|
| Place filter | Align the kernel with a small input region |
| Multiply | Multiply corresponding entries across the region and input channels |
| Add | Sum products, then add the filter’s bias |
| Move | Shift by the stride; repeat across positions |
| Activate | Apply an activation, such as ReLU |

In the top-left region of the diagram, the result is **1 × 1 + 2 × 0 + 0 × 0 + 1 × (−1) = 0**, with bias zero. The other regions produce the remaining feature-map values.

Most DL libraries call this convolution but perform **cross-correlation**, without flipping the kernel. The kernel is learned. A feature map records where that learned pattern responds; it is not guaranteed to correspond to one human-named object.

Backpropagation sends gradients to kernel values from every location where they were used. Those contributions add because the kernel weights are shared.

<a id="dl-cnn-shapes"></a>
### 6.2 · Stride, padding, dilation and receptive field

| Concept | Effect | Main trade-off |
|---|---|---|
| Kernel size | Size of one filter’s local view | Larger kernels usually cost more |
| Stride | How far the filter moves | Larger strides reduce output resolution |
| Padding | Add boundary values | Controls edge treatment and output size |
| Dilation | Space out kernel positions | Larger receptive field without filling every intermediate position |
| Input channels | Features summed by each ordinary filter | RGB has three channels; later channels are learned features |
| Output channels | Number of learned filters/maps | More representation capacity and compute |
| Receptive field | Input region that can affect an output | The theoretical field can differ from the effective learned influence |

For one spatial dimension with symmetric padding:

$$
O=\left\lfloor\frac{I+2P-D(K-1)-1}{S}+1\right\rfloor
$$

**I/O** = input/output size; **P** = padding on each side; **D** = dilation; **K** = kernel size; **S** = stride; **⌊ ⌋** = round down. Apply separately to height and width. “Same” padding rules depend on stride and the implementation.

<a id="dl-cnn-architecture"></a>
### 6.3 · Follow a complete CNN prediction

![CNN from an RGB image through convolution, pooling, feature extraction and the output head](../images/curriculum/04-Deep-Learning/014-cnn-architecture.png)

*Both convolutions use 3 × 3 kernels, stride 1 and padding 1. Max pooling uses a 2 × 2 window and stride 2.*

| Stage | What happens |
|---|---|
| RGB image | Keep spatial structure; normalize using the intended preprocessing |
| Convolution + ReLU | Learn local features and apply nonlinearity |
| Max pooling | Keep the strongest value in each region; reduce spatial resolution |
| Further convolution | Combine earlier maps into more complex patterns |
| Global average pooling | Average each channel over its spatial positions |
| Dense output head | Convert the channel vector into task logits or numeric targets |

For the diagram’s final 16 features, a dense head with two logits has **16 × 2 + 2 = 34 parameters**. Softmax can turn those logits into two exclusive class probabilities. Train using the logits expected by the loss.

A standard 2D convolution has **(KₕK_wC_in + 1)C_out** parameters when it includes biases. **Kₕ/K_w** = kernel dimensions; **C_in/C_out** = input/output channels. Spatial reuse means the parameter count does not multiply by the number of image positions.

<a id="dl-pooling"></a>
### 6.4 · Pooling and efficient convolutions

| Operation | Role | Limit |
|---|---|---|
| Max pooling | Select the largest local response | Can discard fine location detail |
| Average pooling | Summarize local responses | Can blur a small strong signal |
| Global average pooling | Convert each feature map to one value | Loses detailed location information |
| 1 × 1 convolution | Mix channels at each position | No wider spatial view by itself |
| Depthwise convolution | Filter each input channel separately | Needs another operation to mix channels |
| Pointwise convolution | A 1 × 1 operation that mixes channels | Often follows a depthwise operation |
| Grouped convolution | Divide channel connections into groups | A different capacity/compute trade-off |
| Transposed convolution | Learn an upsampling operation | Not a true inverse of convolution; can create checkerboard artifacts |

Pooling does not learn ordinary kernel weights. A CNN’s translation behavior also depends on boundaries, stride, pooling and training; “perfectly translation invariant” is too broad a claim.

<a id="dl-classic-cnns"></a>
### 6.5 · CNN architecture families

| Architecture | Main idea | Problem addressed |
|---|---|---|
| LeNet | Convolution and pooling with a small classifier | Early compact image recognition |
| AlexNet | Deeper learned visual features with ReLU and practical training choices | Learn large-scale image representations |
| VGGNet | Repeated small convolutions | A simple, regular depth pattern; can be costly |
| GoogLeNet / Inception | Parallel branches with different processing scales | Capture varied patterns while controlling compute |
| ResNet | Add a shortcut around learned transformations | Make deep optimization easier |
| DenseNet | Concatenate earlier feature maps into later layers | Reuse features; memory/channel growth matters |
| MobileNet | Depthwise/pointwise operations; later variants add other efficient blocks | Reduce mobile/edge compute |
| EfficientNet | Balance depth, width and resolution | Scale capacity with a coordinated resource budget |

![Inception-style parallel convolution and pooling branches](../images/curriculum/04-Deep-Learning/016-inception-parallel-branches.png)

Inception branches see different patterns; concatenation joins channels. DenseNet also concatenates features, but its connectivity pattern is different. Concatenation increases channels; elementwise addition requires compatible shapes.

<a id="dl-residual"></a>
### 6.6 · Residual connections and gradient flow

![A residual path adds the input or its projection to learned features](../images/curriculum/04-Deep-Learning/015-residual-architecture.png)

$$
y=x+F(x)
$$

**x** = block input; **F** = learned transformation; **y** = block output. Use a projection when shapes differ. The learned branch can focus on a change to the input instead of relearning the whole mapping.

A backward signal has a direct route through the shortcut as well as through F. This improves optimization; it does not remove all gradient or generalization problems. Some ResNet blocks place normalization/activation before the addition; others use a different arrangement.

Reference: [Deep Residual Learning](https://arxiv.org/abs/1512.03385). Spatial arithmetic: [D2L padding, stride and dilation](https://d2l.ai/chapter_convolutional-neural-networks/padding-and-strides.html).

---

<a id="dl-transformers"></a>
## 07 · Attention and Transformers

**Attention builds a representation by weighting information from allowed positions. A Transformer combines attention, position information, feedforward layers and residual paths.**

<a id="dl-attention"></a>
### 7.1 · Queries, keys and values

| Part | Simple role |
|---|---|
| Query, Q | What this position is looking for |
| Key, K | What each source position offers for matching |
| Value, V | Information taken from each source position |
| Score | Compatibility between a query and a key |
| Attention weights | Softmax-normalized scores over visible source positions |
| Context | Weighted sum of the value vectors |

Q, K and V are usually learned projections of representations, not literal question/keyword/answer fields.

$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V
$$

**Kᵀ** = transposed key matrix; **dₖ** = key width; **M** = visibility mask, usually zero for allowed positions and a very negative value for blocked positions; softmax is over keys for each query. Scaling controls score magnitude as width grows.

Process: project Q/K/V → calculate scores → scale and mask → softmax → weighted value sum. Attention weights describe this computation; they are not automatically a causal explanation of the final prediction.

<a id="dl-masks"></a>
### 7.2 · Self-attention, cross-attention and masks

![Unmasked and causal attention weights for three dummy token positions](../images/curriculum/04-Deep-Learning/018-attention-and-causal-mask.png)

| Choice | Information source |
|---|---|
| Self-attention | Q, K and V come from the same sequence representation |
| Cross-attention | Queries come from one stream; keys/values from another |
| Causal mask | Prevent access to later positions |
| Padding mask | Prevent padded positions acting as real evidence |
| Local/window mask | Restrict attention to selected neighborhoods |

The image uses constructed scores. Each row sums to one after masking. The first causal position cannot read later tokens; its own visible value receives all the weight.

A padding mask alone does not block future answers. A causal mask alone does not remove padding. Mask meanings and boolean conventions differ by API; test them on a tiny sequence.

<a id="dl-transformer-block"></a>
### 7.3 · Inside a Transformer block

![Pre-normalized Transformer block with attention, MLP and two residual paths](../images/curriculum/04-Deep-Learning/017-transformer-block.png)

| Stage | Process |
|---|---|
| Embed | Convert token IDs or image patches to vectors |
| Add position information | Let the model distinguish order/relative positions |
| Normalize and attend | Mix information across allowed positions |
| Add residual | Keep a route from the earlier representation |
| Normalize and feedforward | Transform each position’s feature vector with an MLP |
| Add residual again | Preserve a direct representation/gradient path |
| Repeat blocks | Build richer contextual representations |
| Task head | Produce token, class, pixel or numeric outputs |

**Multi-head attention** uses several learned projection sets, then combines their outputs. Heads can learn different relationships; each is not guaranteed to have one clean human-named role.

In **pre-norm**, normalize before each learned sublayer, as shown. In **post-norm**, normalization follows the residual addition. Their training behavior differs; use the actual architecture’s rule.

Position choices: fixed sinusoidal encoding, learned absolute embeddings, relative-position biases and **Rotary Position Embeddings (RoPE)**. RoPE rotates query/key components according to position. It is not just another token ID.

<a id="dl-transformer-variants"></a>
### 7.4 · Encoder, decoder and encoder–decoder

![Source encoder states and previous target states meet through cross-attention](../images/curriculum/04-Deep-Learning/019-encoder-decoder-cross-attention.png)

| Family | Visibility / process | Example use |
|---|---|---|
| Encoder-only | Typically reads both sides of the available input | BERT-style understanding and representation learning |
| Decoder-only | Causal self-attention predicts later tokens from earlier ones | GPT-style generation |
| Encoder–decoder | Encode source; causal target decoder cross-attends to source | T5-style text-to-text tasks, translation |
| Vision Transformer (ViT) | Treat image patches as tokens | Image classification or a visual backbone |

Encoder-only, decoder-only and encoder–decoder are architecture patterns, not quality rankings. A generative task can also use non-Transformer models.

<a id="dl-transformer-cost"></a>
### 7.5 · Context length, memory and efficient attention

| Technique | What it changes | Limit |
|---|---|---|
| Standard full self-attention | All query–key pairs in a sequence | Pair interactions grow quadratically with length |
| FlashAttention-style algorithms | Compute exact attention with less memory traffic and without materializing the full score matrix | Do not remove every quadratic compute term |
| Sparse/local attention | Attend to fewer pairs | Some distant interactions need another route |
| KV cache | Reuse earlier keys/values during autoregressive generation | Cache memory grows with context and batch |
| Grouped-query / multi-query attention | Share some key/value projections across query heads | Architecture and quality/efficiency trade-off |
| Position/context extension methods | Adapt position handling for longer inputs | A larger limit does not prove reliable use of distant evidence |

Check both prefill (reading the prompt) and decode (generating later tokens). Training can process many target positions in parallel under a causal mask; ordinary autoregressive generation still creates later tokens step by step.

References: [Attention Is All You Need](https://arxiv.org/abs/1706.03762), [FlashAttention](https://arxiv.org/abs/2205.14135).

---

<a id="dl-generative"></a>
## 08 · Generative models

**A generative model learns a process that can produce samples with patterns related to its training data.** The training objective and sampling process vary by family.

<a id="dl-autoencoders"></a>
### 8.1 · Autoencoders: learn a useful code

**An autoencoder learns to reconstruct an input through an intermediate representation.**

![Basic autoencoder and VAE paths, showing their different latent representations](../images/curriculum/04-Deep-Learning/020-autoencoder-vae-architecture.png)

| Step | Basic autoencoder |
|---|---|
| Encode | Map input x to a code z |
| Decode | Map z to reconstruction x̂ |
| Compare | Calculate a reconstruction loss |
| Backpropagate | Update encoder and decoder weights |

A bottleneck or another constraint prevents a trivial copy. A large unconstrained model can memorize inputs.

| Variant | Change | Main use / limit |
|---|---|---|
| Vanilla / undercomplete | Limit code size | Compression/representation learning; code quality needs evaluation |
| Sparse | Encourage few active code units | Sparsity does not guarantee semantic meaning |
| Denoising | Corrupt input, reconstruct the clean target | Learn stable structure; choose realistic corruption |
| Variational (VAE) | Learn an approximate latent distribution and regularize it toward a prior | Supports sampling; reconstruction and latent constraints must balance |
| Vector-Quantized VAE (VQ-VAE) | Select discrete codebook entries | Needs codebook and commitment training; codes can be underused |

An ordinary autoencoder does not ensure that arbitrary random codes decode into useful samples. For anomaly detection, reconstruction error can help, but a model may also reconstruct anomalies well.

<a id="dl-vae"></a>
### 8.2 · VAE: distribution, sampling and loss

The encoder predicts latent **μ** and **σ**. Sample noise **ε ~ N(0,I)** and set:

$$
z=\mu+\sigma\odot\epsilon
$$

**μ/σ** = latent mean/standard deviation; **ε** = standard normal noise; **z** = sampled code; **I** = identity covariance. This **reparameterization** lets gradients train the distribution parameters through the sampled code.

The usual VAE training objective balances **reconstruction likelihood** with a **KL-divergence term** comparing the approximate posterior q(z given x) with the prior p(z). KL divergence measures distribution mismatch, not ordinary squared distance.

A common minimized negative-ELBO objective is:

$$
L_{VAE}=-\mathbb{E}_{q_\phi(z\mid x)}[\log p_\theta(x\mid z)]
+D_{KL}\big(q_\phi(z\mid x)\,\|\,p(z)\big)
$$

**qφ** = encoder’s approximate posterior; **pθ(x given z)** = decoder likelihood; **p(z)** = latent prior; **E** = average over sampled latent codes; **D_KL** = KL divergence; **φ/θ** = encoder/decoder parameters. The decoder likelihood determines the reconstruction term; it is not always plain MSE.

Training: encode x → sample z → decode → calculate both terms → backpropagate. Generation: sample z from the prior → decode. Posterior collapse occurs when the decoder learns to ignore the latent code.

References: [VAE paper](https://arxiv.org/abs/1312.6114), [VQ-VAE paper](https://arxiv.org/abs/1711.00937).

<a id="dl-gans"></a>
### 8.3 · GANs: generator and discriminator

**A Generative Adversarial Network (GAN) trains a generator against a discriminator or critic.**

![GAN generator creates fake samples while the discriminator compares real and generated data](../images/curriculum/04-Deep-Learning/021-gan-architecture.png)

| Step | What happens |
|---|---|
| Sample noise | Draw a latent vector z |
| Generate | G maps z, and optional conditions, to a fake sample |
| Train discriminator | Compare real samples with generated samples using the chosen objective |
| Train generator | Freeze discriminator parameters for this update but keep the gradient path through it to G |
| Alternate | Repeat updates and check sample quality/diversity |

For a common logistic GAN, minimize:

$$
L_D=-\mathbb{E}_x[\log D(x)]-\mathbb{E}_z[\log(1-D(G(z)))],\qquad
L_G=-\mathbb{E}_z[\log D(G(z))]
$$

**x** = real sample; **z** = sampled noise; **G** = generator; **D** = discriminator’s real-probability output; **E** = averaging over real/noise samples. D raises real scores and lowers fake scores. This non-saturating G loss raises fake samples’ real scores. WGAN uses a different critic objective.

**Mode collapse** means poor sample diversity, such as generating only a few patterns. **Instability** can come from an unbalanced training game. A discriminator near chance is not sufficient evidence of a good generator; it could also be weak or broken.

| Variant | Main idea |
|---|---|
| DCGAN | Convolutional generator/discriminator patterns |
| Conditional GAN | Condition generation and discrimination on labels or other information |
| WGAN | Use a Wasserstein-related critic objective with a Lipschitz constraint |
| StyleGAN | Control generation through style-based transformations |
| CycleGAN | Learn unpaired domain mappings with cycle consistency |

Cycle consistency does not guarantee that medically or semantically important content is preserved. Check the application, not only visual realism.

Reference: [Generative Adversarial Networks](https://arxiv.org/abs/1406.2661).

<a id="dl-diffusion"></a>
### 8.4 · Diffusion: learn to remove added noise

**Diffusion models learn a reverse process for a known corruption/noising process.**

![A small synthetic training image becomes noisier under the known forward process](../images/curriculum/04-Deep-Learning/022-diffusion-noising.png)

| Training | Sampling |
|---|---|
| Start with a training sample | Start with noise |
| Choose a noise level/time t | Follow the chosen reverse-time schedule |
| Add noise using a known rule | Predict noise, score or another trained target |
| Give noisy sample and t to the network | Use the sampler’s update rule |
| Compare its output with the known training target | Repeat toward a sample; decode if working in latent space |
| Update the network | No target image is supplied during ordinary generation |

For a common DDPM forward parameterization:

$$
x_t=\sqrt{\bar\alpha_t}\,x_0+\sqrt{1-\bar\alpha_t}\,\epsilon
$$

**x₀** = clean sample; **xₜ** = noisy sample; **t** = noise step; **ᾱₜ** = cumulative signal-retention factor from the schedule; **ε** = standard normal noise. A noise-prediction model learns ε from xₜ and t. Generation is not simply subtracting one guessed noise image once.

Score-based models learn a score related to the gradient of log density. DDPM and score-based descriptions connect under suitable formulations. Faster samplers change the numerical sampling process and can trade quality for speed.

![Latent diffusion: encode images, denoise latent codes with conditioning, then decode](../images/curriculum/04-Deep-Learning/023-latent-diffusion-architecture.png)

**Latent diffusion** denoises compressed representations to reduce cost. A U-Net or Transformer can be the denoiser. Text conditioning often enters through attention. Classifier-free guidance combines conditional and unconditional predictions; stronger guidance can affect diversity and artifacts.

Stable Diffusion is a latent-diffusion family. DALL·E names a family whose versions use different mechanisms; not every version has the same architecture. Reference: [DDPM](https://arxiv.org/abs/2006.11239).

<a id="dl-flows"></a>
### 8.5 · Flows, autoregressive models and comparison

![Normalizing flow maps a simple base distribution through invertible transformations](../images/curriculum/04-Deep-Learning/024-normalizing-flow.png)

**A normalizing flow uses invertible transformations to map a simple distribution to a data distribution.** Its likelihood accounts for how each transformation stretches or compresses volume, using a Jacobian determinant. Invertibility and tractable determinants constrain the layers.

An **autoregressive model** breaks a joint prediction into ordered conditional predictions: predict one element given earlier elements, then continue. Tokens, pixels or discrete latent codes can be generated this way.

**Flow matching / rectified-flow methods** learn a velocity field for transporting samples between distributions. Flow matching can train continuous normalizing flows; it is a different training construction from a stack of classic discrete invertible flow layers. See [Flow Matching](https://arxiv.org/abs/2210.02747).

| Family | Training signal | Sampling / common issue |
|---|---|---|
| VAE | Reconstruction + distribution regularization | Sample latent then decode; blurry reconstructions/posterior collapse in some setups |
| GAN | Adversarial objectives | Generator pass; instability and mode collapse |
| Diffusion | Denoising/score-related objective | Repeated sampler steps; cost and conditioning failures |
| Normalizing flow | Change-of-variables likelihood | Invertible mapping; architectural constraints |
| Autoregressive | Conditional likelihood | Ordered generation; error accumulation and latency |

Use held-out likelihood only where comparable and meaningful. For images, FID and precision/recall-style generation measures provide partial evidence; preprocessing, sample count and reference dataset matter. Check diversity, condition adherence, memorization and human/task quality as well.

---

<a id="dl-workflow"></a>
## 09 · End-to-end deep learning workflow

**Choose the prediction task before choosing the architecture.** The target, available information and evaluation split come first.

![Deep learning workflow from task and split through debugging, validation and final testing](../images/curriculum/04-Deep-Learning/025-dl-experiment-workflow.png)

<a id="dl-data"></a>
### 9.1 · Data, labels and split design

| Step | What to do | Problem avoided |
|---|---|---|
| Define | State output, units, cutoff and action | Solving the wrong problem |
| Inspect | Check labels, duplicates, missing values and corrupted files | Learning data errors |
| Split | Separate people, sources, devices or time when required | Leakage through related examples |
| Prepare | Fit learned preprocessing on training only | Validation influencing preparation |
| Batch | Build examples, targets and valid-position masks | Misaligned labels or padding loss |
| Baseline | Compare a simple rule and suitable small/pretrained model | Paying for complexity that does not help |

Examples: frames from one video should not leak across splits; patients should be split by identity where the goal is new-patient prediction; future forecasts need chronological evaluation. Deduplicate before claims about generalization.

Image resizing must transform boxes/masks consistently. Text normalization must not erase meaningful labels. Audio chunking must not place the same speaker/recording on both sides of a speaker-generalization test.

<a id="dl-experiment"></a>
### 9.2 · Build an experiment in a useful order

| Stage | Process |
|---|---|
| Tiny check | Inspect one batch and its targets; run one forward pass |
| Learning check | Temporarily try to overfit one small batch |
| Baseline run | Use a small model and reasonable settings |
| Validation | Compare the main metric, error slices and resource use |
| Improve | Change one useful aspect; record the result |
| Selection | Choose architecture, preprocessing, threshold and checkpoint using development data |
| Final test | Evaluate the frozen choice on the untouched test |
| Handover | Save the full prediction process and monitor real outcomes |

**Tune a small set of useful settings**

| Setting | What changes | Keep in view |
|---|---|---|
| Learning rate and optimizer | How updates move | Loss stability and convergence |
| Depth, width and attention heads | Representation and compute | Validation quality and memory |
| Dropout and weight decay | Amount/type of regularization | Underfitting as well as overfitting |
| Batch size and accumulation | Data per effective update | Memory, optimization and normalization behavior |
| Resolution/context and augmentation | Information and training variation | Task validity and serving cost |

Use a fixed trial budget and suitable validation or nested evaluation. Compare random/grid/Bayesian search only with the same honest evaluation rules; the [ML tuning section](../03-Machine-Learning/Machine-Learning.md#ml-tuning) explains those methods.

An **ablation** changes/removes one component to check its value. Keep split, budget and evaluation comparable. Search budgets and repeated validation choices affect how much we can trust the best score.

<a id="dl-checkpoints"></a>
### 9.3 · Reproducibility and checkpointing

Save model weights, architecture/configuration, preprocessing/tokenizer, optimizer state, scheduler state, mixed-precision scaler state when used, training position and random-number states where needed.

Weights alone can support inference if the rest of the model/preprocessing is known. To resume the same training process, save the required training state too. Record data versions, splits, framework versions and relevant hardware settings.

A fixed seed helps repeat a run; it does not prove stability. Different devices or nondeterministic operations may still change results. Use a practical reproducibility level and report it.

---

<a id="dl-practical"></a>
## 10 · Frameworks, training loops and debugging

**The framework stores tensors, evaluates the model and calculates derivatives.** We still control the task, data, loss and evaluation.

<a id="dl-frameworks"></a>
### 10.1 · PyTorch, TensorFlow/Keras and JAX

| Framework / part | Role |
|---|---|
| PyTorch tensors | Arrays with device, type and optional gradient tracking |
| `torch.nn` | Layers, modules and losses |
| Autograd | Derivatives through recorded operations |
| Dataset / DataLoader | Construct examples and batches |
| TensorFlow Core | Tensor operations, differentiation and execution tools |
| Keras API | Layer/model/training abstractions; backend support depends on the setup |
| JAX | Array computation with transformations such as `grad`, `jit` and `vmap` |

**Device placement** means putting model and required tensors on compatible CPU/GPU/accelerator devices. Class IDs commonly need integer types; continuous features and activations use suitable floating-point types.

TorchScript appears in older PyTorch workflows. Current PyTorch documentation marks it deprecated and points toward `torch.export` for export use cases. TensorFlow Lite is now named **LiteRT** in Google’s on-device ecosystem. Check export/runtime support for the actual model and target hardware.

References: [TensorFlow/Keras quickstart](https://www.tensorflow.org/tutorials/quickstart/beginner), [JAX differentiation](https://docs.jax.dev/en/latest/automatic-differentiation.html), [PyTorch TorchScript notice](https://docs.pytorch.org/docs/stable/notes/cpu_threading_torchscript_inference), [LiteRT](https://ai.google.dev/edge/litert).

<a id="dl-loop"></a>
### 10.2 · The training loop

| In order | What happens |
|---|---|
| Training mode | Enable training behavior such as dropout |
| Load batch | Features, targets and masks on suitable devices |
| Clear gradients | Remove unwanted earlier accumulated gradients |
| Forward | Calculate logits/predictions |
| Loss | Compare with valid targets using the correct reduction |
| Backward | Calculate parameter gradients |
| Clip if needed | With mixed precision, apply norm clipping after unscaling |
| Optimizer step | Update trainable parameters |
| Validation | Use evaluation mode and no-gradient inference where appropriate |
| Save / stop | Record metrics and keep the chosen best checkpoint |

`eval()` changes layer behavior. It does **not** itself switch off autograd. A no-gradient context avoids derivative recording; it does **not** itself turn dropout off. Use both where the framework requires them.

<details>
<summary>The same one-order calculation in PyTorch — optional code</summary>

```python
import torch

x = torch.tensor(2.0, dtype=torch.float64)  # distance / 10 km
y = torch.tensor(5.0, dtype=torch.float64)  # delivery minutes / 10
params = [torch.nn.Parameter(torch.tensor(v, dtype=torch.float64))
          for v in (0.5, 0.1, 2.0, 0.2)]
w1, b1, w2, b2 = params
optimizer = torch.optim.SGD(params, lr=0.01)

def predict():
    return w2 * torch.relu(w1 * x + b1) + b2

optimizer.zero_grad()
loss = 0.5 * (predict() - y).square()
loss.backward()
optimizer.step()
with torch.no_grad():
    print(round(predict().item() * 10, 3))  # 29.849 minutes
```

This verifies the arithmetic in sections 02–03. It is one update on one dummy order, not an end-to-end generalization test.

</details>

<a id="dl-debugging"></a>
### 10.3 · Debug before adding complexity

| Symptom | First checks | Useful action |
|---|---|---|
| Cannot overfit one small batch | Labels, loss, shapes, masks, gradient path, trainable parameters | Fix the implementation first; temporarily simplify regularization |
| Loss stays flat | Learning rate, detached tensors, frozen layers, target scaling | Inspect gradients and actual parameter changes |
| Loss becomes NaN/Inf | Invalid data, overflow, huge updates, invalid logs | Check values and numerics; reduce scale/rate where justified |
| Excellent train, weak validation | Leakage/split mismatch, small data, excess capacity | Audit the split; regularize or improve data |
| Validation changes with batch order | Train/eval mode, BatchNorm behavior, state carried between unrelated sequences | Correct mode/state handling |
| Output has the wrong shape | Broadcasting, channels, sequence layout | Assert shapes at each boundary |
| Good score but implausible results | Preprocessing mismatch, target shortcut, wrong labels | Inspect actual examples and failure slices |

Track activation and gradient distributions, not only the final loss. Gradients equal to `None` can mean a disconnected path or an intentionally unused parameter; zero gradients have a different meaning.

<a id="dl-profile"></a>
### 10.4 · Profile the real bottleneck

| Bottleneck | What to measure | Possible improvement |
|---|---|---|
| Data loading | Time waiting for the next batch | Better preprocessing/cache/prefetch and suitable workers |
| Compute | Time in kernels and operations | Suitable batch shape, precision, compiler or architecture |
| Memory | Parameters, gradients, optimizer states, saved activations | Smaller microbatch, checkpointing, sharding |
| Transfers | CPU–accelerator copy and synchronization time | Reduce unnecessary transfers/synchronization |
| Generation | Prompt prefill and per-token decode latency | Context/cache/batching choices |

Measure representative workloads after warmup. GPU work is often asynchronous; naive host timing can be misleading. High parameter count, high FLOPs and high measured latency are related but not identical.

---

<a id="dl-transfer"></a>
## 11 · Transfer and representation learning

**Transfer learning reuses a representation learned on earlier data or tasks.** It can reduce the labelled data and training needed for a related task.

![Pretrained backbone, new head, selective unfreezing and fine-tuning](../images/curriculum/04-Deep-Learning/026-transfer-learning.png)

<a id="dl-transfer-process"></a>
### 11.1 · Feature extraction and fine-tuning

| Step | Process | Why |
|---|---|---|
| Check source | Understand pretrained data, preprocessing and intended outputs | Avoid incompatible inputs or contamination |
| Replace head | Match the new target/classes | The old task’s output is usually wrong for the new one |
| Freeze backbone | Train a new head using fixed representations | A useful small-data baseline |
| Unfreeze selectively | Update selected backbone layers | Adapt when fixed features are insufficient |
| Fine-tune | Usually use a smaller backbone learning rate; validate | Large updates can damage useful earlier features |
| Compare | Check against the frozen and simple baselines | Adaptation can hurt as well as help |

Freezing gradients is not the same as fixing BatchNorm running statistics. Set the intended behavior explicitly. Domain adaptation addresses source-to-target mismatch; it does not guarantee the transferred knowledge remains useful.

<a id="dl-representation"></a>
### 11.2 · Self-supervised and contrastive learning

| Method | Learning signal | Check |
|---|---|---|
| Masked prediction | Recover hidden tokens, patches or signal portions | Do not reveal the masked target through another path |
| Contrastive learning | Match positive views relative to mismatches | Positive views and negatives must reflect the desired invariance |
| Self-distillation | A student learns from another view/model target | Avoid collapse using the method’s intended constraints |
| Reconstruction | Recover input or clean data | Reconstruction alone may preserve unhelpful details |

Representation collapse means many different examples receive nearly the same embedding. A contrastive objective often prevents it using mismatches; other methods use teacher/stop-gradient/variance constraints.

Evaluate with a frozen-feature **linear probe**, retrieval, or fine-tuning on held-out tasks. A low pretraining loss does not prove that the representation helps the application.

<a id="dl-adaptation"></a>
### 11.3 · Multi-task, few-shot, continual and federated training

| Setting | Main issue |
|---|---|
| Multi-task learning | Share a backbone but balance losses so one task does not dominate |
| Few-shot learning | New tasks/classes have few labelled examples; separate tasks in evaluation |
| Meta-learning | Learn across tasks to adapt quickly; adaptation and test data must remain separate |
| Continual learning | Learn new data without forgetting earlier useful behavior |
| Federated learning | Train across clients; non-identical client data and communication matter |

Replay, suitable regularization and task-specific adapters can reduce forgetting. Federated training does not automatically prevent private information leaking through model updates. The [ML related-settings section](../03-Machine-Learning/Machine-Learning.md#ml-related-advanced) explains the shared concepts.

---

<a id="dl-efficiency"></a>
## 12 · Memory, distributed training and deployment

**A model must fit the available memory and finish within the useful time budget.** Optimize the measured bottleneck while checking quality.

<a id="dl-precision"></a>
### 12.1 · Mixed precision and memory

| Technique | What it changes | Main check |
|---|---|---|
| Mixed precision | Use lower precision for suitable operations and higher precision where needed | Stability, supported hardware and loss scaling where required |
| Gradient accumulation | Combine several microbatch gradients before an update | Correct effective batch size and loss scaling |
| Activation checkpointing | Recompute some forward activations during backward | Saves memory at extra compute cost |
| Smaller sequence/image/batch | Reduce activation/storage needs | Information loss or changed optimization |
| Optimizer-state reduction/sharding | Store less state per device | Communication and implementation complexity |

FP16 can need loss scaling to avoid underflow. BF16 has a wider exponent range but less mantissa precision than FP32; it still needs numerical checks. Mixed precision is not the same as quantized inference.

<a id="dl-distributed"></a>
### 12.2 · Data, tensor and pipeline parallelism

![Data parallel workers process different examples and synchronize gradients](../images/curriculum/04-Deep-Learning/027-data-parallel-training.png)

| Method | Split what? | Main cost |
|---|---|---|
| Data parallelism | Each worker has a model copy and different data | Gradient synchronization; duplicates/sampling need care |
| Tensor parallelism | Parts of operations/weight tensors across devices | Frequent communication within layers |
| Pipeline parallelism | Different layer groups on different devices | Pipeline bubbles and microbatch scheduling |
| Parameter/state sharding | Weights, gradients or optimizer states | Gathering and communication costs |

Data-parallel workers apply consistent updates after synchronization. BatchNorm may need an explicit synchronized variant if cross-worker batch statistics are intended. Distributed speedup depends on compute, communication and input loading; adding devices is not a guaranteed proportional gain.

<a id="dl-compression"></a>
### 12.3 · Quantization, pruning and distillation

| Method | Process | What can go wrong? |
|---|---|---|
| Post-training quantization | Convert supported values/operations to lower precision after training | Calibration data and activation outliers affect quality |
| Quantization-aware training | Simulate quantization effects during training | More training complexity; deployment arithmetic must match |
| Pruning | Remove selected weights, channels or blocks | Unstructured sparsity may not speed up unsupported hardware |
| Knowledge distillation | Train a student from teacher targets/representations | Student can inherit teacher errors; task data still matter |
| Architecture compression | Use a smaller model or efficient blocks | Lower capacity may hurt difficult cases |

For distillation, soft targets can show relationships among classes beyond a hard label. A temperature softens logits; training-loss scaling must match the chosen formulation. Compare the compressed model on important slices, not just its overall score.

<a id="dl-serving"></a>
### 12.4 · Export, inference and monitoring

Save preprocessing, tokenizer/vocabulary, architecture settings, weights, label mapping, output units and task thresholds. Confirm that exported/runtime predictions match the reference within suitable numerical tolerance.

Check supported operators, dynamic shapes, memory, latency and concurrency on the target device. Warmup, batching and caching can change measured serving behavior. Track resource failures as well as prediction quality.

Reference workflow: [PyTorch export](https://docs.pytorch.org/docs/main/user_guide/torch_compiler/export.html). Deployment and model operations are expanded in [MLOps, LLMOps and Production](../07-MLOps-Deployment/MLOps.md).

---

<a id="dl-language-models"></a>
## 13 · Language models: data, training and generation

**A language model learns probabilities over token sequences.** A token can be a word piece, character, byte or another unit chosen by the tokenizer. Predicting tokens is not the same as verifying facts.

![Causal language modeling uses shifted targets during training and earlier tokens during generation](../images/curriculum/04-Deep-Learning/028-causal-language-model.png)

<a id="dl-lm-data"></a>
### 13.1 · Text data and tokenization

| Stage | Process | Main check |
|---|---|---|
| Collect | Choose task-relevant sources and mixture weights | Quality, coverage and permitted use |
| Cleaning and deduplication | Remove corrupted or repeated material | Repetition can dominate learning |
| Tokenize | Convert text into IDs using a fixed tokenizer | Special tokens, languages and token lengths |
| Split | Hold out suitable sources/tasks/time periods | Benchmark contamination and near-duplicate leakage |
| Pack/batch | Combine valid sequences efficiently | Document boundaries, attention masks and loss masks |
| Budget | Count training tokens and actual compute | Parameters alone do not describe training effort |

Padding tokens should not contribute ordinary target loss. Packing several documents into one sequence needs a clear boundary/attention policy. Do not accidentally train on a test answer just because it appears on another source page.

<a id="dl-lm-objectives"></a>
### 13.2 · Causal and masked language modeling

| Objective | Input and target | Typical architecture |
|---|---|---|
| Causal language modeling | Earlier tokens predict the next token | Decoder-only or an autoregressive decoder |
| Masked language modeling | Predict hidden tokens using the permitted surrounding context | BERT-style encoder |
| Denoising text-to-text | Reconstruct target text from a corrupted source | Encoder–decoder, such as T5-style models |

For causal training, input “the parcel arrives” aligns with next-token targets shifted by one position, with defined start/end handling. The causal mask blocks future answers even though many positions are computed in one training pass.

Cross-entropy averages negative log probability of correct target tokens. **Perplexity = exp(average token negative log likelihood)** with natural logs. Lower is better on a comparable tokenization/evaluation setup. Different tokenizers make perplexity values hard to compare directly.

<a id="dl-lm-adaptation"></a>
### 13.3 · Full fine-tuning and PEFT

| Method | What is trained | Useful trade-off |
|---|---|---|
| Full fine-tuning | Most/all base parameters | Flexible, but expensive and can forget earlier behavior |
| Adapters | Small inserted trainable modules | More parameters at inference unless merged/handled appropriately |
| Prefix tuning | Learned representations used as prefixes in the intended layers | The precise mechanism differs from plain text prompting |
| LoRA | Low-rank updates to selected weight matrices | Fewer trainable parameters; rank and target modules matter |
| QLoRA | Low-rank adaptation with a quantized frozen base model | Saves base-weight memory; compute and optimizer memory still exist |

For one LoRA-adapted matrix:

$$
W_{adapted}=W_{base}+\frac{\alpha}{r}BA
$$

**W_base** = frozen matrix of shape m × n; **A** = r × n; **B** = m × r; **r** = chosen rank; **α** = scaling setting. Learn A and B rather than all mn entries. The low-rank update may be merged when the model/runtime supports it.

Instruction tuning trains on instruction–response examples. Use task-relevant quality data and valid response masks. Evaluate the tuned model against the base model to see both improvements and regressions.

Reference: [LoRA](https://arxiv.org/abs/2106.09685).

<a id="dl-lm-preferences"></a>
### 13.4 · Preference training, RLHF and DPO

| Stage / method | What it learns |
|---|---|
| Pretraining | Broad prediction patterns from the chosen data objective |
| Supervised instruction tuning | Desired response behavior from demonstrations |
| Preference data | Which response is preferred under a rubric |
| RLHF | In a common setup, fit a reward model and optimize a policy against it with a reference constraint |
| Direct Preference Optimization (DPO) | Train on preferred/rejected response pairs relative to a reference without fitting a separate reward model in the standard formulation |

Preferences reflect the data and rubric; they are not a universal truth score. Reward hacking means improving the learned reward without achieving the intended goal. Check factuality, task success, robustness and regressions separately.

Reference: [DPO](https://arxiv.org/abs/2305.18290).

<a id="dl-lm-decoding"></a>
### 13.5 · Decoding and generation

| Strategy | Process | Main effect |
|---|---|---|
| Greedy | Pick the highest-probability allowed token | Deterministic under a fixed computation, but not guaranteed best complete sequence |
| Beam search | Keep several high-scoring partial sequences | Useful for some tasks; length bias/repetition need care |
| Temperature | Divide logits by T > 0 before softmax | Larger T usually flattens probabilities; smaller T sharpens them |
| Top-k sampling | Sample among the k highest-scoring tokens | A fixed candidate count |
| Top-p / nucleus sampling | Keep a set reaching the chosen probability mass | Candidate count adapts to the distribution |
| Constrained decoding | Restrict tokens according to a grammar/schema | Valid structure does not guarantee correct content |

Stop at a defined end token, length limit or other rule. Too-short limits can cut off an answer; longer generation can increase latency and unwanted content. A fixed random seed does not guarantee identical results across every runtime.

In-context learning uses examples in the prompt without changing model weights. Zero-shot/few-shot prompting describe prompt examples, not proof that the task was absent from pretraining. Reasoning-oriented prompts can change behavior; explanations still need checking against evidence and outcomes.

<a id="dl-lm-evaluation"></a>
### 13.6 · Scaling and evaluation

**Scaling laws describe empirical relationships among data, parameters, compute and loss under a stated setup.** They do not guarantee a particular skill at a particular size. Some apparently sudden “emergent abilities” depend on the metric or threshold used to measure them.

| Evaluate | What to check |
|---|---|
| Base versus tuned | Task gains and losses on the same held-out cases |
| Capability | Correct answers, format and useful task completion |
| Factual grounding | Whether claims match the supplied evidence |
| Robustness | Paraphrases, long context, noisy and unfamiliar inputs |
| Human/judge scoring | Rubric agreement, judge calibration and position/length bias |
| Regression suite | Earlier useful capabilities and safety-related behavior |
| Resources | Token budget, memory, latency and throughput |

Model-family examples in the wider ecosystem include OpenAI GPT, Google PaLM/Gemini, Meta LLaMA, Anthropic Claude and Mistral/Mixtral. These are names, not an accuracy ranking or a claim that every family discloses the same architectural details.

A small fine-tuning experiment: choose one task → hold out sources/tasks → run the base model → train a small adapter → evaluate the same rubric → inspect failures → keep the change only if gains justify cost and regressions.

---

<a id="dl-vision"></a>
## 14 · Computer vision: representation, tasks and evaluation

**Computer vision extracts useful information from images or video.** A classifier, detector and segmenter predict different things, so their heads, labels and metrics differ.

<a id="dl-vision-foundations"></a>
### 14.1 · Image representation and classical vision

| Concept | Process / use | Check |
|---|---|---|
| Image representation | Pixel grid with channels, data type and range | RGB/BGR order; 0–255 versus normalized values |
| Color spaces | RGB, HSV, Lab and grayscale describe color differently | Conversion and task relevance |
| Filtering | Smooth, sharpen or remove selected noise patterns | Can remove small defects along with noise |
| Edge detection | Sobel/Canny-style methods find intensity boundaries | An edge is not automatically an object |
| Morphology | Erosion/dilation/opening/closing change mask shapes | Kernel choice and object size |
| Feature detection | Harris corners, SIFT/SURF/ORB-style features | Rotation/scale behavior and resource constraints |
| Feature matching | Compare descriptors and reject bad matches | Repeated texture and false matches |
| Image stitching | Estimate geometry, align and blend views | Parallax and unsuitable homography assumptions |
| Optical flow | Estimate apparent motion between frames | Lighting changes, occlusion and large movement |

Classical methods remain useful baselines and preprocessing tools. They do not require a deep network. HOG describes gradient patterns; Haar cascades use selected image features in stages; template matching compares a stored pattern with candidate regions.

<a id="dl-vision-tasks"></a>
### 14.2 · Classification, detection and segmentation

![Object boxes, semantic class regions and instance-specific regions](../images/curriculum/04-Deep-Learning/030-vision-output-types.png)

| Task | Output | Important difference |
|---|---|---|
| Image classification | Class(es) for an image | Does not locate every object |
| Object detection | Boxes + classes + scores | Must locate and identify objects |
| Semantic segmentation | Class for each pixel | Same-class objects share a class label |
| Instance segmentation | Separate mask for each object instance | Distinguishes two objects of the same class |
| Panoptic segmentation | Unified instance “things” and background “stuff” labels | Requires consistent class and instance assignments |
| Interactive segmentation | Mask conditioned on clicks, boxes or other prompts | Evaluate the interaction budget as well as mask quality |

Choose the annotation format first: image label, box coordinates, polygon or mask. Include class definitions, uncertain/ignored regions and quality checks.

<a id="dl-detection"></a>
### 14.3 · Detection architectures and prediction process

| Family | Main idea | Trade-off |
|---|---|---|
| R-CNN | Classify proposed regions | Many separate region computations |
| Fast R-CNN | Share image features; pool proposed regions | Still uses proposals |
| Faster R-CNN | Learn region proposals inside the network | Two-stage detection; good fit depends on task/resources |
| YOLO family | Dense single-stage prediction patterns | Versions differ; measure small-object and crowded-scene behavior |
| SSD | Predictions at several feature-map scales | Multi-scale design and anchor choices matter |
| RetinaNet | Dense detection with focal loss | Addresses easy-negative dominance; labels/noise still matter |
| Transformer/set-based detectors | Predict an object set with a matching objective | Different matching/postprocessing assumptions |

Process: encode image → create candidate/object predictions → predict box coordinates and classes → decode/scale coordinates → apply the model’s intended filtering/postprocessing → return detections.

Many detectors use **Non-Maximum Suppression (NMS)** to remove overlapping duplicate boxes. It can also remove nearby real objects if settings are unsuitable. Some set-prediction detectors use a different strategy. Anchors, anchor-free points and set queries are different detection parameterizations.

<a id="dl-segmentation"></a>
### 14.4 · Segmentation architectures

![U-Net-style downsampling, upsampling and spatial skip features](../images/curriculum/04-Deep-Learning/029-unet-architecture.png)

| Architecture | Main idea |
|---|---|
| FCN | Produce spatial predictions with convolutional features |
| U-Net | Encoder for context; decoder and skip features for detail |
| SegNet | Encoder–decoder using pooling-index information in its design |
| DeepLab | Dilated context and multi-scale spatial processing in its variants |
| Mask R-CNN | Add an instance-mask branch to a region-based detector |

Read the U-shaped path: build coarse contextual features → upsample → merge corresponding encoder features → predict pixel labels. The first encoder layers produce high-resolution features; the final head converts decoder features to masks.

Train with suitable cross-entropy, Dice/overlap or combined objectives. Resize masks with a label-safe rule; ordinary image interpolation can invent invalid class IDs.

<a id="dl-vision-metrics"></a>
### 14.5 · IoU, detection AP and mask metrics

**Intersection over Union (IoU)** compares overlap with total occupied area:

$$
IoU=\frac{|A\cap B|}{|A\cup B|}
$$

**A/B** = actual and predicted box or mask regions; **| |** = area/pixel count. In the detection illustration, each box has area 25, overlap is 12 and union is 38, so **IoU = 12/38 = 0.316**.

| Measure | What it checks | Limit |
|---|---|---|
| Detection precision/recall | Correct matched detections versus extra/missed objects | Matching class and IoU rules must be stated |
| Detection AP / mAP | Score-ranked detection quality, often averaged over classes and specified IoU thresholds | Report the exact benchmark protocol; AP@0.5 is not the same as averaging 0.5–0.95 |
| Mean IoU | Average class-region overlap | Small/rare classes and ignored pixels need attention |
| Dice coefficient | 2 × intersection / sum of region sizes | State empty-mask handling and class averaging |
| Pixel accuracy | Correct pixel labels / evaluated pixels | A large background class can hide missed small objects |

Show performance by object size, occlusion, lighting, motion and image source. A high average can hide failure on the small defects that matter most.

<a id="dl-vision-more"></a>
### 14.6 · Faces, video, 3D and image generation tasks

| Area | Topics and process | Main check |
|---|---|---|
| Face analysis | Detect → align → embed → verify a pair or identify among candidates | Verification and identification have different thresholds and error rates |
| Expression recognition | Predict an expression label from an image/sequence | Labels do not directly reveal a person’s true mental state |
| Video classification / action recognition | Combine spatial frames with temporal information | Split by video/source, not random overlapping frames |
| Object tracking | Detect/represent objects, then associate identities over time | Missed objects, ID switches and occlusion |
| Video summarization | Select/produce useful content over time | Coverage and temporal consistency |
| Stereo vision | Use corresponding views and geometry | Calibration, matching and depth scale |
| Depth estimation | Predict distance structure | Relative versus metric depth; changing cameras/domains |
| 3D reconstruction | Combine views/depth into structure | Geometry, viewpoint coverage and uncertainty |
| SLAM | Estimate location while building a map | Drift, dynamic objects and sensor assumptions |
| 3D object detection | Locate objects in 3D coordinates | Coordinate frames and sensor alignment |
| Style transfer | Change appearance while retaining chosen content | Content preservation and artifacts |
| Super resolution | Predict higher-resolution output | Attractive detail can be invented rather than recovered |
| Image captioning | Visual encoding → language output | Hallucinated objects and missing important detail |

A practical inspection workflow: define a defect → audit annotations → split by product/source/time → train a baseline → inspect missed small defects → choose a threshold against review capacity → test camera/lighting changes → measure end-to-end latency. Resolution changes both detection quality and cost.

---

<a id="dl-multimodal"></a>
## 15 · Multimodal learning and document understanding

**A modality is a type of information, such as text, image, audio or video. Multimodal learning combines more than one modality.** Alignment means connecting information that refers to the same thing or time.

<a id="dl-clip"></a>
### 15.1 · CLIP and dual encoders

![Image and text encoders produce embeddings compared through similarity](../images/curriculum/04-Deep-Learning/031-clip-dual-encoder.png)

**CLIP-style training learns matching image and text embeddings using a contrastive objective.** In a batch, raise similarity for the matched pairs relative to mismatched pairs, commonly in both image-to-text and text-to-image directions.

Process: encode image → encode caption → normalize/project as specified → calculate pair similarities → calculate contrastive loss → backpropagate through both trainable paths.

At retrieval time, compare an image embedding with text candidates, or vice versa. Candidate wording and distribution matter. A dual encoder is useful for matching; it is not itself a full image-question-answering decoder.

Reference: [CLIP paper](https://arxiv.org/abs/2103.00020).

<a id="dl-fusion"></a>
### 15.2 · Fusion and vision–language models

![Modality features are aligned and combined with text for a task output](../images/curriculum/04-Deep-Learning/034-multimodal-fusion.png)

| Strategy | Where information meets | Trade-off |
|---|---|---|
| Early fusion | Combine inputs/low-level features | Needs suitable alignment and representation |
| Late fusion | Combine separate predictions | Simple, but may miss detailed cross-modal relationships |
| Cross-attention / intermediate fusion | One stream reads another stream’s features | Richer interactions; more compute and masking decisions |
| Vision–language model (VLM) | Connect visual representations to language understanding/generation | Language fluency can hide visual mistakes |

Test what each modality adds: compare text-only, image-only and fused models. Remove or corrupt one modality at evaluation to check reliance. If captions already contain the answer, a model may ignore images.

<a id="dl-documents"></a>
### 15.3 · OCR, document QA and visual grounding

| Task | Information needed | Check |
|---|---|---|
| OCR | Read text from an image | Character/word errors, layout and script |
| Document understanding | Combine text, tables, images and position | Reading order, merged cells and page boundaries |
| Visual question answering | Answer using visual evidence and a question | Correctness and grounding in visible evidence |
| Visual grounding | Locate the image region referred to by text | Region matching, not only a plausible sentence |
| Generative multimodal output | Produce text, image/audio or combinations | Cross-modal consistency and task-specific quality |

A document-QA experiment should contain text-only pages, tables, images and noisy scans. Keep answer evidence and page/region references. Score answer correctness and whether the claimed evidence supports it. A plausible answer with an invented visual detail is a hallucination.

For video with subtitles, align timestamps before claiming the model used both streams. Shifted subtitles can make a useful visual model appear wrong or give a text-only shortcut.

---

<a id="dl-audio"></a>
## 16 · Speech and audio

**Audio models learn from waveforms or derived time–frequency features.** The input representation, alignment objective and streaming limits affect the architecture.

<a id="dl-audio-features"></a>
### 16.1 · Sampling, waveform, STFT and mel features

![Synthetic waveform and its computed spectrogram](../images/curriculum/04-Deep-Learning/032-waveform-spectrogram.png)

*This is a synthetic changing-frequency signal, not a speech recording. The waveform panel shows only the first 0.1 seconds; the spectrogram shows the full second.*

| Term | Simple meaning | Main check |
|---|---|---|
| Sampling rate | Samples recorded per second | Match model expectations; resampling needs anti-alias filtering |
| Waveform | Signal amplitude over time | Channel count, clipping and recording level |
| STFT | Fourier transforms of short overlapping windows | Window size trades time and frequency detail |
| Spectrogram | Time–frequency magnitude/power representation | State scale: magnitude, power or log scale |
| Mel features | Combine frequency energy using mel-spaced bands | Human-inspired frequency spacing, not a transcript |
| Log-mel | Compress mel-band energy with a log operation | Handle zeros and match the pretrained preprocessing |
| MFCC | Cosine-transformed log-mel features | Useful classical representation; not required by every deep model |

Waveform encoders learn front-end features directly. Spectrogram CNNs and sequence models use a prepared representation. Changing the sampling rate without proper conversion changes the signal’s meaning.

<a id="dl-asr"></a>
### 16.2 · Speech recognition and alignment

![Audio features enter an encoder and a CTC head or sequence decoder](../images/curriculum/04-Deep-Learning/033-speech-recognition-architecture.png)

**Automatic Speech Recognition (ASR) maps speech to text.** Audio contains many frames while the transcript has fewer tokens, so training must handle alignment.

| Method | Process | Main limit |
|---|---|---|
| CTC | Sum over valid monotonic frame-to-token alignments using blank/repeat rules | Monotonic alignment and encoder length constraints |
| Encoder–decoder attention | Encode audio; generate text conditioned on audio and earlier tokens | Autoregressive errors and hallucination risk |
| Transducer | Combine acoustic and prediction states in an alignment model | Training/decoding and streaming choices matter |

CTC uses a blank symbol and collapses repeated labels according to its rule. Repeated actual letters need a valid separating path. Greedily collapsing the most likely frame path is not always the most likely transcript, because several paths can map to one transcript.

**Word Error Rate (WER) = (substitutions + deletions + insertions) / number of reference words.** Lower is better. It can exceed 100% when insertions are numerous. Report text normalization rules and performance across accents, noise and languages.

<a id="dl-speakers"></a>
### 16.3 · Speaker tasks and timestamps

| Task | Question |
|---|---|
| Speaker verification | Do these recordings come from the same speaker? |
| Speaker identification | Which known speaker is this? |
| Speaker diarization | Who spoke when in this recording? |
| Timestamp alignment | When does a token/word/segment occur? |

Diarization errors include missed speech, false speech and speaker confusion under the chosen scoring protocol. Overlapping voices and short turns are difficult. Speaker identity and spoken words are different targets.

<a id="dl-tts"></a>
### 16.4 · Text-to-speech and generated audio

**Text-to-Speech (TTS) converts text into speech.** A common path is text/phonemes → acoustic representation → waveform through a vocoder. Other systems generate audio tokens or waveforms more directly.

| Component | Role |
|---|---|
| Text normalization / pronunciation | Decide how written content should sound |
| Duration/alignment | Connect text units with time |
| Acoustic model | Predict speech features or codes |
| Vocoder | Generate waveform from acoustic features |
| Diffusion / autoregressive / flow model | Possible generation mechanisms within a system |

Check intelligibility, pronunciation, timing, naturalness and speaker/style consistency. Human listening tests need a clear rubric and enough varied examples. A visually clean spectrogram is not proof of good audio.

<a id="dl-streaming-audio"></a>
### 16.5 · Streaming and noisy-input evaluation

Streaming models must act with limited future context. Measure time to first usable output, chunk delay, final transcript quality and memory. State any lookahead; a bidirectional full-recording result is not a zero-lookahead live result.

Evaluate silence, background noise, clipping, overlapping speech and sample-rate mismatch. Check separate recordings and speakers rather than leaking neighboring chunks from the same file across splits.

---

<a id="dl-evaluation"></a>
## 17 · Evaluation, explanations and reliability

**Check the task result, confidence, failure cases and resource use.** One loss curve or one benchmark score cannot answer all four.

<a id="dl-task-metrics"></a>
### 17.1 · Match the metric to the output

| Output | Useful checks | Common trap |
|---|---|---|
| Numeric target | MAE, RMSE, residual slices, prediction intervals | Only reporting training loss |
| Classes | Confusion matrix, precision/recall/F1, appropriate averages | Accuracy hiding rare-class failures |
| Scores/probabilities | ROC/PR ranking, log loss, Brier, calibration | Good ranking mistaken for good probabilities |
| Embeddings | Retrieval recall@K, suitable downstream tasks | Attractive 2D plots mistaken for proof |
| Boxes/masks | Detection AP, IoU, Dice, support by size/class | Comparing incompatible protocols |
| Generated text | Held-out loss and task/human quality | Perplexity mistaken for factuality |
| Generated images/audio | Quality, diversity, adherence and human/task checks | One realism score hiding memorization or missing modes |
| Streaming | Quality versus latency/coverage | Comparing full-context and causal results as equivalent |

The [shared ML evaluation section](../03-Machine-Learning/Machine-Learning.md#ml-evaluation) contains the worked metric calculations. Keep evaluation representative, with uncertainty and a baseline.

<a id="dl-explanations"></a>
### 17.2 · Saliency, integrated gradients and Grad-CAM

| Method | What it shows | Limit |
|---|---|---|
| Input gradients / saliency | Local sensitivity of a chosen output to input values | Can be noisy and affected by saturation |
| Integrated Gradients | Accumulate gradients along a path from a baseline | Baseline and path matter |
| Grad-CAM | Use output gradients to weight selected spatial feature maps | Usually coarse, layer-dependent and not a causal proof |
| Occlusion | Hide/change a region and recompute | The modified input may be unrealistic |
| Attention visualization | Information-weighting patterns within attention | Does not fully explain the final model decision |

Choose the output being explained: class logit, probability or another quantity. Check whether explanations change sensibly when the model or input changes. A colorful heatmap alone is not evidence that the model learned the intended feature. Reference: [Integrated Gradients](https://arxiv.org/abs/1703.01365).

<a id="dl-confidence"></a>
### 17.3 · Calibration, uncertainty and unfamiliar inputs

**A confident score can still be wrong.** Calibration compares predicted probabilities with observed frequencies on suitable held-out data.

Temperature scaling can adjust logits using separate calibration data. Deep ensembles or dropout-based approximations can provide uncertainty signals under their assumptions. None automatically detects every out-of-distribution input.

Check coverage and width for regression intervals, and use valid calibration assumptions for conformal methods. A changing deployment distribution can invalidate earlier calibration. An abstaining system must report how many cases it answers as well as its error on those cases.

<a id="dl-robustness"></a>
### 17.4 · Robustness, fairness and monitoring

| Risk | Practical check |
|---|---|
| Shortcut learning | Change background/source cues and inspect whether predictions follow the intended evidence |
| Adversarial sensitivity | Test suitable bounded or realistic perturbations; distinguish threat models |
| Distribution shift | Test new devices, locations, time periods and populations |
| Subgroup failure | Report important group errors with counts and uncertainty |
| Privacy/memorization | Audit sensitive-data handling and inappropriate training-data exposure |
| Hallucination | Check outputs against actual evidence, not only fluency |
| Live degradation | Monitor input schema, drift, latency and actual errors once labels arrive |

Use shadow evaluation or a limited rollout where appropriate. Keep a fallback and rollback plan. A new checkpoint, quantized runtime or preprocessing change deserves regression testing on representative cases.

---

<a id="dl-advanced"></a>
## 18 · Additional architectures, comparisons and revision

<a id="dl-other-architectures"></a>
### 18.1 · Other neural architecture patterns

| Pattern | How information moves | Useful fit / limit |
|---|---|---|
| Temporal Convolutional Network (TCN) | Causal/dilated filters over time | Parallel temporal processing; receptive field and available history matter |
| Graph Neural Network (GNN) | Aggregate messages from connected nodes | Relational data; graph construction and leakage matter |
| State-space model / selective SSM | Update a structured state across positions | Long sequences with a different memory/compute trade-off |
| Mamba-style selective models | Make parts of state-space processing input-dependent | A family of designs, not a guarantee of superior long-context quality |
| Mixture of Experts (MoE) | A router activates selected expert sublayers | More total capacity with selected compute; routing and communication costs |
| Siamese / metric-learning network | Share an encoder across paired inputs | Verification/retrieval; positive and negative sampling matter |
| Neural ODE | Describe state change with a learned differential equation | Solver accuracy, compute and training stability |
| Physics-Informed Neural Network (PINN) | Add equation/boundary residuals to the learning objective | Balancing constraints and data is difficult; no automatic physical correctness |

![Graph message passing combines neighbor features with the node’s own representation](../images/curriculum/04-Deep-Learning/035-graph-message-passing.png)

**GNN process:** choose available edges → transform neighboring features → aggregate messages → update each node → predict node, edge or graph targets. GCN uses a graph-normalized aggregation rule; GAT learns attention weights for messages; GraphSAGE samples and aggregates neighbors. Too many layers can make node representations too similar (**oversmoothing**). Compressing too much distant information through a small state is **oversquashing**. Check graph/time leakage before claiming useful accuracy.

![Mixture-of-experts routing and combination of selected expert outputs](../images/curriculum/04-Deep-Learning/036-mixture-of-experts.png)

**MoE process:** router scores the token state → select experts → run selected expert networks → combine their weighted outputs. Load-balancing rules help avoid sending almost every token to one expert. Expert capacity and cross-device routing affect latency and whether tokens are dropped/rerouted in a particular design.

**Deep reinforcement learning** uses neural networks to represent a policy, value or action-value function. DQN-style methods learn action values; actor–critic methods have policy and value roles. Replay, target networks, reward design and on/off-policy choices depend on the algorithm; see [reinforcement learning](../03-Machine-Learning/Machine-Learning.md#ml-reinforcement).

A GNN can contain attention; a diffusion denoiser can be a Transformer; a multimodal model can contain several encoders. These are combinable design choices.

References: [selective state-space modeling / Mamba](https://arxiv.org/abs/2312.00752), [sparse MoE layers](https://arxiv.org/abs/1701.06538), [Neural ODEs](https://arxiv.org/abs/1806.07366).

<a id="dl-compare"></a>
### 18.2 · Choose a model from the data structure

| Data / need | Useful starting comparison | What to measure |
|---|---|---|
| Small tabular dataset | Linear/tree baseline versus a small MLP | Held-out quality, stability and complexity |
| Local image patterns | Pretrained CNN versus suitable ViT | Data regime, resolution and transfer quality |
| Ordered sensor stream | Temporal baseline, TCN, GRU/LSTM or suitable attention/SSM | Horizon, streaming context and latency |
| Text understanding | Suitable encoder versus a generative model | Output requirement and resource cost |
| Text generation | Appropriate autoregressive/encoder–decoder model | Task quality, grounding and generation cost |
| Compression/reconstruction | Autoencoder variants | Representation quality beyond reconstruction |
| Realistic conditional generation | Suitable VAE/GAN/diffusion/flow family | Quality, diversity, constraints and sample cost |
| Entity relationships | Graph baseline versus GNN | Graph availability and valid node/edge split |

Do not force all models to have the same explanation template. Explain the common learning process once; give each model the steps and problems that are specific to its mechanism.

<a id="dl-advanced-concepts"></a>
### 18.3 · Capacity, learning behavior and research checks

| Concept | Simple meaning | Important distinction |
|---|---|---|
| Universal approximation | Certain neural families can approximate broad function classes under stated conditions | Does not promise easy training, small data needs or generalization |
| Inductive bias | Structure that favors certain patterns | Convolution favors local/shared processing; it is not assumption-free |
| Double descent | Some settings show error fall, rise and fall again as capacity/data vary | Not a universal curve for every task |
| Representation learning | Learn useful internal features | “Useful” must be checked on an actual task |
| Disentanglement | Seek codes separating underlying factors | Not guaranteed by a small bottleneck or a named model |
| Ablation and replication | Test component value and reproduce a reported setup | Match data, budget, tuning and evaluation |

Read a result in this order: task → data → split → baseline → architecture/objective → training budget → metrics/uncertainty → failure cases. Repeat suitable seeds/samples and report unsuccessful or unstable runs.

<a id="dl-reading-map"></a>
### 18.4 · Revision map

| Question | Go to |
|---|---|
| What is DL, and what are its types? | [01 · Foundations](#dl-start) |
| What do weights, layers and activations do? | [02 · ANN and forward propagation](#dl-ann) |
| How does a loss change each weight? | [03 · Backpropagation](#dl-backprop) |
| What goes wrong during training? | [04 · Stable training](#dl-training) |
| How do RNN, LSTM and GRU remember a sequence? | [05 · Recurrent models](#dl-rnn) |
| How do filters learn image patterns? | [06 · CNNs](#dl-cnn) |
| How does attention combine positions? | [07 · Transformers](#dl-transformers) |
| How are samples generated? | [08 · Generative models](#dl-generative) |
| How do I build an honest experiment? | [09 · Workflow](#dl-workflow) |
| How do I implement and debug it? | [10 · Practical training](#dl-practical) |
| How do I reuse a pretrained model? | [11 · Transfer](#dl-transfer) |
| How do I fit and serve within resources? | [12 · Efficiency](#dl-efficiency) |
| How do language models learn and generate? | [13 · Language models](#dl-language-models) |
| What changes for vision, documents and audio? | [14 · Vision](#dl-vision), [15 · Multimodal](#dl-multimodal), [16 · Audio](#dl-audio) |
| How do I check reliability? | [17 · Evaluation](#dl-evaluation) |
| What other model patterns should I know? | [18 · Advanced connections](#dl-advanced) |

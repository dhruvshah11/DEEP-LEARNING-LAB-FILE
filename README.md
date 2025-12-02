# DEEP-LEARNING-LAB-FILE
DEEP LEARNING LAB – COMPLETE TECHNICAL SUMMARY (Experiments 1–14)

Student: Dhruv Shah
Batch: B11 (AI/ML)
Mentor: Dr. Rakesh Ranjan

EXPERIMENT 1 — Study of Deep Learning Frameworks
Objective

Analyze TensorFlow, PyTorch, and Keras in terms of execution architecture, computational graphs, autograd systems, optimizers, deployment capabilities, and limitations.

Technical Summary

Computational Graphs:

Static graphs (older TensorFlow) enable global optimization.

Dynamic graphs (PyTorch) enable define-by-run flexibility.

Automatic Differentiation:
Reverse-mode autodiff (backpropagation) used for efficient gradient computation.

Optimized Operations:
Frameworks rely on cuDNN, cuBLAS, XLA optimizations for GPU/TPU execution.

Comparison:

TensorFlow: scalable, deployment friendly (TF-Lite, TF-Serving).

PyTorch: research-optimized, intuitive Python execution.

Keras: high-level, fast prototyping.

Limitations: debugging difficulty, hardware dependence, version conflicts, model opacity.

EXPERIMENT 2 — Building Neural Networks from Scratch
Objective

Manually implement NN components using NumPy to understand core mathematics.

Technical Summary
A. Single Neuron (AND Gate)

Implemented weighted sum + bias + sigmoid + thresholding → verified AND truth table.

B. Feedforward Neural Network (FFNN)

Implemented 2→4→1 network for XOR/AND. Developed custom:

Forward propagation

Sigmoid activation

Loss computation (MSE)

Gradient calculation via chain rule

Weight updates via gradient descent

C. Multilayer Perceptron (MLP)

Built full MLP pipeline for Wine dataset:

Standardization, one-hot encoding

Multi-hidden-layer architecture

Manual backprop at each layer

Achieved ≈94% accuracy

EXPERIMENT 3 — Basic NN for Classification using TensorFlow & PyTorch
Objective

Implement identical NN architecture in TensorFlow and PyTorch and compare metrics.

Technical Summary
TensorFlow Model:

Architecture: 13 → 64 → 32 → 3, ReLU + Softmax

Loss: Sparse CCE

Optimizer: Adam

Accuracy: 0.9444

PyTorch Model:

Custom nn.Module class

Manual training loop (forward, backward, step)

Loss: CrossEntropyLoss

Optimizer: Adam

Accuracy: 0.9722

Conclusion:

PyTorch achieved higher accuracy, precision, recall, F1 due to fine-grained control; TensorFlow offered easier high-level training pipeline.

EXPERIMENT 4 — Training Deep Networks (Loss, Backpropagation & Optimization)
Objective

Visualize activation/loss functions and analyze backpropagation and optimizer behavior.

Technical Summary
Activation Functions:

Sigmoid: saturates; vanishing gradients

ReLU: sparse gradients; may die

Tanh: zero-centered

Softmax: probability normalization for multi-class outputs

Loss Functions:

MSE (regression)

Binary Cross-Entropy

Categorical Cross-Entropy
Applied ε-clipping for numerical stability.

Backpropagation:

Derived ∂Loss/∂W, ∂Loss/∂b for all layers.
Implemented gradient flow through activation derivatives.

Optimizer Comparison:

SGD: slow, high variance

SGD + Momentum: faster convergence

Adam: fastest due to adaptive LR and momentum terms

EXPERIMENT 5 — Introduction to Pretrained Models & Transfer Learning
Objective

Understand feature extraction using pretrained CNNs and fine-tuning.

Technical Summary

Used pretrained networks (e.g., VGG16/ResNet/MobileNet).

Feature Extractor Mode: froze base layers; trained classifier head.

Fine-Tuning Mode: unfreezing last convolution blocks for deeper adaptation.

Achieved higher accuracy with fewer samples due to ImageNet-learned representations.

Reduced training time and risk of overfitting.

EXPERIMENT 6 — MLP with Multiple Activation & Loss Functions
Objective

Train an MLP using different activation and loss combinations and visualize loss curves.

Technical Summary

Tested combinations:

ReLU + CCE

Sigmoid + BCE

Tanh + MSE

Observed that:

ReLU improved convergence speed.

Sigmoid slowed training on deeper networks.

MSE not ideal for classification (slower gradient signals).

Plots showed optimizer behavior, gradient saturation, and stability differences.

EXPERIMENT 7 — CNN for MNIST + Feature Map Visualization
Objective

Train a Convolutional Neural Network on MNIST and visualize intermediate feature maps.

Technical Summary

Architecture: Conv → ReLU → MaxPool → Conv → ReLU → Pool → Flatten → Dense → Softmax

Achieved >98% accuracy on MNIST.

Feature Maps Visualized:

Early layers capture edges/gradients.

Deeper layers capture textures and digit-specific shapes.

Evaluated using accuracy, confusion matrix, and runtime profiling.

EXPERIMENT 8 — Introduction to Object Detection (R-CNN Approach)
Objective

Understand classical object detection pipeline (before YOLO/Faster R-CNN).

Technical Summary

Steps:

Region Proposal Generation (Selective Search)

Feature Extraction (CNN)

Classification for each region

Bounding Box Regression

Key principles: localization + classification.

Limitations: extremely slow inference due to per-region CNN passes.

EXPERIMENT 9 — Image Segmentation using U-Net
Objective

Implement encoder–decoder style segmentation architecture.

Technical Summary

Encoder: convolution + pooling for downsampling

Decoder: upsampling + concatenation via skip-connections

Skip connections preserve spatial details lost during downsampling.

Output: pixel-wise probability map.

Used Dice/IoU metrics to evaluate segmentation quality.

EXPERIMENT 10 — Introduction to Object Detection (Reference: Comprehensive Guide of Object Detection Algorithms)

Objective: Understand and study classical and modern object detection algorithms — bounding-box based detection, region proposals, end-to-end detectors — and their strengths/limitations.

Technical Summary:

Reviewed object detection pipelines: feature extraction (backbone CNN), proposal generation or region proposal networks (for two-stage detectors), bounding-box regression, classification head. 

Understood difference between object detection vs classification vs segmentation: object detection outputs bounding boxes + class labels; segmentation yields pixel-wise masks. 

Studied representative algorithms (as per the guide): e.g. region-based (R-CNN family), single-shot detectors, trade-offs between accuracy, speed, number of proposals/boxes, and real-time applicability.

Key Insights / Use-cases:

Object detection is suitable when you need to locate and classify objects in an image (bounding boxes) but don’t necessarily require precise object boundaries.

It is less computationally heavy than segmentation, and often faster — good for real-time detection tasks (e.g., surveillance, real-time detection pipelines).

Limitations:

Bounding boxes approximate objects — won’t model their exact shape. 

For tasks needing precise shape/region (e.g. medical imaging, fine-grained segmentation, background removal), bounding boxes are insufficient.

Therefore, to achieve pixel-level detail, you need segmentation-based models — which leads to Exp 11.

EXPERIMENT 11 — Image Segmentation Using U-Net Model (Semantic Segmentation)

Objective: Learn semantic segmentation through U-Net; perform per-pixel classification (mask generation), understand encoder-decoder architecture, skip connections, and evaluate segmentation performance.

Technical Summary:

Implemented U-Net, a fully-convolutional neural network with a contracting (encoder) path and a symmetric expanding (decoder) path. 

The encoder downsamples the input via convolution + pooling → captures high-level semantic features. The decoder upsamples via transposed convolutions (or up-convolution), reconstructing spatial resolution to original input size. 

Skip Connections: Feature maps from encoder layers are concatenated with decoder layers at corresponding levels. This preserves spatial detail lost during down-sampling and allows precise boundary reconstruction. 


The final layer applies a 1×1 convolution (or equivalent) to map decoder output to number of classes / segmentation masks. 


Demonstrated that U-Net performs well even with relatively small datasets, a major advantage especially in domains like medical imaging where labeled data is scarce. 

Outcome / Significance:

Semantic segmentation generates a pixel-wise class map for the image — much more granular than bounding boxes. 

Allows delineating exact object shapes, boundaries, and structures — useful in tasks like medical image analysis, satellite imagery, scene understanding, background segmentation, etc. 

Provides high-quality segmentation even with limited training data (thanks to architecture design and skip-connections), which is critical where annotated datasets are small. 

Constraints / Trade-offs:

More computationally intensive than simple bounding-box detection.

Requires pixel-level annotated masks for training — which is often more labor-intensive to create than bounding boxes.

For real-time applications or when speed is critical, segmentation (especially heavy U-Net variants) may be slower than object detection models.

EXPERIMENT 12 — Autoencoders for Image Reconstruction & Compression
Objective

Build an autoencoder to learn compressed latent representations.

Technical Summary

Encoder: progressively reduces dimensionality

Latent Space: compressed bottleneck representation

Decoder: reconstructs original image

Trained using MSE loss for reconstruction quality.

Observed:

Lower-dimensional latent vectors store key spatial features.

Overfitting avoided using tied weights / regularization.

EXPERIMENT 13 — Variational Autoencoders (VAE)
Objective

Generate new images using probabilistic latent variables.

Technical Summary

Latent space modeled as Gaussian distribution (μ, σ).

Reparameterization trick:

𝑧
=
𝜇
+
𝜎
⋅
𝜖
z=μ+σ⋅ϵ

Loss:

Reconstruction Loss (MSE/BCE)

KL Divergence for latent distribution regularization

VAEs generated smooth, continuous latent interpolations.

EXPERIMENT 14 — Generative Adversarial Networks (GANs)
Objective

Generate synthetic images using adversarial training.

Technical Summary

Consists of:

Generator G(z): produces synthetic samples

Discriminator D(x): classifies real vs fake

Loss: Min-Max adversarial loss

Training alternates between:

Updating D to maximize real/fake separation

Updating G to fool D

Observed:

Mode collapse issues

Training instability

Improvements with label smoothing, batchnorm, Adam optimizer

Generated realistic synthetic images after sufficient epochs.

FINAL LAB SUMMARY

Across Experiments 1–14, you covered the complete spectrum of Deep Learning:

✔ Framework fundamentals
✔ From-scratch neural networks
✔ Framework-based training
✔ Loss/activation analysis
✔ MLPs, CNNs, R-CNN, U-Net
✔ Transfer Learning
✔ Autoencoders, VAEs, GANs

This lab demonstrates mastery over both the theoretical foundations and practical implementations of modern Deep Learning systems.

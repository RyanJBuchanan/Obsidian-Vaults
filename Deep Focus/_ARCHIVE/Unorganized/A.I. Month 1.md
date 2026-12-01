### Month 1 Playbook: Foundations & The PyTorch Engine

The primary goal for this month is to understand how gradients flow and how PyTorch represents dynamic computation graphs.

- **Week 1: Tensors & Autograd.** Master base PyTorch tensors, broadcasting semantics, and the `torch.autograd` engine. You will map the theoretical chain rule in matrix calculus to functional backpropagation.
    
- **Week 2: Data Representation & Probability.** Build custom `Dataset` and `DataLoader` classes. Mathematically map maximum likelihood estimation to cross-entropy loss to understand the statistical geometry of your objective function.
    
- **Week 3: The Manual MLP.** Build a Multi-Layer Perceptron (MLP) for the MNIST dataset using only base tensors. You will manually implement both the forward passes and the backward passes.
    
- **Week 4: Architectural Abstractions.** Once the manual implementation works, rewrite the network using `torch.nn` modules. We will formally introduce Stochastic Gradient Descent (SGD) and the Adam optimizer to understand their differing flows across the loss surface.
    

### Week 1 Schedule: Tensor Calculus & Gradients

Allocate roughly 2.5 to 3 hours per day to stay within your weekly time budget.

|**Day**|**Focus**|**Actionable Task**|
|---|---|---|
|**Monday**|Tensor Fundamentals|Initialize base PyTorch tensors, move them to the GPU, and rigorously test broadcasting semantics.|
|**Tuesday**|Matrix Calculus|Compute Jacobians and trace the chain rule manually on paper to solidify the mechanics of backpropagation.|
|**Wednesday**|`torch.autograd`|Construct a complex computational graph (e.g., $f(x) = \exp(-\Vert{}x\Vert{}^2)$) and use `torch.autograd` to calculate gradients.|
|**Thursday**|Vectorized Optimization|Implement a manual Stochastic Gradient Descent (SGD) update step on a toy quadratic function to minimize its loss.|
|**Friday**|Non-linearities|Explore the mathematical properties of activation functions (like ReLU or Sigmoid) and how they bend the vector space to allow for complex representations.|
|**Saturday**|MNIST Sandbox|Download the MNIST dataset and visualize the data tensors as points in a high-dimensional space.|
|**Sunday**|Rest & Synthesize|Review how PyTorch builds its dynamic computation graphs on the fly during the forward pass.|
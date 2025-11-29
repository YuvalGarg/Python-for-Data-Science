# Tensors and Deep Learning: A PyTorch Deep Dive

## Table of Contents
1.  [Introduction to Deep Learning Frameworks](#1-introduction-to-deep-learning-frameworks)
2.  [PyTorch Tensors: Beyond NumPy](#2-pytorch-tensors-beyond-numpy)
3.  [Tensor Operations and GPU Acceleration](#3-tensor-operations-and-gpu-acceleration)
4.  [Autograd: The Engine of Neural Networks](#4-autograd-the-engine-of-neural-networks)
5.  [Building Neural Networks with `torch.nn`](#5-building-neural-networks-with-torchnn)
6.  [Optimizers and Loss Functions](#6-optimizers-and-loss-functions)
7.  [The Full Training Loop](#7-the-full-training-loop)
8.  [Datasets and Dataloaders](#8-datasets-and-dataloaders)

---

## 1. Introduction to Deep Learning Frameworks

Deep Learning involves training neural networks with many layers on massive datasets. Frameworks like PyTorch and TensorFlow provide:
1.  **Tensors**: N-dimensional arrays that run on GPUs.
2.  **Autograd**: Automatic differentiation for calculating gradients.
3.  **Neural Network API**: Pre-built layers and optimizers.

---

## 2. PyTorch Tensors: Beyond NumPy

A PyTorch `Tensor` is conceptually similar to a NumPy `ndarray`, but with added superpowers:
*   **GPU Support**: Can move to VRAM for massive parallel processing.
*   **Gradient Tracking**: Can remember the operations performed on it.

### Creating Tensors
```python
import torch
import numpy as np

# Uninitialized (fast)
x = torch.empty(5, 3)

# Random initialized
x = torch.rand(5, 3)

# From data
x = torch.tensor([5.5, 3])

# From NumPy (Zero copy!)
np_arr = np.array([1, 2, 3])
t_arr = torch.from_numpy(np_arr)
```

---

## 3. Tensor Operations and GPU Acceleration

### Operations
Most NumPy operations have PyTorch equivalents.
```python
y = torch.rand(5, 3)
print(x + y) # Addition
print(torch.add(x, y))

# In-place operations (suffixed with _)
y.add_(x) # y is modified
```

### Reshaping (`view` vs `reshape`)
*   `view()`: Returns a new tensor with the same data. Requires contiguous memory.
*   `reshape()`: Returns a new tensor, copying data if necessary.

```python
x = torch.randn(4, 4)
y = x.view(16)
z = x.view(-1, 8) # -1 infers dimension
```

### CUDA Tensors
```python
if torch.cuda.is_available():
    device = torch.device("cuda")
    x = x.to(device) # Move to GPU
    y = y.to(device)
    z = x + y # Operation happens on GPU
    print(z)
    z = z.to("cpu") # Move back to CPU for printing/numpy conversion
```

---

## 4. Autograd: The Engine of Neural Networks

Autograd provides automatic differentiation for all operations on Tensors. It builds a **Dynamic Computational Graph**.

### The `requires_grad` Flag
If `requires_grad=True`, PyTorch tracks all operations on the tensor.

```python
x = torch.ones(2, 2, requires_grad=True)
y = x + 2
z = y * y * 3
out = z.mean()

print(y.grad_fn) # <AddBackward0>
print(z.grad_fn) # <MulBackward0>
```

### Backpropagation
Calling `backward()` on a scalar (like loss) computes the gradient of that scalar w.r.t. all leaves in the graph.

```python
out.backward()
# d(out)/dx
print(x.grad) 
```

### Stopping Gradient Tracking
Useful for inference (validation/testing).
```python
with torch.no_grad():
    print((x ** 2).requires_grad) # False
```

---

## 5. Building Neural Networks with `torch.nn`

`torch.nn` provides the building blocks for creating networks.

### The `nn.Module` Class
All custom models should subclass `nn.Module`.

```python
import torch.nn as nn
import torch.nn.functional as F

class Net(nn.Module):
    def __init__(self):
        super(Net, self).__init__()
        # 1 input image channel, 6 output channels, 5x5 square convolution
        self.conv1 = nn.Conv2d(1, 6, 5)
        self.conv2 = nn.Conv2d(6, 16, 5)
        # an affine operation: y = Wx + b
        self.fc1 = nn.Linear(16 * 5 * 5, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, 10)

    def forward(self, x):
        # Max pooling over a (2, 2) window
        x = F.max_pool2d(F.relu(self.conv1(x)), (2, 2))
        x = F.max_pool2d(F.relu(self.conv2(x)), 2)
        x = torch.flatten(x, 1) # flatten all dimensions except batch
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.fc3(x)
        return x

net = Net()
print(net)
```

---

## 6. Optimizers and Loss Functions

### Loss Functions
Measure how far the output is from the target.
*   `nn.MSELoss`: Mean Squared Error (Regression).
*   `nn.CrossEntropyLoss`: For Classification.

### Optimizers (`torch.optim`)
Update weights based on gradients.
*   `optim.SGD`
*   `optim.Adam`

```python
import torch.optim as optim

optimizer = optim.SGD(net.parameters(), lr=0.01)
criterion = nn.CrossEntropyLoss()
```

---

## 7. The Full Training Loop

Standard boilerplate for training.

```python
# Dummy inputs
inputs = torch.randn(1, 1, 32, 32)
target = torch.randn(1, 10)  # A dummy target
target = target.view(1, -1)  # Make it the same shape as output

# Training Step
optimizer.zero_grad()   # 1. Zero the gradient buffers
output = net(inputs)    # 2. Forward pass
loss = criterion(output, target) # 3. Calculate loss
loss.backward()         # 4. Backward pass (compute gradients)
optimizer.step()        # 5. Update weights
```

---

## 8. Datasets and Dataloaders

`torch.utils.data.Dataset` and `DataLoader` handle data loading and batching.

```python
from torch.utils.data import Dataset, DataLoader

class CustomDataset(Dataset):
    def __init__(self, data, labels):
        self.data = data
        self.labels = labels

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]

# DataLoader handles batching, shuffling, and parallel loading
# train_loader = DataLoader(dataset, batch_size=64, shuffle=True)
```

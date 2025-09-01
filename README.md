# Linear-and-Non-Linear-SVM-with-and-without-Kernels
Support Vector Machines (SVM) – Linear and Non-Linear with Visualizations

This project demonstrates **Support Vector Machines (SVMs)** in Python using **scikit-learn** with **perfect visualizations** and **accuracy evaluation**.  
It is designed for **students** who want to understand how different SVM kernels work.

## Features

- **Linear SVM (without kernel trick)**  
- **Non-linear SVM without kernel** (manual feature transformation)  
- **Linear SVM with linear kernel**  
- **Non-linear SVM with different kernels**:
  - Gaussian Kernel (RBF with specific σ)
  - RBF Kernel
  - Sigmoid Kernel
  - Polynomial Kernel (degree = 2)

- **Clear 2D visualizations** with decision boundaries  
- **Class labels with names:**  
  - 🟥 Red Apple (Class 0)  
  - 🟩 Tomato (Class 1)  
- **Accuracy score** printed for every model  
- **Transformation function name** shown on the plot (only when used)

## Datasets Used

Two simple **synthetic datasets** (values in range [0, 5]) are created for clarity:

1. **Linear Dataset**  
   - Points above a line (`y = x + 0.3`) → Tomato  
   - Points below the line → Red Apple  
   - Perfectly linearly separable.

2. **XOR Dataset**  
   - Non-linear problem.  
   - Quadrants I & III → Tomato  
   - Quadrants II & IV → Red Apple  
   - Requires non-linear kernels or manual transformation to separate.

## Transformation Function

For the **non-linear SVM without kernel**, we manually apply a **polynomial feature map**:

The transformation is given by $\Phi(x_1, x_2) = [x_1, x_2, x_1^2, x_2^2, x_1 x_2]$.

This allows a **linear SVM** to classify the XOR dataset correctly.

## Visualizations

- Each model produces a **2D plot**:
  - Red dots = **Red Apples**  
  - Green dots = **Tomatoes**  
  - Shaded regions = decision areas  
  - Black line = decision boundary  

- Example titles:
  - `Linear SVM (No Kernel Trick) on Linear Data`
  - `Non-linear SVM (Polynomial Kernel, degree=2) on XOR`
  - `Non-linear SVM WITHOUT Kernel on XOR [Transformation: Degree-2 Polynomial Features]`

## 🛠Installation & Usage

1. Clone the repository or copy the script.
2. Install dependencies:
   ```bash
   pip install numpy matplotlib scikit-learn
3. Run the script:
    python svm_demo.py
4. View the plots and accuracy scores in the terminal & figures.

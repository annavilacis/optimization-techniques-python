# Optimization Techniques with Python

University laboratory projects from the Optimization Techniques course in Telecommunications Engineering at Universitat Pompeu Fabra (UPF).

The notebooks explore numerical and convex optimization, linear algebra, image processing, resource allocation, and machine learning through mathematical derivations, Python implementations, visualizations, and experiments.

## Laboratory projects

| Lab | Project | Main topics |
| --- | --- | --- |
| 01 | [Least squares, SVD and PCA](lab-01-least-squares-svd-pca/least-squares-svd-pca.ipynb) | Normal equations, singular value decomposition, pseudoinverse, polynomial regression, dimensionality reduction, eigenfaces |
| 02 | [Gradient descent and image denoising](lab-02-gradient-descent-image-denoising/gradient-descent-image-denoising.ipynb) | Gradient descent, convergence, discrete gradients and divergence, regularization, image restoration |
| 03 | [Conjugate gradient and Poisson image editing](lab-03-conjugate-gradient-poisson-editing/conjugate-gradient-poisson-editing.ipynb) | Quadratic optimization, gradient descent, conjugate gradient, Poisson blending |
| 04 | [Constrained optimization](lab-04-constrained-optimization/constrained-optimization.ipynb) | KKT conditions, constrained numerical optimization, water-filling, entropy maximization |
| 05 | [Convex duality](lab-05-convex-duality/convex-duality.ipynb) | Min-max problems, duality gap, non-differentiable convex objectives, primal-dual and projected gradient methods |
| 06 | [Stochastic gradient descent and logistic regression](lab-06-sgd-logistic-regression/sgd-logistic-regression.ipynb) | Logistic loss, mini-batches, learning rates, binary classification, MNIST handwritten digits |

## Selected applications

- **Signal and image processing:** PCA-based dimensionality reduction, image denoising and Poisson image blending.
- **Communications:** water-filling for allocating a fixed resource across channels with different parameters under non-negativity and total allocation constraints.
- **Machine learning:** logistic regression trained using stochastic gradient descent, with experiments on synthetic two-dimensional data and binary digit classification using MNIST.
- **Numerical optimization:** comparison of iterative algorithms, constrained minimization, and primal-dual approaches to non-smooth objectives.

## Technologies

- Python
- NumPy and SciPy
- Matplotlib and Plotly
- pandas
- Pillow and OpenCV
- scikit-learn
- Jupyter Notebook / Google Colab

## Viewing and running

Each notebook includes original saved outputs and visualizations. All six can be inspected without downloading the external datasets.

Labs 1–3 reference the course's auxiliary repository, [OptTechCourse_Aux](https://github.com/Muchay/OptTechCourse_Aux), for sample data and images. These assets are not copied into this archive. The notebooks use their original Google Colab and Drive paths, which may need to be set up or adapted in a working copy to rerun them. Lab 6 retrieves MNIST from OpenML and requires network access for the initial download. Interactive Plotly visualizations may require a local notebook environment to view fully.

The notebooks have not been rerun or comprehensively validated for this portfolio.

## Academic context

These are collaborative university coursework notebooks developed using course-provided instructions and starter code. The original notebook content, formatting, metadata, graphs and saved outputs have been preserved unchanged. Third-party assets and course materials remain subject to their own permissions.

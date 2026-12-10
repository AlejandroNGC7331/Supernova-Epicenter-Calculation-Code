# Supernova-Epicenter-Calculation-Code
 ***All commits on GitHub are recent as most of my code has been used independently from my PC using JupyterLab. All code sent was developed in JupyterLab and transferred to GitHub.

Code is a physics-based supernova shockwave simulator, with the usage of the Sedov-Taylor Formula for both generation and Pipeline 3 calculations.
Packages: numpy, scipy, matplotlib
  Pipeline 1 (Geometric Vectorization): By creating vectors that converge inwards, many intersections will occur at various coordinates across the image. With this method, the bisector points are averaged to produce the final epicenter prediction. The geometric vectorization approach will be the ground variable for this research, as it does not account for interstellar medium-based asymmetry and instead analyzes visual asymmetry. 

  Pipeline 2 (Geometric ISM-Weighted Vectorization): ): The vectors in Methodology 1 all have equal length; therefore, intersections are often either too close or too far from the epicenter. Methodology 2 weighs each vector using the integral of ISM density along the vector’s path. In areas of less density, the vectors are larger and follow Sedov-Taylor Supernova Mechanics.

  Pipeline 3 (Least Squares ISM-Weighted Vectorization): A concern with using bisectors for epicenter calculations is that when two vectors have a similar direction, the bisector coordinate can end up very far. Methodology 3 solves this problem by taking the weighted vectors and applying a least-squares method, which locates the point closest to all the vectors. That coordinate results in the epicenter prediction. By finding the regression point, vectors that have a far-away bisector should not affect the calculation.

  ### Incomplete Supernova Shockwave Results: 
  <img width="940" height="921" alt="image" src="https://github.com/user-attachments/assets/54bd6a20-a2e5-41d7-b4b4-625766c49aca" />
  
  ### Complete Supernova Shockwave Results:
  <img width="940" height="922" alt="image" src="https://github.com/user-attachments/assets/c0bb8e5a-5998-4f9d-a868-e8a81658a455" />

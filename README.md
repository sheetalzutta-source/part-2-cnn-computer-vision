## Task 6: CNN Concept Explanation

- **What is convolution?**
  Convolution is the process of sliding a small filter (e.g. 3x3) across an image and multiplying it with the pixel values underneath. This produces a feature map that highlights patterns like edges, textures, or shapes. Think of it as the model learning to "look for" specific visual patterns at every location in the image.

- **Why is pooling used?**
  Pooling reduces the size of feature maps by keeping only the most important values (e.g. the maximum in a 2x2 region). This makes the model faster, uses less memory, and makes it less sensitive to small shifts in where a pattern appears in the image.

- **Why is ReLU commonly used in CNNs?**
  ReLU (Rectified Linear Unit) sets all negative values to zero and keeps positive ones unchanged. It's fast to compute, prevents the vanishing gradient problem, and introduces the non-linearity needed for the model to learn complex patterns.

- **Why are CNNs better than regular feed-forward networks for image data?**
  Regular networks treat every pixel as an independent input — they ignore spatial relationships and require millions of parameters for even small images. CNNs use shared filters that scan the image, so they learn spatial patterns efficiently with far fewer parameters, making them much better suited for visual data.
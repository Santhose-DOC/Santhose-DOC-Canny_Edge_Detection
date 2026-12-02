# Workshop 3 – Canny Edge Detection

## Aim

To detect edges in a grayscale image using the Canny Edge Detection algorithm in Python with OpenCV.

## Procedure

1. Import the OpenCV (`cv2`) and Matplotlib libraries.
2. Read the input image in grayscale mode using `cv2.imread()` with `cv2.IMREAD_GRAYSCALE`.
3. Apply Gaussian Blur with a kernel size of `(5, 5)` and a standard deviation of `0` to reduce noise.
4. Apply the Canny Edge Detection algorithm using lower and upper threshold values of `50` and `150`, respectively.
5. Create a figure with two subplots.
6. Display the original grayscale image in the first subplot.
7. Display the detected edge image in the second subplot.
8. Show both images for visual comparison.

## Program

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread(r"C:\Users\ADMIN\Downloads\ex.png", cv2.IMREAD_GRAYSCALE)

blurred = cv2.GaussianBlur(img, (5, 5), 0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10, 5))
plt.subplot(121), plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122), plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

## Output

The program displays two images side by side:

1. **Original Image:** The input image converted to grayscale.
2. **Detected Edges:** The edges identified by the Canny algorithm after Gaussian smoothing.

The exact output depends on the input image (`ex.png`).

## Result

Canny Edge Detection was implemented successfully using OpenCV. Gaussian Blur was applied to reduce image noise, and the Canny algorithm detected the edges using threshold values of 50 and 150.

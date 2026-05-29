# WORKSHOP– 3 CANNY EDGE DETECTION

## Aim

To detect the edges of an image using Canny Edge Detection technique with Python and OpenCV.

## Software Required

- Anaconda – Python 3.7
- OpenCV
- Matplotlib
- 
## Algorithm
Step 1: Load the necessary packages.

Step 2: Read the input image in grayscale mode.

Step 3: Apply Gaussian Blur to reduce noise in the image.

Step 4: Apply Canny Edge Detection algorithm to detect edges.

Step 5: Display the original image and detected edge image.

## Program
## Developed By : HARINI S
## Register Number : 212224240049
```PYTHON
import cv2
import matplotlib.pyplot as plt

# Read image in grayscale
img = cv2.imread('passport_photo.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Gaussian Blur
blurred = cv2.GaussianBlur(img, (5,5), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blurred, 50, 150)

# Display images
plt.figure(figsize=(10,5))

plt.subplot(121)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(122)
plt.imshow(edges, cmap='gray')
plt.title('Detected Edges')
plt.axis('off')

plt.show()
```

## Output
### Original Image
<img width="266" height="382" alt="image" src="https://github.com/user-attachments/assets/e1a5fe6e-9944-443b-b95f-580f98aaa13e" />

### Detected Edges
<img width="286" height="387" alt="image" src="https://github.com/user-attachments/assets/59136a11-e799-417e-8d75-91d5ced00bdf" />

## Result
Thus the edges of the image are successfully detected using Canny Edge Detection technique with Python and OpenCV.


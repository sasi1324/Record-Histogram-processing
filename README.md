## Aim

To write a Python program using OpenCV to perform histogram equalization on both grayscale and color images to enhance image contrast and brightness.

The program performs the following operations:

- Read and display a grayscale image  
- Plot histogram of the grayscale image  
- Apply histogram equalization on grayscale image  
- Read and display a color image  
- Plot histogram of B, G, R channels  
- Convert image to HSV color space  
- Apply histogram equalization on the Value (V) channel  
- Convert the enhanced image back to BGR format  
- Display original and enhanced images with histograms  

---

## Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

## Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the image `parrot.jpg` in grayscale format.

### Step 3:
Display the grayscale image and plot its histogram.

### Step 4:
Apply histogram equalization using `cv2.equalizeHist()` to enhance contrast.

### Step 5:
Display original grayscale image, its histogram, enhanced image, and its histogram using a 2 × 2 grid.

### Step 6:
Read the same image in color format.

### Step 7:
Split the image into B, G, R channels and plot their histograms.

### Step 8:
Convert the image from BGR to HSV color space.

### Step 9:
Apply histogram equalization on the V (Value) channel.

### Step 10:
Merge the channels and convert the image back to BGR format.

### Step 11:
Display original color image, histogram, enhanced image, and enhanced histogram using a 2 × 2 grid.

---



### Developed By:

### Name:  Sasinthara S
### Reg. No:  212223110058

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
Histogram Equalization for Grayscale Images
img = cv2.imread('img3.jpg', cv2.IMREAD_GRAYSCALE)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()

plt.hist(img.ravel(),256,range = [0, 255]);
plt.title('Original Image')
plt.show()

img_eq = cv2.equalizeHist(img)
plt.hist(img_eq.ravel(), 256, range = [0, 256])
plt.title('Equalized Histogram')
Text(0.5, 1.0, 'Equalized Histogram')

plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()

Histogram Equalization for Color Images
img = cv2.imread('img3.jpg', cv2.IMREAD_COLOR)
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
img_hsv[:,:,2] = cv2.equalizeHist(img_hsv[:, :, 2])
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)
 plt.imshow(img_eq[:,:,::-1]); plt.title('Equalized Image');plt.show()

plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized');plt.show()

plt.figure(figsize = (30,10))
plt.subplot(221); plt.imshow(img[:, :, ::-1]); plt.title('Original Color Image')
plt.subplot(222); plt.imshow(img_eq[:, :, ::-1]); plt.title('Equalized Image')
plt.show()

plt.figure(figsize = [15,4])
plt.subplot(121); plt.hist(img.ravel(),256,range = [0, 256]); plt.title('Original Image')
plt.subplot(122); plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized')
Text(0.5, 1.0, 'Histogram Equalized')

 
```
---

##  Output





### Grayscale Histogram Equalization

- Original grayscale image is displayed

<img width="552" height="343" alt="download" src="https://github.com/user-attachments/assets/c2abf13c-461b-41b0-b808-9f6335840923" />

- Histogram of original grayscale image is plotted

<img width="570" height="434" alt="download" src="https://github.com/user-attachments/assets/1324024f-9d2e-465a-ba46-b14b81ae8553" />

- Enhanced image after histogram equalization is displayed


<img width="552" height="343" alt="download" src="https://github.com/user-attachments/assets/e57f1db4-f1a6-4ce2-85ff-ef80a00855d2" />


- Histogram of enhanced grayscale image shows improved contrast

<img width="552" height="343" alt="download" src="https://github.com/user-attachments/assets/18f4c63d-3a8b-4bba-bc4a-a80fbcd7385d" />



### Color Image Histogram Equalization

- Original color image is displayed  
- Histogram of B, G, R channels is plotted  
- Enhanced image after HSV-based equalization is displayed  
- Histogram of enhanced image shows better intensity distribution

<img width="1947" height="414" alt="download" src="https://github.com/user-attachments/assets/71c22cfc-7efd-475f-9670-75f8dd964d44" />

<img width="1246" height="372" alt="download" src="https://github.com/user-attachments/assets/9baba97a-22d5-4a1f-a030-5f9cd7995cf6" />

---

## Result

Thus, histogram equalization is successfully performed on both grayscale and color images using OpenCV. The contrast and brightness of the images are significantly improved, enhancing visual quality and feature visibility.

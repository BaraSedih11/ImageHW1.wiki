# Image Processing HW1

## Objective:

To explore image processing techniques using the cv2 library, including image reading, grayscale conversion, histogram analysis, gamma correction, and performance comparison of different methods.


## Procedure:

### 1. Image Reading:

Utilize cv2.imread() to load the input image.
Display the original image using cv2.imshow().


### 2. Grayscale Conversion:

Convert the image to grayscale using cv2.cvtColor(image, cv2.COLOR_BGR2GRAY).
Display the grayscale image.


### 3. Histogram Analysis:

Calculate the histogram of the grayscale image using cv2.calcHist().
Plot the histogram using matplotlib.pyplot.plot() or cv2.imshow().


### 4. Gamma Correction:

Apply gamma correction with a random gamma value using two methods:

. Look-up Table (LUT) Method:

Create a LUT with 256 entries using np.linspace().
Apply the LUT using cv2.LUT().


### 5. Pixel-wise Modification Method:

Modify each pixel's intensity value using the gamma formula: I_out = I_in^(1/gamma).
Display the corrected images.


### 6. Performance Comparison:

Measure the execution time of both methods using time.time().
Compare the results and discuss efficiency differences.


### 7. Histogram Comparison:

Calculate and display the histograms of the corrected images using both methods.
Verify that the histograms are identical, indicating consistent brightness adjustments.


## Key Findings:

The LUT method is generally faster than pixel-wise modification for gamma correction.
Both methods produce the same visual results and histograms.
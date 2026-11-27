# Image Processing using OpenCV – ROI Segmentation, Handwriting Detection and Object Detection

## Aim

To write a Python program using OpenCV and Matplotlib to perform the following image processing operations:

i) Perform ROI (Region of Interest) segmentation in an image using Bitwise AND.

ii) Perform handwriting detection in an image using Canny Edge Detection and Contours.

iii) Perform object detection with labels in an image using the MobileNet-SSD pretrained DNN model.

## Software Required

- Anaconda - Python 3.7 or above
- OpenCV library (`opencv-python`)
- NumPy library (`numpy`)
- Matplotlib library (`matplotlib`)
- Jupyter Notebook or any Python IDE (e.g., VS Code, PyCharm)

## Algorithm

### I) ROI Segmentation in an Image using Bitwise AND

- Step 1: Import the necessary packages: `cv2`, `numpy`, and `matplotlib.pyplot`.
- Step 2: Read the input image using `cv2.imread()`.
- Step 3: Convert the image from BGR to RGB using `cv2.cvtColor()` and display the original image.
- Step 4: Define the ROI coordinates using array slicing.
- Step 5: Create a blank mask using `np.zeros_like()` with the same dimensions as the original image.
- Step 6: Place the extracted ROI onto the blank mask.
- Step 7: Perform Bitwise AND operation using `cv2.bitwise_and()` between the original image and the mask.
- Step 8: Convert the segmented ROI image from BGR to RGB.
- Step 9: Display the segmented ROI using `plt.imshow()`.

### II) Handwriting Detection in an Image

- Step 1: Import the necessary packages: `cv2`, `numpy`, and `matplotlib.pyplot`.
- Step 2: Read the input image using `cv2.imread()` and convert it from BGR to RGB.
- Step 3: Display the original image using Matplotlib.
- Step 4: Convert the input image into grayscale using `cv2.cvtColor()`.
- Step 5: Apply Gaussian Blur using `cv2.GaussianBlur()` with a 5×5 kernel to reduce noise.
- Step 6: Apply Canny Edge Detection using `cv2.Canny()` with threshold values 50 and 150.
- Step 7: Find contours in the edge-detected image using `cv2.findContours()`.
- Step 8: Filter contours based on area greater than 50 pixels.
- Step 9: Draw bounding rectangles around the detected contours using `cv2.rectangle()`.
- Step 10: Convert the result image from BGR to RGB and display the handwriting detection result using Matplotlib.

### III) Object Detection with Labels in an Image using MobileNet-SSD

- Step 1: Import the necessary packages: `cv2`, `numpy`, and `matplotlib.pyplot`.
- Step 2: Load the pretrained MobileNet-SSD model using the configuration file (`deploy.prototxt`) and weights file (`mobilenet_iter_73000.caffemodel`).
- Step 3: Define the class labels for the 20 object categories.
- Step 4: Read the input image using `cv2.imread()` and obtain its height and width.
- Step 5: Convert the image from BGR to RGB for displaying with Matplotlib.
- Step 6: Create a blob from the input image using `cv2.dnn.blobFromImage()` with size 300×300.
- Step 7: Set the input blob to the network using `net.setInput()` and perform forward propagation using `net.forward()`.
- Step 8: Extract the confidence score and class index from the detection results.
- Step 9: Apply a confidence threshold of 0.5 to identify valid detections.
- Step 10: Calculate the bounding box coordinates and draw rectangles around detected objects using `cv2.rectangle()`.
- Step 11: Display the detected object labels using `cv2.putText()`.
- Step 12: Display the final object detection result using `plt.imshow()`.

## Result

Thus, ROI segmentation using Bitwise AND, handwriting detection using Canny Edge Detection and Contours, and object detection with labels using the MobileNet-SSD pretrained DNN model were successfully performed using OpenCV and Matplotlib.

# Object and Insect Detection Using OpenCV and YOLO

This project demonstrates various object detection techniques, including YOLO-based object detection and color-based insect detection, using OpenCV in Python. The code is designed for use in Google Colab for ease of displaying images and processing videos.

## Features

1. **YOLO-based Object Detection**:
   - Uses YOLOv3 model for object detection.
   - Loads COCO class labels to identify objects in an image.
   - Draws bounding boxes around detected objects with their class labels.

2. **HOG-based Human Detection(used for insects)**:
   - Employs Histogram of Oriented Gradients (HOG) for detecting people and insects in an image.

3. **Color-based Insect Detection**:
   - Distinguishes insects based on color segmentation in the HSV color space.
   - Detects green and red objects in images and video frames.

4. **Contour-based Insect Detection**:
   - Identifies and highlights insects using contours in binary masks.
  
- Extract contours to detect insects in the video frames.
- Track the movements of individual insects using their centroids.
- Generate radial plots of insect positions relative to the video frame's center.
- Filter noise using size thresholds for detected contours.

## Dependencies

- Python 3.x
- OpenCV
- NumPy
- Google Colab (`cv2_imshow` is used for image display in Colab)
- Matplotlib

# Hybrid-CNN-Architecture-for-Lane-Detection

Lane detection is a fundamental task in driving, since it helps keep a vehicle within its lane boundaries, supports smooth traffic flow, and reduces the risk of collisions with nearby vehicles. This capability is equally essential for autonomous vehicles, which must continuously perceive and interpret road lane markings to drive safely and reliably. A deep learning project for robust lane boundary detection using a hybrid convolutional neural network designed for road scene understanding and autonomous driving applications. The system is designed to identify lane markings, estimate lane curvature, determine the vehicle’s position relative to the lane center, and visualize the detected driving corridor on the road.

![](https://github.com/1Px-Vision/Hybrid-CNN-Architecture-for-Lane-Detection/blob/main/lane_sensor.jpg)

The pipeline includes the following stages:

- Compute the camera calibration matrix and distortion coefficients using chessboard calibration images
- Undistort the input images
- Apply color and gradient thresholding to highlight lane line features
- Generate a bird’s-eye-view representation using a perspective transform
- Use a sliding-window search to detect lane-line pixels
- Fit second-order polynomials to model the left and right lane boundaries
- Estimate lane curvature and vehicle offset from the lane center
- Warp the detected lane region back onto the original image and overlay lane boundaries and geometric information

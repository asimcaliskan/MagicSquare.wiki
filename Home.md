import cv2
import numpy as np

def stabilize_frame(frame, prev_gray, prev_points):
    current_gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    # Calculate optical flow
    current_points, status, _ = cv2.calcOpticalFlowPyrLK(prev_gray, current_gray, prev_points, None)
    
    # Select good points
    good_new = current_points[status == 1]
    good_old = prev_points[status == 1]

    # Estimate geometric transformation
    transformation_matrix, _ = cv2.estimateAffinePartial2D(good_old, good_new)
    
    # Warp the frame to stabilize it
    stabilized_frame = cv2.warpAffine(frame, transformation_matrix, (frame.shape[1], frame.shape[0]))
    return stabilized_frame, current_gray, good_new

# Initialize the video capture from webcam
cap = cv2.VideoCapture(0)

# Parameters for ShiTomasi corner detection
feature_params = dict(maxCorners=100, qualityLevel=0.3, minDistance=7, blockSize=7)

# Parameters for Lucas-Kanade optical flow
lk_params = dict(winSize=(15, 15), maxLevel=2,
                 criteria=(cv2.TERM_CRITERIA_EPS | cv2.TERM_CRITERIA_COUNT, 10, 0.03))

# Take first frame and find corners in it
ret, old_frame = cap.read()
old_gray = cv2.cvtColor(old_frame, cv2.COLOR_BGR2GRAY)
p0 = cv2.goodFeaturesToTrack(old_gray, mask=None, **feature_params)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Stabilize the frame
    stabilized_frame, old_gray, p0 = stabilize_frame(frame, old_gray, p0)

    # Frame differencing to detect moving objects
    frame_diff = cv2.absdiff(cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY), cv2.cvtColor(stabilized_frame, cv2.COLOR_BGR2GRAY))
    _, thresh = cv2.threshold(frame_diff, 25, 255, cv2.THRESH_BINARY)

    # Morphological operations to remove noise and fill holes
    kernel = np.ones((3,3), np.uint8)
    closing = cv2.morphologyEx(thresh, cv2.MORPH_CLOSE, kernel, iterations=2)
    opening = cv2.morphologyEx(closing, cv2.MORPH_OPEN, kernel, iterations=2)

    # Find contours of the moving objects
    contours, _ = cv2.findContours(opening, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    for contour in contours:
        if cv2.contourArea(contour) > 500:
            (x, y, w, h) = cv2.boundingRect(contour)
            cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)

    # Display the resulting frame
    cv2.imshow('frame', frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Release the video capture and close windows
cap.release()
cv2.destroyAllWindows()

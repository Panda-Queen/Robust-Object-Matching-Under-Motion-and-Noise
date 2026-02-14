# Robust-Object-Matching-Under-Motion-and-Noise (PyQt6 + OpenCV)

A desktop computer vision application that:
1) extracts moving-object crops from a video,
2) lets the user select one crop as a template, and
3) tracks the selected object in the video using optical flow (primary) with SIFT re-detection when tracking quality drops.

## Features
- Video selection and playback inside a PyQt6 GUI
- Motion-based object extraction (background subtraction MOG2) and saving cropped images
- Template selection from an extracted-image gallery
- Tracking pipeline:
  - Optical flow (Lucas–Kanade PyrLK) for smooth frame-to-frame tracking
  - Forward–backward check to estimate tracking quality and reduce drift
  - SIFT + FLANN matching + RANSAC homography for re-detection / recovery
  - Polygon box drawing with geometry validation
  - Point reseeding inside the current box when tracked points become too few
- Optional debug overlays:
  - Show SIFT keypoints
  - Show Harris corners
  - Use Harris mask to filter SIFT keypoints

## Requirements
- Python 3.9+ (recommended)
- OpenCV (opencv-contrib-python is recommended for SIFT)
- PyQt6
- NumPy

Example install:
- pip install opencv-contrib-python PyQt6 numpy

## Project Structure (suggested)
- main.py                     # application entry point
- tracker/                    # tracking + detection logic
- extractor/                  # motion-based extraction logic
- ui/                         # PyQt6 UI helpers (optional)
- outputs/                    # saved crops (created automatically)

(Your file names may differ; update this section to match your repository.)

## How to Run
1) Clone the repository:
   git clone https://github.com/<your-username>/video-object-tracker-pyqt-opencv.git
   cd video-object-tracker-pyqt-opencv

2) Install dependencies:
   pip install -r requirements.txt
   (or) pip install opencv-contrib-python PyQt6 numpy

3) Start the app:
   python main.py

## How to Use (Workflow)
1) Click "Select Video" and choose a video file (.mp4, .avi, .mov, .mkv).
2) Click "Extract Objects (save images)" to generate cropped moving-object images.
3) Click one image in the gallery to set it as the template.
4) Click "Start Tracking Selected Object" to track the object through the video.
5) Use debug checkboxes if you want to visualize SIFT keypoints / Harris corners.

## Notes
- SIFT is part of OpenCV contrib. If you get an error like "SIFT not available", install:
  opencv-contrib-python
- Best results happen when the chosen object has visible texture (corners/patterns).
- Heavy occlusion, very fast motion, or the object leaving the frame may cause tracking loss.

## References
OpenCV. (n.d.). OpenCV documentation. https://docs.opencv.org/  
NumPy Developers. (n.d.). NumPy documentation. https://numpy.org/doc/  
Riverbank Computing Limited. (n.d.). PyQt6 documentation. https://www.riverbankcomputing.com/static/Docs/PyQt6/

## License
Choose a license (MIT is common for student projects) and add a LICENSE file.

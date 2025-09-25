This project implements a small-scale face recognition system using FaceNet, designed for identity verification within a group of individuals. The system was trained and tested using a dataset of facial images from group members, allowing the model to generate embeddings and recognize identities in real time. The project highlights how deep learning can be applied to facial recognition tasks even with limited data.

Dataset
- Dataset consisted of group members’ facial images collected specifically for this project.
- Preprocessing was applied using OpenCV for:
  - Face detection and alignment
  - Resizing and normalization
 
Methodology
1. Face Detection & Preprocessing
   - Real-time image capture using OpenCV.
   - Faces cropped, aligned, and resized to fit FaceNet input.
2. Embedding Extraction
   - FaceNet generates 128-d vector embeddings from facial images.
   - Embeddings stored for each group member.
3. Recognition Pipeline
   - A new face is captured and encoded into embeddings.
   - Embeddings compared to stored vectors using Euclidean distance for identity matching.
4. Deployment
   - Flask-based interface developed for testing.
   - Local deployment enabled through Ngrok, allowing camera streaming and verification from different devices.

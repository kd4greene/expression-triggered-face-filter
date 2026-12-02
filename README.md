# Expression-Triggered AR Face Filter (MediaPipe)

A Snapchat-style filter that reacts to your face in real time. **MediaPipe Face Mesh** tracks 468 facial landmarks from a webcam feed; an `isOpen()` check measures eye and mouth openness from landmark distances; and an `overlay()` function places and switches filter images to match the expression.

📓 [Notebook](expression_controlled_face_filter.ipynb) (runs in Colab using the browser webcam)

<sub>Built from an online MediaPipe tutorial.</sub>

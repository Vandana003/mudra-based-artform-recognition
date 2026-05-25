# mudra-based-artform-recognition
A fine-grained hand gesture recognition system for Kerala classical dance mudras using geometric hand landmark features and content-based image retrieval.

## Features
- Hand landmark detection using MediaPipe
- 125-dimensional geometric feature extraction
- MLP-based mudra classification
- Cosine similarity image retrieval
- Fine-grained gesture recognition
- Mobile deployment support using FastAPI and React Native

## Technologies Used
- Python
- MediaPipe
- OpenCV
- Scikit-learn
- NumPy
- FastAPI
- React Native

## Dataset
- 24 Kerala classical dance mudra classes
- ~24,000 training images
- Landmark-based geometric representation

## Methodology
1. Hand landmark detection
2. Coordinate normalization
3. Feature extraction
4. MLP classification
5. Similar image retrieval

## Results
- 91.06% classification accuracy
- Top-k similarity-based image matching

## Future Work
- Transformer-based gesture recognition
- Real-time video recognition
- Two-handed mudra support

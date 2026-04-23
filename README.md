# Gesture Classification Web App

A browser-based machine learning application that uses TensorFlow.js to classify hand gestures from webcam input using transfer learning with MobileNet.

## Features

- **Real-time Gesture Recognition**: Classify up to 8 different gestures from webcam
- **Transfer Learning**: Uses pretrained MobileNet model for efficient training
- **Browser-based Training**: Train models directly in the browser
- **Customizable Gestures**: Define your own gesture classes
- **Model Export**: Download trained models for use in other applications
- **No Server Required**: Runs entirely in the browser

## Tech Stack

- **Framework**: TensorFlow.js
- **Base Model**: MobileNet (transfer learning)
- **Input**: Webcam video stream
- **Training**: Browser-based model training
- **Export**: Model JSON + weights + labels

## Setup Instructions

### Prerequisites

1. Modern web browser (Chrome or Safari recommended)
2. Webcam access
3. Internet connection (for loading TensorFlow.js)

### Quick Start

1. **Clone the repository**
```bash
git clone https://github.com/add-more-tabasco/gesture-classification.git
```

2. **Open the application**
- Simply open `index.html` in Chrome or Safari
- No web server required

3. **Grant camera permissions**
- Allow webcam access when prompted

### Safari Users

Enable camera access for local files:
- Safari > Develop > WebRTC > Allow Media Capture on Insecure Sites

## How to Use

1. **Collect Training Data**
- Click on gesture icons to collect samples
- Perform each gesture multiple times for better accuracy
- Aim for 50-100 samples per gesture

2. **Configure Training Parameters**
- Learning rate: Start with 0.01
- Batch size: 16-32
- Epochs: 10-50
- Hidden units: 100-200

3. **Train the Model**
- Click "Train" button
- Wait for training to complete (may take several minutes)
- Monitor training accuracy

4. **Test the Model**
- Click "Test" to try real-time gesture recognition
- Perform gestures in front of webcam
- See predictions in real-time

5. **Export Model**
- Click "Download" to save trained model
- Files generated:
  - `model.json` - Model architecture
  - `model-weights.bin` - Trained weights
  - `labels.txt` - Gesture class labels

## Model Architecture

- **Base Model**: MobileNet (width: 0.25, input: 224x224)
- **Truncated Layer**: `conv_pw_13_relu` (internal activation)
- **Custom Head**: Dense layers for gesture classification
- **Output**: 8 gesture classes (configurable)

## Supported Gestures

Default gestures include:
- Up
- Down
- Left
- Right
- Left Click
- Right Click
- Scroll Up
- Scroll Down

## Project Structure

```
gesture-classification/
├── index.html              # Main application
├── index.js                # TensorFlow.js logic
├── webcam.js               # Webcam handling
├── ui.js                   # UI interactions
├── controller_dataset.js   # Data collection
├── style.css               # Styling
├── assets/                 # Icons and images
└── README.md               # This file
```

## Dependencies

- TensorFlow.js (loaded via CDN)
- No npm or build process required

## Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Safari (with settings adjustment)
- ❌ Firefox (model download issues)

## Future Enhancements

- [ ] Support for more gestures
- [ ] Mobile device support
- [ ] TensorFlow Lite conversion
- [ ] Backend model storage
- [ ] Multi-user model sharing
- [ ] Advanced data augmentation

## Use Cases

- Accessibility tools
- Gaming controls
- Presentation navigation
- Hands-free computer control
- Educational demonstrations

## License

This project is part of TensorFlow examples and follows the Apache 2.0 license.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Resources

- [TensorFlow.js Documentation](https://www.tensorflow.org/js)
- [MobileNet Model](https://github.com/tensorflow/tfjs-models)
- [Transfer Learning Guide](https://www.tensorflow.org/js/tutorials/transfer-learning)

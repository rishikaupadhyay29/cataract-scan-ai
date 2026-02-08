# Cataract-Scan AI 👁️

A mobile-first AI-powered diagnostic platform for early-stage cataract detection.

## 🌟 Features

- **AI-Driven Diagnostics**: Advanced image analysis algorithm to detect lens opacity
- **Layered Classification**: Grades cataract severity (Normal, Immature, Mature, Hypermature)
- **Offline Accessibility**: Runs completely on-device, no internet required after loading
- **Dual Input Methods**: 
  - 📸 Live camera scanning
  - 🖼️ Upload existing eye images
- **Instant Results**: Real-time cloudiness and opacity scoring

## 🚀 Live Demo

Access the app at:  https://rishikaupadhyay29.github.io/cataract-scan-ai/

## 💻 How to Use

1. **Open the app** in your web browser (works on mobile & desktop)
2. **Choose input method**:
   - Click "Start Camera Scan" to use your device camera
   - Click "Upload Eye Image" to analyze an existing photo
3. **Capture/Upload** an eye image
4. **View Results** with detailed metrics:
   - Severity classification
   - Cloudiness score
   - Opacity level
   - Recommended actions

## 🔬 Detection Algorithm

The app analyzes the lens area of the eye using:
- **Brightness distribution** - Average luminosity patterns
- **Cloudiness ratio** - Percentage of cloudy pixels
- **Opacity metrics** - White and grayish pixel analysis
- **Contrast levels** - Variance in RGB values

### Classification Thresholds:
- **Normal**: <15% cloudiness, minimal opacity
- **Immature**: 10-15% grayish pixels OR 15-35% cloudiness (early detection)
- **Mature**: 15-30% white pixels OR >35% cloudiness
- **Hypermature**: >30% white pixels (severe)

## ⚠️ Medical Disclaimer

This is a **preliminary screening tool** for educational and demonstration purposes. It is NOT a replacement for professional medical diagnosis.

- Always consult with a qualified ophthalmologist for diagnosis
- This tool should not be used for self-diagnosis
- Results are indicative only and require professional verification
- For production use, integrate a trained CNN model (see TRAINING_GUIDE.md)

## 🛠️ Technical Details

- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **AI Framework**: TensorFlow.js (loaded via CDN)
- **Image Processing**: Canvas API for pixel-level analysis
- **Compatibility**: Works on all modern browsers (Chrome, Firefox, Safari, Edge)
- **Mobile Ready**: Responsive design optimized for smartphones

## 📊 Current Limitations

- Uses heuristic-based detection (not a trained neural network)
- Accuracy depends on image quality and lighting
- Best results with well-lit, focused eye images
- For production deployment, replace with trained CNN model

## 🔮 Future Enhancements

- [ ] Train CNN model on cataract dataset (see TRAINING_GUIDE.md)
- [ ] Add multi-language support
- [ ] Implement result history tracking
- [ ] Export reports as PDF
- [ ] Integration with healthcare systems
- [ ] Professional dashboard for health workers

## 📖 Documentation

See `TRAINING_GUIDE.md` for instructions on:
- Training a real CNN model
- Using cataract datasets
- Converting models to TensorFlow.js
- Deploying production-ready AI

## 🤝 Contributing

Contributions welcome! This is an educational project aimed at improving access to eye health screening in remote areas.

## 📄 License

MIT License - Free to use for educational and non-commercial purposes.

## 👨‍💻 Developer

Built with ❤️ for improving healthcare accessibility in underserved communities.

---

**Note**: This app works completely offline after initial load. All processing happens on your device - no data is sent to any server.

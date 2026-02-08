# Training a Real Cataract Detection Model

## Current Limitation
The demo app uses a **randomly initialized CNN** that doesn't actually detect cataracts - it just simulates the process. For real detection, you need a trained model.

## Solution Path

### Option 1: Train Your Own Model (Recommended for Production)

#### Step 1: Get a Cataract Dataset

**Public Datasets:**
- **ODIR (Ocular Disease Intelligent Recognition)**: 5,000 fundus images
  - Download: https://odir2019.grand-challenge.org/
  
- **Kaggle Cataract Dataset**: 
  - https://www.kaggle.com/datasets/jr2ngb/cataractdataset
  - Contains Normal, Immature, Mature, Hypermature categories
  
- **ACRIMA Dataset**: Retinal images with various conditions
  - https://figshare.com/articles/dataset/ACRIMA/14855820

#### Step 2: Train the Model with Python

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense, Dropout
from tensorflow.keras.preprocessing.image import ImageDataGenerator

# Data augmentation for medical images
train_datagen = ImageDataGenerator(
    rescale=1./255,
    rotation_range=20,
    width_shift_range=0.2,
    height_shift_range=0.2,
    horizontal_flip=True,
    zoom_range=0.2,
    validation_split=0.2
)

# Load dataset (assumes folder structure: data/train/Normal, data/train/Immature, etc.)
train_generator = train_datagen.flow_from_directory(
    'data/train',
    target_size=(224, 224),
    batch_size=32,
    class_mode='categorical',
    subset='training'
)

validation_generator = train_datagen.flow_from_directory(
    'data/train',
    target_size=(224, 224),
    batch_size=32,
    class_mode='categorical',
    subset='validation'
)

# Build CNN Model
model = Sequential([
    Conv2D(32, (3, 3), activation='relu', input_shape=(224, 224, 3)),
    MaxPooling2D(2, 2),
    
    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D(2, 2),
    
    Conv2D(128, (3, 3), activation='relu'),
    MaxPooling2D(2, 2),
    
    Conv2D(128, (3, 3), activation='relu'),
    MaxPooling2D(2, 2),
    
    Flatten(),
    Dense(512, activation='relu'),
    Dropout(0.5),
    Dense(4, activation='softmax')  # 4 classes: Normal, Immature, Mature, Hypermature
])

# Compile model
model.compile(
    optimizer='adam',
    loss='categorical_crossentropy',
    metrics=['accuracy']
)

# Train model
history = model.fit(
    train_generator,
    epochs=50,
    validation_data=validation_generator,
    callbacks=[
        tf.keras.callbacks.EarlyStopping(patience=5, restore_best_weights=True),
        tf.keras.callbacks.ReduceLROnPlateau(factor=0.5, patience=3)
    ]
)

# Save model
model.save('cataract_model.h5')

# Convert to TensorFlow.js format for web deployment
import tensorflowjs as tfjs
tfjs.converters.save_keras_model(model, 'tfjs_model')
```

#### Step 3: Convert to TensorFlow.js

```bash
# Install tensorflowjs converter
pip install tensorflowjs

# Convert the model
tensorflowjs_converter \
    --input_format keras \
    cataract_model.h5 \
    tfjs_model/
```

#### Step 4: Update the Web App

Replace the model loading code in the HTML file:

```javascript
// Instead of creating a random model, load the trained model
async function loadModel() {
    try {
        await tf.ready();
        debug('Loading trained model...');
        
        // Load your trained model
        model = await tf.loadLayersModel('tfjs_model/model.json');
        
        debug('Trained model loaded successfully');
        
        // Show scan screen
        document.getElementById('loading-screen').classList.add('hidden');
        document.getElementById('scan-screen').classList.remove('hidden');
    } catch (error) {
        debug('Error loading model: ' + error.message);
        showAlert('❌ Failed to load AI model: ' + error.message, 'error');
    }
}
```

### Option 2: Use Transfer Learning (Faster)

Use a pre-trained model like MobileNetV2 and fine-tune for cataract detection:

```python
from tensorflow.keras.applications import MobileNetV2
from tensorflow.keras.layers import GlobalAveragePooling2D, Dense

# Load pre-trained MobileNetV2
base_model = MobileNetV2(
    input_shape=(224, 224, 3),
    include_top=False,
    weights='imagenet'
)

# Freeze base model
base_model.trainable = False

# Add custom classification head
model = Sequential([
    base_model,
    GlobalAveragePooling2D(),
    Dense(256, activation='relu'),
    Dropout(0.5),
    Dense(4, activation='softmax')
])

# Compile and train
model.compile(
    optimizer='adam',
    loss='categorical_crossentropy',
    metrics=['accuracy']
)

# Train (will be much faster)
model.fit(train_generator, epochs=20, validation_data=validation_generator)
```

### Option 3: Use an Existing Pre-trained Model

Some researchers have published cataract detection models:

1. **Search on TensorFlow Hub**: https://tfhub.dev/
2. **Check research papers**: Look for papers with public models
3. **GitHub repositories**: Search "cataract detection tensorflow"

## Important Medical Image Preprocessing

For accurate cataract detection, apply these preprocessing steps:

```python
def preprocess_eye_image(image):
    # Resize to 224x224
    image = tf.image.resize(image, [224, 224])
    
    # Normalize to [0, 1]
    image = image / 255.0
    
    # Optional: CLAHE (Contrast Limited Adaptive Histogram Equalization)
    # This enhances subtle opacity patterns
    
    # Optional: Focus on lens area (circular crop/mask)
    
    return image
```

## Model Accuracy Tips

To improve accuracy:

1. **Data Augmentation**: Rotate, flip, zoom images during training
2. **Class Balancing**: Ensure equal samples of each cataract stage
3. **Cross-validation**: Use k-fold validation to test generalization
4. **Ensemble Methods**: Combine multiple models for better accuracy
5. **Expert Validation**: Have ophthalmologists verify your model's predictions

## Deployment Checklist

- [ ] Model achieves >90% accuracy on validation set
- [ ] Model is converted to TensorFlow.js format
- [ ] Model files are hosted (in same directory as HTML or on CDN)
- [ ] Web app loads model correctly
- [ ] Predictions match expected categories
- [ ] Confidence scores are calibrated (not overconfident)

## Expected Performance

A well-trained model should achieve:
- **Normal detection**: 95%+ accuracy
- **Immature cataract**: 85-90% accuracy
- **Mature cataract**: 90-95% accuracy  
- **Hypermature cataract**: 90-95% accuracy

## Legal/Medical Disclaimer

⚠️ **IMPORTANT**: Any medical AI tool must:
- Include clear disclaimers (already in the app)
- Not replace professional diagnosis
- Comply with medical device regulations (FDA, CE marking)
- Be validated by medical professionals
- Handle patient data securely (HIPAA, GDPR)

## Next Steps

1. Download a cataract dataset
2. Train a model using the code above
3. Convert to TensorFlow.js
4. Replace the demo model in the web app
5. Test with real eye images
6. Get validation from medical professionals

---

**Need help with any step? Let me know!**

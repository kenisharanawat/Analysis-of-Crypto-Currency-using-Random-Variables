# LSTM IMPLEMENTATION GUIDE
## Step-by-Step Code Template for Bitcoin Price Prediction

---

## Table of Contents
1. Environment Setup
2. Data Loading & Exploration
3. Data Preprocessing
4. Model Building
5. Training & Evaluation
6. Making Predictions
7. Advanced Tips

---

## 1. ENVIRONMENT SETUP

### 1.1 Install Required Libraries

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install --upgrade pip
pip install tensorflow==2.12.0
pip install keras==2.12.0
pip install numpy==1.23.5
pip install pandas==1.5.3
pip install scikit-learn==1.2.2
pip install matplotlib==3.7.1
pip install seaborn==0.12.2
pip install statsmodels==0.14.0
pip install jupyterlab==3.6.3
```

### 1.2 Verify Installation

```python
import tensorflow as tf
import pandas as pd
import numpy as np
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score

print(f"TensorFlow Version: {tf.__version__}")
print(f"GPU Available: {tf.config.list_physical_devices('GPU')}")
print("All libraries imported successfully!")
```

---

## 2. DATA LOADING & EXPLORATION

### 2.1 Load Data

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Load Bitcoin data
df = pd.read_csv('BTC-USD_cleaned.csv')

# Display basic information
print("Dataset Shape:", df.shape)
print("\nFirst Few Rows:")
print(df.head())
print("\nData Types:")
print(df.dtypes)
print("\nMissing Values:")
print(df.isnull().sum())
print("\nStatistical Summary:")
print(df.describe())
```

### 2.2 Convert Date Format

```python
# Convert date string to datetime
df['Date'] = pd.to_datetime(df['Date'], format='%d-%m-%Y')
df = df.sort_values('Date').reset_index(drop=True)

# Extract date features
df['Year'] = df['Date'].dt.year
df['Month'] = df['Date'].dt.month
df['Quarter'] = df['Date'].dt.quarter
df['DayOfWeek'] = df['Date'].dt.dayofweek
```

### 2.3 Exploratory Data Analysis (EDA)

```python
# Price trends
fig, axes = plt.subplots(3, 1, figsize=(15, 10))

# Close price trend
axes[0].plot(df['Date'], df['Close'], label='Bitcoin Price', color='blue')
axes[0].set_title('Bitcoin Price Over Time')
axes[0].set_ylabel('Price (USD)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# Volume trend
axes[1].bar(df['Date'], df['Volume'], label='Volume', color='green', alpha=0.7)
axes[1].set_title('Trading Volume Over Time')
axes[1].set_ylabel('Volume')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

# Returns distribution
daily_returns = df['Close'].pct_change().dropna()
axes[2].hist(daily_returns, bins=50, color='purple', alpha=0.7, edgecolor='black')
axes[2].set_title('Distribution of Daily Returns')
axes[2].set_xlabel('Daily Return')
axes[2].set_ylabel('Frequency')
axes[2].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()

# Statistics
print("Basic Statistics:")
print(f"Mean Close Price: ${df['Close'].mean():.2f}")
print(f"Min Close Price: ${df['Close'].min():.2f}")
print(f"Max Close Price: ${df['Close'].max():.2f}")
print(f"Average Daily Return: {daily_returns.mean()*100:.4f}%")
print(f"Daily Volatility: {daily_returns.std()*100:.4f}%")
print(f"Total Volume: {df['Volume'].sum()/1e12:.2f}T units")
```

---

## 3. DATA PREPROCESSING

### 3.1 Feature Selection & Engineering

```python
# Select features for modeling
features_to_use = ['Open', 'High', 'Low', 'Close', 'Volume']
data = df[features_to_use].values

# Create technical indicators
def create_technical_indicators(df):
    # Moving Averages
    df['MA10'] = df['Close'].rolling(window=10).mean()
    df['MA20'] = df['Close'].rolling(window=20).mean()
    df['MA50'] = df['Close'].rolling(window=50).mean()
    
    # Exponential Moving Average
    df['EMA12'] = df['Close'].ewm(span=12).mean()
    df['EMA26'] = df['Close'].ewm(span=26).mean()
    
    # Relative Strength Index (RSI)
    delta = df['Close'].diff()
    gain = (delta.where(delta > 0, 0)).rolling(window=14).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(window=14).mean()
    rs = gain / loss
    df['RSI'] = 100 - (100 / (1 + rs))
    
    # MACD
    df['MACD'] = df['EMA12'] - df['EMA26']
    df['Signal'] = df['MACD'].ewm(span=9).mean()
    
    # Volatility (Standard Deviation)
    df['Volatility'] = df['Close'].rolling(window=20).std()
    
    # Daily Return
    df['Return'] = df['Close'].pct_change()
    
    return df

df_with_indicators = create_technical_indicators(df.copy())
print("\nFeatures with Technical Indicators:")
print(df_with_indicators.head())
```

### 3.2 Normalize Data

```python
from sklearn.preprocessing import MinMaxScaler

# Select features to normalize
data = df[['Close', 'Open', 'High', 'Low', 'Volume']].values

# Initialize scaler
scaler = MinMaxScaler(feature_range=(0, 1))
scaled_data = scaler.fit_transform(data)

print("Original Data Range:")
print(f"Close: ${df['Close'].min():.2f} - ${df['Close'].max():.2f}")
print(f"Volume: {df['Volume'].min()} - {df['Volume'].max()}")

print("\nScaled Data Range: [0, 1]")
print(f"Min: {scaled_data.min():.4f}")
print(f"Max: {scaled_data.max():.4f}")
```

### 3.3 Create Sequences for LSTM

```python
def create_sequences(data, seq_length=60):
    """
    Create sequences for LSTM training
    
    Parameters:
    - data: normalized price data
    - seq_length: length of input sequence (default 60 days)
    
    Returns:
    - X: input sequences
    - y: target values
    """
    X, y = [], []
    
    for i in range(len(data) - seq_length):
        X.append(data[i:i+seq_length])  # 60 days of data
        y.append(data[i+seq_length, 3])  # Close price at day 61
    
    return np.array(X), np.array(y)

# Create sequences
SEQUENCE_LENGTH = 60
X, y = create_sequences(scaled_data, SEQUENCE_LENGTH)

print(f"X shape: {X.shape}")  # (num_sequences, 60 days, 5 features)
print(f"y shape: {y.shape}")  # (num_sequences,)
print(f"Total sequences: {len(X)}")
```

### 3.4 Split Data

```python
from sklearn.model_selection import train_test_split

# Time-series aware split (70-15-15)
train_size = int(len(X) * 0.7)
val_size = int(len(X) * 0.15)

X_train = X[:train_size]
y_train = y[:train_size]

X_val = X[train_size:train_size+val_size]
y_val = y[train_size:train_size+val_size]

X_test = X[train_size+val_size:]
y_test = y[train_size+val_size:]

print(f"Training set: {X_train.shape[0]} sequences")
print(f"Validation set: {X_val.shape[0]} sequences")
print(f"Test set: {X_test.shape[0]} sequences")
print(f"Total: {X_train.shape[0] + X_val.shape[0] + X_test.shape[0]} sequences")

# Verify shapes
assert X_train.shape[0] + X_val.shape[0] + X_test.shape[0] == len(X)
print("\n✓ Data split verified")
```

---

## 4. MODEL BUILDING

### 4.1 Define LSTM Model

```python
from tensorflow import keras
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense, Dropout
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import EarlyStopping

# Set random seeds for reproducibility
np.random.seed(42)
tf.random.set_seed(42)

# Build LSTM model
model = Sequential([
    # First LSTM layer
    LSTM(units=128, return_sequences=True, 
         input_shape=(SEQUENCE_LENGTH, X_train.shape[2])),
    Dropout(0.2),
    
    # Second LSTM layer
    LSTM(units=64, return_sequences=True),
    Dropout(0.2),
    
    # Third LSTM layer
    LSTM(units=32, return_sequences=False),
    
    # Dense layers
    Dense(units=32, activation='relu'),
    Dense(units=1)  # Output layer
])

# Compile model
optimizer = Adam(learning_rate=0.001)
model.compile(optimizer=optimizer, 
              loss='mse', 
              metrics=['mae'])

# Display model architecture
print(model.summary())
```

### 4.2 Model Architecture Visualization

```python
from tensorflow.keras.utils import plot_model

# Plot model
plot_model(model, to_file='model_architecture.png', 
           show_shapes=True, show_layer_names=True)

print("""
Model Architecture:
┌─────────────────────────────────┐
│  Input (60 timesteps × 5 feat)  │
└─────────────┬───────────────────┘
              ↓
┌─────────────────────────────────┐
│  LSTM(128, return_seq=True)     │
│  Dropout(0.2)                   │
└─────────────┬───────────────────┘
              ↓
┌─────────────────────────────────┐
│  LSTM(64, return_seq=True)      │
│  Dropout(0.2)                   │
└─────────────┬───────────────────┘
              ↓
┌─────────────────────────────────┐
│  LSTM(32, return_seq=False)     │
└─────────────┬───────────────────┘
              ↓
┌─────────────────────────────────┐
│  Dense(32, activation='relu')   │
└─────────────┬───────────────────┘
              ↓
┌─────────────────────────────────┐
│  Dense(1)  ← Price Prediction   │
└─────────────────────────────────┘
""")
```

---

## 5. TRAINING & EVALUATION

### 5.1 Train Model

```python
# Define early stopping callback
early_stop = EarlyStopping(
    monitor='val_loss',
    patience=10,
    restore_best_weights=True,
    verbose=1
)

# Train model
print("Training LSTM Model...")
history = model.fit(
    X_train, y_train,
    epochs=100,
    batch_size=32,
    validation_data=(X_val, y_val),
    callbacks=[early_stop],
    verbose=1
)

print("\n✓ Training completed!")
```

### 5.2 Plot Training History

```python
# Plot training and validation loss
fig, axes = plt.subplots(1, 2, figsize=(15, 4))

# Loss plot
axes[0].plot(history.history['loss'], label='Training Loss', color='blue')
axes[0].plot(history.history['val_loss'], label='Validation Loss', color='red')
axes[0].set_title('Model Loss Over Epochs')
axes[0].set_xlabel('Epoch')
axes[0].set_ylabel('Loss (MSE)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# MAE plot
axes[1].plot(history.history['mae'], label='Training MAE', color='blue')
axes[1].plot(history.history['val_mae'], label='Validation MAE', color='red')
axes[1].set_title('Model MAE Over Epochs')
axes[1].set_xlabel('Epoch')
axes[1].set_ylabel('MAE (USD)')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()

print(f"Training stopped at epoch {len(history.history['loss'])}")
```

### 5.3 Evaluate Model

```python
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score

# Make predictions
train_pred = model.predict(X_train)
val_pred = model.predict(X_val)
test_pred = model.predict(X_test)

# Inverse transform to original scale
train_pred_original = scaler.inverse_transform(
    np.concatenate([np.zeros((len(train_pred), 4)), train_pred], axis=1)
)[:, 4]

test_pred_original = scaler.inverse_transform(
    np.concatenate([np.zeros((len(test_pred), 4)), test_pred], axis=1)
)[:, 4]

y_train_original = scaler.inverse_transform(
    np.concatenate([np.zeros((len(y_train), 4)), y_train.reshape(-1, 1)], axis=1)
)[:, 4]

y_test_original = scaler.inverse_transform(
    np.concatenate([np.zeros((len(y_test), 4)), y_test.reshape(-1, 1)], axis=1)
)[:, 4]

# Calculate metrics
def calculate_metrics(y_true, y_pred):
    mse = mean_squared_error(y_true, y_pred)
    rmse = np.sqrt(mse)
    mae = mean_absolute_error(y_true, y_pred)
    r2 = r2_score(y_true, y_pred)
    mape = np.mean(np.abs((y_true - y_pred) / y_true)) * 100
    
    return {
        'MSE': mse,
        'RMSE': rmse,
        'MAE': mae,
        'R²': r2,
        'MAPE': mape
    }

# Training metrics
train_metrics = calculate_metrics(y_train_original, train_pred_original)
test_metrics = calculate_metrics(y_test_original, test_pred_original)

print("=" * 60)
print("MODEL PERFORMANCE METRICS")
print("=" * 60)
print("\nTraining Set:")
print(f"  RMSE: ${train_metrics['RMSE']:.2f}")
print(f"  MAE:  ${train_metrics['MAE']:.2f}")
print(f"  R²:   {train_metrics['R²']:.4f}")
print(f"  MAPE: {train_metrics['MAPE']:.2f}%")

print("\nTest Set:")
print(f"  RMSE: ${test_metrics['RMSE']:.2f}")
print(f"  MAE:  ${test_metrics['MAE']:.2f}")
print(f"  R²:   {test_metrics['R²']:.4f}")
print(f"  MAPE: {test_metrics['MAPE']:.2f}%")
print("=" * 60)
```

### 5.4 Visualize Predictions

```python
# Plot predictions vs actual
fig, axes = plt.subplots(2, 1, figsize=(15, 8))

# Training set
axes[0].plot(y_train_original, label='Actual', color='blue', linewidth=2)
axes[0].plot(train_pred_original, label='Predicted', color='red', alpha=0.7, linewidth=2)
axes[0].set_title('Training Set: Actual vs Predicted Bitcoin Prices')
axes[0].set_ylabel('Price (USD)')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# Test set
axes[1].plot(y_test_original, label='Actual', color='blue', linewidth=2)
axes[1].plot(test_pred_original, label='Predicted', color='red', alpha=0.7, linewidth=2)
axes[1].set_title('Test Set: Actual vs Predicted Bitcoin Prices')
axes[1].set_xlabel('Days')
axes[1].set_ylabel('Price (USD)')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()

# Calculate prediction errors
test_errors = y_test_original - test_pred_original

fig, axes = plt.subplots(1, 2, figsize=(15, 4))

# Error distribution
axes[0].hist(test_errors, bins=30, color='purple', alpha=0.7, edgecolor='black')
axes[0].set_title('Distribution of Prediction Errors')
axes[0].set_xlabel('Error (USD)')
axes[0].set_ylabel('Frequency')
axes[0].grid(True, alpha=0.3)

# Error over time
axes[1].plot(test_errors, color='orange', alpha=0.7)
axes[1].axhline(y=0, color='black', linestyle='--', linewidth=1)
axes[1].set_title('Prediction Errors Over Time')
axes[1].set_xlabel('Days')
axes[1].set_ylabel('Error (USD)')
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

---

## 6. MAKING PREDICTIONS

### 6.1 Predict Future Prices

```python
# Predict next day's price
def predict_next_day(recent_data, scaler, model):
    """
    Predict Bitcoin price for next day
    
    Parameters:
    - recent_data: last 60 days of OHLCV data
    - scaler: fitted MinMaxScaler
    - model: trained LSTM model
    
    Returns:
    - predicted_price: predicted close price in USD
    """
    # Normalize recent data
    recent_normalized = scaler.transform(recent_data)
    recent_normalized = recent_normalized.reshape(1, -1, 5)  # (1, 60, 5)
    
    # Make prediction
    prediction = model.predict(recent_normalized)
    
    # Inverse transform
    prediction_original = scaler.inverse_transform(
        np.concatenate([np.zeros((1, 4)), prediction], axis=1)
    )[0, 4]
    
    return prediction_original

# Example: Predict next day
last_60_days = df[['Open', 'High', 'Low', 'Close', 'Volume']].tail(60).values
predicted_price = predict_next_day(last_60_days, scaler, model)

print(f"Last Bitcoin Price: ${df['Close'].iloc[-1]:.2f}")
print(f"Predicted Next Price: ${predicted_price:.2f}")
print(f"Expected Change: {((predicted_price - df['Close'].iloc[-1]) / df['Close'].iloc[-1]) * 100:.2f}%")
```

### 6.2 Multi-step Predictions

```python
def predict_multi_days(last_60_days, num_days=10):
    """
    Predict multiple days ahead
    """
    predictions = []
    current_sequence = scaler.transform(last_60_days)
    current_sequence = current_sequence.reshape(1, -1, 5)
    
    for _ in range(num_days):
        # Predict next day
        next_pred = model.predict(current_sequence, verbose=0)
        predictions.append(next_pred[0, 0])
        
        # Update sequence (remove first day, add predicted day)
        current_sequence = np.append(current_sequence[0, 1:, :], 
                                    np.array([[0, 0, 0, next_pred[0, 0], 0]]), 
                                    axis=0)
        current_sequence = current_sequence.reshape(1, -1, 5)
    
    # Inverse transform
    predictions_original = []
    for pred in predictions:
        pred_original = scaler.inverse_transform(
            np.array([[0, 0, 0, pred, 0]])
        )[0, 3]
        predictions_original.append(pred_original)
    
    return predictions_original

# Predict next 10 days
future_predictions = predict_multi_days(last_60_days, num_days=10)

print("\nNext 10 Days Price Predictions:")
for i, price in enumerate(future_predictions, 1):
    print(f"Day {i}: ${price:.2f}")

# Plot predictions
plt.figure(figsize=(12, 6))
plt.plot(range(len(df['Close'].tail(60))), df['Close'].tail(60), 
         label='Historical Price', marker='o', color='blue')
plt.plot(range(60, 70), future_predictions, 
         label='10-Day Forecast', marker='s', color='red')
plt.axvline(x=60, color='black', linestyle='--', alpha=0.5)
plt.title('Bitcoin Price: History and 10-Day Forecast')
plt.xlabel('Days')
plt.ylabel('Price (USD)')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

---

## 7. ADVANCED TIPS

### 7.1 Save & Load Model

```python
# Save model
model.save('bitcoin_lstm_model.h5')
print("✓ Model saved successfully")

# Save scaler (important for preprocessing)
import pickle
with open('scaler.pkl', 'wb') as f:
    pickle.dump(scaler, f)
print("✓ Scaler saved successfully")

# Load model
from tensorflow.keras.models import load_model
loaded_model = load_model('bitcoin_lstm_model.h5')

# Load scaler
with open('scaler.pkl', 'rb') as f:
    loaded_scaler = pickle.load(f)

print("✓ Model and scaler loaded successfully")
```

### 7.2 Model Optimization

```python
# Reduce model size (quantization)
def convert_to_lite_model(model_path):
    import tensorflow as tf
    
    converter = tf.lite.TFLiteConverter.from_keras_model(
        tf.keras.models.load_model(model_path)
    )
    converter.optimizations = [tf.lite.Optimize.DEFAULT]
    tflite_model = converter.convert()
    
    with open('bitcoin_lstm_model.tflite', 'wb') as f:
        f.write(tflite_model)
    
    print("✓ Model converted to TensorFlow Lite format")

convert_to_lite_model('bitcoin_lstm_model.h5')
```

### 7.3 Hyperparameter Tuning

```python
from tensorflow.keras.tuner import Hyperband

# Define search space
def build_model(hp):
    model = Sequential([
        LSTM(hp.Int('units_1', 64, 256, step=32), 
             return_sequences=True, 
             input_shape=(SEQUENCE_LENGTH, 5)),
        Dropout(hp.Float('dropout_1', 0.1, 0.4, step=0.1)),
        LSTM(hp.Int('units_2', 32, 128, step=32),
             return_sequences=True),
        Dropout(hp.Float('dropout_2', 0.1, 0.4, step=0.1)),
        LSTM(32),
        Dense(32, activation='relu'),
        Dense(1)
    ])
    
    model.compile(
        optimizer=Adam(hp.Float('learning_rate', 1e-4, 1e-2, sampling='log')),
        loss='mse',
        metrics=['mae']
    )
    
    return model

# Run hyperparameter search
tuner = Hyperband(build_model, objective='val_loss', max_epochs=10, 
                  directory='hyperparameter_tuning')
# tuner.search(X_train, y_train, epochs=10, validation_data=(X_val, y_val))
# best_model = tuner.get_best_models(num_models=1)[0]
```

### 7.4 Ensemble Predictions

```python
def ensemble_prediction(X, models):
    """
    Combine predictions from multiple models
    """
    predictions = []
    for model in models:
        pred = model.predict(X)
        predictions.append(pred)
    
    # Average ensemble
    ensemble_pred = np.mean(predictions, axis=0)
    return ensemble_pred

# Example: Train multiple models with different seeds and average
predictions_1 = model.predict(X_test)
# Train another model...
predictions_2 = model.predict(X_test)

ensemble_results = (predictions_1 + predictions_2) / 2
ensemble_metrics = calculate_metrics(y_test_original, 
                                     ensemble_results.flatten())
print("Ensemble Results:")
print(f"  RMSE: ${ensemble_metrics['RMSE']:.2f}")
print(f"  R²:   {ensemble_metrics['R²']:.4f}")
```

### 7.5 Model Monitoring & Retraining

```python
# Monitor for model drift
def check_model_performance(X_recent, y_recent):
    """
    Check if model performance has degraded
    """
    predictions = model.predict(X_recent)
    metrics = calculate_metrics(y_recent, predictions.flatten())
    
    if metrics['RMSE'] > 2500:  # Threshold
        print("⚠ WARNING: Model performance degraded")
        print(f"Current RMSE: ${metrics['RMSE']:.2f}")
        return False
    return True

# Scheduled retraining
import schedule
import time

def retrain_model():
    # Load new data
    new_data = pd.read_csv('BTC-USD_cleaned.csv')
    # Retrain model on new data...
    print("✓ Model retrained with new data")

schedule.every().month.do(retrain_model)

# while True:
#     schedule.run_pending()
#     time.sleep(60)
```

---

## 8. COMPLETE WORKFLOW EXAMPLE

```python
"""
Complete Bitcoin LSTM Prediction Workflow
"""

# 1. Load and explore data
df = pd.read_csv('BTC-USD_cleaned.csv')

# 2. Prepare data
scaler = MinMaxScaler()
scaled_data = scaler.fit_transform(df[['Open', 'High', 'Low', 'Close', 'Volume']])
X, y = create_sequences(scaled_data, seq_length=60)

# 3. Split data
train_size = int(0.7 * len(X))
val_size = int(0.15 * len(X))
X_train, y_train = X[:train_size], y[:train_size]
X_val, y_val = X[train_size:train_size+val_size], y[train_size:train_size+val_size]
X_test, y_test = X[train_size+val_size:], y[train_size+val_size:]

# 4. Build and train model
model = Sequential([
    LSTM(128, return_sequences=True, input_shape=(60, 5)),
    Dropout(0.2),
    LSTM(64, return_sequences=True),
    Dropout(0.2),
    LSTM(32),
    Dense(32, activation='relu'),
    Dense(1)
])
model.compile(optimizer=Adam(0.001), loss='mse', metrics=['mae'])

history = model.fit(X_train, y_train, epochs=100, batch_size=32,
                    validation_data=(X_val, y_val),
                    callbacks=[EarlyStopping(patience=10)])

# 5. Evaluate model
test_pred = model.predict(X_test)
metrics = calculate_metrics(y_test, test_pred.flatten())
print(f"Test RMSE: ${metrics['RMSE']:.2f}")

# 6. Make future predictions
last_60 = df[['Open', 'High', 'Low', 'Close', 'Volume']].tail(60).values
future_price = predict_next_day(last_60, scaler, model)
print(f"Predicted Price: ${future_price:.2f}")

# 7. Save model
model.save('bitcoin_lstm_model.h5')
```

---

## References & Documentation

- TensorFlow/Keras: https://www.tensorflow.org/
- LSTM Explained: https://colah.github.io/posts/2015-08-Understanding-LSTMs/
- Time Series Forecasting: https://www.tensorflow.org/tutorials/structured_data/time_series

**Last Updated**: May 19, 2026

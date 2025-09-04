# Image Classification Using CNN

This project is an image classification web app built with FastAPI and TensorFlow. It allows users to upload an image and get predictions for five classes: **Flower**, **Bird**, **Human**, **Elephant**, and **Car**.

## Features

- Train a Convolutional Neural Network (CNN) on custom image datasets.
- Upload images via a web interface for classification.
- Returns predicted class and confidence score.

## Project Structure

```
.
├── app
│   ├── main.py          # Entry point of the application
│   ├── train.py         # Script to train the CNN model
│   ├── model.py         # Contains the CNN model architecture
│   ├── utils.py         # Utility functions for data processing
│   └── templates
│       └── index.html   # HTML template for the web interface
├── data
│   ├── README.md        # Instructions for dataset preparation
│   └── dataset.zip      # Sample dataset (zip file)
├── .venv                 # Virtual environment directory
├── pyproject.toml       # Python dependencies and project configuration
└── README.md            # Project documentation
```

## Installation

To set up the project, follow these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/image-classification-cnn.git
   cd image-classification-cnn
   ```

2. Create a virtual environment and activate it:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r pyproject.toml
   ```

4. Download the dataset and place it in the `data` directory. Update the `data/README.md` file with instructions on how to prepare the dataset.

## Usage

To train the model and run the web app, use the following commands:

```bash
uvicorn app.main:app --reload
```

- Navigate to `http://127.0.0.1:8000` in your web browser.
- Use the web interface to upload images and view classification results.

## Training the Model

To train the CNN model on your custom dataset, modify the `train.py` script with the appropriate data paths and parameters. Then, run the script:

```bash
python app/train.py
```
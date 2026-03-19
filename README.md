# Gemini Multimodal Video Transcription 🎬🤖

This project demonstrates how to solve complex multimodal data extraction problems using a single prompt with the Gemini API via Google Cloud Vertex AI. 

By passing a video directly to Gemini 1.5/3.1 models, this notebook extracts an exhaustive transcript, identifies distinct speakers through audio-visual cues, and outputs the result in a highly structured, predictable JSON format.

## ✨ Key Features

* **Multimodal Processing:** Analyzes both the audio track and visual context of a video file simultaneously.
* **Speaker Diarization & Identification:** Assigns unique IDs to distinct voices and extracts speaker names/roles based on on-screen text and dialogue.
* **Structured JSON Output:** Uses `pydantic` data models to enforce a strict schema, ensuring the LLM returns clean data ready for production pipelines.
* **Google Cloud Storage Integration:** Securely reads custom video assets directly from a private `gs://` bucket.
* **Local Development Ready:** Configured to run locally using Application Default Credentials (ADC) and includes a custom IPv4 socket patch to bypass common Windows networking timeouts with the GenAI SDK.

## 🛠️ Technologies Used

* **Language:** Python
* **Environment:** Jupyter Notebook
* **AI/ML:** Google GenAI SDK, Vertex AI (Gemini 3.1 Flash/Pro)
* **Cloud Infrastructure:** Google Cloud Platform (GCP), Google Cloud Storage (GCS)
* **Data Structuring:** Pydantic

## 🚀 Getting Started

### 1. Prerequisites
* Python 3.9+ installed
* Google Cloud CLI (`gcloud`) installed
* A GCP Project with the **Vertex AI API** enabled

### 2. Local Setup
Clone the repository and set up your virtual environment:
```bash
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
cd gemini-video-transcription
python -m venv venv
venv\Scripts\activate  # On Windows
pip install -r requirements.txt
```

### 3. Authentication
Authenticate your local machine to use your GCP credits securely:
```bash
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
```

### 4. Running the Code
1. Upload your target `.mp4` video to a Google Cloud Storage bucket and copy the `gs://` URI.
2. Launch the notebook:
```bash
jupyter notebook
```
3. Open `multimodal_video_transcription.ipynb`.
4. Update the `GOOGLE_CLOUD_PROJECT` variable and the `MyVideo` class with your custom `gs://` URI.
5. Run the cells to generate the structured transcription!

## 🧠 What I Learned

Building this project reinforced how to handle massive context windows (1M+ tokens) for video analysis and how to write strict tabular extraction prompts to prevent AI hallucinations. It also provided hands-on experience bridging local Python environments with secure Google Cloud infrastructure.
```

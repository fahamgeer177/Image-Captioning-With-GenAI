# 🖼️ Image Captioning With GenAI

Generate captions for images using BLIP/BLIP2 models from Hugging Face Transformers. This project includes multiple scripts for local images, web page images, and a simple Gradio app interface.

https://github.com/user-attachments/assets/605b69fc-951e-428a-9156-20c4ea3e93cd

## ✨ Features

- 🧠 AI-powered image captioning with BLIP and BLIP2 models
- 🌐 Caption images collected from a webpage URL
- 🖼️ Caption local image files in bulk
- 🧪 Simple single-image testing script
- 🎛️ Gradio web interface for interactive caption generation
- 📄 Writes captions to a text file for easy review

## 📁 Project Structure

- automate_url_captioner.py: Scrapes images from a web page and captions them
- image_cap.py: Captions one local image
- image_captioning.py: Captions local images in a target folder
- local_image_captioning.py: Template for captioning local images
- image_captioning_app.py: Gradio app for uploading image and getting caption
- captions.txt: Output file for generated captions
- myapp/: Additional demo app and Docker files

## ⚙️ Prerequisites

- Python 3.9+
- Internet connection (required to download model weights on first run)
- Optional GPU for faster inference

## 🚀 Installation

```bash
git clone https://github.com/fahamgeer177/Image-Captioning-With-GenAI.git
cd Image_Captioning_With_GenAI_P1
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

## 🧰 Usage

### 1) Run Gradio App (Interactive)

```bash
python image_captioning_app.py
```

Then open the local URL shown in terminal (usually http://127.0.0.1:7860).

### 2) Caption a Single Local Image

1. Set the image path in image_cap.py:
   - Change img_path = "test5.png" to your file
2. Run:

```bash
python image_cap.py
```

### 3) Caption Images From a Web Page

1. Set target URL in automate_url_captioner.py:
   - Change url = "https://en.wikipedia.org/wiki/IBM" if needed
2. Run:

```bash
python automate_url_captioner.py
```

### 4) Caption Local Folder Images in Bulk

1. Set image_dir in image_captioning.py (or local_image_captioning.py)
2. Run:

```bash
python image_captioning.py
```

Captions are saved in captions.txt.

## 📝 Notes

- The first run can take time because model files are downloaded.
- BLIP2 model (Salesforce/blip2-opt-2.7b) is large and may require high RAM/VRAM.
- If you face memory issues, prefer scripts using Salesforce/blip-image-captioning-base.

## 🐳 Optional: Run myapp with Docker

Inside the myapp folder:

```bash
docker build -t myapp-demo .
docker run -p 5000:5000 myapp-demo
```

## 🤝 Contributing

Pull requests and suggestions are welcome.

## 📜 License
MIT

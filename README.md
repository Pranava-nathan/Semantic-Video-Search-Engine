# 🎥 Semantic Video Search Engine
### Moment Retrieval using CLIP + Whisper + FAISS + BLIP

A multimodal AI-powered video search engine that enables users to search inside videos using natural language instead of manually scrubbing through timelines.

The system combines **Computer Vision**, **Speech Recognition**, **Vector Search**, and **Multimodal Embeddings** to retrieve the most relevant moments from any uploaded video.

---

## 🚀 Features

- 🔍 **Semantic Video Search**
  - Search videos using natural language.
  - Example queries:
    - *"crew reunites"*
    - *"two people talking"*
    - *"close-up of a character speaking"*

- 🖼️ **Visual Retrieval with CLIP**
  - Extracts frames from uploaded videos.
  - Converts frames into semantic embeddings using OpenAI CLIP.
  - Finds visually relevant moments through vector similarity search.

- 🎙️ **Speech Search using Whisper**
  - Automatically transcribes video audio.
  - Creates timestamped transcript chunks.
  - Retrieves moments based on spoken content.

- ⚡ **Multimodal Fusion Search**
  - Combines:
    - Visual similarity
    - Transcript similarity
  - Produces more accurate retrieval than using either modality alone.

- 🎬 **Preview Clip Generation**
  - Generates short clips around retrieved timestamps.
  - Eliminates the need to stream the entire video.

- 📝 **Scene Caption Generation**
  - Uses BLIP to generate an explainable caption describing the retrieved scene.

- 📊 **Ranked Results**
  - Returns:
    - Timestamp
    - Similarity score
    - Transcript evidence
    - Scene description
    - Preview clip

---

# Demo Workflow

```
Upload Video
      │
      ▼
Extract Frames
      │
      ▼
Generate CLIP Embeddings
      │
      ▼
Transcribe Audio (Whisper)
      │
      ▼
Generate Transcript Embeddings
      │
      ▼
Index Everything with FAISS
      │
      ▼
User Query
      │
      ▼
Fusion Scoring
      │
      ▼
Top Matching Moments
      │
      ▼
Preview Clip + Scene Summary
```

---

# Tech Stack

| Category | Technologies |
|-----------|--------------|
| Language | Python |
| Frontend | Streamlit |
| Computer Vision | OpenCV |
| Vision Embeddings | OpenAI CLIP |
| Speech Recognition | OpenAI Whisper |
| Text Embeddings | Sentence Transformers |
| Vector Database | FAISS |
| Image Captioning | BLIP |
| Video Processing | ffmpeg |
| Deployment | Google Colab + Cloudflared Tunnel |

---

# Project Architecture

```
             Video Upload
                   │
        ┌──────────┴──────────┐
        │                     │
   Frame Extraction     Audio Extraction
        │                     │
        ▼                     ▼
   CLIP Embeddings     Whisper Transcription
        │                     │
        ▼                     ▼
 Frame Vector Index    Transcript Embeddings
        │                     │
        └──────────┬──────────┘
                   ▼
            Fusion Retrieval
                   │
                   ▼
          Top Matching Moments
                   │
        ┌──────────┴──────────┐
        │                     │
  Preview Clip         BLIP Caption
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/yourusername/semantic-video-search.git

cd semantic-video-search
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run

```bash
streamlit run app.py
```

---

# Usage

1. Launch the Streamlit application.
2. Upload any video.
3. Wait for indexing to complete.
4. Enter a natural language query.
5. View:
   - Best matching timestamps
   - Preview clips
   - Transcript matches
   - Generated scene descriptions

---

# Example Queries

- A person giving a presentation
- Someone entering the room
- Two characters talking
- Car driving on a road
- Group celebrating
- Person using a laptop
- Crew reunites
- Close-up of a character speaking

---

# Project Highlights

- Supports **any uploaded video** without requiring a predefined dataset.
- Combines visual and speech understanding into a unified retrieval system.
- Uses semantic embeddings instead of keyword matching.
- Generates explainable search results with captions and transcript evidence.
- Designed as a practical tool for searching large video collections.

---

# Potential Applications

- 🎥 Video archive search
- 📹 CCTV investigation
- 🎓 Lecture retrieval
- 🏢 Meeting recording analysis
- 🎬 Movie scene search
- 📚 Educational content indexing
- 📰 Media asset management
- 📱 Personal video organization

---

# Future Improvements

- Video-to-video similarity search
- Face and object-aware retrieval
- OCR-based text search inside videos
- Speaker identification
- Multi-language support
- Hybrid cloud deployment
- Real-time streaming video search
- Temporal event understanding

---

# Acknowledgements

This project leverages several state-of-the-art open-source models and libraries:

- OpenAI CLIP
- OpenAI Whisper
- Sentence Transformers
- FAISS
- Hugging Face Transformers
- BLIP
- OpenCV
- Streamlit

---

# License

This project is intended for educational and research purposes.

---

## ⭐ If you found this project useful, consider giving it a star!

# 🎬 Text-to-Video Generator

A text-to-video generation app built with **Stable Diffusion-based video models**, wrapped in a custom **dark-mode Gradio UI**. Enter a text prompt and generate a short cinematic video clip — runs on Google Colab with a free T4 GPU.

## ✨ Features

- Text-to-video generation using Hugging Face `diffusers` pipelines (Zeroscope / DAMO text-to-video models)
- Automatic fallback: tries multiple models if the primary one fails to load
- Custom **dark mode UI** built with Gradio's theming system
- Adjustable frame count and inference steps (quality vs speed tradeoff)
- Auto keep-alive to prevent Colab session timeout
- One-click example prompts

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Model | `diffusers` (Zeroscope v2 / DAMO text-to-video) |
| UI | Gradio (custom dark theme) |
| Video processing | MoviePy, OpenCV |
| Runtime | Google Colab (T4 GPU) |
| Language | Python |

## 🚀 How to Run

1. Open [`Text_to_Video_Generator_DarkMode.ipynb`](./Text_to_Video_Generator_DarkMode.ipynb) in [Google Colab](https://colab.research.google.com)
2. Set runtime to GPU: **Runtime → Change runtime type → T4 GPU**
3. Run the cell (Runtime → Run all)
4. Wait for the Gradio public link to appear in the output
5. Open the link, enter a prompt, and generate your video (takes ~3–5 minutes per video)

## 📝 Example Prompts

- *"A peaceful lake reflecting autumn trees and mountains, cinematic, 4k"*
- *"A cat walking on a sunny street, realistic, detailed fur"*
- *"A spaceship flying through a colorful nebula, sci-fi, dramatic"*

## ⚠️ Notes

- Requires GPU (CPU will be extremely slow or may fail)
- Model weights (~2GB+) download on first run
- Gradio public link expires after ~1 week (Colab session limitation)

## 📌 Future Improvements

- Deploy permanently on Hugging Face Spaces with GPU hosting
- Add light/dark theme toggle in UI
- Support longer video durations

---

Built as part of an AI/GenAI portfolio project — BS Artificial Intelligence, The Islamia University of Bahawalpur.

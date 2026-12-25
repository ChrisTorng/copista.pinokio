# Copista / Copisteria — unofficial Pinokio launcher

![Project preview](docs/project-preview.webp)

Actual local form with a synthetic example image selected; inference not run.

Local optical music recognition web UI built on [KobiMusic Copisteria](https://github.com/kobimusic/copisteria).

1. In Pinokio, **Download from URL**: https://github.com/ChrisTorng/copista.pinokio
2. Select **Install → Start → Open Web UI**.
3. Upload PDF or image; select page range and model (28M default or 2M).
4. Download MusicXML, JSON, annotated HTML and ZIP results.

Windows x64 / NVIDIA or Ubuntu x64 (CPU fallback available). Requires Pinokio AI bundle, Python 3.12 and Poppler on PATH for PDFs. The service is loopback-only at port 50882. Output files are in `app/runs`; Update preserves them. Standard staff notation only, not numbered notation.

[Models](https://huggingface.co/collections/kobimusic/copista-6ac3033f1a779b0c63ad41a9) · [MIT License](LICENSE) for original launcher only; upstream code, weights and dependencies retain their own terms. Physical GPU inference remains to be verified.

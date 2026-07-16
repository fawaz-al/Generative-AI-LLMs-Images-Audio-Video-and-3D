# Generative-AI-LLMs-Images-Audio-Video-and-3D

Repositori ini merupakan kumpulan eksperimen dan implementasi berbagai arsitektur **Generative AI** mutakhir. Cakupan proyek di dalamnya sangat beragam, mulai dari optimalisasi pemrosesan bahasa alami (LLM) hingga pemodelan sintesis gambar berbasis difusi.

## 🚀 Modul Proyek
Saat ini, repositori terdiri dari tiga sub-proyek utama:

### 1. DDPM dari Nol (DDPM-from-Scratch)
* **Deskripsi:** Implementasi dasar *Denoising Diffusion Probabilistic Models* (DDPM) yang dibangun murni dari awal.
* **Fokus:** Memahami landasan matematika tingkat rendah (*low-level*) serta proses *forward/reverse* dalam pembentukan gambar dari distribusi *noise*.

### 2. Fine-tuning LLM (Efficient-LLM-Finetuning-with-Unsloth-LoRA)
* **Deskripsi:** Modul pelatihan ulang (*fine-tuning*) *Large Language Models* menggunakan parameter yang sangat efisien.
* **Teknologi:** Menggunakan **Unsloth** untuk akselerasi komputasi yang masif dan **LoRA** (*Low-Rank Adaptation*) untuk meminimalkan penggunaan memori VRAM GPU tanpa mengorbankan performa model.

### 3. Text-to-Image (Stable-Diffusion-Text2Image)
* **Deskripsi:** Implementasi *pipeline* generasi gambar dari teks (*Text-to-Image*) yang siap pakai dengan memanfaatkan *pretrained weight* dari model Stable Diffusion.
* **Fokus:** Menghasilkan gambar beresolusi tinggi berdasarkan *prompt* teks secara presisi.

## 🛠️ Teknologi & Library (Tech Stack)
* **Bahasa Pemrograman:** Python 3.x
* **Deep Learning Framework:** PyTorch
* **Generative & NLP Libraries:** Hugging Face `transformers`, `diffusers`, `unsloth`, `peft`
* **Akselerasi:** Dukungan penuh CUDA / GPU

## 📂 Struktur Direktori (Folder Structure)
Untuk menjaga modularitas, setiap proyek dipisahkan ke dalam direktorinya masing-masing:

```text
Generative-AI-LLMs-Images-Audio-Video-and-3D/
├── DDPM-from-Scratch/                            # Skrip inti model difusi dasar
├── Efficient-LLM-Finetuning-with-Unsloth-LoRA/   # Notebook/Skrip fine-tuning LLM
├── Stable-Diffusion-Text2Image/                  # Pipeline generasi gambar
├── .gitignore                                    # Pengecualian file Git
└── README.md                                     # Dokumentasi utama proyek
```

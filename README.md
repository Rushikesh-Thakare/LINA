# 🎙️ LINA – AI Voice Assistant for Linux

**LINA (Linux Intelligent Neural Assistant)** is an offline + AI-powered voice assistant designed specifically for Linux systems.  
It uses **Vosk** for speech recognition and **Groq API** for intelligent Bash command generation.


## 🚀 Features

- 🎤 **Voice Commands** — Speak naturally to control your Linux system.  
- 🧠 **AI Understanding** — Uses Groq / Gemini LLMs to generate safe Bash scripts.  
- 🔒 **Secure Execution** — Whitelisted commands, Firejail sandbox protection.  
- 🗂️ **RAG Context Retrieval** — Understands context from system knowledge files.  
- 🪶 **Lightweight & Offline** — Vosk model allows speech recognition without internet.  
- 💬 **Interactive GUI** — Built with PyQt5 for smooth terminal-like interface.

## 🛠️ Installation process 

To install the `.deb` package directly:

```bash
wget -O lina_2.0.deb "https://www.dropbox.com/scl/fi/m5sarbyav2etujfccryp1/lina_2.0.deb?rlkey=asz897tdfw6zdza3ysheystl4&st=3see8isc&dl=1"
sudo dpkg -i lina_2.0.deb
sudo apt-get install -f -y

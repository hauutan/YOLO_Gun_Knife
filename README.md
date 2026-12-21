# YOLO_Gun_Knife
YOLO_Gun_Knife is a Object Detection AI model that detects guns and knives objects, built on Ultralytics YOLOv12 with its "best.pt" results file saved as "yolo12_gun_knife.pt". It integrated Telegram bot to send out alert to designated Telegram chatbox.

**IDEs & Software to Download (Code Editors / IDEs (Pick One))**
- Visual Studio Code (recommended for local Python + OpenCV debugging) + Python & Pylance extensions
- PyCharm Community / Professional (optional)
- Google Colab (recommended if you want free/cloud GPU inference without local CUDA setup; integrates directly with Google Drive)

**Core Software & Runtimes**
- Python 3.10–3.12 (64-bit)
- Git (for version control)
- Telegram Desktop or Mobile App (to create the bot and inspect alerts)
- Optional GPU Acceleration: NVIDIA Drivers + CUDA Toolkit (only if running local GPU inference; CPU inference works with PyTorch/OpenCV, including Intel Core i5 class CPUs + NVMe SSD setups)

**How to Set Up Telegram Bot Token & Chat ID**

1. Create a Bot & Get TELEGRAM_BOT_TOKEN
- Open Telegram and search for @BotFather.
- Send /newbot and follow the prompts to choose a display name and username (ending in bot).
- Copy the HTTP API token (looks like 123456789:AAHd...).

2. Get TELEGRAM_CHAT_ID
- Open your newly created bot in Telegram and press Start (or send any message like hello).
- Open the URL below in your browser (replace <YOUR_BOT_TOKEN>):
https://api.telegram.org/bot](https://api.telegram.org/bot)<YOUR_BOT_TOKEN>/getUpdates

3. Look for "chat":{"id": ...} in the JSON response to obtain chatID:
- Private chat / user: a positive integer (e.g., 987654321)
- Group or supergroup: a negative integer (e.g., -1001234567890)
  
4. For a channel, add the bot as an administrator and use @your_channel_username or the -100... channel ID from a forwarded message/bot API.

**Where to Insert the .mp4 File & Run Inference**
- Look for the line below in "Video file detection" section in GunKnife_Testing_TelegramAlerts.ipynb :
video_path = "gunshoot.mp4"
- Replace "gunshoot.mp4" with any .mp4 file's path on your local machine as "gunshoot.mp4" is my own file

**to set environment variable before every run to keep the telegram token and chatID secured and must use the same cmd window to run "GunKnife_Testing_TelegramAlerts.ipynb":**
- set GUNKNIFE_TELEGRAM_BOT_TOKEN=(telegram_API_token here)
- set GUNKNIFE_CHAT_ID=(telegram_chat_ID here)



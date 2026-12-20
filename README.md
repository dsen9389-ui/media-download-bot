Media Download Bot

A production ready Telegram bot built with Python 3.11 and aiogram 3.x that helps users download online videos and split large files automatically.

Features
- Download videos from popular sites
- Split large files automatically
- Pick media quality easily

Local Setup
1. Clone the repository
2. Create a virtual environment: python3.11 -m venv venv
3. Activate environment: source venv/bin/activate
4. Install dependencies: pip install -r requirements.txt
5. Copy .env.example to .env and fill in your BOT_TOKEN
6. Run the bot: python main.py

Cloud Deployment Guide for Render or Koyeb
1. Create a new Web Service or Background Worker on Render or Koyeb
2. Connect your GitHub repository
3. Set the build command to: pip install -r requirements.txt
4. Set the start command to: python main.py
5. Add an environment variable named BOT_TOKEN with your Telegram bot token
6. Deploy the service

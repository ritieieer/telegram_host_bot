# 🤖 Telegram Bot Hosting on Render

A powerful Telegram bot that allows users to upload and run Python/JS scripts with admin approval system.

## Features
- ✅ Upload & run Python (.py) scripts
- ✅ Upload & run JavaScript (.js) scripts
- ✅ ZIP file support with automatic dependency installation
- ✅ Admin approval system for uploaded files
- ✅ AI integration (/mpx command)
- ✅ User management with subscriptions
- ✅ File management with start/stop/restart controls
- ✅ Broadcast messages to all users
- ✅ Statistics and monitoring

## 🚀 Deployment on Render

### 1. Prerequisites
- Telegram Bot Token from [@BotFather](https://t.me/BotFather)
- GitHub account
- Render account (free tier available)

### 2. Steps to Deploy

#### Step 1: Prepare Files
1. Clone this repository or download all files
2. Ensure you have these files:
   - `H.py` (main bot code)
   - `requirements.txt`
   - `Procfile`
   - `render.yaml`
   - `runtime.txt` (optional)

#### Step 2: Upload to GitHub
```bash
git init
git add .
git commit -m "Initial commit: Telegram Bot"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
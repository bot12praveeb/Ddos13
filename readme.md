# Telegram Bot

A Telegram bot for managing attack requests with admin approval system, MongoDB database, and external API integration.

## Features

- 🔐 User approval system with expiration dates
- 👑 Admin commands for user management
- 📊 Attack statistics and logging
- 🚫 Blocked ports validation
- 💾 MongoDB database for persistent storage
- 🔄 24/7 deployment ready (Railway, Heroku, etc.)

## Prerequisites

- Python 3.11 or higher
- MongoDB database (Atlas or local)
- Telegram Bot Token (from @BotFather)
- External API endpoint with authentication key

## Environment Variables Setup

Create a `.env` file in the root directory with the following variables:

```env
BOT_TOKEN=8245522981:AAGbMHJnf4AhW71L4g68vOJUjXMaP3OieC0
MONGODB_URI=mongodb+srv://praveenji9599_db_user:<db_password>@cluster0.tzznkh8.mongodb.net/?appName=Cluster0
DATABASE_NAME=my_database
API_URL=https://https://kimstress.st
API_KEY=7d6134479bd735f9c85b0ac129ef5df47
2b11614e6f6eec07a00fcc0240c7ca
ADMIN_IDS=5858083762
```
# Forex Killzone Notification Bot

## Overview
This is a Telegram bot that sends automated notifications for Forex trading killzone times. The bot runs on a schedule and sends messages to a specified Telegram chat at key trading times throughout the day.

## Purpose
- Sends timely notifications for Asia, London, and New York trading killzones
- Helps traders stay aware of important market sessions
- Runs continuously in the background with scheduled messages

## Current State
- **Status**: Successfully imported and running
- **Last Updated**: November 15, 2025
- **Python Version**: 3.12

## Recent Changes
- **Nov 15, 2025**: Initial GitHub import and Replit setup
  - Fixed critical security issue: Moved hardcoded credentials to environment variables
  - Removed conflicting `pydantic-core` dependency from requirements.txt
  - Configured workflow to run the bot continuously
  - Added .gitignore for Python best practices
  - Configured deployment settings for VM deployment

## Project Architecture

### Technologies
- **Python 3.12**: Main runtime
- **aiogram 3.4.1**: Telegram Bot API framework
- **APScheduler 3.10.4**: Job scheduling for timed notifications
- **aiohttp 3.9.5**: Async HTTP server for health checks
- **pytz**: Timezone handling (America/New_York)

### Project Structure
```
.
├── main.py              # Main bot application
├── requirements.txt     # Python dependencies
├── runtime.txt          # Python version specification
├── Procfile            # Process configuration (legacy)
├── .gitignore          # Git ignore rules
└── replit.md           # This documentation
```

### Key Features
1. **Scheduled Notifications**: Sends messages at specific times (Mon-Fri):
   - Asia Killzone alerts (18:00-19:00 EST)
   - London Killzone alerts (00:00-01:00 EST)
   - NY AM Killzone alerts (06:00-07:00 EST)
   - NY PM Killzone alerts (13:00-14:00 EST)

2. **Health Check Endpoint**: HTTP server on port 8000 with `/health` endpoint

3. **Environment Variables**:
   - `BOT_TOKEN`: Telegram bot token (stored in Replit Secrets)
   - `CHAT_ID`: Telegram chat ID for notifications (stored in Replit Secrets)
   - `PORT`: HTTP server port (defaults to 8000)

### Workflow Configuration
- **Name**: forex-bot
- **Command**: `python main.py`
- **Output**: Console
- **Port**: 8000 (for health checks)

### Deployment Configuration
- **Type**: VM (always running)
- **Command**: `python main.py`
- **Reason**: This bot needs to maintain state and run continuously to send scheduled notifications

## Usage
The bot runs automatically once started. It will send Telegram notifications at the scheduled times to the configured chat ID.

## Troubleshooting
- If the bot isn't sending messages, verify that `BOT_TOKEN` and `CHAT_ID` are correctly set in Replit Secrets
- Check the workflow logs for any error messages
- Ensure the Telegram bot has permission to send messages to the specified chat

# CreatorGrow_bot

CreatorGrow AI is a Telegram bot for creators. Send it a public
YouTube, Facebook, Instagram, TikTok, or website link and it replies
with a creator-growth report: a content summary, strengths and
weaknesses, content ideas, title ideas, hashtags, and practical
growth suggestions.

## Setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Set your secrets as environment variables. Never put a real bot
   token or API key in code or commit one to this repository.

   ```bash
   export TELEGRAM_TOKEN="your-new-telegram-bot-token"
   export GEMINI_API_KEY="your-gemini-api-key"
   ```

   On a hosting platform, add these in its environment/secrets settings
   instead. In GitHub Actions, use repository secrets.

3. Run the bot:

   ```bash
   python bot.py
   ```

## Security

If a bot token or API key was ever committed to a public repository,
treat it as exposed: revoke/reset the Telegram token in BotFather and
rotate the Gemini API key, then use only the new values as environment
variables.

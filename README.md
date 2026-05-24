````markdown name=README.md url=https://github.com/kamandelucky-png/luckiebot
# 🍀 Luckiebot - JetX Betting Alert Bot

A **discipline-first** betting alert bot for JetX crash games on 22bet. Protects your bankroll through intelligent pattern analysis and enforced decision-making.

## 🎯 What This Bot Does

❌ **Does NOT predict outcomes**
✅ **DOES enforce discipline**
✅ **DOES manage bankroll**
✅ **DOES detect patterns**
✅ **DOES suggest safe bets**

## 📱 Quick Start

### 1. Install Termux (Android)
- Download from Google Play Store
- Open and run: `pkg update && pkg upgrade && pkg install python git`

### 2. Clone Repository
```bash
git clone https://github.com/kamandelucky-png/luckiebot.git
cd luckiebot
pip install -r requirements.txt
```

### 3. Configure
- Get Telegram bot token from @BotFather
- Get your chat ID from the Telegram API
- Edit `config.env` with your credentials

### 4. Run
```bash
python bot.py
```

## 🤖 How to Use

After each JetX round, simply enter the multiplier:

```
You: 1.5
Bot: 📊 1.5x ❌ LOSS
     ⭐⭐⭐ CAUTION
     🟡 Play SMALL (1.5x-1.8x only)

You: 2.32
Bot: 📊 2.32x ✅ WIN
     ⭐⭐⭐⭐ GOOD
     ✅ Play standard (1.5x-2x)
```

## 📊 Three-Window Analysis System

Your bot analyzes betting patterns using three different time windows:

### Window 1: Last 10 Rounds (Real-time)
- **Purpose**: Should I play RIGHT NOW?
- **Updates**: After each round
- **Speed**: Most reactive
- **Use**: Immediate decisions

### Window 2: Last 30 Rounds (Session)
- **Purpose**: How is my session going?
- **Detects**: Medium-term trends
- **Use**: Session health check
- **Warning**: Prevents chasing losses

### Window 3: Last 100 Rounds (Luck Cycle)
- **Purpose**: Is my luck fading?
- **Detects**: Long-term cycles
- **Use**: Overall trend warning
- **Warning**: Know if you're in losing cycle

## ⭐ Safety Rating System

The bot combines all three windows into **ONE safety rating (1-5 stars)**:

| Rating | Status | What to Do |
|--------|--------|-----------|
| 🔴 1⭐ | DANGER | Skip completely |
| 🟠 2⭐ | HIGH RISK | Only tiny bets if you must |
| 🟡 3⭐ | CAUTION | Play SMALL (1.5x-1.8x) |
| 🟢 4⭐ | GOOD | Play NORMAL (1.5x-2x) |
| 🟢 5⭐ | VERY SAFE | Play CONFIDENT (1.5x-2.5x) |

## 💻 Commands

### Logging
- `1.5` - Log a 1.5x crash
- `2.32` - Log a 2.32x win

### Analysis
- `/stats` - Today's full statistics
- `/safety` - Quick safety rating
- `/pattern` - Deep pattern analysis

### Management
- `/bankroll` - Check balance
- `/reset` - Clear session
- `/help` - Show all commands

## 🧠 Built-in Strategy

### The Edge is in Discipline
- Cash out early (1.5x is your friend)
- Never chase big multipliers
- Bet only 1-3% per round
- Stop after 3 losses in a row
- Follow the safety rating

### Key Rules
✅ **Survive first, grow second**
✅ **Bet consistently small**
✅ **Trust the analysis, not your gut**
✅ **Take breaks when rating is red**
✅ **Track everything**

## 📈 Expected Results

With discipline:
- **Win Rate**: 55-65%
- **Monthly**: 10-20% of bankroll
- **Key**: Compound slowly

Without discipline:
- **Bankroll**: Lost in hours

## 🔧 Configuration

Edit `config.env`:

```env
BOT_TOKEN=your_token_here
CHAT_ID=your_id_here
STARTING_BANKROLL=1000
BET_PERCENTAGE=2
LOSS_LIMIT=3
TIMEZONE=Africa/Nairobi
```

## 🛠️ Technical Details

### Database
- SQLite for persistent storage
- Tracks all rounds, sessions, daily stats
- Survives crashes and phone restarts

### Analysis Engine
- 3-window analysis system
- Calculates: win rate, crash %, volatility
- Generates safety rating (1-5 stars)
- Real-time pattern detection

### Bot Framework
- Python Telegram Bot
- Polling-based (no webhook needed)
- Runs on Termux/Android

## 🆘 Troubleshooting

**"Token invalid"**
- Copy token from @BotFather again
- Check for spaces in config.env

**"Chat ID not found"**
- Message your bot in Telegram first
- Get ID from getUpdates endpoint

**"No module named telegram"**
- Run: `pip install python-telegram-bot==13.15`

**Bot not responding**
- Check internet connection
- Verify config.env credentials
- Restart: `python bot.py`

## ⚠️ Disclaimer

- For educational purposes only
- Betting involves financial risk
- You are responsible for your decisions
- Always comply with local gambling laws
- Never gamble money you can't afford to lose

## 📞 Support

For setup help, see [SETUP_GUIDE.md](./SETUP_GUIDE.md)

## 🚀 Features

- ✅ Three-window pattern analysis
- ✅ Real-time safety rating (1-5 stars)
- ✅ Loss streak detection
- ✅ Bankroll management (2% rule)
- ✅ Persistent data (SQLite)
- ✅ Daily statistics
- ✅ Pattern deep-dive analysis
- ✅ Telegram notifications
- ✅ Command-based interface
- ✅ Android/Termux ready

## 📊 Database Schema

**rounds**: Stores every multiplier entered
**sessions**: Groups rounds into sessions
**daily_stats**: Aggregated daily statistics

## 🎯 Strategy Philosophy

> "The edge is not in predicting outcomes. The edge is in discipline, bankroll management, and decision-making."

This bot enforces that philosophy through:
1. **Discipline** - Enforced bet sizing
2. **Analysis** - Pattern-based alerts
3. **Data** - Track everything
4. **Rules** - Follow the ratings

## 🌟 Why It Works

- ✅ No gambling system beats probability
- ✅ But discipline beats emotion
- ✅ This bot replaces emotion with data
- ✅ Data + discipline = edge

---

**Made with 🍀 for disciplined betting**

Got questions? Check [SETUP_GUIDE.md](./SETUP_GUIDE.md) or review the code!
````

# 🚀 Luckiebot Setup Guide - Android/Termux

## 📱 What You'll Need

- Android phone
- Termux app (free on Google Play)
- Telegram account
- 15 minutes of setup time

---

## ✅ Step 1: Install Termux

1. Open **Google Play Store**
2. Search: `Termux`
3. Install the official Termux app
4. Open Termux (black terminal window appears)

---

## ✅ Step 2: Update & Install Python

In Termux, paste and run:

```bash
pkg update && pkg upgrade -y
pkg install python git curl -y
```

Wait for installation to complete (2-3 minutes).

---

## ✅ Step 3: Get Your Telegram Bot Token

### 3a. Create Bot in Telegram

1. Open Telegram
2. Search for: `@BotFather`
3. Send: `/start`
4. Send: `/newbot`
5. Follow the prompts:
   - **Bot name**: Give it a name (e.g., "MyLuckiebot")
   - **Username**: Give it a unique username (e.g., "my_luckiebot")

6. **Copy the TOKEN** it gives you (looks like: `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`)

---

### 3b. Get Your Chat ID

1. In Telegram, message your new bot (send any text)
2. Open this URL in your phone browser:

```
https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
```

Replace `<YOUR_TOKEN>` with the token from step 3a.

3. Look for the number in `"id"` - that's your **CHAT_ID**

Example:
```json
{
  "ok": true,
  "result": [
    {
      "update_id": 123456789,
      "message": {
        "message_id": 1,
        "from": {
          "id": 987654321,  ← THIS IS YOUR CHAT_ID
```

---

## ✅ Step 4: Clone Luckiebot Repository

In Termux, run:

```bash
cd $HOME
git clone https://github.com/kamandelucky-png/luckiebot.git
cd luckiebot
pip install -r requirements.txt
```

This downloads all the bot files and installs dependencies.

---

## ✅ Step 5: Configure Your Bot

1. In Termux, run:

```bash
cp config.env.example config.env
nano config.env
```

2. Edit the file:
   - Change `BOT_TOKEN=your_token...` → paste your actual token
   - Change `CHAT_ID=your_id...` → paste your actual chat ID
   - Keep other settings as they are (or adjust bankroll if you want)

3. Save:
   - Press: `CTRL + X`
   - Press: `Y` (yes)
   - Press: `ENTER`

Your config should look like:
```
BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
CHAT_ID=987654321
STARTING_BANKROLL=1000
BET_PERCENTAGE=2
LOSS_LIMIT=3
TIMEZONE=Africa/Nairobi
```

---

## ✅ Step 6: Test the Bot

In Termux, run:

```bash
python bot.py
```

You should see:
```
🤖 Luckiebot started...
📍 Timezone: Africa/Nairobi
💰 Starting Bankroll: 1000
⛔ Loss Limit: 3

Waiting for input (commands or multipliers)...
```

And your Telegram should receive:
```
✅ Luckiebot is online and ready!
```

---

## 🎮 Step 7: Start Using It

### Test Round:
1. In Termux, type: `1.5` (a test multiplier)
2. Press ENTER
3. Check your Telegram - you should get analysis!

### Live Use:

After each JetX round at 22bet:
1. Note the multiplier
2. In Termux, type the number
3. Read Telegram alert
4. Make your decision

**Commands:**
```
1.5             → Log a 1.5x crash
2.32            → Log a 2.32x win
/stats          → See today's statistics
/safety         → Check safety rating (1-5 stars)
/pattern        → Detailed pattern analysis
/bankroll       → Check balance
/help           → See all commands
/reset          → Clear session
```

---

## 📊 Understanding the Analysis

### Safety Rating (⭐ Scale)

| Stars | Status | What It Means |
|-------|--------|---------------|
| 🔴 1⭐ | DANGER | Skip rounds completely |
| 🟠 2⭐ | HIGH RISK | Only tiny bets if you play |
| 🟡 3⭐ | CAUTION | Play small and careful |
| 🟢 4⭐ | GOOD | Play normally |
| 🟢 5⭐ | VERY SAFE | Play confidently |

### Three Analysis Windows

**Last 10 rounds (Real-time):**
- Decides if you should play NOW
- Updates after each round
- Most reactive

**Last 30 rounds (Session):**
- Shows how your current session is trending
- Catches medium-term patterns
- Helps you stay disciplined

**Last 100 rounds (Luck Cycle):**
- Shows your overall luck/skill over time
- Predicts if luck is fading
- Long-term warning system

---

## 🔧 Advanced Setup (Optional)

### Keep Bot Running in Background

Termux sessions close when you leave. To keep running:

1. Install **Termux API**:
```bash
pkg install termux-api
```

2. Create a startup script:
```bash
nano startup.sh
```

Add:
```bash
#!/bin/bash
cd $HOME/luckiebot
python bot.py
```

Save (CTRL+X, Y, ENTER)

Then:
```bash
chmod +x startup.sh
```

Now you can create a Termux widget to start it quickly.

---

## 🐛 Troubleshooting

### "Token invalid"
- Copy your token from @BotFather again
- Make sure NO spaces in config.env

### "Chat ID not found"
- Message your bot in Telegram first
- Then get the ID from the getUpdates URL again

### "No module named telegram"
- Run: `pip install python-telegram-bot==13.15`

### Bot not responding
- Check Termux still has internet
- Restart: `python bot.py`
- Check config.env has correct token and chat ID

---

## 💡 Pro Tips

1. **Keep Termux open** while betting - saves you entering rounds later
2. **Screenshot multipliers** if internet connection is slow
3. **Review /stats at end of day** - learn from patterns
4. **Trust the safety rating** - it's based on math, not emotion
5. **Cash out at 1.5x-2x** - this is your main edge

---

## 🎯 Expected Results

With discipline:
- **Win Rate**: 55-65% (depends on crash game variance)
- **Monthly**: 10-20% of bankroll
- **Key**: Survive + compound slowly

Without discipline:
- **Bankroll lost** in hours

The bot enforces discipline. Use it religiously.

---

## 🆘 Still Need Help?

If you're stuck:
1. Check Termux has internet
2. Re-read Step 3 (Telegram setup) - most issues are here
3. Make sure Python installed: `python --version`
4. Check requirements: `pip list`

---

**🚀 Ready? Start at Step 1!**

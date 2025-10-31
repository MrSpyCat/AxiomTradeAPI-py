# 🔒 Private Wallet Monitor

Your private real-time wallet monitoring script is ready!

## 🎯 What It Does

Monitors ANY Solana wallet in **real-time** and shows:
- ✅ Every buy/sell transaction as it happens
- ✅ Token names, prices, and amounts
- ✅ Market cap and liquidity changes
- ✅ Direct links to Solscan explorer
- ✅ Formatted, easy-to-read output

## 🔐 Privacy

Your monitoring script is **100% private**:
- ✅ `private_wallet_monitor.py` is **NOT tracked** in git
- ✅ Your wallet address stays on your machine only
- ✅ `.env` files are automatically ignored

## 🚀 Quick Start

### Step 1: Get Your Authentication Tokens

First, you need to login and get your tokens:

```bash
python examples/login_example.py
```

This will give you:
- `access_token`
- `refresh_token`

**Save these tokens!** You'll need them.

### Step 2: Configure Your Monitor

**Option A: Using .env file (RECOMMENDED)**

```bash
# Copy the example file
cp .env.monitor.example .env

# Edit .env and add your details
nano .env   # or use your favorite editor
```

Your `.env` should look like:
```bash
MONITOR_WALLET_ADDRESS=YourWalletAddressHere
AXIOM_ACCESS_TOKEN=your_access_token_here
AXIOM_REFRESH_TOKEN=your_refresh_token_here
```

**Option B: Edit the script directly**

Open `private_wallet_monitor.py` and find this section:

```python
# Option 2: Or set directly here
WALLET_ADDRESS = "YOUR_WALLET_ADDRESS_HERE"
ACCESS_TOKEN = "YOUR_ACCESS_TOKEN_HERE"
REFRESH_TOKEN = "YOUR_REFRESH_TOKEN_HERE"
```

### Step 3: Run Your Monitor

```bash
python private_wallet_monitor.py
```

## 📊 Example Output

```
🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀
WALLET MONITOR STARTING
🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀🚀

👛 Monitoring Wallet: BJBgjyDZx5FSsyJf6bFKVXuJV7DZY9PCSMSi5d9tcEVh
⏰ Started at: 2025-10-31 15:30:45
🔄 Status: Connecting to WebSocket...

⏳ Waiting for transactions...

================================================================================
🔔 NEW TRANSACTION #1 | 2025-10-31 15:31:12
================================================================================
📝 Signature: 3xK9...7mN2
💱 Type: BUY
💰 Price: 0.000045 SOL ($0.0068)
📊 Amount: 1.5000 SOL | 33,333 tokens
🪙 Token: PEPE Coin (PEPE)
📍 Token Address: 4k3Dj...9W5m
📈 Market Cap: 125.50 SOL
💧 Liquidity: 42.30 SOL
🔗 View on Solscan: https://solscan.io/tx/3xK9...7mN2
================================================================================
```

## 🎯 Use Cases

### Monitor Your Own Wallet
Track all your transactions in real-time as they happen.

### Watch Whale Wallets
Monitor successful traders and see what they're buying/selling instantly.

### Track Smart Money
Follow wallets that consistently make profitable trades.

### Research Token Activity
See who's buying or selling specific tokens.

## ⚙️ Customization

You can modify the `transaction_callback` function in the script to:
- Send Telegram/Discord notifications
- Log transactions to a file or database
- Trigger automatic trades based on patterns
- Calculate profit/loss tracking
- Set up alerts for large transactions

## 🛑 Stopping the Monitor

Press `Ctrl+C` to stop monitoring. It will show you total transactions tracked.

## 💡 Pro Tips

1. **Monitor Multiple Wallets**: Make copies like `private_whale1.py`, `private_whale2.py`
2. **Background Running**: Use `screen` or `tmux` to run 24/7
3. **Add Filters**: Modify the code to only alert on transactions over X SOL
4. **Integration**: Combine with Telegram bot for mobile alerts

## 🔧 Troubleshooting

**"No wallet address provided"**
- Make sure you set `MONITOR_WALLET_ADDRESS` in `.env` or in the script

**"No authentication tokens provided"**
- Run `python examples/login_example.py` first to get tokens
- Set them in `.env` or in the script

**"Connection failed"**
- Check your internet connection
- Verify your tokens are still valid (they expire after some time)
- Try running the login example again to refresh tokens

## 📝 Notes

- The script uses WebSocket for real-time updates (< 10ms latency)
- Tokens may need to be refreshed periodically
- You can monitor any public Solana wallet address
- The script automatically reconnects if connection drops

## 🎨 Want to Customize?

The script is well-commented and easy to modify. Some ideas:
- Change the emoji and formatting
- Add sound notifications
- Export to CSV
- Create a web dashboard
- Add price alerts
- Track only specific tokens

Happy monitoring! 🚀

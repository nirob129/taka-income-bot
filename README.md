# taka-income-bot
A Telegram bot that pays users for watching ads, with referral bonus and manual withdrawal system.
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackContext, CallbackQueryHandler
import logging

TOKEN = "YOUR_BOT_TOKEN"
ADMIN_ID = 6250893240

logging.basicConfig(level=logging.INFO)

users = {}

def start(update: Update, context: CallbackContext):
    user = update.effective_user
    if user.id not in users:
        users[user.id] = {"balance": 0, "referrals": [], "ads_seen": 0}
    update.message.reply_text(
        "👋 Welcome to Taka Income Bot!\nEarn coins by watching ads.\n💰 500 coins per ad\n💸 10% referral bonus\n\n/start to begin!"
    )

def profile(update: Update, context: CallbackContext):
    user = update.effective_user
    u = users.get(user.id, {"balance": 0, "referrals": [], "ads_seen": 0})
    update.message.reply_text(
        f"🧾 Profile\n\n👤 ID: {user.id}\n💰 Balance: {u['balance']} coins\n👥 Referrals: {len(u['referrals'])}\n📺 Ads Watched: {u['ads_seen']}/100"
    )

def watch_ad(update: Update, context: CallbackContext):
    user = update.effective_user
    u = users.get(user.id)
    if u['ads_seen'] >= 100:
        update.message.reply_text("⛔ You've reached the 100 ads/day limit.")
        return

    keyboard = [[InlineKeyboardButton("✅ I’ve Watched", callback_data="ad_watched")]]
    update.message.reply_text("📺 Please watch this ad for 15 seconds...", reply_markup=InlineKeyboardMarkup(keyboard))

def ad_watched_callback(update: Update, context: CallbackContext):
    query = update.callback_query
    query.answer()
    user_id = query.from_user.id

    if user_id not in users:
        users[user_id] = {"balance": 0, "referrals": [], "ads_seen": 0}

    if users[user_id]['ads_seen'] < 100:
        users[user_id]['balance'] += 500
        users[user_id]['ads_seen'] += 1
        query.edit_message_text("✅ Thanks! You’ve earned 500 coins.")
    else:
        query.edit_message_text("⛔ You've already watched 100 ads today.")

def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("profile", profile))
    app.add_handler(CommandHandler("watch", watch_ad))
    app.add_handler(CallbackQueryHandler(ad_watched_callback, pattern="^ad_watched$"))
    app.run_polling()

if __name__ == "__main__":
    main()

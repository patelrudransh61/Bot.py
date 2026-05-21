# Bot.py
import telebot
import time
import os
from telebot.types import InlineKeyboardMarkup, InlineKeyboardButton

# TOKEN FROM RAILWAY VARIABLES
TOKEN = os.getenv("BOT_TOKEN")

bot = telebot.TeleBot(TOKEN)

# CHANNEL LINKS
CHANNEL_LINKS = [
    "https://t.me/+r9QK1p5UmvQ4ODE1",
    "https://t.me/+wgeCmoTWqNkwMWI1",
    "https://t.me/+H-HihRds5zpkZGFl",
    "https://t.me/+fFCQImbb0Sc1NmE1",
    "https://t.me/+uZvwC03tydliNWM1"
]

# REAL CHANNEL USERNAMES
CHANNELS = [
    "@channel1",
    "@channel2",
    "@channel3",
    "@channel4",
    "@channel5"
]

users_data = {}

# CHECK CHANNEL JOIN
def check_joined(user_id):

    for channel in CHANNELS:

        try:
            member = bot.get_chat_member(channel, user_id)

            if member.status in ["left", "kicked"]:
                return False

        except:
            return False

    return True


# START COMMAND
@bot.message_handler(commands=['start'])
def start(message):

    user_id = message.from_user.id

    if check_joined(user_id):

        bot.send_message(
            user_id,
            "✅ Access Granted\n\n📱 Enter 10 digit phone number"
        )

    else:

        markup = InlineKeyboardMarkup()

        for i, link in enumerate(CHANNEL_LINKS):

            markup.add(
                InlineKeyboardButton(
                    text=f"📢 Join Channel {i+1}",
                    url=link
                )
            )

        markup.add(
            InlineKeyboardButton(
                text="✅ VERIFY",
                callback_data="verify"
            )
        )

        bot.send_message(
            user_id,
            "❌ Access Denied\n\nJoin all channels first.",
            reply_markup=markup
        )


# VERIFY BUTTON
@bot.callback_query_handler(func=lambda call: call.data == "verify")
def verify(call):

    if check_joined(call.from_user.id):

        bot.edit_message_text(
            "✅ Access Granted\n\n📱 Enter 10 digit phone number",
            call.message.chat.id,
            call.message.message_id
        )

    else:

        bot.answer_callback_query(
            call.id,
            "❌ Join all channels first.",
            show_alert=True
        )


# HANDLE PHONE NUMBER
@bot.message_handler(func=lambda msg: True)
def handle_message(message):

    user_id = message.from_user.id
    text = message.text.strip()

    # VALIDATE NUMBER
    if text.isdigit() and len(text) == 10:

        users_data[user_id] = text

        markup = InlineKeyboardMarkup(row_width=2)

        markup.add(
            InlineKeyboardButton("📞 CALL", callback_data="call"),
            InlineKeyboardButton("📲 OTP", callback_data="otp")
        )

        bot.send_message(
            user_id,
            "✅ Number Verified\n\nChoose Method:",
            reply_markup=markup
        )

    else:

        bot.send_message(
            user_id,
            "❌ Invalid Number\n\nEnter valid 10 digit phone number"
        )


# CALL / OTP BUTTONS
@bot.callback_query_handler(func=lambda call: call.data in ["call", "otp"])
def method_select(call):

    number = users_data.get(call.from_user.id, "Not Found")

    # CALL
    if call.data == "call":

        bot.edit_message_text(
            f"📞 CALL Selected\n\n📱 Number: {number}\n\n⏳ Getting API...",
            call.message.chat.id,
            call.message.message_id
        )

        time.sleep(2)

        bot.edit_message_text(
            f"📞 CALL Selected\n\n📱 Number: {number}\n\n✅ Getting API...\n⏳ Reinstructing Bot...",
            call.message.chat.id,
            call.message.message_id
        )

        time.sleep(2)

        bot.edit_message_text(
            f"📞 CALL Selected\n\n📱 Number: {number}\n\n✅ Getting API...\n✅ Reinstructing Bot...\n⏳ Checking Phone Number...",
            call.message.chat.id,
            call.message.message_id
        )

        time.sleep(2)

        bot.edit_message_text(
            f"📞 CALL Selected\n\n📱 Number: {number}\n\n✅ Getting API...\n✅ Reinstructing Bot...\n✅ Checking Phone Number...\n⏳ Firing will start in some time...",
            call.message.chat.id,
            call.message.message_id
        )

    # OTP
    elif call.data == "otp":

        bot.edit_message_text(
            f"📲 OTP Selected\n\n📱 Number: {number}\n\n⏳ Getting API...",
            call.message.chat.id,
            call.message.message_id
        )

        time.sleep(2)

        bot.edit_message_text(
            f"📲 OTP Selected\n\n📱 Number: {number}\n\n✅ Getting API...\n⏳ Reinstructing Bot...",
            call.message.chat.id,
            call.message.message_id
        )

        time.sleep(2)

        bot.edit_message_text(
            f"📲 OTP Selected\n\n📱 Number: {number}\n\n✅ Getting API...\n✅ Reinstructing Bot...\n⏳ Checking Phone Number...",
            call.message.chat.id,
            call.message.message_id
        )

        time.sleep(2)

        bot.edit_message_text(
            f"📲 OTP Selected\n\n📱 Number: {number}\n\n✅ Getting API...\n✅ Reinstructing Bot...\n✅ Checking Phone Number...\n⏳ Firing will start in some time...",
            call.message.chat.id,
            call.message.message_id
        )


print("BOT RUNNING...")
bot.infinity_polling()

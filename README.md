# Leo-games-
import telebot
import time
import threading
import random
from telebot import types

# التوكن الجديد مالتك المثبت والشغال 100%
API_TOKEN = '8924918810:AAEqQ-xhs6HDSll835u4X9CGaJXcBDf9ZhY'
bot = telebot.TeleBot(API_TOKEN)

# 📢 القنوات المطلوبة للاشتراك الإجباري
CHANNELS = ['@Leo_sero', '@apollonminecraft']

# قائمة المودات للكروب
minecraft_mods = [
    "مبنى القصور الأسطوري: https://mcpedl.com/luxury-mansion/",
    "مود الحيوانات الخرافية: https://mcpedl.com/mythical-creatures-addon/",
    "تعديلات الجرافيكس (للجوال): https://mcpedl.com/real-shader-pack/",
    "مود السيارات والدرجات: https://mcpedl.com/car-addon/"
]

def get_unsubscribed_channels(user_id):
    unsubscribed = []
    for channel in CHANNELS:
        try:
            member = bot.get_chat_member(channel, user_id)
            if member.status not in ['member', 'administrator', 'creator']:
                unsubscribed.append(channel)
        except Exception as e:
            unsubscribed.append(channel)
    return unsubscribed

def subscription_keyboard(unsubscribed_list):
    markup = types.InlineKeyboardMarkup(row_width=1)
    for ch in unsubscribed_list:
        clean_name = ch.replace('@', '')
        btn = types.InlineKeyboardButton(f"📢 اشترك في: {ch}", url=f"https://t.me/{clean_name}")
        markup.add(btn)
    check_btn = types.InlineKeyboardButton("✅ تحقق من الاشتراك", callback_data="check_sub")
    markup.add(check_btn)
    return markup

def send_mod_periodically():
    CHAT_ID = "-100123456789"
    while True:
        try:
            random_mod = random.choice(minecraft_mods)
            bot.send_message(CHAT_ID, f"🎮 **مود ماينكرافت جديد لليوم!**\n\n{random_mod}")
        except Exception as e:
            pass
        time.sleep(300)

@bot.message_handler(func=lambda message: True)
def handle_all_messages(message):
    user_id = message.from_user.id
    unsubscribed = get_unsubscribed_channels(user_id)
    
    if unsubscribed:
        bot.reply_to(
            message, 
            "⚠️ **الاشتراك الإجباري** ⚠️\n\nعزيزي المستخدم، يجب عليك الاشتراك في القنوات التالية لاستخدام البوت:\n\n👇 اضغط على القنوات للاشتراك، ثم اضغط على زر التحقق ✅", 
            reply_markup=subscription_keyboard(unsubscribed)
        )
        return

    if message.text == '/start':
        bot.reply_to(message, "أهلاً بك يا بطل! تم تفعيل البوت بنجاح لأنك مشترك بالقنوات بشكل رسمي. 🚀🎮")

@bot.callback_query_handler(func=lambda call: call.data == "check_sub")
def check_callback(call):
    user_id = call.from_user.id
    unsubscribed = get_unsubscribed_channels(user_id)
    
    if unsubscribed:
        bot.answer_callback_query(call.id, "❌ ما زلت غير مشترك في جميع القنوات! اشترك أولاً ثم اضغط تحقق.", show_alert=True)
    else:
        bot.answer_callback_query(call.id, "🎉 تم التحقق بنجاح! أهلاً بك.")
        bot.delete_message(call.message.chat.id, call.message.message_id)
        bot.send_message(call.message.chat.id, "أهلاً بك يا بطل! تم تفعيل البوت بنجاح لأنك مشترك بالقنوات بشكل رسمي. 🚀🎮")

# تشغيل التايمر بالخلفية
threading.Thread(target=send_mod_periodically, daemon=True).start()

print("🚀 البوت جاهز ومقفل بنظام أزرار التحقق الصارم!")
bot.infinity_polling()


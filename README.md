import telebot

# 🔑 BotFather’dan olingan tokeningizni shu yerga yozing
TOKEN = "SIZNING_TOKENINGIZ"
ADMIN_ID = 123456789  # Sizning Telegram ID raqamingiz (buyurtmalar shu yerga keladi)

bot = telebot.TeleBot(TOKEN)

# Mahsulotlar ro‘yxati
products = {
    "Atir": "Narxi: 150 000 so‘m",
    "Kitob": "Narxi: 50 000 so‘m",
    "Aksessuar": "Narxi: 80 000 so‘m"
}

@bot.message_handler(commands=['start'])
def start(message):
    markup = telebot.types.ReplyKeyboardMarkup(resize_keyboard=True)
    for product in products.keys():
        markup.add(product)
    bot.send_message(message.chat.id, "Assalomu alaykum! Buyurtma berish uchun mahsulot tanlang:", reply_markup=markup)

@bot.message_handler(func=lambda message: message.text in products.keys())
def show_product(message):
    product = message.text
    bot.send_message(message.chat.id, f"{product}\n{products[product]}\n\nBuyurtma berish uchun telefon raqamingizni yuboring:")

    # Keyingi xabarni buyurtma sifatida qabul qilish
    bot.register_next_step_handler(message, lambda m: save_order(m, product))

def save_order(message, product):
    order_text = f"🛒 Buyurtma:\nMahsulot: {product}\nMijoz: {message.from_user.first_name}\nTel: {message.text}"
    bot.send_message(ADMIN_ID, order_text)
    bot.send_message(message.chat.id, "Rahmat! Buyurtmangiz qabul qilindi ✅")

print("Bot ishga tushdi...")
bot.polling()

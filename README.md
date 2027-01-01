
import os
import logging
import tempfile
import httpx

from telegram import Update
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    filters,
)

BOT_TOKEN = os.getenv("BOT_TOKEN")
AUDD_TOKEN = os.getenv("AUDD_TOKEN")

logging.basicConfig(
    format="%(asctime)s - %(levelname)s - %(message)s",
    level=logging.INFO
)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "🎵 Привет! Я Shazam Alladin!\n\n"
        "Отправь голосовое сообщение, аудио или видео "
        "с музыкой, и я попробую найти песню."
    )

async def recognize(update: Update, context: ContextTypes.DEFAULT_TYPE):
    message = update.message

    if message.voice:
        media = message.voice
    elif message.audio:
        media = message.audio
    elif message.video:
        media = message.video
    else:
        await message.reply_text("Отправь аудио, голосовое или видео.")
        return

    status = await message.reply_text("🎧 Слушаю музыку...")

    try:
        telegram_file = await context.bot.get_file(media.file_id)

        with tempfile.NamedTemporaryFile(suffix=".audio") as temp:
            await telegram_file.download_to_drive(temp.name)

            with open(temp.name, "rb") as audio:
                response = httpx.post(
                    "https://api.audd.io/",
                    data={
                        "api_token": AUDD_TOKEN,
                        "return": "spotify",
                    },
                    files={"file": audio},
                    timeout=90,
                )

        response.raise_for_status()
        result = response.json()

        if result.get("status") == "success" and result.get("result"):
            song = result["result"]

            title = song.get("title", "Неизвестно")
            artist = song.get("artist", "Неизвестно")
            link = song.get("song_link")

            answer = f"🎵 Название: {title}\n🎤 Исполнитель: {artist}"

            if link:
                answer += f"\n🔗 Слушать: {link}"

            await status.edit_text(answer)
        else:
            await status.edit_text(
                "😔 Не удалось определить песню. "
                "Попробуй отправить другой фрагмент."
            )

    except Exception:
        logging.exception("Ошибка распознавания")
        await status.edit_text(
            "⚠️ Произошла ошибка при распознавании. Попробуй ещё раз."
        )

def main():
    if not BOT_TOKEN or not AUDD_TOKEN:
        raise RuntimeError("Не заданы BOT_TOKEN или AUDD_TOKEN")

    app = Application.builder().token(BOT_TOKEN).build()

    app.add_handler(CommandHandler("start", start))

    app.add_handler(
        MessageHandler(
            filters.VOICE | filters.AUDIO | filters.VIDEO,
            recognize
        )
    )

    app.run_polling()

if __name__ == "__main__":
    main()

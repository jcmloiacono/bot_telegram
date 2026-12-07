# Telegram and WhatsApp Automation Experiments

[English](#english) | [Italiano](#italiano)

## English

Historical Python experiments with messaging automation. The repository includes a Telegram bot, a Selenium script for WhatsApp Web and an unfinished ChatterBot example.

### Telegram bot

The bot uses `python-telegram-bot` and polling to respond to commands, add two numbers and reply to selected messages. Its source includes a modified echo-bot example with a CC0 notice. The code targets an older version of the library, and its behavior has not been tested during this review.

Before running `mloiacono_telegram.py`, configure the `TELEGRAM_BOT_TOKEN` environment variable with a valid token. The code will report an error if it is missing. Keep tokens out of the repository. A compatible version of `python-telegram-bot` is required; the project does not specify or verify an exact version.

### WhatsApp and ChatterBot

The Selenium script opens WhatsApp Web and sends a user-entered message to a selected chat. It relies on old Selenium APIs and page selectors, so it may require changes to run today. The ChatterBot file is a short, incomplete experiment.

## Italiano

Esperimenti storici in Python sull'automazione della messaggistica. Il repository include un bot Telegram, uno script Selenium per WhatsApp Web e un esempio ChatterBot incompleto.

### Bot Telegram

Il bot utilizza `python-telegram-bot` e il polling per rispondere ai comandi, sommare due numeri e rispondere a messaggi selezionati. Il codice include un esempio di echo bot modificato con indicazione di licenza CC0. È destinato a una versione precedente della libreria e il suo funzionamento non è stato verificato durante questa revisione.

Prima di eseguire `mloiacono_telegram.py`, configura la variabile d'ambiente `TELEGRAM_BOT_TOKEN` con un token valido. Il codice segnala un errore se la variabile manca. Non inserire token nel repository. È necessaria una versione compatibile di `python-telegram-bot`; il progetto non specifica né verifica una versione esatta.

### WhatsApp e ChatterBot

Lo script Selenium apre WhatsApp Web e invia un messaggio inserito dall'utente a una chat selezionata. Utilizza API Selenium e selettori della pagina datati, quindi potrebbe richiedere modifiche per funzionare oggi. Il file ChatterBot è un breve esperimento incompleto.

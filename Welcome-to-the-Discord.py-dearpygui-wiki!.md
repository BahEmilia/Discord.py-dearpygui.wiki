Well... for now it's not working at all,

doing this 

soundbox.py
```py
import discord
from discord import Intents
from discord.ext import commands
import time

bot = commands.Bot(command_prefix="T ", intents=Intents.all())
bot.remove_command('help')

@bot.event
async def on_ready():
    print(f'{time.strftime("%H:%M:%S", time.localtime())}: {bot.user} is working')

@bot.command()
async def test(ctx):
    await ctx.send("woaw")

def botstart():
    bot.run(TOKEN)
```

And this :
App.py

```py
from dearpygui import core, simple
import soundbot
import threading

"""def save_callback(sender, data):
    print("Clicked")

with simple.window("Example Window"):
    core.add_text("Hello world")
    core.add_button("Save", callback=save_callback)


th1 = threading.Thread(target=core.start_dearpygui)

    th2 = threading.Thread(target=soundbot.botstart)
    th2.start()
#th1.start()"""

from dearpygui import core, simple
import soundbot
import threading

def run_callback(sender, data):
    print("Run")
    th1 = threading.Thread(target=sb)
    th1.start()
    th1.join()

def test_callback(sender, data):
    print("Clicked")

def sb():
    soundbot.botstart()

def primary():
    with simple.window("Example Window"):
        core.add_text("Hello world")
        core.add_button("Run", callback=run_callback)
        core.add_button("Test", callback=test_callback)
        core.add_slider_float("Can I move it ?")
    core.start_dearpygui()


primary()
```

Only allow me to start the bot with a ui... then the ui freeze and can't be used anymore... Still searching why ^^
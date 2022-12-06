# commands

also you can create some command what you need

```python
# @bot.command - decorator ('ping' - name of the command)
# in all command event, the method takes one parameter - message (class Message)

@bot.command('ping')
async def ping(message):
    await bot.send_message(message.chat.id,'pong')
```

listeners process some kind of event tg. for example: a new participant, someone, send a photo and much more

```python
# @bot.listener - decorator 
# in all listener, the method takes one parameter - message (class Message)

@bot.lictener()
async def on_message_new(message):
    await message.reply(message.user.get_full_name())

```
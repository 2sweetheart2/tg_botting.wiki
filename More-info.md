# Commads and Listeners

## @bot.command()

### decorator parametrs

*  fisrt decorator parametr - command name ( type - str )
*  second decorator paramet - ignored by chat filter ( by default if False ) ( type - bool )

### incoming command method parameters

message - Message obj.

### Command hierarchy

prefix = '!'

if you add two command: 'hi' and 'hi all'
and user send message '! hi' then he invoke command hi

if user send message '! hi all' then he invoke command 'hi all'

but, if user send message '! hi notall' then he invoke command 'hi'

### Message text stuff

when the user invoke some command, then bot cut the prefix and command name from the text of the message automatically

## @bot.listener()

### decorator parametrs 

Null

### incoming command method parameters

message - Message obj.

***

# Cogs

Cogs will help make your code more convenient by breaking it into the necessary classes

## How to make

```python

class Someclass(Cog)
    @command('message reply')
    async def message_reply(self, mes):
        await mes.reply(mes.text)

    @listener()
    async def on_message_new(self,message):
        await self.bot.send_message(message.chat.id,'some text')
        # or
        await message.send('some text)

# with method needed for add your Cog into bot

def someclass_setup(bot):
    bot.add_cog(Someclass(bot))

```

also you need to add your Cog into the bot


**main class**
```python
from someclass import someclass_setup


bot = Bot(...)

someclass_setup(bot)

```

***

# Bot

## Function

### add_chat_filter

* parametrs - chat_id ( type - int )
* output - None
* description - needed if you wont to handle commands form the current chat ( don't forget to add ignore_filter parametr to command decorator )

### add_cog

* parametrs - cls ( type - Cog obj )
* output - None
* description - needed to add Сod's commands and listeners to the bot

### run 

* parametrs - token ( type - str ) (des.: your bot token)
* output - None
* description - needed to start bot. **CALL THIS METHOD AT THE END OF THE MAIN SCRIPT, OTHERWISE EVERYTHING YOU ADD AFTER THIS CALL WILL NOT WORK**

## bot API

### send_photo
parametrs :
1. chat_id - int
2. photo - str of file_id
3. **kwargs - all of you need ( check tg bot API )

output :
dict object of response

description :
this method send picture by file_id to the chat

### send_sticker
parametrs :
1. chat_id - int
2. sticker - str of file_id
3. **kwargs - all of you need ( check tg bot API )

output :
dict object of response

description :
this method send sticker by file_id to the chat

### send_chat_action
parametrs :
1. chat_id - int
2. chat_action - str ( enum class ChatAction )

#### ChatAction

    TYPING = "typing"
    UPLOAD_PHOTO = 'upload_photo'
    RECORD_VIDEO = 'record_video'
    UPLOAD_VIDEO = 'upload_video'
    RECORD_AUDIO = 'record_audio'
    UPLOAD_AUDIO = 'upload_audio'
    UPLOAD_DOCUMENT = 'upload_document'
    FIND_LOCATION = 'find_location'

output :
dict object of response

description :
this method set status for your bot that all user can see

### get_user_profile_picture
parametrs :
1. user_id - int
2. **kwargs - all of you need ( check tg bot API )

output :
obj of class UserProfilePicture

description :
this method get all profilepictures of user

### kick_chat_member
parametrs :
1. chat_id - int
2. user_id - int

output :
dict of the response

description :
this method kick user with id user_id from chat with id chat_id

### answer_callback_query
parametrs :
1. id - int ( id of query_callback ) 
2. text - str
3. show_alert - bool 

output :
message object or call **on_invoke_command_listener**

description :
this method can answer when the user click on callback keyboard


### send_message
parametrs :
1. chat_id - int
2. text - str
3. reply_markup - Keyboard obj. ( default - None )
4. **kwargs - another paramet

output :
message object or call **on_invoke_command_listener**

description :
this method can send message to chat

## Listeners

### on_message_new

called when the user send new message

### on_unknow_command

called when the user invoke not created command

### on_photo

called when the user send the photo

### on_sticker_new

called when the user send sticker

### on_new_member

called when a new participant has joined the chat

### on_chat_filter

called when a command was called by a user that was blocked using a chat filter (will not work if the command decorator has ignore_filter=True )

## UserProfilePicture

* count - int ( count of all user pictures )
* photos - array ( array of obj Photo )

## Photo

* file_id - int 
* file_unique_id - int
* media_group_id - int ( unical indificator of Album )

## Keyboard

params:

1. inline_keyboard_button - array of KButton
2. resize - bool
3. one_time - bool
4. selective - bool

methods:

**add_button**

params:
1. button - KButton object

returns:
None

to use Keyboard in send_message or reply, just insert a class object into the function parameters

## KButton

params:

1. text - str 
2. url - str ( optional )
3. callback_data - str ( optional ) ( data that you can get, when the user click on this button )

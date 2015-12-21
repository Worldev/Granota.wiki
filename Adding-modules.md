In this pages you will learn how to add new modules or functions to Granota. You **must** know Python to do it.

# Location
All modules are located at willie/modules/ folder. If you create a file outside this location, it will not load as a module and will not work. We recommend you to choose an easy to remember name for your module as it will be easier for you to reload it from the bot (with the _reload_ command).

# Creating a basic module
In this guide we will take as an example the module _hello.py_, which contains the command _hello_ (with the alias _hola_ and _saluda_). First of all, let's see the basic structure of any module. Look at this code:

    import willie
    
    @willie.module.commands('hello')
    def helloworld(bot, trigger):
        bot.say("Hello!")

In the first line, we import `willie`. This is necessary for all modules. Then, we create the command _hello_ by using the `@willie.module.command()` decorator. After the decortaror there is the function. The function name must have a different name from any other function and the arguments _bot_ and _trigger_ inside the parenthesis. Inside the function, we make the bot to say _Hello!_ with the function `bot.say()`.

## Adding arguments to the command
Ok, now we have our bot saying "Hello" every time you type _.hello_. Let's make the bot to greet an specific person:

    def helloworld(bot, trigger):
        bot.say("Hello %s!" % trigger.group(2))

Now, if you type _.hello Mr Smith_ in IRC, the bot will say "Hello Mr Smith!". `trigger.group()` is the function that represents the arguments. The number inside parenthesis (in this case _2_) represents what argument the bot have to look at. `trigger.group(1)` represents the command itseld (without the prefix), `trigger.group(2)` all arguments after the command, `trigger.group(3)` all arguments after the first argument...


TO BE CONTINUED
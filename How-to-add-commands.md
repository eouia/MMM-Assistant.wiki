How to add your commands is not difficult. If you have experiences of making command for `MMM-TelegramBot`, that is ideally same. (See https://github.com/eouia/MMM-TelegramBot/wiki/How-to-add-commands)

Here I assume this is the first time. 

# 1. Simplest 6 lines solution
Your module might already have some functions to execute.
```javascript
turnOnRadio: function() {
  // your code for turning on Radio
},
```
In this case, add below function in your module. It has just 6 line codes and it would cause no side-effect to your existing codes.
```javascript
getCommands: function(commander) {
  commander.add({
    command: 'turn on radio',
    callback: 'turnOnRadio'
  })
},
```
This makes your voice `turn on radio` to be added as command in `MMM-Assistant`.

Or you can just return your commands array instead of using `commander` object.
```javascript
getCommands: function(commander) {
  return [
    {
      command: 'turn on radio',
      callback: 'turnOnRadio'
    }
  ]
},
```
> Don't use both methods together at same time. Your command will be registered twice.

When this command `turn on radio` is called by the voice of the user, your callback-function named `turnOnRadio` will be executed.
It's really easy, isn't it?

`.getCommands()` function is used for getting available commands of your module. It might be also used for other Commander modules like voice assistants, web admins, sensors, buttons, or any other modules which want to command other modules if they supports.

## How to support `MMM-TelegramBot` and `MMM-Assistant` together
```javascript
getCommands: function(commander) {
  var command = {
    command: '',
    callback: 'turnOnRadio'
  }
  if (commander.constructor.name == 'TelegramBotCommandRegister') {
    command.command = '/radioon'
  }
  if (commander.constructor.name == 'AssistantCommandRegister') {
    command.command = 'turn on radio'
  }
  commander.add(command)
},
```






Wait! Some module has already registered the same command with mine, what happens? 

In that case, your `/tvon` will be changed to `/tvon0` or `/tvon1` or `/tvon2`, ... automatically. Don't worry. It depends on which modules user installed. And your callback-function or commands or arguments are never affected.
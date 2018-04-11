As of v0.6.0, macros can be created to extend TiVo Control with custom user-defined command sequences. To enable macros in the skill, first set:
```
"macros": true
```
in your config.json file. Then make a copy of examples/example_macros.json and name it macros.json in the skill's root directory. This file will contain an array of your macros in the following format:

```
  {
    "name": "name of the macro used by the 'Alexa, tell TiVo to execute macro <name>' command",
    "description": "description of what macro does (will be added to the help card)",
    "commands": "comma-separated list of commands" 
  },
```

Refer to the values in [TIVOCOMMAND_SLOT](https://github.com/jradwan/alexa_tivo_control/blob/94eee637a06925401ddf65cc2bac66fadf71a14b/app.js#L84) for available commands. A sample macros.json file might look like this:

```
[
  {
    "name": "ENTER PIN",
    "description": "enter my parental controls PIN",
    "commands": "NUM1, NUM0, NUM1, NUM0"
  },
  {
    "name": "MY SHOWS END",
    "description": "go to to end of My Shows",
    "commands": "NOWPLAYING,ADVANCE"
  },
  {
    "name": "PLEX LOGIN",
    "description": "log into Plex",
    "commands": "SELECT,NUM6,NUM6,NUM6,NUM6"
  }
]
```

To "pause" a macro (i.e., wait for an app to launch before continuing), use the 'WAIT _x_' command, where _x_ is the number of seconds to wait. For example, this macro:

```
  {
    "name": "SLEEP TEST",
    "description": "test the sleep-pause feature",
    "commands": "LIVETV,NUM1,NUM1,NUM4,NUM8,ENTER,WAIT 5,NUM1,NUM0,NUM0,NUM8,ENTER,WAIT 10,NUM1,NUM0,NUM1,NUM3,ENTER"
  }
```
will drop to live TV and switch to channel 1148, wait 5 seconds and change to channel 1008, wait 10 seconds and finally change to channel 1013.

To assist Alexa with the voice matching of your macro names, update the TIVOMACRO_SLOT slot in your skill's interaction model and add your macro names to it as values:

[[https://github.com/jradwan/alexa_tivo_control/blob/master/docs/alexa-macro-slot.png]]

Now, use the _"Alexa, tell TiVo to list macros"_ utterance to hear a list of your macros (the list, with descriptions, will also be added to a card in the Alexa app). Say _"Alexa, tell TiVo to execute macro \<name\>"_ to run a macro.

Some things to be aware of when using macros:

- macros are not context-aware: the command sequence you define will be sent to the TiVo regardless of what state it is in and what screen is being displayed. For example, the sample "SEND PIN" macro sends four numeric key presses: 1 0 1 0. If the TiVo is at Live TV, this macro will end up changing the channel to 1010. If the parental control PIN prompt is displayed, the numbers will be entered in as the PIN. 
- macros are meant to extend the skill's functionality, not replace it. You could theoretically write a macro sequence to launch Netflix (instead of using the _"Alexa, tell TiVo to launch Netflix"_ utterance) but really they are meant to automate non-standard areas of use. That being said, the current implementation is pretty flexible so feel free to experiment and let me know how it goes and what you come up with.
- there is currently no way to call a macro from another macro (this may be added in the future).
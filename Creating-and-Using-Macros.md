As of v0.6.0, macros can be created to extend TiVo Control with custom user-defined command sequences. To enable macros in the skill, first set:
```
"macros": true
```
in your config.json file. Then make a copy of example_macros.json and name it macros.json. This file will contain an array of your macros in the following format:

```
  {
    "name": "name of the macro used by the 'Alexa, tell TiVo to execute macro <name>' command",
    "description": "description of what macro does (will be added to the help card)",
    "commands": "comma-separated list of commands" 
  },
```

Refer to the [TIVOCOMMAND_SLOT.txt](https://github.com/jradwan/alexa_tivo_control/blob/master/docs/TIVOCOMMAND_SLOT.txt) for available commands. A sample macros.json file might look like this:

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

To assist Alexa with the voice matching of your macro names, add a custom TIVOMACRO_SLOT slot to your skill's interaction model and add your macro names to it as values:

[[https://github.com/jradwan/alexa_tivo_control/blob/master/docs/alexa-macro-slot.png]]

Now, use the _"Alexa, tell TiVo to list macros"_ utterance to hear a list of your macros (the list, with descriptions, will also be added to a card in the Alexa app). Say _"Alexa, tell TiVo to execute macro \<name\>"_ to run a macro.

Some things to be aware of when using macros:

- macros are not context-aware: the command sequence you define will be sent to the TiVo regardless of what state it is in and what screen is being displayed. For example, the sample "SEND PIN" macro sends four numeric key presses: 1 0 1 0. If the TiVo is at Live TV, this macro will end up changing the channel to 1010. If the parental control PIN prompt is displayed, the numbers will be entered in as the PIN. 
- macros are meant to extend the skill's functionality, not replace it. You could theoretically write a macro sequence to launch Netflix (instead of using the _"Alexa, tell TiVo to launch Netflix"_ utterance) but really they are meant to automate non-standard areas of use. That being said, the current implementation is pretty flexible so feel free to experiment and let me know how it goes and what you come up with.
- there is currently no way to add a pause in the middle of a macro or call a macro from another macro. These features may be added in the future.
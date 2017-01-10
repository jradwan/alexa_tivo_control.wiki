The channels.json file contains an array of items mapping uttered (verbal) channel names to their numbers. The general format (between the two curly braces) is:

```
     "<channel name in lower case>": <channel number>,
```

A sample channels.json file might look like this:

```
   {
     "nbc": 1008,
     "cbs": 1010,
     "abc": 1011,
     "fox": 1013,
     "pbs": 1003,
     "espn": 1127,
     "espn2": 1128,
     "sci fi": 1286,
     "comedy central": 1292
   }
```
Notice the commas after each channel number except the last one (1292).

You could put your entire lineup into this file (which sounds appealing since that means theoretically you could tune to any channel you receive as long as you know the name) but really only need to add the ones you want to be able to tune to via a voice command. 

Also keep in mind that this feature is dependent on Alexa's pattern matching of the phrase it hears. This relies on the [AMAZON.TelevisionChannel](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/built-in-intent-ref/slot-type-reference#televisionchannel) slot type so it will match most channels without the need for phonetic spelling in the <channel name> field (i.e., you can use "nbc" and not "en bee see"), but some channels may require creative aliases (like "e network" for E!, "oprah" for OWN, "sci fi" for SyFy, etc.).  See [here](https://github.com/dominicankev/alexa_tivo_control/blob/master/example_channels.json) for some good examples.

After your channels.json file is set up properly, you can use the voice command _"Alexa, tell TiVo to put on &lt;channel name&gt;."_ The skill will try to match the returned utterance to a line in the file, retrieve the channel number, and then instruct the TiVo to change to that channel number. If the skill can't match the channel name it heard to an item in the file, Alexa will say so and no channel change will take place. There is debug messaging available in the console log that you can use to determine what Alexa heard:

```
[2017-01-06T19:51:42.008Z] Request to put on channel: showtime
[2017-01-06T19:51:42.008Z] Undefined channel: showtime
```

You can also say _"Alexa, ask TiVo to list my channels"_ to hear a list of the channel names you have set up in the channels.json file. This read-back list can be pretty long (you can cancel it with _"Alexa, stop"_), so a card will also be added to your Alexa app with the list:

![Channels card](https://github.com/jradwan/alexa_tivo_control/blob/master/docs/card-channels.png)
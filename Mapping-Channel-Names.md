The channels.json file contains an array of items mapping uttered (verbal) channel names to their numbers along with a display name (for the help card), pronounciation (for Alexa to speak), and genre (for filtering). The general format (between the two brackets) is:

```
  { "name":"<CHANNEL NAME>", "alias":"<CHANNEL ALIAS>", "channel":<CHANNEL NUMBER>, "pronounce":"<CHANNEL PRONUNCIATION>", "genre":"<CHANNEL GENRE>" },
```

A sample channels.json file might look like this:

```
[
  { "name":"nbc", "alias":"nbc", "channel":1008, "pronounce":"n.b.c", "genre":"locals" },
  { "name":"cbs", "alias":"cbs", "channel":1010, "pronounce":"c.b.s", "genre":"locals" },
  { "name":"abc", "alias":"abx", "channel":1011, "pronounce":"a.b.c", "genre":"locals" },
  { "name":"fox", "alias":"fox", "channel":1013, "pronounce":"fox", "genre":"locals" },
  { "name":"pbs", "alias":"pbs", "channel":1003, "pronounce":"p.b.s", "genre":"locals" },
  { "name":"espn", "alias":"espn", "channel":1127, "pronounce":"e.s.p.n", "genre":"sports" },
  { "name":"espn2", "alias":"espn2", "channel":1128, "pronounce":"e.s.p.n. 2", "genre":"sports" },
  { "name":"syfy", "alias":"sci fi", "channel":1286, "pronounce":"sci fi", "genre":"entertainment" },
  { "name":"comedy central", "alias":"comedy central", "channel":1292, "pronounce":"comedy central", "genre":"entertainment" }
]
```
Notice the commas after each line except the last one ("comedy central" in the example above).

You could put your entire lineup into this file (which sounds appealing since that means theoretically you could tune to any channel you receive as long as you know the name) but really only need to add the ones you want to be able to tune to via a voice command. 

Also keep in mind that this feature is dependent on Alexa's pattern matching of the phrase it hears. This relies on the [AMAZON.TelevisionChannel](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/built-in-intent-ref/slot-type-reference#televisionchannel) slot type so it will match most channels without the need for phonetic spelling in the &lt;channel alias&gt; field (i.e., you can use "nbc" and not "en bee see"), but some channels may require creative aliases (like "e network" for E!, "oprah" for OWN, "sci fi" for SyFy, etc.). If you find Alexa not quite matching what you say to what she hears, adjust the &lt;channel alias&gt; field accordingly. See the [example_channels.json](https://github.com/jradwan/alexa_tivo_control/blob/master/examples/example_channels.json) for some examples.

After your channels.json file is set up properly, you can use the voice command _"Alexa, tell TiVo to put on &lt;channel name&gt;."_ The skill will try to match the returned utterance to an alias in the file, retrieve the channel number, and then instruct the TiVo to change to that channel number. If the skill can't match the channel name it heard to an item in the file, Alexa will say so and no channel change will take place. There is debug messaging available in the console log that you can use to determine what Alexa heard:

```
[2017-01-06T19:51:42.008Z] Request to put on channel: showtime
[2017-01-06T19:51:42.008Z] Unmapped channel: showtime
```

You can also say _"Alexa, ask TiVo to list my channels"_ to hear a list of the channel names you have set up in the channels.json file (using the &lt;channel pronunciation&gt; field). This read-back list can be pretty long (you can cancel it with _"Alexa, stop"_), so a card will also be added to your Alexa app with the list (using the &lt;channel name&gt; field):

![Channels card](https://github.com/jradwan/alexa_tivo_control/blob/master/docs/card-channels.png)

You can also shorten the list of channels read aloud (or added to the help card) by filtering by genre. Say _"Alexa, ask TiVo to list my channels by &lt;genre&gt;"_ and only the channels in the channels.json file that match the genre will be returned:

![Channels-by-genre card](https://github.com/jradwan/alexa_tivo_control/blob/master/docs/card-channels-bygenre.png)

Say _"Alexa, ask TiVo to list my genres"_ to hear a list of available genres:

![Genres card](https://github.com/jradwan/alexa_tivo_control/blob/master/docs/card-channels-genres.png)

As indicated on the help card above, you can customize the list of available genres by editing the corresponding line in the constants.json file and then using those genres in channels.json where you want.
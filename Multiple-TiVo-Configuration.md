As of v0.2.0 you can use TiVo Control to control multiple TiVo boxes in your household.

The [config.json](https://github.com/jradwan/alexa_tivo_control/blob/master/example_config.json) file contains an array called "tivos". Each TiVo element in the array needs to contain the following items between curly braces:

```
{
  "name": "<box name>",
  "address": "<IP address>",
  "port": 31339,
  "mini": false,
  "hydra": false,
  "netflix": true,
  "amazon": true,
  "hbogo": true,
  "xfinityondemand": true,
  "hulu": true,
  "youtube": true,
  "mlbtv": true,
  "plex": true,
  "vudu": true,
  "epix": true,
  "hsn": true,
  "alt": true,
  "flixfling": true,
  "toongoggles": true,
  "wwe": true,
  "yahoo": true,
  "yupptv": true,
  "vewd": true,
  "ameba": true,
  "tubi": true,
  "ign": true,
  "tastemade": true,
  "baeble": true,
  "iheartradio": true,
  "pandora": true
}
```

This allows you to define multiple TiVos in the file by adding more elements to the array. Just copy/paste the existing element and make the appropriate changes. Be sure to use a comma after the closing curly brace between each element (but you don't need one after the last curly brace before the closing bracket of the array). For example, here's what my config.json file looks like for my TiVo Bolt, Roamio Pro, and two Minis:

```
"tivos": [
  {
    "name": "Office",
    "address": "192.168.1.73",
    "port": 31339,
    "mini": false,
    "netflix": false,
    "hydra": true,
    "amazon": true,
    "hbogo": false,
    "xfinityondemand": false,
    "hulu": true,
    "youtube": true,
    "mlbtv": true,
    "plex": true,
    "vudu": true,
    "epix": true,
    "hsn": true,
    "alt": true,
    "flixfling": true,
    "toongoggles": true,
    "wwe": true,
    "yahoo": true,
    "yupptv": true,
    "vewd": true,
    "ameba": true,
    "tubi": true,
    "ign": true,
    "tastemade": true,
    "baeble": true,
    "iheartradio": true,
    "pandora": true
  },
  {
    "name": "Family Room",
    "address": "192.168.1.72",
    "port": 31339,
    "mini": false,
    "hydra": false,
    "netflix": false,
    "amazon": true,
    "hbogo": false,
    "xfinityondemand": false,
    "hulu": false,
    "youtube": true,
    "mlbtv": false,
    "plex": true,
    "vudu": true,
    "epix": false,
    "hsn": false,
    "alt": false,
    "flixfling": false,
    "toongoggles": false,
    "wwe": false,
    "yahoo": false,
    "yupptv": false,
    "vewd": false,
    "ameba": false,
    "tubi": false,
    "ign": false,
    "tastemade": false,
    "baeble": false,
    "iheartradio": true,
    "pandora": true
  },
  {
    "name": "Bedroom",
    "address": "192.168.1.77",
    "port": 31339,
    "mini": true,
    "hydra": false,
    "netflix": false,
    "amazon": true,
    "hbogo": false,
    "xfinityondemand": false,
    "hulu": false,
    "youtube": true,
    "mlbtv": false,
    "plex": true,
    "vudu": true,
    "epix": false,
    "hsn": false,
    "alt": false,
    "flixfling": false,
    "toongoggles": false,
    "wwe": false,
    "yahoo": false,
    "yupptv": false,
    "vewd": false,
    "ameba": false,
    "tubi": false,
    "ign": false,
    "tastemade": false,
    "baeble": false,
    "iheartradio": true,
    "pandora": true
  },
  {
    "name": "Guest Room",
    "address": "192.168.1.74",
    "port": 31339,
    "mini": true,
    "hydra": false,
    "netflix": false,
    "amazon": true,
    "hbogo": false,
    "xfinityondemand": false,
    "hulu": false,
    "youtube": true,
    "mlbtv": false,
    "plex": true,
    "vudu": true,
    "epix": false,
    "hsn": false,
    "alt": false,
    "flixfling": false,
    "toongoggles": false,
    "wwe": false,
    "yahoo": false,
    "yupptv": false,
    "vewd": false,
    "ameba": false,
    "tubi": false,
    "ign": false,
    "tastemade": false,
    "baeble": false,
    "iheartradio": true,
    "pandora": true
  }
]
```
The first TiVo listed in the file is considered the "default" box and will be the one selected when the skill initially launches and if the skill fails to find a requested TiVo name (see below).

Since each TiVo (element) in the array has its own set of video and audio providers, you can customize those various options to match the settings on each box. You can have as many entries as you like, even duplicates with a different name. For example, if you wanted to refer to a TiVo as "Family Room" _or_ "Bolt" you'd set up your array like this:

```
"tivos": [
  {
    "name": "Family Room",
    "address": "192.168.1.72",
    "port": 31339,
    "mini": false,
    "hydra": false,
    "netflix": false,
    "amazon": true,
    "hbogo": false,
    "xfinityondemand": false,
    "hulu": false,
    "youtube": true,
    "mlbtv": false,
    "plex": true,
    "vudu": true,
    "epix": false,
    "hsn": false,
    "alt": false,
    "flixfling": false,
    "toongoggles": false,
    "wwe": false,
    "yahoo": false,
    "yupptv": false,
    "vewd": false,
    "ameba": false,
    "tubi": false,
    "ign": false,
    "tastemade": false,
    "baeble": false,
    "iheartradio": true,
    "pandora": true
  },
  {
    "name": "Bolt",
    "address": "192.168.1.72",
    "port": 31339,
    "mini": false,
    "hydra": false,
    "netflix": false,
    "amazon": true,
    "hbogo": false,
    "xfinityondemand": false,
    "hulu": false,
    "youtube": true,
    "mlbtv": false,
    "plex": true,
    "vudu": true,
    "epix": false,
    "hsn": false,
    "alt": false,
    "flixfling": false,
    "toongoggles": false,
    "wwe": false,
    "yahoo": false,
    "yupptv": false,
    "vewd": false,
    "ameba": false,
    "tubi": false,
    "ign": false,
    "tastemade": false,
    "baeble": false,
    "iheartradio": true,
    "pandora": true
  }
]
```
Since both of those entries refer to the same TiVo box, make sure the video and audio provider settings match. The only difference should be the "name" field.

After your config.json is set up properly, you can use the voice command _"Alexa, tell TiVo to control &lt;box name&gt;"_ and any subsequent TiVo Control commands will be sent to that TiVo box until you switch to another. As of v0.4.0, you can also issue "one-off" channel changes to a TiVo in another room without explicitly switching to that box first (for example, _"Alexa, tell TiVo to put on ESPN in Guest Room."_). After the command is sent to the remote TiVo, control is returned to the previous TiVo box.

Say _"Alexa, ask TiVo which box"_ to determine which TiVo is currently being controlled, or _"Alexa, ask TiVo to list my boxes"_ to hear a list of TiVos you've set up in this manner ([a card](https://github.com/jradwan/alexa_tivo_control/blob/master/docs/card-boxes.png) will also be added to your Alexa app indicating the default and current boxes). When switching between TiVos, there is debug messaging in the console log that you can use to determine what Alexa heard. If the skill can't match the TiVo name it heard to an element in the array, it will use the default (first) box in the file:

```
[2017-01-02T04:58:18.456Z] Control requested for 'basement' TiVo.
[2017-01-02T04:58:18.456Z] Searching for 'basement' in config file ...
[2017-01-02T04:58:18.456Z] Not found!
[2017-01-02T04:58:18.456Z] Undefined TiVo requested. Switching back to default.
[2017-01-02T04:58:18.456Z] Now controlling: Office (192.168.1.73).
```
The skill is using the AMAZON.Rooms slot since most people probably name their TiVos after the room they are located in. However, the skill will still match words that aren't in that list, so you can use custom phrases like "Bolt" but beware of Alexa's phonetic matching because "roamio" is returned as "romeo" so you'd have to use that as the name of the TiVo in the array. You don't need to worry about case-sensitivity in your TiVo names as the skill will convert everything to lower case when doing its comparisons. You can name your TiVos with phrases, like "Family Room" or "Upstairs Theater Room" but avoid special characters like apostrophes ("Jeremy<strong>'</strong>s Room"), parentheses ("Kitchen **(**Mini**)**"), asterisks, ampersands, etc. since you can't control how Alexa is going to "hear" and "translate" your utterance into text (again, this is where the debug messages in the console log can come in handy).
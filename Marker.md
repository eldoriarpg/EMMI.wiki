EMMI uses a marker system to format text. \
Marker can start or end a section.\
A sections starts with a start marker and ends with a end marker.

Start Marker: `[marker]`\
End Marker: `[/marker]`

A end section is not always needed. If you want to mark the whole text after the marker, dont end it end on the marker will be applied to the whole text after the marker.

Here is a list of marker and the usage:

#### Bold
Description: Makes the text bold\
Start Marker: `[b]`\
End Marker: `[/b]`\
Examples:
* `[b]this text is bold[/b]` =>  **this text is bold**

#### Italic
Description: Makes the text italic\
Start Marker: `[i]`\
End Marker: `[/i]`\
Examples:
* `[i]this text is italic[/i]` => _this text is italic_

#### Underlined
Description: Makes the text underlined\
Start Marker: `[u]`\
End Marker: `[/u]`\
Examples:
* `[u]this text is underlined[/u]`

#### Strikethrough
Description: Makes the text struck out\
Start Marker: `[s]`\
End Marker: `[/s]`\
Examples:
* `[s]this text is struck out[/s]` => ~~this text is struck out~~

#### Obfuscated
Description: Makes the text obfuscated\
Start Marker: `[o]`\
End Marker: `[/o]`\
Examples:
* `[o]this text is obfuscated[/o]`

#### Color
Description: Changes the color of the text. Color is set by a char.\
To reset the color use the 'r' char.\
The other colors are the common minecraft colors. You can find them [here](https://wiki.vg/Chat#Colors). \
Start Marker: `[c=<ColorChar>]`\
End Marker: The color doesn't have an end marker. It just overrides the last set color.\
Examples:
* `[c=4]this text is red[c=r]this has the default color`

#### Open URL
Description: Creates a clickable text, which opens a url on click.\
Start Marker: `[url={<url>}]`\
End Marker: `[/url]`\
Examples:
* `[url={eldoria.de}]open the website of eldoria[/url}` => Creates a clickable text, which open the url "eldoria.de"


#### Run Command / Write Text
Description: Creates a clickable text, which runs a command or sends a message to the chat\
Start Marker: `[runcmd={<command/text>}]`\
End Marker: `[/runcmd]`\
Examples:
* `[runcmd={/help}]click here for help[/runcmd]` => creates a clickable text, which executes the "/help" command on click.
* `[rundmc={I am awesome}]Are you awesome? Click to find it out![/runcmd]` => creates a clickable text, which sends the message "I am awesome" to the chat on click.

#### Suggest Command / Text
Description: Creates a clickable text, which suggests a command or text to the player. \
Start Marker: `[sugcmd={<command/text>}]`\
End Marker: `[/sugcmd]`\
Examples:
* `[sugcmd={/msg eldoria}]Click here to send a message to eldoria[/sugcmd]` => suggests a "/msg eldoria" command to the player.
* `[sugcmd={I am groot}]Click here for some wise words to send[/sugcmd]` => suggests the player to send "I am groot" in the chat.

#### Change Page
Description: Changes the page of a book. Obviously only works in books.\
Start Marker: `[gotopage={<pagecount>]`\
End Marker: `[/gotopage]`\
Examples:
* `[gotopage={2}]Click here to go to site 2[/gotopage]` => Changes to site 2 in the book

#### Hover Text
Description: Displays a text on Hover.\
Markers can used for the hover Text. Except the hover or click Marker ;)\
Start Marker: `[htext={hovertext}]`\
End Marker: `[/htext]`\
Examples:
* `[htext={this text is shown when you over over "hover me"}]hover me[/htext]` => Shows the text, when you hover over "hover me"
* `[htext={[b]this is a nice bold text[/b]}]show me some nice bold text[/htext]`=> Shows a bold text on hover.

#### Hover Item
Description: Displays a item on hover.\
The Item input is as a NBT-JSON string.\
Start Marker: `[hitem={<json-nbt string>}]`\
End Marker: `[/hitem]`\
Examples:
* `[hitem={id:"minecraft:stone",Damage:5,Count:2,tag:{display:{Name:Testing}}}]display test item[/hitem]`

#### Hover Entity
Description: Displays an entity on hover\
The entity input is as a NBT-JSON string.\
Start Marker: `[hentity={<json-nbt string>}]`\
End Marker: `[/hentity]`\
Examples:
* `[hentity={id:7e4a61cc-83fa-4441-a299-bf69786e610a,type:minecraft:zombie,name:Zombie}]show me a zombie[/hentity]`

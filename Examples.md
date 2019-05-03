### Example
Let's say we want to write this text in a config:\
![alt text](https://cdn.discordapp.com/attachments/484383037178642442/573273908849934368/unknown.png "")

In JSON notation it would be a long string, which isn't really readable without routine.\
**JSON Notation**:\
`[{"text":"red ","color":"red"},{"text":"bold","bold":true,"color":"red"},{"text":" italic","italic":true,"color":"red"},{"text":" green","italic":true,"color":"dark_green"},{"text":" blue ","color":"dark_blue"},{"text":"strike","strikethrough":true,"color":"dark_blue"}]`

With EMMI notation its way shorter and more readable:\
**EMMI Notation**:\
`[c=c]red [b]bold[/b][i] italic[c=2] green[/i][c=1] blue [s]strike[/s]`\
Way better right?

#### But why should I use EMMI? I can even make this with the normal formatting codes?
I knew that this question would comes up.\
EMMI doesn't support only the common formatting codes of Minecraft. It also supports hover and clickable text and this is a big plus.\
Let's say you want to let a player execute a command via click on a text. But you want to write this in your config. How do you make this?\
With EMMI it's pretty easy:\
`You need help? Click [runcmd={/help}]here[/runcmd]`\
Did i told ya right? Just implement the EMMI to JSON converter in your plugin and send the received message via tellraw to the player. That's all the magic.

Not convinced yet?

Maybe i should show you a more complex example:\
A text with some colors and some style elements:\
![message image](https://cdn.discordapp.com/attachments/232204409306742784/573893966630486036/unknown.png "")\
and a text hover:\
![hover image](https://cdn.discordapp.com/attachments/232204409306742784/573894051116482564/unknown.png "")

**JSON Notation**:\
`["",{"text":"Small "},{"text":"bold and ","bold":true},{"text":"italic and ","bold":true,"italic":true},{"text":"colored test","bold":true,"italic":true,"color":"dark_red"},{"text":" and maybe a small "},{"text":"hover test","hoverEvent":{"action":"show_text","value":["",{"text":"bold and colored ","bold":true},{"text":"hover","bold":true,"color":"dark_blue"},{"text":" text","bold":true}]}}]`\
Can you still read this in a easy way? Or even write this quick?

**EMMI Notation**:\
`Small [b]bold and [i]italic and [c=4]colored test[c=r][/b][/i] and maybe a small [htext={[b]bold and colored [c=1]hover[c=r] text[/b]}]hover test[/htext]`\
This is way easier to understand and pretty neat. As you can see, it is also possible to use marker in the hover text.

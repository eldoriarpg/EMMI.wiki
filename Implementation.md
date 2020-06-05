## Implementation

How difficult is the implementation?\
Getting started is really easy. It is just one line for the basic EMMI implementation. Let's have a look.

### Basic Implementation
The basic implementation is pretty easy and self explaining:

Just import: `de.eldoria.emmi.converter`

Then call the static method convert() on JsonConverter and pass the EMMI message.

`String myTellrawMessage = JsonConverter.convert(myEmmiMessage);`

Yes thats all. I think this is pretty easy. You can do it :3

### Implementation with Placeholdern
Placeholder are one more nice feature of EMMI. They are simple but useful.

First comes the import:\
`de.eldoria.emmi.converter.placeholder`

Now we can start with the creation.

**Creation**\
To create Placeholders you will need a placeholder creator. It first seems a bit weird, but in the end it will be useful.\
Creation is simple:\
`Placeholder.Creator c = new Placeholder.Creator();`

After this you can create placeholder. As many as you want.\
The creator caches your placeholder and keep them save and warm:\
`c.create("%player%", "Hadde").create("%servername%", "eldoria")`

After that you can use them everytime. I recommend to cache the creator at a good and reachable place.\
Let's have a look at a example implementation:

        String myEmmiMessage = "My name is %player% and I am playing on %servername%.";

        Placeholder.Creator c = new Placeholder.Creator();
        c.create("%player%", "Hadde").create("%servername%", "eldoria");

        String myTellrawMessage = JsonConverter.convert(myEmmiMessage, c.toArray());

Now your myTellrawMessage looks like this:\
`{"text":"My name is Hadde and I am playing on eldoria."}`

But yes I hear you saying "But not every player has the same name."\
Of course and that's why you can change the value of a placeholder every time.\

        String myEmmiMessage = "My name is %player% and I am playing on %servername%.";

        Placeholder.Creator c = new Placeholder.Creator();
        
        c.create("%player%", "Hadde").create("%servername%", "eldoria");

        String myTellrawMessage1 = JsonConverter.convert(myEmmiMessage, c.toArray());
        
        c.changePlaceholderValue("%player%", "SirYwell");  //Changes the player name to "SirYwell"
        
        String myTellrawMessage2 = JsonConverter.convert(myEmmiMessage, c.toArray());

So your first Message will look like the previous. But your second is slightly different:\
`{"text":"My name is SirYwell and I am playing on eldoria."}`


Now there are two more small feature. Of course you can also delete a placeholder with:\
`c.removePlaceholder("%player%");`\
or all placeholders if you don't like them anymore or if you need a fresh start:\
`c.clearPlaceholder();`

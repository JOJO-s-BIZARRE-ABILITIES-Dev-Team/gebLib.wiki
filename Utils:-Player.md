## **Entity:gebLib_ChatAddText( varargs ) [SHARED]**
Sends a chat message to a player. Uses [chat.AddText](https://wiki.facepunch.com/gmod/chat.AddText) internally.

Example:

    for k, v in ents.Pairs() do
       if !v:gebLib_IsPerson() then continue end
       v:TakeDamage( 100 )
    end

Deals damage to all NPCs, Players and NextBots




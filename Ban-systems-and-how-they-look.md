Discord-unban currently supports 2 ban systems:
* [Vanilla](#vanilla)
* [DKbans](#dkbans)
* [LiteBans](#litebans) (Very experiment and untested)
# Vanilla
When using vanilla Discord-Unban can only give limited information. This is how the ban info page looks:  
[[/images/Vanilla-Baninfo.png|baninfo for a vanilla ban system]]  
# DKbans
When using DKbans, Discord-Unban will properly log unbans. It'll put "unbanned via discord" as the reason. It'll also log the person who unbanned using the DiscordSRV link data.
Discord-Unban can also display more info with the ban info:  
[[/images/DKbans-Baninfo.png|baninfo for the DKbans ban system]]  
With DKbans, you can also put a number after your baninfo command (eg: `!baninfo @TheEpicBlock_TEB 2`) to get a page of history for a person:  
[[/images/DKbans-HistoryEntry.png|baninfo for the DKbans ban system]]  
# LiteBans
This is very experimental. And I haven't been able test it due to it being closed source. Unbanning should work fine. But there might be some issues with the baninfo.
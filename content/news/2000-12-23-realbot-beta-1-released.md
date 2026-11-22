+++
title = "Realbot Beta 1 released"
date = 2000-12-23T17:45:00+13:00
authors = ["ToiletDuck"]

[taxonomies]
archive = ["2000-12"]
+++

Beta 1 of (in my opinion) the best bot for Counter-Strike has been released which you can download @ [http://www.home.zonnet.nl/counterbot/rb_beta1.zip](http://www.home.zonnet.nl/counterbot/rb_beta1.zip) . Lots of stuff added and fixed in this release:

> Beta 1.0 - Finally:
> ===================
> List compared to FTR 2.1
>
> Fixes:
> - More fixes for changing angle.
> - MAC10 is now no longer used as sniper gun.
> - Fix in Menu, accidently switched SNIPE and CAMP info-point, thats
> why the CAMP info-point didnt work properly
> - Fix in time for blinded bots. (Thanks [DUSK]PacMan!)
> - Bots aim better.
> - Bots buy Armor more often.
> - Only Servers can perform realbot specific commands, also only servers
> can use MENU and add bots. Clients will get a 'unknown command' error
> when they try to add bots or do any other RealBot specific command.
> - Bots use FN Five Seven Handgun now properly.
> - Again a distance check fix in Defuse Code
> - info_bomb_target is now also chased by Terror bots to plant bomb.
> - All Counter Bots will have the C4 as goal when planted now.
>
> Changes:
> - Better info-point refine code
> - Bots get less confused now by more MOVE info-points.
> - Bots buy less grenades and flashbangs.
> - Bots chase you better
> - Bots speed up faster.
> - rb_extraskill console command more effective. Bots only aim for the head
> and the aiming is more refined, STILL based uppon skill though!
> - When enemy far away, it will aim for body, not head (also not when extra
> skill is enabled).
> - Botmenu is now bound with key "h".
>
> Info-Points:
> - CAMP info-point works now basicly.
> Bots report 'in position' most of the time (depends on skill).
>
> New:
> - Bots learn jumping and ducking again!
> - rb_forceskill command,
> will force realbots be .
> - When a bot is hit by a bullet but he can't see where the enemy
> is, then (depended on skill) the bot will not know immidiatly where that
> shot came from.
> - Bot Personalities:
>
> COWARD -> Calls more for backup and is more afraid
>
> More personalities will be implemented in further versions.
> (this code is in early stages)
>
> - New Navigation Thinking! Instead of 2 seperate Navigations, the bots use the
> 2 navigation types combined! Still, maps WITHOUT ANY MOVE info-points will use
> the FTR 1 navigation. (*new navigation type, read further for rb_navigationtype*)
> - Bot dont shoot team mates , lower skilled bots do shoot teammates.
> - Bots now understand the new sniper gun of CS 1.0
> - rb_freeze command, for those who think moving targets are hard to hit... ![](data:image/gif;base64,R0lGODlhDwAPANUAAPfXAPPTAO3NAOrKAOPDAODBAN6+ANi5ANO0ANGyANCxAM2uAMGjAManAMWmAMDAwLyeALmbALaYALWXALGTAK2PAKyOAKqNAKmMAKKFAKWHAKCCAJ+CAJ1/AJl8AJR3AJJ1AJB0AI1xAI5xAIlsAIltAIhrAIVoAIJmAL+/vwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACH5BAEAAA8ALAAAAAAPAA8AAAaUwIdQqCoWh8hH0XBQNCBHpGogGBAOC4YEoxpOA4DAwJBwRCycrlIAKAoKiGJl01UZBoHiOFFEg4oHBFRWWFoYHSFFCgcGBUxOEBQaHiJFDQsJCAkLTxMXHB8lRRAMKg0ODBATFhkqIyd1EhEqERIUF60hJmoqGBYVRkUhJChqShwbHB0eHyMmxUlFICEiJbDG0cFJQQA7)
> - Bots can camp now, even low skilled bots might just have a habit of camping
> - rb_init console command (same as realbot_init)
> - New fighting style : Strafe
> - Bots do a little chat when they are dead, sentences are hard-coded and
> picked randomly. Some sentences are 'global', meaning they can be a reaction
> or just a comment on how they died. There is no logical order in picking the
> sentences, but there can be some funny dialogs by these Global sentences.
> - rb_navigationtype ## command, choose what type of navigation:
> 0 (default) = Optimized and merged FTR 1 + FTR 2.1 Navigation (less CPU usage)
> 1 = New Ai Think order usage of FTR 1 and FTR 2.1 Navigation (more CPU usage, smoother nav)
> - Basic Hostage Rescue Code implemented. (mail me if you notice a bot rescue a hostage! thx!)
> - Primitive Smoke Grenade Support. Higher skilled bots dont lose enemy fast,
> while lower skilled bots do. Some bots 'wait' and some bots rush through smoke.
> - Bots buy and use smoke grenades.
>
> Misc:
> - Nice windows-help file. Realbot_help.chm. Dubbelclick on it to see it.
> Created by Sadbloke, thanks!
>
> Summary of new Commands:
> - rb_init (same as realbot_init)
> - rb_forceskill
> - rb_freeze
> - rb_navigationtype

btw if you take a look in rb_names.txt you will see a ToiletDuck in the list so don't be supprised if you start up a LAN game vs some bots and I turn up ![](data:image/gif;base64,R0lGODlhDwAPANUAAPfXAPPTAO3NAOrKAOPDAODBAN6+ANi5ANO0ANGyANCxAM2uAMGjAManAMWmAMDAwLyeALmbALaYALWXALGTAK2PAKyOAKqNAKmMAKKFAKWHAKCCAJ+CAJ1/AJl8AJR3AJJ1AJB0AI1xAI5xAIlsAIltAIhrAIVoAIJmAL+/vwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACH5BAEAAA8ALAAAAAAPAA8AAAaUwIdQqCoWh8hH0XBQNCBHpGogGBAOC4YEoxpOA4DAwJBwRCycrlIAKAoKiGJl01UZBoHiOFFEg4oHBFRWWFoYHSFFCgcGBUxOEBQaHiJFDQsJCAkLTxMXHB8lRRAMKg0ODBATFhkqIyd1EhEqERIUF60hJmoqGBYVRkUhJChqShwbHB0eHyMmxUlFICEiJbDG0cFJQQA7)

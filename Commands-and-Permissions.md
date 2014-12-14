## Commands and Permissions ##
***
| Command Name | Usage                                 | Permission Node                | Default Permission State | Aliases          |
|--------------|---------------------------------------|--------------------------------|--------------------------|------------------|
| top          | /top                                  | fundamentals.top               | FALSE                    |                  |
| killall      | /killall <entity_type>                | fundamentals.kilall            | FALSE                    | butcher          |
| gamemode     | /gamemode <gamemode>                  | fundamentals.gamemode          | FALSE                    | gm               |
|              | /gamemode <player> <gamemode>         | fundamentals.gamemode.others   | FALSE                    | gm               |
| speed        | /speed <speed>                        | fundamentals.speed             | FALSE                    |                  |
|              | /speed <speed> <fly|walk>             | fundamentals.speed             | FALSE                    |                  |
|              | /speed <speed> <player> <fly|walk>    | fundamentals.speed.others      | FALSE                    |                  |
| tp           | /tp <player>                          | fundamentals.tp                | FALSE                    |                  |
|              | /tp <player from> <player to>         | fundamentals.tp.others         | FALSE                    |                  |
| tppos        | /tppos <x> <y> <z>                    | fundamentals.tppos             | FALSE                    |                  |
| doas         | /doas <player> <command> [args]       | fundamentals.doas              | FALSE                    | sudo, runas      |
| hat          | /hat                                  | fundamentals.hat               | TRUE                     |                  |
| trash        | /trash                                | fundamentals.trash             | TRUE                     | garbage, rubbish |
| enchant      | /enchant <enchantment> <level>        | fundamentals.enchant           | FALSE                    | ec               |
| powertool    | /powertool <command> [args]           | fundamentals.powertool         | FALSE                    | pt               |
|              | /powertool                            | fundamentals.powertool         | FALSE                    | pt               |
| pttoggle     | /pttoggle                             | fundamentals.pttoggle          | FALSE                    | ptt              |
| socialspy    | /socialspy                            | fundamentals.socialspy         | FALSE                    |                  |
| tptoggle     | /tptoggle                             | fundamentals.tptoggle          | FALSE                    | tpt              |
| tpoverride   | /tpoverride <player>                  | fundamentals.tpoverride        | FALSE                    | tpo              |
|              | /tpoverride <player from> <player to> | fundamentals.tpoverride.others | FALSE                    | tpo              |
| tell         | /tell <player> <message>              | fundamentals.tell              | TRUE                     | msg              |
| god          | /god                                  | fundamentals.god               | FALSE                    |                  |
|              | /god <player>                         | fundamentals.god.others        | FALSE                    |                  |
| heal         | /heal                                 | fundamentals.heal              | FALSE                    |                  |
|              | /heal <player>                        | fundamentals.heal.others       | FALSE                    |                  |
| heal         | /heal                                 | fundamentals.feed              | FALSE                    |                  |
|              | /feed <player>                        | fundamentals.feed.others       | FALSE                    |                  |
| tpa          | /tpa <player>                         | fundamentals.tpa               | TRUE                     |                  |
| tpahere      | /tpahere <player>                     | fundamentals.tpahere           | TRUE                     |                  |
| tpaccept     | /tpaccept                             | fundamentals.tpaccept          | TRUE                     |                  |
| tpdeny       | /tpdeny                               | fundamentals.tpdeny            | TRUE                     |                  |
| warp         | /warp                                 | fundamentals.warp              | TRUE                     | warps            |
|              | /warp <warp>                          | fundamentals.warp              | TRUE                     | warps            |
|              | /warp <player> <warp>                 | fundamentals.warp.others       | FALSE                    | warps            |
| setwarp      | /setwarp <warp>                       | fundamentals.setwarp           | FALSE                    |                  |
| delwarp      | /delwarp <warp>                       | fundamentals.delwarp           | FALSE                    |                  |
| spawn        | /spawn                                | fundamentals.spawn             | TRUE                     |                  |
|              | /spawn <player>                       | fundamentals.spawn.others      | FALSE                    |                  |
| setspawn     | /setspawn                             | fundamentals.setspawn          | FALSE                    |                  |
| home         | /home                                 | fundamentals.home              | TRUE                     |                  |
| sethome      | /sethome                              | fundamentals.sethome           | TRUE                     |                  |
| back         | /back                                 | fundamentals.back              | FALSE                    |                  |
| prefix       | /prefix <player> <prefix>             | fundamentals.prefix            | FALSE                    | pre              |
|              | /prefix <player> _                    | fundamentals.prefix            | FALSE                    | pre              |
| suffix       | /suffix <player> <suffix>             | fundamentals.suffix            | FALSE                    | suf              |
|              | /suffix <player> _                    | fundamentals.suffix            | FALSE                    | suf              |
| nickname     | /nickname <player> <nickname>         | fundamentals.nickname          | FALSE                    | nick             |
|              | /nickname <player> _                  | fundamentals.nickname          | FALSE                    | nick             |
| commchest    | /commchest                            | fundamentals.commchest         | TRUE                     |                  |
| cmdalias     | /cmdalias                             | fundamentals.cmdalias          | TRUE                     |                  |
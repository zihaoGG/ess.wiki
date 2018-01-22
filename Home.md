# Thank you for purchasing UltimateEssentials Pro.sk by TheJimmyJ57 and HYPExMon5ter!
# Use '&' or '��' for color codes!
# Use '{player}' for the senders name! (supported in most strings)
# Use '{recipient}' for the argument players name! (supported only in strings that have a player argument)
# Use '{player-prefix}' for the player's prefix (works in chat format)
# Use '{player-suffix}' for the player's suffix (works in chat format)
# Use '{message}' for the player's message (works in chat format)
# Use '{newline}' for a new line (works in most strings)


messages:
  1-important:
    no-permission-message: §3§lUE§8§l» §c您无权使用此命令
    no-permission-to-create-sign: §3§lUE§8§l» §c您无权创建这种类型的标志
    no-permission-to-use-sign: §3§lUE§8§l» §c您无权使用此标志
    prefix: §3§lUE§8§l»
    staffchat-prefix: §4[§cStaffChat§4]§7
  addrules:
    proper-usage: '§9正确的使用: §7/addrules <text>'
    success: '§8规则已添加: §7{rule}'
  afk:
    disabled: §8➥ {player} §7回来了.
    enabled: §8➥ {player} §7开始挂机.
    invincibility-msg-to-attacker: §9{victim} §7在挂机 §9你不能造成伤害.
  alias:
    alias-already-exists: §4错误. §c该命令已经存在该别名.
    improper-command-syntax: §4ERROR. §cPlease place the command in single quotes (' ')
    invalid-double-alias: §4ERROR. §cThat alias is pointing to another alias.
    invalid-looping-alias: §4ERROR. §cThat alias/command combination will cause an infinite loop.
    no-aliases-set: §4ERROR. §cNo aliases currently
    no-aliases: §7No aliases §9exist §7for §9/{arg-2}.
    proper-usage-remove: '§9Proper Usage: §7/alias remove (command)'
    proper-usage-set: '§9Proper Usage: §7/alias set ''command'' <alias> §8| Command
      must be in '' '''
    proper-usage: '§9Proper Usage: §7/alias <set/remove/purge> ''command'' <alias>
      §8| Command must be in '' '''
    purge-success: §7All aliases have been §9purged.
    remove-success: §7All aliases have §9been removed §7for command §9/{arg-2}.
    set-success: §9/{arg-3} §7is now an alias for §9/{arg-2}
  autobroadcast:
    clearall: §7All autobroadcasts §9successfully deleted.
    does-not-exist: §7Broadcast §9{arg-2} §7does §9not exist.
    no-autobroadcasts-set: §7No AutoBroadcast §9have been set.
    prefix: §7[§3Auto§9Broadcast§7]
    proper-usage-general: '§9Proper Usage: §3/autobroadcast <set/remove/clearall>
      (broadcast message)'
    proper-usage-remove: '§9Proper Usage: §3/autobroadcast remove <index number>'
    remove-success: '§7Broadcast §9{arg-2} §7has been deleted: §9{broadcast}'
    set-success: '§9AutoBroadcast Set: {colored arg-2}'
  back:
    none-set: §7You have not teleported anywhere §9recently§7.
    success: §7Successfully sent you back to your §9last location§7.
  balance:
    bal-with-zero: '§9{arg-1}''s §7balance: §a${balance}.00'
    bal-without-zero: '§9{arg-1}''s §7balance: §a${balance}'
  baltop:
    banner: '§7----§8[§9Balance Top: §3Page {arg-1}§8]§7----'
    format: §9{position}. §7{player} - §a${balance}
    page-not-exist: §9Sorry §7that page doesn't §9exist yet.
  ban:
    already-banned: §9§l{arg-1} §7is already §cbanned.
    broadcast-no-reason: §9§l{arg-1} §7has been banned because §c§lThe Ban Hammer has spoken!
    broadcast-with-reason: §9§l{arg-1} §7has been banned for §9§l{colored arg-2}
    exempted: §9§l{arg-1} §7is exempted from being banned by permission.
    never-been-online: §9§l{arg-1} §7has never been on the server.
    proper-usage: '§9Proper Usage: §7/ban <player> <reason>'
  bank:
    custom-value: §7Enter a value between §a$0 §7and §a${amount}
    only-can-clear: §4ERROR. §cYou can only clear other player's accounts.
    reset-others: §9{arg-2}'s §7bank account §9has been reset.
    reset-self: §7Bank account §9has been reset.
    specify-value-about-zero: §4ERROR. §cPlease specify a value over 0.
    transfer-account-to-balance: §a${amount} §7has been transferred from your §9bank account §7to your §9balance.
    transfer-balance-to-account: §a${amount} §7has been transferred from your §9balance §7to your §9bank account.
  banlist:
    invalid-ban-type-1: §cThat is not a ban type, valid ban types are 'bans' or 'tempbans'.
    invalid-ban-type-2: §cPlease specify a type of ban! Valid ban types are 'bans' or 'tempbans'.
    no-bans: §7There aren't any currently banned players, lets keep it that way.
    no-temp-bans: §7There aren't any currently temp-banned players, lets keep it that way.
  block:
    cancelled: §7Craft cancelled! You do not have enough materials to turn into blocks!
    crafting-done-multiple: §7Successfully crafted §9{num} §7blocks!
    crating-done-single: §7Successfully crafted §9{num} §7block!
    loading: §7Attempting to craft...
  break:
    success: §7Block has been §9Broken.
  broadcast:
    broadcast-prefix: '§3[§7Broadcast§3]:'
    broadcast-proper-usage: '§9Proper Usage: §7/broadcast <text>'
    title-broadcast-proper-usage: '§9Proper Usage: §7/tbroadcast <text>'
  burn:
    others-not-in-creative: §7You §ccannot §7burn §9{arg-1} while they are in §bcreative mode.
    others-success-to-receiver: §7You have been ignited by §9{player}
    others-success-to-sender: §7You have §7ignited §9{arg-1}.
    self-not-in-creative: §7You §ccannot §7burn yourself in §bcreative mode.
    self-success: §7You have been §9ignited.
  butcher:
    can-not-kill-players: §4You can't kill players with this command!
    no-mobs-in-radius: No §9{arg-1} §7were found within §9{arg-2} §7meters.
    no-mobs-in-world: No §9{arg-1} §7were found in this world.
    proper-usage: '§9Proper Usage: §7/butcher (entity type) in radius (radius) [Both
      variables are optional]'
    success: §7Successfully killed §9{num} §7{arg-1}(s)!
  chatcolor:
    aqua: §7Chat color has been set to §3§lAqua.
    black: §7Chat color has been set to §0§lBlack.
    blue: §7Chat color has been set to §1§lBlue.
    cleared: §7Chat colors have been §f§lCleared.
    cyan: §7Chat color has been set to §b§lCyan.
    gold: §7Chat color has been set to §6§lGold.
    green: §7Chat color has been set to §2§lGreen.
    grey: §7Chat color has been set to §8§lGrey.
    indigo: §7Chat color has been set to §9§lIndigo.
    invalid-argument: §4ERROR. §9Invalid Argument. §7Please enter a valid color name or color code.
    light-grey: §7Chat color has been set to §7§lLight Grey.
    light-red: §7Chat color has been set to §c§lLight Red.
    lime-green: §7Chat color has been set to §a§lLime Green.
    magenta: §7Chat color has been set to §d§lMagenta.
    purple: §7Chat color has been set to §5§lPurple.
    red: §7Chat color has been set to §4§lRed.
    white: §7Chat color has been set to §f§lWhite.
    yellow: §7Chat color has been set to §e§lYellow.
  chatcooldown:
    too-many-messages: §cYou have sent too many messages, please slow down.
  chattype:
    bold: §7Chat type has been set to §f§lBold.
    italic: §7Chat type has been set to §f§oItalics.
    strikethrough: §7Chat type has been set to §f§mStrikethrough.
    underline: §7Chat type has been set to §f§nUnderline.
  clearchat:
    clear-chat: §7Chat has been §9cleared §7by §9{player}.
    personal-clear-chat: §7Personal chat has been §9cleared.
  clearinventory:
    success: §7Your inventory has been §9cleared.
  clearlag:
    success: §7All dropped items have been §9removed.
    timed-warning: §7All dropped Items will be §9removed §7in §9{arg-1}
  clearwarns:
    success: §aSuccessfully §ccleared §9{target}'s §7warnings!
  combatlog:
    been-tagged: §aYou have been combat tagged by §7{attacker}§a. You cannot log out until you are not in combat anymore.
    counter: §7{time-left} §9seconds left until you are no longer in combat.
    godmode-disabled: §cYour godmode has been disabled because you have hit someone and you do not have bypass permission.
    logged-out: §7{player} §9has logged out during combat.
    no-commands: §9You can't run commands while in combat.
    no-teleport: §9You can't teleport while in combat.
    over: §9You are no longer in combat!
    tag-success: §aYou combat tagged §7{victim}§a. You are now in combat and cannot leave until you are not in combat anymore.
  command-blocker:
    add:
      cannot-block-main-command: §4ERROR. §cYou can't block the commandblock command.
      command-already-blocked: §4ERROR. §cThat command is already blocked.
      success-blocked: '§7Successfully blocked command: §9{arg-2}'
    clear:
      success-cleared-all: §7Successfully cleared §9all blocked commands.
    command-blocked-on-usage: §cSorry, that command is blocked.
    no-blocked-commands: §4ERROR. §cThere are no blocked commands.
    proper-usage: '§9Proper Usage: §7/blockcommand <add/remove/list/clear> (command)'
    remove:
      command-not-blocked: §4ERROR. §cThat command is not blocked.
      success-unblocked: ''
  commandsign:
    cannot-break: §7Command Block/Sign §9cannot be broken §7while commands are still active.
    clipboard-1: §7Command has been §9added to your clipboard.
    clipboard-2: §cPlease Right-click on a block or sign to apply command.
    clipboard-cleared: §9Clipboard cleared.
    clipboard-empty: §4ERROR. §cNo commands have been added to the clipboard.
    command-added: '§9Command: §7/{command} §9has been added.'
    no-commands-applied: §4ERROR. §cNo commands are applied to that block/sign.
    proper-usage: '§9Proper Usage: §7/cmdsign set <command>'
    purge-success: §9All commands §7have been §9successfully removed §7from all blocks/signs.
    remove-success: §7Command successfully §9removed.
    removeall-success: §7All commands successfully §9removed.
    rightclick-to-removeall: §cPlease §4Right-click §con a block or sign to remove all commands.
    rightclick-to-remove: §cPlease §4Right-click §con a block or sign to remove commands from.
  commandspy:
    console-message: §cConsole §7performed §9'/{command}'
    console-spy-disabled: §cConsole Commandspy §7has been §cDisabled.
    console-spy-enabled: §cConsole Commandspy §7has been §aEnabled.
    player-message: §9{player} §7performed §9'/{command}'
    player-spy-disabled: §9Player Commandspy §7has been §cDisabled.
    player-spy-enabled: §9Player Commandspy §7has been §aEnabled.
    prefix: §4[§cCMDSpy§4]
    proper-usage: '§9Proper Usage: §7/cmdspy <console/player> §8| View Commands from
      console or players.'
  death-messages:
    attack:
      '1': §4§l✘ §9§l{victim} §7has been slain by §3§l{attacker}§7.
      '2': §4§l✘ §9§l{victim} §7got mauled by §3§l{attacker}.
      '3': §4§l✘ §3§l{attacker} §7destroyed §9§l{victim}.
      '4': §4§l✘ §9§l{victim} §7got attacked by §3§l{attacker}§7.
      '5': §4§l✘ §9§l{victim} §7died fighting with §9§l{attacker}.
    burning:
      '1': §4§l✘ §9§l{victim} §7just got cooked alive.
      '2': §4§l✘ §9§l{victim} §7burned to death!
      '3': §4§l✘ §9§l{victim} §7was a human campfire.
      '4': §4§l✘ §9§l{victim} §7got roasted.
      '5': §4§l✘ §9§l{victim} §7should learn to not play with fire.
    contact:
      '1': §4§l✘ §7Cacti are sharper than they look for §9§l{victim}
      '2': §4§l✘ §9§l{victim} §7got too close to the cactus!
      '3': §4§l✘ §9§l{victim} §7should stop playing around cacti.
      '4': §4§l✘ §9§l{victim} §7has been pricked to death!
      '5': §4§l✘ §9§l{victim} §7got a cactus thorn in their eye.
    drowning:
      '1': §4§l✘ §9§l{victim} §7has drowned!
      '2': §4§l✘ §7The coast guard couldn't save §9§l{victim}
      '3': §4§l✘ §9§l{victim} §7didn't take a big enough breath.
      '4': §4§l✘ §9§l{victim} §7rests at the bottom of the ocean.
      '5': §4§l✘ §9§l{victim} §7took on too much water!
    entity explosion:
      '1': §4§l✘ §9§l{victim} §7just blew up!
      '2': §4§l✘ §9§l{victim} §7just got blown sky high!
      '3': §4§l✘ §9§l{victim} §7got caught in an explosion!
      '4': §4§l✘ §9§l{victim} §7got blown to bits!
      '5': §4§l✘ §9§l{victim} §7got splattered all the ground!
    fall:
      '1': §4§l✘ §9§l{victim} §7took a wrong step.
      '2': §4§l✘ §9§l{victim} §7hit the ground hard!
      '3': §4§l✘ §9§l{victim} §7took a dive head first!
      '4': §4§l✘ §7The ground is harder than it looks for §9§l{victim}
      '5': §4§l✘ §9§l{victim} §7fell a little too far.
    falling block:
      '1': §4§l✘ §9§l{victim} §7just got squished to death!
      '2': §4§l✘ §9§l{victim} §7just got crushed by a block.
      '3': §4§l✘ §7All the bones in §9§l{victim}'s §7body have been broken!
      '4': §4§l✘ §9§l{victim} §7found out blocks can be really heavy.
      '5': §4§l✘ §9§l{victim} §7got flattened.
    lava:
      '1': §4§l✘ §9§l{victim} §7just drowned in lava.
      '2': §4§l✘ §9§l{victim} §7couldn't escape the fiery depths.
      '3': §4§l✘ §9§l{victim} §7just got burned alive!
      '4': §4§l✘ §7A pit of lava, the final resting place of §9§l{victim}
      '5': §4§l✘ §7Swimming in lava wasn't the best idea for §9§l{victim}
    projectile:
      '1': §4§l✘ §9§l{victim} §7has been skewered by §3§l{attacker}.
      '2': §4§l✘ §9§l{victim} §7got an arrow through their foot whilst playing arrow roulette.
      '3': §4§l✘ §9§l{victim} §7shouldn't play with bow and arrows anymore.
      '4': §4§l✘ §9§l{victim} §7was shot by §3§l{attacker}§7.
      '5': §4§l✘ §3§l{attacker}'s §7arrow just pierced §9§l{victim}'s §7heart.
    starvation:
      '1': §4§l✘ §9§l{victim} §7has starved to death.
      '2': §4§l✘ §7It has been too long since §9§l{victim}'s §7last meal.
      '3': §4§l✘ §9§l{victim} §7ran out of food.
      '4': §4§l✘ §9§l{victim} §7doesn't have the energy to continue.
      '5': §4§l✘ §9§l{victim} is too hungry to continue.
    suffocation:
      '1': §4§l✘ §9§l{victim} §7was suffcated to death.
      '2': §4§l✘ §9§l{victim} §7was smothered to death.
      '3': §4§l✘ §9§l{victim} §7got trapped inside a block.
      '4': §4§l✘ §9§l{victim} §7was buried alive!
      '5': §4§l✘ §9§l{victim} §7got trapped underground!
    void:
      '1': §4§l✘ §9§l{victim} §7just fell into the void.
      '2': §4§l✘ §9§l{victim} §7just fell into an alternate universe.
      '3': §4§l✘ §9§l{victim} §7has been swallowed by the void.
      '4': §4§l✘ §7The void has consumed §9§l{victim}
      '5': §4§l✘ §9§l{victim} §7has been lost forever in the void.
  deathchest:
    not-the-owner: §c§lYou do not own this deathchest. §7It cannot be opened.
    pickup-others: §7You have §9taken §7the contents of §9{arg-1}'s deathchest.
    pickup-self: §7Next time try §9not §7to die.
  delhome:
    home-removed: §7Home §9{arg-1} §7has been removed.
    no-homes-left: '§4Invalid Usage: §cYou have no homes to delete.'
    proper-usage: '§cInvalid Usage. §9Proper Usage: §7/delhome <name>. Use /home for
      home names.'
  deljail:
    no-jail-set: §7No jail has been set with that name.
    specify: '§4Error: §7Please specify a jail to delete.'
    success: §7Jail §9'{arg-1}' §7has been §9Deleted.
  delrules:
    no-rule-with-number: §4Error. §7No rule with that number set.
    proper-usage: '§9Proper Usage: §7/delrules <number>'
    success: §7Successfully §9removed §7rule number §9{rule}
  delspawn:
    no-spawn-set: '§4Error: §cNo spawn set to delete.'
    removed-success: §7Spawn has successfully been §9deleted.
  delworth:
    no-worth-set: §4ERROR. §cNo value set for this item.
    success: §7Value §9successfully §7removed for §9{tool}.
  depth:
    success: §7You are at §9'y' §7level §9{loc}
  disenchant:
    item-not-enchanted-with-that-enchant: '§4Error: §7Your item §cisn''t §7enchanted
      with §9{enchant}§7!'
    not-enchanted: '§4Error: §7Your item is §cnot §7enchanted!'
    not-holding-item: '§4Error: §7Please hold something while unenchanting!'
    success-all: §aSuccessfully §cremoved §9all §7enchantments from your item!
    success-specific: §aSuccessfully §cremoved §9{enchant} §7from your item!
  dye:
    error: §cYou are not holding a piece of leather armor.
    success: §7You have §asuccessfully §9dyed §7your armor piece §r{color}
  eco:
    add:
      success-to-receiver: §a{arg-3} Dollars §7has been §9added §7to your account.
      success-to-sender: §7You added §a{arg-3} Dollars §7to §9{arg-2}'s account.
    giveall:
      success-to-receiver: §a{arg-2} Dollars §7has been §9added §7to your account.
      success-to-sender: §7You have §9given §a${arg-2} §9to everyone.
    purge:
      success: §9Purge Complete. §7There have been §9{num} §7accounts purged.
    remove:
      success-to-receiver: §a{arg-3} Dollars §7has been §9removed §7from your account.
      success-to-sender: §7You §9removed §a{arg-3} Dollars §7from §9{arg-2}'s account.
    removeall:
      success-to-receiver: §a{arg-3} Dollars §7has been §9removed §7from your account.
      success-to-sender: §7You have §9removed §a${arg-2} §9from everyone.
    reset:
      success-to-receiver: §7Your balance has been reset to §a${balance}
      success-to-sender: §7You have reset §9{arg-2}'s §7balance.
    set:
      success-to-receiver: §7Your balance has been set to §a${balance}
      success-to-sender: §7You set §9{arg-2}'s §7balance to §a${balance}
  economy:
    insufficient-funds: '§4Error: §cInsufficient Funds.'
    never-been-online: §9{arg-1} §7has §9never§7 been on the server.
    not-enough-space: '§4ERROR: §cNot Enough Space.'
    not-required-item: '§4ERROR: §cYou DO NOT have the required item.'
  emojis:
    invalid-page: §4ERROR. §cInvalid page number. §7Max page is §c{num}.
  enchant:
    error: '§4Error: §7Please hold something to enchant.'
    success: §7Successfully §9enchanted §7your tool with §3{enchant}§7.
  exp:
    add-level-others-success: §7Successfully added §9{amount} §7xp level(s) to §3{target}'s §7current xp level.
    add-level-others: §3{sender} §7has added §9{amount} §7level(s) to your current xp level.
    add-level-self: §7You have given yourself §9{amount} §7xp level(s).
    add-xp-others-success: §7Successfully added §9{amount} §7xp to §3{target}'s §7current xp.
    add-xp-others: §3{sender} §7has added §9{amount} §7xp to your current xp.
    add-xp-self: §7You have given yourself §9{amount} §7xp.
    proper-usage: '§9Proper Usage: §7/[e]xp <set/give/add/take/remove/subtract> <amount>
      [[e]xp, level[s]] [player]'
    remove-level-others-success: §7Successfully took §9{amount} §7xp level(s) from §3{target}'s §7current xp level.
    remove-level-others: §3{sender} §7has taken §9{amount} §7level(s) from your current xp level.
    remove-level-self: §7You have taken §9{amount} §7xp level(s) from yourself.
    remove-xp-others-success: §7Successfully took §9{amount} §7xp from §3{target}'s §7current xp.
    remove-xp-others: §3{sender} §7has taken §9{amount} §7xp from your current xp.
    remove-xp-self: §7You have taken §9{amount} §7xp from yourself.
    set-level-others-success: §7Successfully set §3{target}'s §7xp level to §9{amount}§7.
    set-level-others: §7Your xp level has been set to §9{amount} §7by §3{sender}§7.
    set-level-self: §7You have set your xp level to §9{amount}§7.
    set-xp-others-success: §7Successfully set §3{target}'s §7xp to §9{amount}§7.
    set-xp-others: §7Your xp has been set to §9{amount} §7by §3{sender}§7.
    set-xp-self: §7You have set your xp to §9{amount}§7.
  ext:
    invalid: §7Nothing to extinguish. You are not §9on fire.
    success: §7You have been §9extinguished.
  feed:
    others-success-receiver: §7Your §9Food Level §7has been replenished by §9{player}§7.
    others-success-sender: §7Successfully fed §9{arg-1}§7.
    self-success: §7Your §9Food Level §7has been replenished.
  flashlight:
    disabled: §7Successfully §cDisabled §7your §9flashlight.
    enabled: §7Successfully §aEnabled §7your §9flashlight.
  fly:
    enabled-temporarily: §7Fly Mode §aEnabled §7for §9{arg-2}.
    others-disabled-to-receiver: §7Fly mode §cDisabled §7by §9{player}
    others-disabled-to-sender: §7You have §cDisabled §9{arg-1}§7's fly mode.
    others-enabled-to-receiver: §7Fly mode §aEnabled §7by §9{player}
    others-enabled-to-sender: §7You have §aEnabled §9{arg-1}§7's fly mode.
    self-disabled: §7Fly mode §cDisabled
    self-enabled: §7Fly mode §aEnabled
    temp-enabled-others-to-receiver: §7Fly Mode §aEnabled §7by §9{player} §7for §9{arg-2}.
    temp-enabled-others-to-sender: §7Fly Mode §aEnabled §7for §9{arg-1} §7for §9{arg-2}.
    temporary-time-over: §7Your §9Fly Mode §7time is up.
  freeze:
    freeze-success-receiver: §7You have been §9Frozen.
    freeze-success-sender: §9{arg-1} §7has been frozen.
    proper-usage: '§9Proper Usage: §7/freeze <player>'
    unfreeze-success-receiver: §7You have been §9Unfrozen.
    unfreeze-success-sender: §9{arg-1} §7has been unfrozen.
    when-player-tries-to-move: §7You cannot move. You are §9Frozen.
  getpos:
    success: §9{arg-1} §7is at §9{loc}
  give:
    blacklisted-item: '§4Error: §4{item} §cis blacklisted and cannot be given.'
    others-success-receiver: §7You were given §9{item} §7by §9{player}.
    others-success-sender: §9{arg-1} §7was given §9{item}§7.
    proper-usage: '§cInvalid Usage. §9Proper Usage: §7/give <player> <item(s)>'
  giveall:
    blacklisted-item: '§4Error: §4{item} §cis blacklisted and cannot be given.'
    others-success-receiver: §7You were given §9{item} §7by §9{player}.
    others-success-sender: §9{arg-1} §7was given §9{item}§7.
    proper-usage: '§cInvalid Usage. §9Proper Usage: §7/giveall <item(s)>'
  gm:
    change-others-adv: §9{arg-2}'s §7game mode is now §cadventure.
    change-others-cre: §9{arg-2}'s §7game mode is now §bcreative.
    change-others-spec: §9{arg-2}'s §7game mode is now §espectator.
    change-others-surv: §9{arg-2}'s §7game mode is now §2survival.
    change-self-adv: §7Your game mode is now §cadventure.
    change-self-cre: §7Your game mode is now §bcreative.
    change-self-spec: §7Your game mode is now §espectator.
    change-self-surv: §7Your game mode is now §2survival.
    player-not-online: §9{arg-2} §3is currently offline.
    proper-usage: '§cInvalid Use. §9Proper Usage: §7/Gamemode <surv/cre/adv/spec>
      §8(player)'
  god:
    disabled-others-to-receiver: §7God Mode §cDisabled §7by §9{player}.
    disabled-others-to-sender: §7God Mode §cDisabled §7for §9{arg-1}.
    disabled-self: §7God Mode §cDisabled.
    enabled-others-to-receiver: §7God Mode §aEnabled §7by §9{player}.
    enabled-others-to-sender: §7God Mode §aEnabled §7for §9{arg-1}.
    enabled-self: §7God Mode §aEnabled.
    enabled-temporarily: §7God Mode §aEnabled §7for §9{arg-2}.
    msg-to-attacker: §9{victim} §7is in §9God Mode.
    player-never-been-online: §4Error. §cPlayer has never been on the server.
    proper-usage: '§9Proper Usage: §7/god <player> [<timespan>]'
    temp-enabled-others-to-receiver: §7God Mode §aEnabled §7by §9{player} §7for §9{arg-2}.
    temp-enabled-others-to-sender: §7God Mode §aEnabled §7for §9{arg-1} §7for §9{arg-2}.
    temporary-time-over: §7Your §9God Mode §7time is up.
  hat:
    cannot-hold-item: '§4Error: §cYou must be holding a block not an item.'
    helmet-slot-full: '§4Error: §cHelmet slot full. Please /unhat or remove helmet.'
    must-hold-block: '§4Error: §cYou must be holding a block.'
    success: §7You now have §9{helmet} §7as a hat!
  heal:
    others-success-receiver: §7Your §9Health §7and §9Food §7have been replenished by §9{player}§7.
    others-success-sender: §7Successfully replenished §9{arg-1}'s §7health and food.
    self-success: §7Your §9Health §7and §9Food §7have been replenished.
  help:
    back: §4« §cBack
    bullet: §8-
    divider: §7|
    footer: §7+-+-+-+-+§8[§9Page {currentpage}/{maxpage}§8]§7+-+-+-+-+
    format: '{bullet} §3{usage} {divider} §9{aliases} {divider} §9{perm} {divider}
      §9{description}'
    info: §7§m--------------------------------------------------{newline}§9§lCommand Usage §7§l| §9§lAliases §7§l| §9§lPermission §7§l| §9§lDescription{newline}§7§m--------------------------------------------------
    invalid-page: §7That isn't a §9valid §7page number!
    next: §aNext §2»
  helpop:
    no-argument: §7Please §9specify §7a problem.
    no-ops-online: §7No Ops §9currently online. §7Please try again later
  home:
    cleared-homes-error: '§4Error: §7Please specify a player.'
    cleared-homes: §7All Home info cleared for §9{arg-1}
    home-teleport-others: §7Teleporting to the §9{arg-1}'s home §9{arg-2} §7at §9{loc}
    home-teleport: §7Teleporting to the home §9{arg-2} §7at §9{loc}
    no-home-set: §7You have §9no homes §7set yet. §8Use /sethome <name>
    no-home-with-name: §7You do §9not §7have a home with that name yet. §9Use /sethome <name>.
    no-homes: §7You currently have §cno §7homes set.
  id:
    not-holding-anything: §7The id of air is 0, please look at a block though!
  ignore:
    disabled: §7You have stopped ignoring §9§l{arg-1}.
    enabled: §7You are now ignoring §9§l{arg-1}.
    ignore-disabled: §7You have stopped ignoring §9§l{recipient}.
    ignore-enabled: §7You are now ignoring §9§l{recipient}.
    no-one-to-ignore: §7There is currently no one online to ignore.
  infinite:
    disabled: §7Infinite §cdisabled §7for item in hand.
    enabled: §7Infinite §aenabled §7for item in hand.
    error-for-items: §4Error. §cYou cannot make item's infinite, sorry.
    not-holding-block: §4Error. §cYou must be holding an block.
  invsee:
    player-is-exempted: §9{arg-1} §7has exempt permission that §cdenies §7you to invsee them.
    specify-player: §cPlease specify a player!
    there-is-no-one-to-invsee: §cThere is no one to invsee at the moment.
  item:
    blacklisted-item: '§4Error: §4{item} §cis blacklisted and cannot be spawned.'
    success: §7You spawned §9{item}.
  iteminfo:
    not-holding-anything: §7You can't get info about air... please hold something!
  jail:
    already-jailed: §9{player} §7is already jailed!
    break-protection: §7You cannot break blocks in jail.
    chat-protection: §7You cannot chat while in jail.
    command-protection: §7You cannot run commands while in jail.
    default-reason: §7being a §9naughty boy!
    jail-reason: '§cJail Reason: §7{arg-4}'
    jail-time: '§cJail Time: §7{arg-3}'
    jailed-no-reason: §9{arg-1} §7has been jailed for §9{time} minute(s).
    jailed-with-reason: §9{arg-1} §7has been jailed for §9{time} minute(s) §7for reason §9{reason}
    no-jails-set-yet: §4Error. §cNo jails have been set yet.
    no-one-online: §7Currently §9no players §7online to jail.
    not-valid: §4Error. §cThere is not a jail with that name yet.
    place-protection: §7You cannot place blocks in jail.
    proper-usage: '§9Proper Usage: §7/jail <player> <jail name> <number of minutes>
      <reason>'
    released: §7You have been §9Released!
    teleport-protection: §7You cannot teleport while in jail.
  join:
    first-join-message: §9{player} §7has joined the server for the §afirst time!
    join-message: §9{player} §chas joined the game! Welcome them!
    leave-message: §9{player} §chas left!
  jump:
    cannot-be-air: §4Error. §cYou cannot jump to air.
    success: §7You have §9jumped!
    too-far: §7That is §9too far away §7to jump.
  kill:
    proper-usage: '§9Proper Usage: §3/Kill <player>'
    success: §7You killed §9{arg-1}
  kit:
    already-exists: §7Kit already exists. Please use §9/delkit {kit}
    cooldown-denied: §4Denied. §7Cannot use for another §9{num}.
    cooldown: §7You can claim the kit in another in §9{num}.
    creation-success: §aSuccessfully §7created a kit named §9{kit} §7with a cooldown of §9{cooldown} §7and a price of §a${price}§9.
    delete-specify: §4Error. §cPlease specify a kit to delete.
    delete-success: §aSuccessfully §cdeleted §7Kit §9{kit}§7.
    does-not-exist: §7Kit §9{kit} §7does not exist.
    no-permission-for-any-kits: §4Error. §cYou do not have permission for any kits.
    no-permission-others: §4Error. §cYou do not have permission to give others kits.
    no-permission: §4Error. §cYou do not have permission for kit §9{kit}§c.
    none-set: §4Error. §cThere are currently no kits made.
    not-enough-money: §4Error. §cYou do not have enough money to equip this kit.
    proper-usage: '§9Proper Usage: §7/createkit <name> <price> <cooldown> §3(set price
      or cooldown to -1 or 0 to disable)'
    specified-self: §4Error. §cYou cannot specify yourself.
  lore:
    not-holding-item: §4Error. §cYou must be holding an item.
    proper-usage: '§9Proper Usage: §7/setlore <set/remove> <line number> <text>'
    success-lored: §7Your §9{tool} §7has been lored.
    success-unlored: §7Your §9{tool} §7has been unlored.
  mail:
    cleared-mailbox: §7All mail has been §9cleared.
    empty-mailbox: §7Your mailbox is §9empty.
    receiver-never-been-online: §9{arg-1} §7has never been online.
    success-sent: §7Mail has been §9sent.
    you-have-mail: §7You have §9{mail} §7mail messages. Use §9/mail §7to view.
  mention:
    disabled: §7Mentioning is turned §cOff.
    enabled: §7Mentioning is turned §aOn.
    subtitle: §7§l§ohas mentioned you!
    title: §c§l§o{player}
  message:
    cannot-message-self: §4Error. §cCannot message yourself.
    msg-afk-player: §9{recipient} §7is currently AFK and may not respond.
    msg-offline-player: §9{recipient} §7is not online.
    msg-proper-usage: '§9Proper Usage: §7/msg <player> <message>'
    msgcolors:
      msg-arrow-color: §3
      msg-receiver-color: §9
      msg-sender-color: §9
      msg-text-color: §7
    nothing-to-reply-to: §4Error. §cNo message to reply to.
    recipient-ignoring: §4Error. §cRecipient is ignoring you.
    reply-proper-usage: '§9Proper Usage: §7/r <message>'
  more:
    already-full-stack: §4Error. §cYou already have a stack of this item. You cannot get anymore.
    not-holding-item: §4Error. §cYou must be holding an item.
    success: §7Successfully gave you more items.
  motd:
    no-line-specified: §7Please specify a line §9ex. §8/setmotd <1/2> <text>
    proper-usage: '§9Proper Usage: §7/setmotd <set/help/placeholders> <line number>
      <text>'
    success: §7Line §9{arg-2} §7set to {colored arg-3}
  motdcommand:
    no-motd-set: §4ERROR. §cNo MOTD is set.
  mute:
    mute-success-to-receiver: §7You have been §9muted.
    mute-success-to-sender: §9{arg-1} §7 has been §9muted.
    muted-on-chat: §7You are §9muted.
    player-already-unmuted: §9{arg-1} §7has already been §9unmuted.
    proper-usage: '§9Proper Usage: §7/mute <player> (time)'
    timed-success-to-receiver: §7You have been §9muted §7for §9{arg-2}.
    timed-success-to-sender: §9{arg-1}§7 has been §9muted §7for §9{arg-2}
    unmuted-success-to-receiver: §7You have been §9unmuted.
    unmuted-success-to-sender: §9{arg-1} §7has been successfully §9unmuted.
  near:
    no-one-near: §9No Players Within 200 blocks.
    success: §9{player} §7is §9{num} §7blocks away.
  nick:
    others-name-cleared-to-receiver: §7{player} has §ccleared §7your nickname.
    others-name-cleared-to-sender: §7Successfully §ccleared §7{arg-2}'s nickname.
    others-success-colored-to-receiver: §9{player} §7set your nickname to '§r{colored arg-1}§7'.
    others-success-colored-to-sender: §aSuccessfully §7set §9{arg-2}'s §7nickname to '§r{colored arg-1}§7'.
    others-success-uncolored-to-receiver: §9{player} §7set your nickname to '§r{uncolored arg-1}§7'.
    others-success-uncolored-to-sender: §aSuccessfully §7set §9{arg-2}'s §7nickname to '§r{uncolored arg-1}§7'.
    proper-usage: '§9Proper Usage: §7/nick <clear/<name>> (player)'
    self-name-cleared: §7Successfully §cremoved §7your nickname.
    self-success-colored: §7Your nickname was §asuccessfully §7set to '§r{colored arg-1}§7'.
    self-success-uncolored: §7Your nickname was §asuccessfully §7set to '§r{uncolored arg-1}§7'.
  nopvp:
    disabled: §cNoPVP §7has been §cDisabled. §8You are not safe from PVP
    enabled: §cNoPVP §7has been §aEnabled. §8You are now safe from PVP
    msg-if-attacker-in-nopvp: §9Cannot attack. §7You are in §9NoPVP.
    msg-to-attacker: §9{player} §7is protected from PVP
  pay:
    invalid-amount: §7The §9minimum §7you can pay someone is §a$0.01§7!
    proper-usage: '§9Proper Usage: §7/pay <player> <amount>'
    success-to-receiver: §9{player} §7has payed you §a${arg-2}
    success-to-sender: §7You have payed §a${arg-2} §7to §9{arg-1}
  ping:
    success: '§9{arg-1}''s Ping: §7{ping} ms'
  playerinfo:
    footer: §7§m----------------------------------
    header: '§7§m-----§8[§9§lPlayerInfo: §3§l{player}§8]§7§m-----'
    never-been-online: §cThat player has never been online.
  playertool:
    cleared-success: §7All §9PlayerTools §7have been §ccleared.
    not-holding-anything: §9Please §7hold something other than §3air§9.
    nothing-set: §7No §9PlayerTool §7currently set.
    proper-usage: '§9Proper Usage: §7/playertool <command> §8| §3/ptclear §7to remove
      commands.'
    success: §9{tool} §7has been bound with §9{command}.
  potion:
    others-custom-time: §9{player} has applied §9{arg-1} §7to you for §9{arg-3}.
    others-default-time: §9{player} has applied §9{arg-1} §7to you for §930 seconds.
    proper-usage: '§9Proper Usage: §7/potion <effect> <player> <duration>'
    self-custom-time: §7You have applied §9{arg-1} §7for §9{arg-3}.
    self-default-time: §7You have applied §9{arg-1} §7for §930 seconds.
  realname:
    no-matches: §7No one has a nickname of '§r{colored arg-1}§7'.
    no-one-on: §7There is currently no one §aonline §7that has a nickname.
    success: §7'§r{nick}§7' is §9{player}§7.
  repair:
    invalid: '§4Invalid Usage: §cYou must be holding a tool.'
    not-damaged: '§4Error: §cYour tool is not damaged, cannot repair.'
    success-all: §7All tools have been §9repaired.
    success: §7Your §9{tool} §7has been repaired.
  rules:
    footer: §7§m----------------------------
    header: §7§m-----------§8[§9§lRules§8]§7§m-----------
    none-set: §7No rules have been set yet.
  search:
    header: §9§lCommand Usage §7§l| §9§lAliases §7§l| §9§lPermission §7§l| §9§lDescription
    no-commands: §7No commands found for §9{arg-1}. §7Try again.
    specify-command: §7Please specify §9a command.
  seen:
    ip: '§9{player}''s IP is: §7{IP}'
    never-been-online: §7The player §9{player} §7has never been online.
    offline: §9{player} §7has been §cOffline §7since
    online: §9{player} §7has been §aOnline §7for
    proper-usage: '§9Proper Usage: §7/seen <player>'
  sell:
    no-items-sold: §4Sorry! §cYou have no items that can be sold.
    sold-success: §7Successfully sold §9{amount} item(s) §7for §a${money}
    unsold-items-returned: §7All §9unsold items §7have been returned.
  sethome:
    max-sethome-messages:
      message-1: §cMax homes already set!
      message-2: §cRemove home with §4/delhome <name> §cto set a new one!
      message-3: §7Use §9/home §7to view list of homes
    normal-sethome-confirm: §7Home §9{arg-1} §7set to §9{loc}
    proper-usage: '§cInvalid Usage. §9Proper Usage: §7/sethome <name>'
    replace-sethome-confirm: §7Replaced home §9{arg-1} §7now set to §9{loc}
    replace-sethome-deny: §7Home replace §cdenied.
  setjail:
    no-perm-to-overwrite: §4Error. §cYou do not have permission to ovewrite jails.
    proper-usage: '§9Proper Usage: §7/setjail <name>'
    success: §7Jail §9'{arg-1}' §7has been set.
  setname:
    not-holding-item: §4Error. §cYou must be holding an item.
    proper-usage: '§9Proper Usage: §7/setname <name>'
    success: §7Your §9{tool} §7has been named §9{arg-1}§7.
  setrespawn:
    success: §7Successfully set the respawn point to §9{loc}.
  setspawn:
    no-spawn-set: '§4Error: §cSpawn not set. Please setspawn or inform an admin.'
    set-spawn-per-world: §9{world}'s spawn §7has successfully been §9set.
    set-spawn-single: §7Spawn has successfully been §9set.
  setworth:
    negative-value: §4ERROR. §cValue must be above 0.
    not-holding-anything: §4ERROR. §cMust be holding an item or block.
    proper-usage: '§9Proper Usage: §7/setworth <number> §8| §cWhile holding an item.'
    value-set: §7The value of §9{tool} §7has been set to §a${arg-1}.
  sign:
    clipboard-cleared: §7Successfully §9cleared your clipboard§7.
    copy-a-line: §7Successfully copied line §3{arg-2} §7of the §9sign §7you are §9looking at§7.
    copy-all: §7Successfully copied the §9sign §7you are §9looking at§7.
    delete-line: §7Successfully changed line §9{arg-2} §7to §9nothing§7.
    incorrect-arg: §4Error. §cThis argument can only be '1', '2', '3', or '4'.
    no-line-specified: §4Error. §cPlease specify a line number (1-4).
    not-a-sign: §4Error. §cThis command is for signs only.
    paste-disabled: §7Paste mode is §9disabled§7.
    paste-enabled: §7Paste mode is §9enabled§7. (Punch a sign to paste).
    proper-usage: '§9Proper Usage: §7/sign <edit/copy/paste/clipboard/clear/gui> <line>
      <text>'
    set-line: §7Successfully changed line §9{arg-2} §7to §9{colored arg-3}§7.
    specify-text: §4Error. §cPlease specify some text (use 'nothing' for blank).
  signs:
    buy: §7You purchased §9{item} §7for §a${price}
    sell: §7You sold §9{item} §7for §a${price}
  skull:
    success-multiple: §7You have been given §9{arg-2} §7of §9{arg-1}§7's head!
    success-one: §7You have been given §91 §7of §9{arg-1}§7's head!
  socialspy:
    socialspy-disabled: §7Socialspy §cDisabled.
    socialspy-enabled: §7Socialspy §aEnabled.
  soulbound:
    already-owned: §4Error. §cSomeone already owns this.
    holding-nothing: §4Error. §cYou cannot soulbound air.
    success: §7Your tool is now §9forever §7with you.
  spawn:
    others-teleport-success: §7You have been teleported to §9Spawn §7at §9{loc} §7by §9{player}
    self-teleport-success: §7You have been teleported to §9Spawn §7at §9{loc}
  spawner:
    not-a-spawner: §cYou must be looking at a spawner to use this command
    not-a-valid-mob: §cThat is not a valid mob, here is a list of them! §7{mobs}
    success: §aSuccessfully §7changed the spawner to a §9{mob} §7spawner.
  spawnmob:
    no-perm-for-multi-spawning: §4Error. §cYou do not have the required permission to spawn multiple mobs at once.
    proper-usage: '§9Proper Usage: §7/spawnmob <mob name> <number>'
    success-multiple: §7Successfully spawned §9{arg-2} {arg-1}(s)
    success-single: §7Successfully spawned §9{arg-2} {arg-1}
  speed:
    incorrect-type: '§4Error: §cThat is not a speed type, the types are: §4walk§c,
      §4walking§c, §4fly§c, or §4flying§c.'
    success-default-flying: §7Successfully set §9{arg-1}§7's flying speed to §91
    success-default-walking: §7Successfully set §9{arg-1}§7's walking speed to §91
    success-flying: §7Successfully set §9{arg-1}§7's flying speed to §9{arg-2}
    success-walking: §7Successfully set §9{arg-1}§7's walking speed to §9{arg-2}
  staffchat:
    disabled: §9Staff Chat §7has been §cDisabled.
    enabled: §9Staff Chat §7has been §aEnabled.
  stafflist:
    none-set: §7Currently §9No Staff Online.
  staffmail:
    cleared: §7Staffmail Inbox has been §9cleared.
    no-argument: §7Please specify an argument to send §9staffmail §7as you §4don't have permission §7to check it!
    no-mail: §7There is currently §9no staffmail.
    remove-proper-usage: '§9Proper Usage: §7/staffmail remove <number>'
    removed-success: §7Successfully §9removed §7mail §9#{num} §7from inbox.
    success: §7Mail §9Sent!
    you-have-mail: §7You have §9{mail} §7staffmail messages. Use §9/staffmail §7to view.
  strikes:
    advert-strike-notifier-message: §7Advertising is §cNOT Allowed. §7You have §c{num} strike(s) left.
    cleared: §9{arg-1}'s §7strikes have been §ccleared.
    max-strikes-reached: §7You have used §cALL your strikes. Action will be taken.
    no-strikes-to-clear: §7Player has §cnever §7been on the server or recieved §ca strike.
    proper-usage: '§9Proper Usage: §7/strikeclear <player>'
    swear-strike-notifier-message: §7Swearing is §cNOT Allowed. §7You have §c{num} strike(s) left.
  sudo:
    proper-usage: '§9Proper Usage: §7/sudo <player> <command>.'
    protection: §9{player} §7has protection against being sudoed!
  suicide:
    success: §9{player} §7has committed suicide.
  tab:
    disabled: §7Custom tab has been §c§lDisabled.
    enabled: §7Custom tab has been §a§lEnabled.
    footer-set: §7Custom tab footer set to {colored arg-2}.
    header-set: §7Custom tab header set to {colored arg-2}.
  teleportation:
    action-bar-countdown: §7Teleporting in §9{time} §8■ §cDO NOT MOVE
    success: §9§lTeleporting Complete!
    timer-activated: §9Teleportation Activated. §c§lDO NOT MOVE §7for §9§l{time}.
    timer-deactivated-from-moving: §9§lYou Moved! §7Teleportation has been §ccancelled.
  tempban:
    already-banned: §9{arg-1} §7is already §cbanned§7.
    broadcast: '§9§l{arg-1} §7has been temp-banned for §9§l{arg-3} §7by §3§l{player}§7.
      Reason: {colored arg-2}'
    proper-usage-1: '§9Proper Usage: §7/tempban <player> <reason> <timespan>'
    proper-usage-2: '§9Example: §3/tempban Notch hacking and asking for op 1 hour'
  time:
    proper-usage: '§cInvalid Usage. §9Proper Usage: §7/Time <day/night>'
    success: §7Time has been set to §9{time}.
  top:
    success: §7You have been §9teleported to the surface.
  tp:
    nothing-to-tp: §7There are currently no players online you can tp to.
    others-teleport: §7You have been teleported to §9{arg-2} §7by §9{player}.
    self-teleport: §7You have been teleported to §9{arg-1}.
    tptoggle-block: §cTP Request has been stopped.
  tpa:
    no-tp: §7There is currently no one §aonline §7that you can send a tpa request to.
    tpa-accepted-actionbar: §2✔ §a§lTpa Accepted §2✔
    tpa-denied-actiobar: §4✘ §c§lTpa Request Denied §4✘
    tpa-expired-actionbar: §4✘ §c§lTpa Request Expired §4✘
    tpa-instructions: §8Use §a§l/tpaccept §8or §c§l/tpdeny §8to respond.
    tpa-received-actionbar: §7You have recieved a §9Tpa Request.
    tpa-sent-receiver: §9Tpa §7request recieved from §9§l{player}
    tpa-sent-sender: §9Tpa §7sent to §9§l{recipient}
    tpa-stopped-player-left-server: §cTeleport Cancelled. §7Player left the server.
    tpa-stopped-player-offline-actiobar: §4✘ §cPlayer Offline §4✘
    tpa-time-remaining-actionbar: §7You have §9§l{num} §7seconds to respond.
    tptoggle-block: §cTPA Request has been stopped.
  tpaccept:
    accepted: §9Request §aAccepted
    denied: §9Request §cDenied.
    no-pending-requests: §7You have no §9Requests §7at this time.
  tpahere:
    no-tp: §7There is currently no one §aonline §7that you can send a tp request to.
    tpahere-accepted-actionbar: §2✔ §a§lTpahere Accepted §2✔
    tpahere-expired-actionbar: §4✘ §c§lTpahere Request Expired §4✘
    tpahere-received-actionbar: §7You have recieved a §9Tpahere Request.
    tpahere-sent-receiver: §9Tpahere §7request recieved from §9§l{player}
    tpahere-sent-sender: §9Tpahere §7sent to §9§l{recipient}
    tpahere-stopped-player-offline-actionbar: §4✘ §c§lTpahere Request Denied §4✘
    tptoggle-block: §cTPAHERE Request has been stopped.
  tpall:
    success: §9All §7players have been teleported to you.
  tphere:
    no-tp: There is no one currently §aonline §7to tp to you.
    tp-success-admin: §9{admin} §7has teleported you to them.
    tp-success-rec: §9{player} §7has been teleported to you.
  tpo:
    no-tp: There is no one currently §aonline §7that you can forcefully tp to.
  tpohere:
    no-tp: There is no one currently §aonline §7that you can forcefully tp to you.
  tppos:
    not-a-number-x: §4ERROR. §cThe x-coordinate must be a number.
    not-a-number-y: §4ERROR. §cThe y-coordinate must be a number.
    not-a-number-z: §4ERROR. §cThe z-coordinate must be a number.
    proper-usage: '§9Proper Usage: §7/tppos <x> <y> <z>'
    success: §7You have been teleported to §9{loc}
  tptoggle:
    never-been-online: §9{arg-1} §7has never been online.
    others-disabled: §7Teleport protection has been §cDisabled §7for §9{arg-1}.
    others-enabled: §7Teleport protection has been §aEnabled §7for §9{arg-1}.
    protection-enabled-tp-blocked2: §9{arg-2} §7has teleport protection §aEnabled.
    protection-enabled-tp-blocked: §9{arg-1} §7has teleport protection §aEnabled.
    self-disabled: §7Teleport protection has been §cDisabled.
    self-enabled: §7Teleport protection has been §aEnabled.
  tree:
    jungle-tree-success: §7You have spawned §9Jungle Tree.
    not-looking-at-dirt: §4Error. §cMust be looking at grass or dirt.
    oak-tree-success: §7You have spawned an §9Oak Tree.
    random-tree-success: §7You have generated a §9Random Tree.
    spruce-tree-success: §7You have spawned a §9Redwood Tree.
  unban:
    never-been-online: §9§l{arg-1} §7has never been on the server.
    not-banned: §9§l{arg-1} §7is already unbanned.
    proper-usage: '§9Proper Usage: §7/unban player'
    success: §9§l{arg-1} §7has been §aunbanned.
  unhat:
    not-wearing-hat: §4Error §cMust be wearing a hat!
    success: §7Hat has been §9removed.
  unjail:
    not-in-jail: §4Error. §cThat player is not in jail!
    proper-usage: '§9Proper Usage: §7/unjail <player> §8| Use /jails for the list.'
    success-inmate: §7You have been §9released §7from §9jail§7.
    success-sender: §7You have §asuccessfully §9released §3{inmate} §7from §9jail§7.
  vanish:
    others-unvanish-success: §7You have been §9unvanished §7by §9{player}.
    others-vanish-success: §7You have §9vanished §7by §9{player}.
    self-unvanish-success: §7You have been §9unvanished.
    self-vanish-success: §7You have §9vanished.
  vault:
    cleared-success: §9§lVault {arg-2} §7has been §ccleared.
    does-not-exist: §4Error. §7That Vault number doesn't exist.
    no-perm: §7You do not have permission for §9§lVault {arg-2}
    proper-usage: '§9Proper Usage: §7/vault tag <number> <text>'
    tag-set-success: §7Tag for §9§lVault {arg-2} §7set to {colored arg-3}.
  warn:
    broadcast: '§9{target} §7has been warned by §9{sender}§7, reason: §9{reason}§7.'
    proper-usage: '§9Proper Usage: §3/warn <player> <reason>'
    success: §7You have §asuccessfully §7warned §9{target} §7for §9{reason}§7.
    warned-max: §7You have been warned by §9{sender}§7! You have no warnings left.
    warned: §7You have been warned by §9{sender}§7! You have §9{warns-left} §7warnings left.
  warns:
    gui-no-warnings: §7There are §9no §7warned players yet!
    no-warnings: §9{target} §7has no warnings!
  warp:
    delete-success: §7Warp §9{arg-1} §7has been deleted.
    location-not-safe: §4Error. §cWarp Location is submerged or blocked.
    no-overwrite-permission: §4ERROR. §cWarp already set and lack of permission to overwrite.
    no-warp-set: §4Error. §cNo warps have been set yet! §8Use /setwarp <name>
    overwrite-success: §7Warp §9{arg-1} §7successfully overwritten.
    set-success: §7Warp §9{arg-1} §7set to §9{loc}
    teleport-success: §7You have been teleported to Warp §9{arg-1}.
    tptoggle-block: §7Warp has been blocked.
    warp-does-not-exist: §4Error. §cA Warp with that name has not been set.
  weather:
    proper-usage: '§cInvalid Weather Type. §9Proper Usage: §7/Weather <clear/rain/storm/thunder>'
    success: §7Weather has been set to §9{weather}
  world:
    no-world-with-name: §4ERROR. §cNo world with that name exists
    world-teleport: §7You have been §9teleported §7to §9{arg-1}
  worth:
    no-values-set: §4ERROR. §cThere are no values set for any items.
    value-not-set: §4ERROR. §cThere is not set value for this item.
    value-set: '§9§l{item} Value: §a${value}'
  zap:
    no-block: §4Error. §cMust be looking at a block!
    success-to-location: §7The ground has been §9striken!
    success-to-receiver: §7You have been §9Zapped!
    success-to-sender: §7You just zapped §9{arg-1}

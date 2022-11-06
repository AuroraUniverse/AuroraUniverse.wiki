ℹ️ AuroraUniverse has its own permission system, that can be configured by changing **/plugins/AuroraUniverse/permissions.yml**


# Plugin perms

- aun.admin - Allows all admin command
- aun.info - Get information about running version of AuroraUniverse
- aun.towninfo- Get information about town by /t [name]
- aun.residentinfo- Get information about town by /aun res [name]
- aun.edittown - Bypass every town check

# Town perms

town.* - All town commands
- town.create
- town.delete
- town.residents.invite
- town.residents.kick
- town.leave
- town.deposit
- town.withdraw
- town.embargo
- town.claim
- town.unclaim
- town.renaim
- town.edit - Allows all block operations in town
- town.destroy - Break block in town
- town.build - Build in town
- town.regions.build
- town.regions.destroy 
- town.teleport.spawn 
- town.teleport.outpost
- teleport.towns - Allows to teleport to others towns spawn
- town.set.* - All set commands
- town.set.spawn
- town.set.perms
- town.set.tax - Set residents tax
- town.set.group
- town.set.mayor

## Auction

- town.auction.use - use /ah command
- town.auction.sell - sell on auction (/ah sell)
- town.auction.buy 
- town.auction.create - build auction structure in town and delete it

## Toggle

- town.toggle.* - All town's toggle
- town.toggle.pvp 
- town.toggle.mobs
- town.toggle.fire
- town.toggle.explosions


## Region
- town.region.* - All region commands
- town.region.give - Give region to player
- town.region.info - Get information about region
- town.region.bypass - Bypass regions
- town.region.reset - Reset resident's region to town region
- town.region.pvp - Allows toggle PvP in region
- town.region.addmember - Allows to add member in your region
- town.region.kick - Allows to kick member from your region

# Nation

- nation.* - All nation commands
- nation.create
- nation.teleport - Teleport on capital's spawn
- nation.invite
- nation.tax
- nation.accept - Accept invite from town
- nation.kick
- nation.leave
- nation.delete (only if you're capital member)

# Economy

- auneconomy.pay - Pay someone from your balance
- auneconomy.give - Give money from air
- auneconomy.take - Take money from player to burn in fire
- auneconomy.balance - Show your balance
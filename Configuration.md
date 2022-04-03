# Suicide Variants
## Default Suicide Variants
### Description
A "**default suicide variant** is a variant you can add without having to use any code. However, these variants are pretty limited as all you can change is the velocity. You can still do some funny stuff.
### Pre-made variants
When the plugin is installed, in the config, will be a few variants added by default.
* **Fling**: Send yourself flying towards the front.
* **Ascend**: Throws you very fast upwards.
* **Flip**: Does a frontflip
* **Backflip**: Does a backflip
* **???**: Honestly I just put big numbers in velocity for this no idea what happens
### How to configure a variant
_**Note:** this also works with Custom Effect variants_

Since there is no description for variant configs, I will explain them here:
```yml
# Info for the ragdoll
damage_handler:
    # The death reason that will appear on the player's _ragdoll_
    - reason: Died of death
    # The Cassie announcement if the player is an SCP (I think this causes the player to be _ghost-disconnected_)
    - cassie_if_scp: ""
    #  Basically where the _ragdoll_ will be sent. Please note that the player's **current velocity** is **additioned** to this. For example, if the player is running, then their ragdoll will be sent further to where they're facing.
    - velocity:
        # (if you want _backwards velocity_, make this number **negative**)
        - forward_velocity: 1
        # The velocity in the Y axis.
        - upwards_velocity: 1
        # (if you want _left velocity_, make this number **negative**)
        - right_velocity: 1
# The name that you need to put after `.kill` -- for example, if you use the fling effect, then it will be `.kill fling`. If set to `default`, then using `.kill` will run this variant.
name: example
# Alternatives for name.
aliases:
    - bruh
    - test
# Response in the player's console after using the command.
response: Done! You died.
# The Exiled permission required to use this command. This is a tricky one, because it has 3 modes
# > none: you do not need any permission to run this.
# > default: the permission for this will be automated, it will be kl.<name>
# > your own custom permission: if it is not none or default, then it will just check for the permission you put. For example, if I want someone with the permission of scpstats.hats to use this, then I would simply put scpstats.hats
permission: none
# Which roles are not allowed to use this.
banned_roles:
    - Scp0492
# The delay in seconds after running the command before killing the player.
delay: 0
```
### How to add your own variant
Just copy and paste any variant and change whatever you want to change.
## Custom Suicide Variants
### Description
These are pre-coded variants, which you can edit a little (with velocity, etc). By default, only one is coded, which is `explosion`, which creates an explosion that does not do any damage or break doors. It's only a visual
### How to add your own
_**NOTE**: this requires coding skills in C#_

Clone the repository or download it's source code ([here if you can't clone](https://github.com/TheUltiOne/SuicidePro/archive/refs/heads/master.zip)). Open the `.sln` file with your IDE of choice. Add the references you need to add and you're good to go to start coding.
Open the `Handlers` folder, then `CustomEffect`, then `Effect`, and add a new class.
You can copy and paste this template for the class.
```cs
using Exiled.API.Features;
using Exiled.API.Features.Items;

namespace SuicidePro.Handlers.CustomEffect.Effect
{
    public class Template : CustomEffect
    {
        public override string Id { get; set; } = "template";

        public override void Use(Player player)
        {
             // code goes here
        }
    }
}
```

Change the name of the class and the Id to whatever you want. Inside of the `Use(Player player)` method, add whatever you want for special cosmetic effects. Note that the plugin already kills the player for you. You can look at the `Explode.cs` class for an example. There is a provided `player` argument which is the player that used the command.

Note that there is a `Config` property to all `CustomEffect` classes which may help you.

Once you're done coding the `Use()` method, open the Configuration folder and open the `Config.cs` class. Scroll down until you find the `CustomEffects` dictionary, and add default config for your effect. Note that the key must be the `Id` you specified in the class.

After that, you're **good to go**. Hop ingame and try out your effect.
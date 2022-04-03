# About
The **Content Gun** is something I added for absolutely no reason. It is a gun that, upon shooting, will spawn a fully customizable ragdoll.

# How to configure
Go to your config file, and scroll down until you find `content_gun_config`. That is what you will need to change for whatever you want to change.

## Configuration description
As there is no description for the configs, here they are:
```yml
content_gun_config:
    # Sets if the .contentgun command will work. If not, it will say that the content gun is not enabled.
    enabled: false
    # The velocity at which the ragdoll will start with.
    velocity:
      # Set to negative for backwards velocity
      forward_velocity: 10
      upwards_velocity: 1
      # Set to negative for left velocity
      right_velocity: 0
    # The name that will pop up when someone hovers over the ragdoll.
    ragdoll_name: Nerd
    # The death cause that will pop up when someone hovers over the ragdoll.
    death_cause: Spawned using the Content Gun!
    # The role of the ragdoll
    ragdoll_role_type: Scientist
    # The size of the ragdoll
    scale:
      x: 1
      y: 1
      z: 1
    # The cooldown before being able to get another content gun.
    cooldown: 180
    # How many bullets you will be able to use from the content gun before it is destroyed.
    uses: 10
    # What gun the Content Gun is
    gun_item_type: GunCOM15
    # Time in seconds before a ragdoll is deleted.
    cleanup_time: 30
```
# How to obtain
You can obtain the Content Gun using `.contentgun` in your console (` or ~). It requires the `cg.give` Exiled permission.

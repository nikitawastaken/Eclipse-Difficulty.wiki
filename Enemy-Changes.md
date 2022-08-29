* General
  * [Streamlined Hesting AI Framework](https://github.com/segabl/pd2-streamlined-heisting/blob/master/README.md)
  * Enemy tickrate is increased to 90.
  * Assault Phases:
    * Control
      * Base control duration is decreased down to a minimum of 7.5s.
      * Hostage hesitation delay is moved to control instead of anticipation (having a hostage increases control instead).
      * Added a skill that extends the hostage hesitation delay by 10s.
      * Killing hostages doesn't extend trade delay.
    * Sustain
      * Length is increased up to a max of 210 seconds and doesn't scale with player count.
    * Fade
      * `min_enemies` threshold change from u173 is reverted (down to 7 from 50).
      * Fade ending conditions change from u181 is reverted. They are also adjusted to not be as abusable as back then.
      * Drama gained per hit now scales with the player count.
  * Enemy Spawn Mechanics:
    * Enemy spawn cap is drastically decreased and doesn't scale with the player count as much.
    * Enemy spawn rate is now capped. It also scales with the player count.
  * Enemy Types and Spawngroups:
    * FBI / GenSec are the main assault factions.
    * FBI is a more common faction than GenSec.
    * GenSec have more advanced tactics and weaponry than FBI.
    * Bulldozer & Cloaker spawn chances scale with difficulty value.
    * Forgotten enemy types like shotgunners are back.
    * During recon phase Hostage Rescue Teams are deployed alongside blue SWAT for support.
    * Reinforce task is turned back on.
      
      
      
    




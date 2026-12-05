PanzerGIB - alpha playtest
==========================

A small multiplayer first-person tank arena shooter. One hit kills. Shells
bounce three times and explode on the fourth hit. The barrel blast throws
your tank around. Up to 8 players.

Thanks for playtesting! This is an early build: expect rough edges.


Starting
--------
Double-click PanzerGIB.exe. Keep the "data" folder next to it.

Needs 64-bit Windows 10 or 11 and a graphics card with OpenGL 3.3.
Windows may warn that the app is from an unknown publisher (it is not
signed): click "More info", then "Run anyway".


Controls (all keys can be changed in Settings)
--------
  W / S          drive forward / reverse
  A / D          turn the hull (on the ground and in the air)
  Mouse          aim (the turret follows your view)
  Left mouse     fire a shell (hold to keep firing)
  Right mouse    barrel blast: pushes your tank away from whatever is in
                 front of the barrel; never hurts anyone
  Space          jump
  Tab            scoreboard
  Esc            pause menu (the match keeps running)

The round compass at the bottom of the screen shows where your hull points
compared to where you are looking.

Moving fast: in the air, hold W and turn the hull with A or D to gain speed.
Press Space again right as you land (within a split second) to keep that
speed and jump again: bunny-hopping. There is no top speed.

Other tricks: bank shells off walls around corners. Look straight down and
blast to fly (two blasts in a row go higher).

Scoring: +1 per kill, -1 for killing yourself.


Playing together
----------------
One player hosts, the others join.

Host:  Host Server -> name it -> Create. Pick the map and time limit, then
       Start. The lobby shows a join code (Copy puts it on the clipboard).
Join:  Join Server -> type the join code, or click the game if it is listed
       under "Games on your network".

The first time you host, Windows asks to allow PanzerGIB through the
firewall: allow it (private networks are enough at home).

Same house / same network: the join code just works.

Over the internet: the join code only works on the host's own network. The
host must forward UDP port 26000 on their router to their PC; the others then
join with the host's public IP address (for example 1.2.3.4). The port can be
changed in Settings.


Reporting problems
------------------
Please send:
  - what happened and what you were doing,
  - the file tankgib.log from this folder (it is rewritten every time the
    game starts, so copy it before starting again).

Settings are stored in settings.cfg in this folder. Delete it to go back to
the defaults.

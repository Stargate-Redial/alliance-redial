<!-- Public repository https://github.com/Stargate-Redial/alliance-redial: this README, CHANGELOG.md, NOTICE.md, docs/GUIDE.md, docs/KNOWN_ISSUES.md, docs/CHEATS.md and docs/SERVER.md only; the installer is a Release asset. Also shipped inside the release zip. -->
# Stargate SG-1 The Alliance: Redial

<p align="center">
  <a href="docs/img/shot1.jpg"><img src="docs/img/shot1.jpg" width="32%" alt="Carter, O'Neill and Teal'c in the SGC control room (campaign)"></a>
  <a href="docs/img/shot2.jpg"><img src="docs/img/shot2.jpg" width="32%" alt="Teal'c at the Stargate in the Mission 2 jungle at night, grass everywhere (campaign)"></a>
  <a href="docs/img/shot3.jpg"><img src="docs/img/shot3.jpg" width="32%" alt="Daniel Jackson with a Zat'nik'tel in the crystal caves (campaign)"></a>
</p>

*A [Stargate Database](https://stargatedatabase.link/en/) project* · *Un projet [Stargate Database](https://stargatedatabase.link/fr/)*

:gb: **English** · :fr: [Français](#français)

The unreleased *Stargate SG-1: The Alliance* (an Xbox prototype from December 2005), as a native PC port. It runs
on the **Unreal Tournament 2004** engine with the OldUnreal patch, so you need UT2004 to play. A [Stargate Redial](https://github.com/Stargate-Redial)
fan project by the [Stargate Database](https://stargatedatabase.link/en/) team. Current release: **V0.2.3**. Join the community on [Discord](https://discord.gg/SgHPP4mZyB).

> Apart from its title picture, no game data is included: the installer rebuilds the game on your PC from your
> own copy of the 2019 release. Fan project, not affiliated with or endorsed by MGM, Perception, JoWooD,
> Microsoft or Epic Games. See [NOTICE.md](NOTICE.md).

## 🚀 Quick start

1. **UT2004 with the OldUnreal patch.**
   - **No UT2004 yet?** Install it with OldUnreal's
     [full-game installer](https://www.oldunreal.com/downloads/ut2004/full-game-installers/): it also installs
     the latest OldUnreal patch, nothing else to do.
   - **Already have it** (Steam, GOG, CD)? Add the latest
     [OldUnreal patch](https://github.com/OldUnreal/UT2004Patches/releases) (3374, 2026-10-20 or later).
   - Our installer checks the patch version and tells you if it is too old.
2. **The 2005 game files.** Download [`Stargate_SG-1_-_The_Alliance-2005-12-15.7z`](https://archive.org/download/StargateSG1TheAlliance20051215/Stargate_SG-1_-_The_Alliance-2005-12-15.7z)
   (about 1 GB, direct download from archive.org; the [archive.org page](https://archive.org/details/StargateSG1TheAlliance20051215) has the details)
   and leave it in your Downloads folder.
3. **The installer.** Download `Stargate-Redial-Alliance-v<version>-win64.zip` from the
   [Releases page](https://github.com/Stargate-Redial/alliance-redial/releases), extract it and run
   **Stargate Redial Setup.exe** (if SmartScreen appears: *More info*, then *Run anyway*).
4. **Install, then play.** The window finds the `.7z` and UT2004 by itself: choose the textures (HD 2K by default;
   Original downloads nothing), click *Install* (a few minutes), then *Play*. Next time, start the game from its Start menu or desktop shortcut: it checks for updates automatically and installs them in one
   click.

**Linux (unofficial):** the [Gate Wanderers](https://gatewanderers.de/redial/) community maintains an Arch Linux
package, [`stargate-redial` on the AUR](https://aur.archlinux.org/packages/stargate-redial). It downloads the same
files, checks them and our release signature, then builds the game on your PC to run with Proton/Wine. Questions
about that package go to its maintainers.

## 🎬 The 2005 trailer

<p align="center">
  <a href="https://www.youtube.com/watch?v=gzdhYxwh2Uc"><img src="docs/img/trailer.jpg" width="720" alt="Play the E3 2005 trailer of Stargate SG-1: The Alliance on YouTube"></a>
</p>
<p align="center">
  The E3 2005 trailer by JoWooD and Perception, on YouTube. See also the <a href="https://www.youtube.com/watch?v=ZrCbDSjDTZ0">first teaser</a> (March 2005).<br>
  <sub>Some scenes may differ from the December 2005 build.</sub>
</p>

### 🎙️ The story behind the game

In August 2025, *Dial the Gate* (episode 349) welcomed **Ben Lenzo**, CEO of Perception at the time, to talk about
The Alliance: the deal with MGM, the story he wrote, the new Haaken enemy, each team member's abilities, the planned
four-player co-op, and what happened to the game, with nearly half an hour of game footage.
▶ **[Watch the interview on YouTube](https://www.youtube.com/watch?v=raCHv9FzVNU)** (about 2 h 8 min, in English).

## 🛸 About this prototype

This is an **unfinished game**: a December 2005 Xbox prototype that was never completed or released. We restore
and fix what exists and add nothing new.

- **The real SG-1:** voiced by the show's cast, Richard Dean Anderson (O'Neill), Amanda Tapping (Carter),
  Michael Shanks (Daniel Jackson) and Christopher Judge (Teal'c), with Carmen Argenziano as Jacob Carter, in
  sessions directed by the series' Peter DeLuise. The SGC is there too: even Walter is a playable character in
  multiplayer.
- **Stargate action:** give orders to your squad, drive vehicles, and dial the Stargates on the multiplayer maps.
- **Playable:** the solo campaign, from your training at Cheyenne Mountain to the final battle:
  - a jungle at night, on the trail of the first piece of the artifact;
  - the rescue of SG-2 on P8J-331;
  - an ancient city and its catacombs, following the Reetou's lead;
  - Langara under attack by Anubis, from the wetlands to the mines;
  - Anubis' shipyard in the Lamoora system;
  - the Tok'ra base on P7C-103, before Anubis strikes;
  - the search for Grey, in the crystal forest where Oma Desala appears;
  - the moon base on P4J-549;
  - the evacuation of the Beta Site;
  - Stargate Command overrun by Anubis' Jaffa and Super Soldiers;
  - the assault on Tartarus, Anubis' fortress;
  - and the Haaken mothership.

  The campaign also plays in co-op, for up to four players. And multiplayer: DeathMatch, Team DeathMatch, Capture
  the Flag and Last Man Standing, on ten maps.
- **Expect flaws:** some surfaces are plain white or grey where the 2005 data has no texture; a few sounds and HUD
  icons are missing; mouths move only in some dialogues; some features were never built
  (split-screen, the *Extras* page) and are hidden; Capture the Flag with bots is rough.
- **The story may not make full sense:** seven missions are not in the build (the first one, *Replicator Attack*
  aboard Thor's ship, was cut), so the story jumps between missions, and some recorded scenes are never played.

See [KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) and the [CHANGELOG](CHANGELOG.md).

## ✨ What Redial brings

A few highlights (the [CHANGELOG](CHANGELOG.md) has the full list):

**🔧 New in v0.2.3: fixes**
- Tok'ra base (mission 13, part 3, M13C): the Jaffa behind the crystal wall could miss Jacob's signal, leaving the wall closed and Jacob waiting; fixed.
- Online: 0.2.3 and 0.2.2 cannot play together; the official servers move to v0.2.3. If the game does not offer the update, download v0.2.3 from the [Releases page](https://github.com/Stargate-Redial/alliance-redial/releases/latest) and run its **Stargate Redial Setup.exe** over your install (your settings and saves are kept).

**🔧 New in v0.2.2: fixes**
- Mission 10 (M10D): the mine entrance doors open after the Goa'uld's death again, even when the mine-entrance cutscene was skipped.
- New: the DHD lights up as it dials, one key per chevron, then the red dome at the lock (every mode, online too).
- Players who join a network game get the bloom, emissive glow, scope depth of field and pause blur; the bloom is cheaper for everyone.
- Multiplayer: picking up a weapon you already hold tops up its ammo instead of giving you a second copy.
- Online: everyone hears the DHD, the chevrons, the kawoosh and the open gate; enemy shots are drawn once.
- AI gunfire (enemies, squadmates, bots) is heard across a fight.
- Online: the closed OpenSpy master server is no longer listed.
- Discord now shows "Stargate SG-1 The Alliance" while you play (menus, campaign mission, co-op, multiplayer) instead of Unreal Tournament 2004. To turn it off: `DiscordPresence=False` under `[SGRedial.Launcher]` in `SGAlliance\System\SGAlliance.ini`.
- Online: 0.2.2 and 0.2.1 cannot play together; the official servers move to v0.2.2. If the game does not offer the update, download v0.2.2 from the [Releases page](https://github.com/Stargate-Redial/alliance-redial/releases/latest) and run its **Stargate Redial Setup.exe** over your install (your settings and saves are kept).

**🔧 New in v0.2.1: fixes**
- The installer's downloads work on every PC again (some fresh Windows PCs stopped at the first download with
  "CERTIFICATE_VERIFY_FAILED").
- A clear message, with the link to OldUnreal's full-game installer, when the chosen UT2004 folder holds only the
  OldUnreal patch.
- Mission 4 (M04A, Vantage Point 2): the staff-cannon gunners can be sniped from the bunker corridor again, and the
  cannons and their gunners no longer vanish when the checkpoint is loaded again.
- Mission 4 (M04A): the Jaffa ambush at the end of the bunker corridor can always be completed; the exit door opens.
- Online: 0.2.1 and 0.2.0 cannot play together; the official servers move to v0.2.1. If the game does not offer the
  update, download v0.2.1 from the [Releases page](https://github.com/Stargate-Redial/alliance-redial/releases/latest)
  and run its **Stargate Redial Setup.exe** over your install (your settings and saves are kept).

**🤝 New in v0.2.0: the co-op update**
- **Co-op campaign for up to four players** (not in 2005: Perception planned it and left only its unfinished start in
  the build): main menu → **Co-op** → *Host a game* (any story mission, the difficulty, LAN or Internet, an optional
  password) or *Join*. One player per SG-1 member, the AI plays the free ones; join at any time by taking over a
  member the AI plays, where it stands. The join page says who leads and offers only the free members.
- **The story together**: everyone sees the cutscenes and interludes at once and only the lead skips them; any player
  can hack, decipher, set C4 and use the DHD; everyone can be revived, by a player or an AI member, and the team
  restarts from the last checkpoint only when every player is down. Vehicles carry up to four players, who get in
  and out freely. At the end, a *Campaign complete* page shows the squad's summary.
- Each player reads the Mission Info page at his own pace, and a player who joins late gets it with the current
  objectives; the checkpoint notice shows on every screen; everyone reads a chat line when a player joins or leaves;
  the host is told once that he skips the cutscenes and restarts or changes the map from the Esc menu; in M20A and
  M20B a hint says where to start Carter's hack.
- **Everything the story moves now moves for every player**: ships, planes, the train, grates, pod doors, cutscene
  camera pans and scene-driven Hummvees move smoothly on every screen; enemy cannons aim at the players, and gun
  emplacements and vehicle guns turn for everyone; your member is no longer taken from you to walk somewhere (you
  walk there and the story waits, or goes on once a teammate gets there); joining players see every placed effect
  and prop.
- **Co-op looks and sounds like single player**: the mission music, the gate's chevrons and iris, fires, explosions,
  the Haaken pods, alarm panels, fog changes and your first-person hands play and show for every player, and messages
  come in each player's own language. On a server, loose props move when shot, and camera shakes reach every player
  (co-op and multiplayer).
- **The SG-1 Team page before the start**: the Host page's *Wait for players* box (checked by default) holds the game
  on a page with four cards (O'Neill, Carter, Jackson, Teal'c), each with its portrait and its player's name, or
  "AI"; chat there in text or by voice, and the lead clicks *Start* when he wants, alone if he likes. Unchecked, the
  game starts at once.
- **Tab** shows the squad page (portraits, player or AI, state, kills, revives, ping, voice): a click on a player's
  row mutes him, and the view never turns while the page is up. Aiming at a character shows its name, and each
  teammate's name shows over his head. The host can restart or change the map from the pause menu.
- **Voice chat** in co-op and multiplayer (not in 2005): hold **N** to talk, **M** to talk to everyone.
- **Host from the game, with voice**: *Host* starts a hidden server on your PC, so the host talks and hears too.
  Optional **passwords** on every Host page, remembered for each server; locked games are marked in the server list.
- **The official co-op server** "Stargate Redial - Co-op": the campaign from M02A for up to four players, with a live
  player count in the list. When it was empty, the first player gets the SG-1 Team page and can start alone; the
  player there the longest leads the team (he is told so) and stays the lead across map changes and restarts until
  he leaves; the server goes back to M02A when the last player leaves.
- **Send the report**: when an install or update fails, the report can go straight to the Stargate Redial team,
  only after you tick the consent box (see [NOTICE](NOTICE.md)).
- **Retry and Continue after a checkpoint** (single player and co-op): a checkpoint taken in the middle of a level
  script no longer loses the rest of it: in M10D the mines doors open again after a Retry, and in M20C the squad is
  no longer sent back to its arrival point. The same fix covers checkpoints in M10A, M15E, M16B, M16D, M20B, M21A,
  M21B and M21D.
- **Fixes for everyone**: the game no longer closes in M12E after the smelter cinematic, when a pod crystal breaks in
  M21B or M21D (the last mission can be finished), or at some level changes; the M16F convoy always leaves; Carter
  goes on to the control room in M20A; skipping the M15A opening no longer leaves a Jaffa stuck behind the force
  field; the M00 range targets are visible again; the checkpoint notice no longer vanishes when a cutscene follows;
  the console key (² on AZERTY) also opens the console in the menus; a game no longer starts as a spectator after
  UT2004's *Spectate* button was used.
- **Transport rings** move smoothly (their animation was jerky), in single player and co-op.
- **Small changes** (not in 2005): M15A's gate room is lit (the 2005 map never had the lighting of most of its models
  computed: the gate and its ramp were almost black), force fields show the game's Goa'uld shield texture (most were
  invisible), squad names are written in normal case on the HUD, and dropped Jaffa weapons rest on the ground and
  stay 90 seconds in the campaign.
- **German proofreaders wanted**: about 220 German texts of this version are drafts; ask on
  [Discord](https://discord.gg/SgHPP4mZyB) for the translation table.

**🎨 v0.1.9: the graphics update**
- **Optional HD textures, 2K or 4K** (not in 2005): the 2005 textures upscaled, for a sharper world, characters,
  weapons, vehicles and interface. They are published in a separate repository,
  [alliance-redial-hd](https://github.com/Stargate-Redial/alliance-redial-hd), and downloaded only if you choose them: HD 2K is the
  installer's default (about 1.2 GB to download, 3 GB on disk), HD 4K adds four-times textures for close-ups (1.5 GB
  more, 5.8 GB on disk), Original downloads nothing. Change the level at any time without reinstalling (Options →
  Video → HD Textures, or *Change only the textures* in the installer window): only the files you do not have are
  downloaded, and fixes to the HD files arrive by themselves when you start the game. Online, players with and
  without HD textures play together.
- **A sharp interface** with the HD textures: HUD, menus, portraits, loading screens and fonts, at their 2005 size.
- **Graphics Quality presets** Low / Medium / High / Extra (Custom when you change one setting) at the top of Options →
  Video, and a **Grass** row for Mission 2 (Off / Near / Medium / Everywhere, no reinstall; the baked grass now
  follows the foliage setting).
- **Our own Direct3D 9 effects** (not in 2005): anti-aliasing (Auto: MSAA 4x with smooth grass edges where the
  graphics card supports it, else our Post smoothing), sharpening, ambient occlusion (Extra preset) and per-pixel
  lighting of characters, weapons and vehicles with their 2005 normal maps. The installer puts our `d3d9.dll` in
  UT2004's `System` folder (inactive outside Stargate Redial); a `d3d9.dll` of another tool (ReShade, dgVoodoo...) is
  kept as `d3d9_sgaa_next.dll` and still works; uninstalling puts it back.
- **Motion blur** as an option with a strength slider, off by default (not in 2005).
- **One Video page** that scrolls (mouse wheel, scroll bar, keys, controller), with an Effects section.

**🧩 The 2005 game, restored and fixed**
- Last Man Standing is back in the multiplayer mode list.
- About 150 recorded voice lines that the 2005 game never played are back in the squad's chatter.
- The SG-1 crew's lip sync plays in every mission, where the 2005 build had it in only a few.
- Cheat codes work from the console in single player ([docs/CHEATS.md](docs/CHEATS.md)).
- Menu and HUD features that were left unwired are back, such as Options from the pause menu and the binocular read-out.
- Each chapter's mission briefing (location, local time, objective) is shown in Chapter Selection.
- Loading screens use the game's own loading art, as Perception's PC version did, instead of the Xbox controller
  picture.
- Characters move as in 2005 again: each weapon's own torso pose, idle gestures, crouching on bent legs, jumps and
  landings, also for other players online. Characters no longer slide upright before they start walking.
- Characters standing still no longer make footstep noises that kept enemies suspicious: in M13C the Jaffa blow
  the crystal wall open after Carter's "Incoming", as in 2005.
- Bodies are thrown by the hit that kills them again (back and over by a staff blast, away by a burst or a
  grenade) instead of dropping straight down.
- Shooting a dead body moves it again (a burst drags it, a staff blast shoves it), and a Hand of Light kill lifts the
  glowing body before it vanishes instead of sinking into the ground.
- Dead bodies no longer creep down gentle slopes (ragdoll friction raised from the 2005 value); they still roll down
  steep ones.
- Fixed a multiplayer crash when a Zat pulse is on a character at the moment it dies.
- Server lists: a Version column shows each server's version (servers of another version are greyed), and the line
  under the list gives the full name of the server you point at and the version it requires. The Players column
  includes bots ("0+6/16").
- Also, on the website (not a game change): an online server browser on Stargate Database shows which Redial servers
  are up, their version, map and players, and lets you copy the address to join:
  https://stargatedatabase.link/en/games/alliance/servers/
- Mission 10 (the mines) can be finished: the SuperSoldier follows Teal'c onto the bait ledge instead of standing
  still after the dialogue.
- Three more story soft-locks fixed: two cutscenes at once in M12D no longer leave a black screen, and the C4
  planted early in M17D or the last Jaffa captain killed before Jacob arrives in M13C no longer block the level.
- M13B (the Tok'ra hangar): if you run ahead of Jacob, he comes back for you after 20 seconds instead of waiting at
  the entrance for good; follow him and the mission goes on. Retrying from the M13B, M13C, M19B, M19C or M19D
  level-start checkpoint no longer
  blocks those missions either, and Retry or Continue from the "Level start" save of any mission (made when you
  arrive from the previous map) now starts the level again as on arrival (in M13C you no longer stay frozen).
- Teal'c's charged staff strike no longer leaves you stuck in mid-air, a crash in the M17A fight at the SGC is fixed,
  and the M00 firing range explains how to order the team to fire (an order given during the doctor's explanation
  now counts).
- Characters walk with their walking animation again instead of sliding in the run cycle, and small hops no longer
  look like jumps.
- The squad's Hold Position (H) and Follow Me (G) orders, finished in 2005 but never given a key, have keys now.
- Melee swings show in third person again, for every character and weapon (also for other players online), and the
  Stinger missile stops where it hits instead of flying on.
- The Zat no longer locks after a right click, and walking sway is back at its 2005 strength.
- Staff weapon, first person: Teal'c's and the SG-1 characters' right hand holds the staff again (the hand mesh had no matching right-arm bones).
- M02D: the Semektet is drivable again: it no longer spins in circles, its crew is hidden, an empty craft parks instead of drifting or running you over, and leaving it brings the squad back.
- Vehicle debug text (physics numbers drawn over vehicles) only shows with the debug command, not in normal play.
- Cannon and turret gunners can be shot again (M04A and the drop turret of M16F), so their objectives complete; Teal'c's staff no longer pokes through the Hummvee roof.
- M07C: skipping the intro cutscene early no longer opens the puzzle wall by itself.
- Editor icons (music, objective and vehicle-sound markers) are hidden in the game world.
- The 2005 Mission Info page opens by itself the first time you arrive in a mission.
- Shell casings fly out of the Tau'ri guns (P90, pistol, shotgun), as in 2005 (the P90's now drop downward, below).
- Hummvee wheels turn and sit on the ground on scripted rides.
- Killed characters always end up lying down; none stays frozen standing on a ledge.
- Level changes no longer crash the game at random (reported on GitHub): after a dialogue the game could free a script object that the map-change cleanup still read, which crashed the game when you left a level or loaded a checkpoint (seen going from M02D to M04A). 56 of the 73 maps have such dialogues.
- Mission 10: Anubis's mothership is no longer cut off in the sky (UT2004's far view limit sliced it; the maps now carry a distant copy of it), the staff cannon no longer shows Teal'c's head in first person, and the cannon's aim no longer rolls over a full turn.
- Mission 10: the staff cannon shoots down the Al'kesh again; aimed high, it fired its bolts backwards at Teal'c instead of up at the ship.
- The 2005 Mission Info page: long objectives wrap instead of running off the page, the page that opens by itself at the start of a mission shows a Continue prompt (Enter, Use, Esc, a click or A on the controller), it opens once you have control, and the Briefing tab is hidden when it is empty.
- The Stargate's chevrons light up one at a time as the gate is dialled, in series order (first lock upper right, the top one last), with a glow on the chevron and its lamp, on every gate (also the one behind the main menu). The glow texture is built on your PC at install time from your own copy of the game; nothing from the game is shipped.
- Xbox-style controllers work out of the box: the controller is turned on when the game starts, RT fires and LT uses the alternate fire (both ways Windows reports the triggers), and the pad buttons no longer repeat on their own when a menu opens.
- Controller and keyboard/mouse work side by side: the on-screen button prompts follow the last device you used.
- Menus are fully playable with the controller: left stick and d-pad move, A selects, B goes back, Start pauses, and YES/NO pages move left and right.
- Squad orders with the controller as on the 2005 Xbox: hold RB, pick a squad member with the d-pad or the left stick, release on the target. A hint line shows how (keyboard: hold X and use the mouse wheel), and CLEAR ORDER is no longer cut at the screen edge.
- Options, Controls, Controller: Off / On / Detect (restart). A controller switched on after the game started is not seen until the game restarts; Detect restarts the game to find it.
- The installer option --gamepad on|off now also records your choice, so the game's own start-up detection does not turn the controller back on after --gamepad off.
- Online: fixes "This server runs a different Stargate Redial version" when joining the official servers after updating to 0.1.5. The game's packages are now compiled with a fixed configuration, so every install matches the servers whatever your UT2004 settings. Update and you can play online again; the official servers move to v0.1.6.
- The interludes and briefings between missions are heard in the campaign: about half an hour of 2005 recordings that no
  2005 map plays, over the 2005 loading art with the speaker's name and portrait, and with subtitles (written by the
  project from the recordings, included). New Game starts with the prologue and the last mission ends with the coda.
- In the interludes, Thor, Walter and the Grey show their 2005 portrait next to their name, like the SG-1 team.
- Hi-detail 2005 models that no map used now replace the simple ones in 28 maps (Mission 10, Mission 13, Mission
  16, the SGC scenes and five multiplayer maps), with the same collision: rounder pipes and railings, real steps,
  riveted machinery, sharper SGC textures. The multiplayer maps change too: servers and players need the same version.
- Mission 16 leftovers are gone: the Death Glider hanging in the M16C sky, the pines standing partly in the air on
  its hillsides, and the box floating above the M16E camp tent.
- Cutscenes keep their black bars with bloom on, checkpoints say "Checkpoint Saved" as in 2005, and the staff
  weapon shows its crackling arcs in first person while it charges.
- Breakable walls and crates are lit as in 2005: the M17B breakable wall no longer glows bright yellow and the M18A
  crates no longer go black (the characters' fill lights reached them).
- The Hummvee's roof camouflage net is back: it showed as a plain grey grid.

**🛠️ Changes not in the 2005 game**
- Every speaker of the interludes has a portrait (not in 2005): General Hammond, Jacob Carter, Jonas Quinn, Oma
  Desala, Shifu, Sgt. Siler, Anubis and the First Prime of Anubis show a picture from the TV series next to their
  name, framed like the 2005 portraits of the SG-1 team (© MGM, credits under Legal).
- The event horizon is round (not in 2005). In the 2005 data the horizon is an upright oval that spills over the inner ring at the top and bottom of the gate; it is now a circle that fits the opening.
- The gate's symbol ring is brought forward (not in 2005). In the 2005 data the ring sits 33-38 units deep, behind the horizon; it is moved 33 units forward so the symbols show.
- Blood (option OFF by default). Options, Video, Blood: pools of blood under bodies and splats on walls and floors where a character is hit. The spray of the flesh-hit blood effect, which looked like a fountain, is also toned down (not in 2005).
- A hand on the Zat in first person (not in 2005, where the Zat has no hand). The hand holds the grip and sits on the model without clipping. The Goa'uld use the Jaffa hand set for their hand on the weapon.
- Shell casings also fly out of the M60 emplacements (M16A, M16B, M16G) and the Hummvee's gatling gun (not in 2005).
- The P90's shell casings drop downward, out of the bottom of the gun as on the real weapon (not in 2005, where they flew up and to the right).
- Bodies and battle marks stay longer: in single player a body stays 120 seconds before it can be removed (2005: 30), and bullet holes, scorch marks and blood pools stay 60 seconds, even when you look away (2005: 5 seconds, gone a second after leaving the screen); at most 150 at once (not in 2005).
- As in the PC version's playthrough: knee-high grass on the Mission 02 jungle maps, the light beams of the Jaffa lamp
  posts there, matte dark metal transport rings, the Haaken energy shield's glowing blades, and sparks when bullets hit
  metal grates or the armour of Jaffa, Haaken and Kull (armour hits also ring like metal now instead of bleeding).
- Mission 07 B: the palace tower stays in view on the way to the palace instead of vanishing and popping back in.

**🖥️ Made for PC**
- Mouse and keyboard, or an Xbox controller with the original 2005 layout.
- Any resolution up to 4K, widescreen field of view, and quick save (F5) and quick load (F9).
- Menus that work with a mouse click, with real buttons on every page, and graphics at their highest by default.
- Better graphics than 2005: sharper character and vehicle shadows, smoother skies, a fixed and cleaner bloom, the
  electric arcs of the Zat'nik'tel and the Kull disruptor back on screen, and scenery that no longer blinks in and out.
  Direct3D 9 is the default; Direct3D 11 is offered as an experimental option with anti-aliasing.
- Real-time shadows the 2005 build never had: trees, rocks, statues, walls and other outdoor scenery now cast their
  shape on the ground, and every character has a shadow. The emissive glow the Xbox switched off is back on the
  lights and consoles, windows shatter again, and an optional depth of field blurs the scenery around your scope's
  target.
- Draw distance and shadows at their maximum: scenery no longer appears a short way ahead of you, the Mission 02
  grass grows everywhere up to the fog (baked by the installer, an option), tree and scenery shadows reach about 300 metres (the forty nearest of
  each) and fade in far away instead of popping, character and vehicle shadows reach 76 and 95 metres, and the fog
  no longer switches at once in a few map pockets.
- A QWERTZ keyboard preset (German, Austrian, Swiss and most Central European keyboards) next to QWERTY and AZERTY:
  Take Cover is on Y, next to X, and team chat on Z. A new install picks it from the Windows keyboard layout; an
  existing install keeps its keys (choose QWERTZ under Options → Controls → Keyboard Layout, or in the installer).
- A sharper loading picture in full screen: the installer makes a 4x larger copy of the 2005 picture on your PC.
- The weapon panel shows the clip and the reserve (e.g. 30 / 250), and characters no longer sink into some floors.
- Fixes for 2005 placeholders: no stray arms around the C4 in first person, a grey ribbon device icon instead of the
  violet one, real models for the ribbon device, frag grenade and C4 instead of a P90, every campaign P90 now has
  the torch (L), and no more "PLACE-HOLDER" banner over the unfinished cutscenes.
- Menus made easier: readable drop-down lists, a restart prompt for settings that need one, and a chapter list where
  one click shows the briefing and Start launches the mission.
- Pausing also pauses dialogue and music, and the campaign's one-weapon-per-slot rule works again.
- Its own name and icon in the Windows taskbar, with desktop and Start menu shortcuts.
- Discord shows "Stargate SG-1 The Alliance" while you play (menus, campaign mission, co-op, multiplayer), not
  Unreal Tournament 2004. To turn it off, add `DiscordPresence=False` under `[SGRedial.Launcher]` in
  `SGAlliance\System\SGAlliance.ini`.

**🌐 Online**
- **Official servers online 24/7** (Deathmatch, Team Deathmatch, Last Man Standing), with bots so there is always
  a game going: *Multi-Player → Internet → Find Match*.
- **The official co-op server** "Stargate Redial - Co-op": the campaign from M02A for up to four players, in the
  Internet list: *Co-op → Join Internet Game*.
- Internet and LAN games, and dedicated servers for Windows and Linux.
- Bots in every multiplayer mode, and fair ones: they fire at a player's rate, and Zat, shock grenade and ribbon
  device hits count on them too.
- A weapon pack per side, and a *Change Character* option in game.
- The Zat'nik'tel and the shock grenade need two hits to kill in multiplayer: the first one slows you to half speed
  for 5 seconds, but you can still fire, and a second hit within that time kills (in 2005 one Zat hit killed). The
  ribbon device slows you the same way instead of throwing you back, and a charged personal shield protects you from
  the slow. Nothing knocks you down in multiplayer any more: grenades, C4, the Stinger and staff strikes only do
  their damage (blasts still push you as in UT2004, but you keep control). The shock grenade no longer hits your own
  team or through walls, and the cloak works online for every player, not only for the host.
- A quick voice menu (V) with each character's own 2005 voice, and text chat that servers can relay to Discord.
- **Voice chat** (not in 2005): hold N to talk, M to talk to everyone; mute a player from the pause menu or, in
  co-op, with a click on the squad page (Tab). *Host* starts a hidden server on your PC so the host has voice too,
  and every Host page takes an optional password.
- The Stargate's event horizon opens inside its ring on every PC, Zat arcs no longer show through walls, kill and
  objective sounds play on time, you see other players reload, and aiming at a player shows his name.
- You respawn with your pack's main weapon in hand and every pack weapon listed at once. Other players' bullet
  tracers reach your screen, the shock grenade's flash no longer floods rooms through walls, every character holds
  its weapon (the Tok'ra included), and Team Deathmatch names show their team colour.
- The Assault pack's P90 now shows in your hands online, with its tracers.
- Online, the weapon menu lists every weapon you carry after a respawn (the Zat could be missing), and the staff
  weapon's charge % goes back to 0 after each shot.
- Online you now see other players flinch when hit, as the 2005 game showed only on the server.
- Last Man Standing: bots come looking for you (but never all at once), a player joining a bots-only round restarts
  it, and a round ends as soon as one player is left. Bots wait for Langara's trains, and the missile launcher riding
  the train now rides it for everyone.
- Smarter bots in every mode: they no longer jump off the Kelownan train into the void, no longer blow themselves
  up with a grenade thrown at a nearby wall or a charged staff blast at point-blank range, charge an enemy out of
  reach instead of sniping across Ha'tak's decks, no longer chase each other through the rings, and no longer dodge
  a grenade onto Langara's tracks in front of a train.
- No more crash on the loading screen when a server changes map at the end of a match (the player then dropped
  out of the server).
- Bots look for the other players on big maps (Deathmatch and Team Deathmatch) instead of wandering after items,
  and a bot stuck at the top of a ladder lets go of it.
- Team games with bots have even teams: Team Deathmatch on Subterranean is 3 against 3 instead of 4 against 3.
- Sounds that were lost online are heard on every PC: other players' and bots' automatic fire, Zat hits, grenade
  blasts and your own staff shot. Other players' bullet impacts now show and sound on your screen, and the game mixes
  128 sounds at once by default (with 32, busy fights dropped sounds).

**⚙️ Easy to live with**
- **French and German**: menus, HUD, subtitles, objectives, briefings and interlude titles in French or German (the
  voices stay in English). First drafts, open to proofreading by the community. A new install follows your Windows language;
  Options → Language changes it. Online, game messages show in each player's own language.
- One-click automatic updates, with your settings and saves kept. The update window shows your options (grass, HD
  textures, keyboard, controller) with your previous choices, and an update no longer deletes the baked Mission 2
  grass.
- Your solo progress at a glance: a percentage in the Single Player menu, a tick on every chapter you finished,
  and Chapter Selection opens on the one you are at.
- *Continue* in the Single Player menu too, and no profile to manage: the game makes one for you.
- A quicker first launch: the installer prepares the game's map list itself, so the game no longer builds it on the
  logo screen. A UT2004 started from another folder no longer blocks the install.
- An incomplete UT2004 is caught before the install starts: the installer names the missing file at once instead
  of failing ten minutes in.
- *Create a report* when an install or update fails: a zip on your Desktop with the logs and your PC's details, to
  attach to your message (creating it sends nothing). Or *Send the report*: describe the problem, say how to reach
  you, tick the consent box, and it goes straight to the Stargate Redial team.

---

## 🔄 Automatic updates

- Starting the game from its shortcut checks this GitHub page for a new version: no account, no personal data.
- A window shows what is new and updates in one click; the download is signature-checked.
- Your settings and saves are kept.
- You can turn this off in the installer. Details: [Updating in detail](docs/GUIDE.md#updating-in-detail).

## 💡 Good to know

- The installer is not signed: Windows SmartScreen may warn you. Click *More info*, then *Run anyway*.
- Windows 11 *Smart App Control*, when on, blocks unsigned programs: the installer cannot run there.
- Plan about 10 GB of free space (plus 3 GB for HD 2K textures, 6 GB for HD 4K) and an Internet connection during
  the install.

More: [player guide](docs/GUIDE.md) · [installer details](docs/GUIDE.md#installer-details) (options, files written,
updating, uninstalling) · [known issues](docs/KNOWN_ISSUES.md) · [cheats](docs/CHEATS.md) ·
[dedicated servers](docs/SERVER.md) · [CHANGELOG](CHANGELOG.md)

---

## 🐞 Problem?

Open an [issue](https://github.com/Stargate-Redial/alliance-redial/issues) or ask on
[Discord](https://discord.gg/SgHPP4mZyB). Please give the version, what you did and what happened, and attach
`<UT2004>\System\UT2004.log` (see [Troubleshooting](docs/GUIDE.md#reporting-a-problem)).

---

## 🗺️ Roadmap (ideas, no promises)

- **Translations**: French and German arrived in v0.1.8 as first drafts; proofreading by the community and other
  languages are welcome. German speakers: ask on [Discord](https://discord.gg/SgHPP4mZyB) for the translation table, a
  spreadsheet with the English text and the German draft side by side, to correct and send back (about 220 German
  texts of v0.2.0 are drafts).
- **Replicators**: the 2005 build still holds unused Replicator code and models (the spider-like Replicator, the
  Queen, a playable Replicator with its own HUD) from a cut mission. We will see whether they can be brought
  back to life.
- **Reetou**: the 2005 build also holds the code of hostile Reetou, invisible enemies that only the TER can hurt,
  and the sets, sounds and music of a cut mission, "Reetou Infiltration". The Reetou you meet in the campaign
  are allies. We will see whether the hostile ones can be brought back to life too.
- **Unused creatures**: pterodactyls (one of them a boss), scarabs and the Extrenites of a cut mission are in the
  2005 code but appear nowhere in the game. We will see whether they can find a place in it.
- **Co-op, next steps**: resuming a co-op campaign later.
- **Kull disruptor in multiplayer**: the 2005 build has the Kull disruptor (Disruptor MKI) in the single-player
  campaign only. We would like to try it in multiplayer on the Tau'ri / Tok'ra side, if it fits the balance.
- **TER in multiplayer**: the TER (Transphase Eradication Rod) is a complete weapon in the 2005 code, but no map
  gives it. It was tuned to kill invisible Reetou in one shot, five shots a second, so it would need a real
  rebalance before joining a multiplayer pack.
- **Unused vehicles**: the 2005 build holds vehicles that no map places: an APC, a quad bike, a jeep, a
  hovercraft, a hover tank, the Warhawk, a gravity crane and a Goa'uld turret console. Their code and settings
  are in the build; we will see which ones could drive on multiplayer maps that suit them.
- **Community maps**: a "Stargate Redial map editor" shortcut that opens UnrealEd, the editor that comes with
  UT2004, with Redial loaded, plus a short guide for mappers (what to place in a multiplayer map, how to share it).
  The game's textures, models and sounds are already on every player's PC, so a community map is shared as a
  single file, with no game asset inside.
- **Cut story archive**: a menu to listen to the story pieces that the 2005 build holds but never plays: the
  interludes between missions (about 380 voice recordings), the audio briefings, the finale with Oma, Haaken and
  Thor, the epilogue and other unused lines, in story order, so the whole story can be followed.
- **Achievements**: a list of achievements to unlock, in the campaign (missions, difficulty levels, secrets) and in
  multiplayer, kept on the player's PC.

## 🙏 Thanks

- The **OldUnreal** team, for the UT2004 community patches and full-game installer: without them, this project
  would not exist. <https://www.oldunreal.com>
- **CVLT OF OSIRIS**, who dumped this Xbox build and released it in 2019, and **Hidden Palace**, who documented
  it.
- **Perception**, who made *The Alliance* on **Epic Games'** Unreal Engine 2.5.
- **Gate Wanderers**, for the German translation, their servers and the Arch Linux package.
- **BlueAmulet**, **Kim2091** and **Helaman**, authors of the ESRGAN models 1x-BC1-smooth2, 4x-UltraSharp and
  4xNomos8kSC, with which the optional HD textures were made ([NOTICE.md](NOTICE.md)).

---

## ⚖️ Legal

Stargate Redial is a free, non-commercial fan project by the Stargate Database team that aims to preserve an unreleased prototype. It has no
link with MGM, Perception, JoWooD, Microsoft or Epic Games, and none of them has approved it. Every name,
character and logo belongs to its owner.

- **What we publish:** our own work (installer, tools, documents) and one title picture credited in
  [NOTICE.md](NOTICE.md). The installer holds no file from the game, and nothing built from one. This page also
  shows a frame of the 2005 trailer and screenshots of the game running with Redial, for illustration only.
- **Interlude portraits:** the interlude speaker portraits for General Hammond, Jacob Carter, Jonas Quinn, Oma Desala, Shifu, Sgt. Siler, Dr. Fraiser, Anubis and the First Prime of Anubis are images
  from the *Stargate SG-1* television series, © MGM, used in this free, non-commercial fan project; removed on
  request ([NOTICE.md](NOTICE.md)).
- **Optional HD textures:** the HD 2K and 4K textures are copies of the 2005 textures, upscaled with ESRGAN models
  (credits in [NOTICE.md](NOTICE.md)). They are published apart from this repository, in
  [alliance-redial-hd](https://github.com/Stargate-Redial/alliance-redial-hd), free and for non-commercial use only, downloaded
  only when you choose them, and removed on request.
- **What stays with you:** the installer turns *your* copy of the 2019 release into a PC game on *your* PC. The files
  it generates come from the game: do not upload, share, bundle or sell them, and do not let a server hand them
  out (see [docs/SERVER.md](docs/SERVER.md)).
- **Rights holders:** to have something changed or removed, open an issue or contact us on Discord. We will act
  promptly.
- **Not legal advice:** this text claims no "fair use" in any country. If you redistribute something yourself,
  you are responsible for it.

## 📜 Licence

Free to use, non-commercial. Third-party licences: [NOTICE.md](NOTICE.md).

---

Made by the **Stargate Database team** · [stargatedatabase.link](https://stargatedatabase.link/en/) · [Alliance on Stargate Database](https://stargatedatabase.link/en/games/alliance/) ·
[Discord](https://discord.gg/SgHPP4mZyB)

---

## Français

:gb: [English](#stargate-sg-1-the-alliance-redial) · :fr: **Français**

Le prototype inédit *Stargate SG-1: The Alliance* (version Xbox de décembre 2005), en portage PC natif. Il tourne
sur le moteur d'**Unreal Tournament 2004** avec le patch OldUnreal : il vous faut donc UT2004 pour jouer. Un projet de fans
[Stargate Redial](https://github.com/Stargate-Redial) par l'équipe [Stargate Database](https://stargatedatabase.link/fr/). Version actuelle : **V0.2.3**. Retrouvez la communauté sur
[Discord](https://discord.gg/SgHPP4mZyB).

> Hormis son image de titre, aucune donnée du jeu n'est incluse : l'installeur reconstruit le jeu sur votre PC à
> partir de votre propre copie de la publication de 2019. Projet de fans, sans lien avec MGM, Perception, JoWooD,
> Microsoft ou Epic Games, ni autorisé par eux. Voir [NOTICE.md](NOTICE.md).

### 🚀 Démarrage rapide

1. **UT2004 avec le patch OldUnreal.**
   - **Pas encore UT2004 ?** Installez-le avec
     l'[installeur complet](https://www.oldunreal.com/downloads/ut2004/full-game-installers/) d'OldUnreal : il
     installe aussi le dernier patch OldUnreal, rien d'autre à faire.
   - **Vous l'avez déjà** (Steam, GOG, CD) ? Ajoutez le dernier
     [patch OldUnreal](https://github.com/OldUnreal/UT2004Patches/releases) (3374 du 20/10/2026 ou plus récent).
   - Notre installeur vérifie la version du patch et vous prévient si elle est trop ancienne.
2. **Les fichiers du jeu de 2005.** Téléchargez [`Stargate_SG-1_-_The_Alliance-2005-12-15.7z`](https://archive.org/download/StargateSG1TheAlliance20051215/Stargate_SG-1_-_The_Alliance-2005-12-15.7z)
   (environ 1 Go, téléchargement direct depuis archive.org ; la [page archive.org](https://archive.org/details/StargateSG1TheAlliance20051215) donne les
   détails) et laissez-le dans votre dossier Téléchargements.
3. **L'installeur.** Téléchargez `Stargate-Redial-Alliance-v<version>-win64.zip` sur la
   [page Releases](https://github.com/Stargate-Redial/alliance-redial/releases), décompressez-le et lancez
   **Stargate Redial Setup.exe** (si SmartScreen s'affiche : *Informations complémentaires*, puis *Exécuter quand
   même*).
4. **Installez, puis jouez.** La fenêtre trouve seule le `.7z` et UT2004 : choisissez les textures (HD 2K par
   défaut ; Originales ne télécharge rien), cliquez sur *Installer* (quelques minutes), puis sur *Jouer*. Les fois suivantes, lancez le jeu par son raccourci du menu Démarrer ou du bureau : il cherche seul les
   mises à jour et les installe en un clic.

**Linux (non officiel) :** la communauté [Gate Wanderers](https://gatewanderers.de/redial/) maintient un paquet
Arch Linux, [`stargate-redial` sur l'AUR](https://aur.archlinux.org/packages/stargate-redial). Il télécharge les
mêmes fichiers, vérifie leurs empreintes et notre signature, puis construit le jeu sur votre PC pour le lancer avec
Proton/Wine. Pour toute question sur ce paquet, adressez-vous à ses mainteneurs.

### 🎬 La bande-annonce de 2005

<p align="center">
  <a href="https://www.youtube.com/watch?v=gzdhYxwh2Uc"><img src="docs/img/trailer.jpg" width="720" alt="Lire la bande-annonce de l'E3 2005 de Stargate SG-1: The Alliance sur YouTube"></a>
</p>
<p align="center">
  La bande-annonce de l'E3 2005, par JoWooD et Perception, sur YouTube. Voir aussi le <a href="https://www.youtube.com/watch?v=ZrCbDSjDTZ0">premier teaser</a> (mars 2005).<br>
  <sub>Certaines scènes peuvent différer de la version de décembre 2005.</sub>
</p>

#### 🎙️ Les coulisses du jeu

En août 2025, *Dial the Gate* (épisode 349) a reçu **Ben Lenzo**, PDG de Perception à l'époque, pour parler de
The Alliance : l'accord avec la MGM, l'histoire qu'il avait écrite, le nouvel ennemi Haaken, les capacités de chaque
membre de l'équipe, la coopération à quatre joueurs prévue, et ce qu'il est advenu du jeu, avec près d'une demi-heure
d'images du jeu.
▶ **[Voir l'interview sur YouTube](https://www.youtube.com/watch?v=raCHv9FzVNU)** (environ 2 h 08, en anglais).

### 🛸 À propos de ce prototype

C'est un **jeu inachevé** : un prototype Xbox de décembre 2005, jamais terminé ni publié. Nous restaurons et
corrigeons l'existant, sans rien ajouter de nouveau.

- **Le vrai SG-1 :** les voix des acteurs de la série, Richard Dean Anderson (O'Neill), Amanda Tapping (Carter),
  Michael Shanks (Daniel Jackson) et Christopher Judge (Teal'c), avec Carmen Argenziano dans le rôle de Jacob
  Carter, sous la direction de Peter DeLuise, réalisateur de la série. Le SGC est là aussi : même Walter est un
  personnage jouable en multijoueur.
- **L'action Stargate :** donnez des ordres à votre escouade, pilotez des véhicules et composez l'adresse des
  portes des étoiles sur les cartes multijoueur.
- **Jouable :** la campagne solo, de votre entraînement à Cheyenne Mountain jusqu'à la bataille finale :
  - une jungle de nuit, sur la piste du premier fragment de l'artefact ;
  - le sauvetage de SG-2 sur P8J-331 ;
  - une cité antique et ses catacombes, sur une piste donnée par les Reetou ;
  - Langara attaquée par Anubis, des marais jusqu'aux mines ;
  - le chantier naval d'Anubis dans le système de Lamoora ;
  - la base Tok'ra de P7C-103, avant l'attaque d'Anubis ;
  - la recherche de Grey, dans la forêt de cristaux où apparaît Oma Desala ;
  - la base lunaire de P4J-549 ;
  - l'évacuation du site Bêta ;
  - le SGC envahi par les Jaffa et les Super Soldats d'Anubis ;
  - l'assaut de Tartarus, la forteresse d'Anubis ;
  - et le vaisseau-mère des Haakens.

  La campagne se joue aussi en coopération, jusqu'à quatre joueurs. Et le multijoueur : DeathMatch, Team
  DeathMatch, Capture du drapeau et Last Man Standing, sur dix cartes.
- **Attendez-vous à des défauts :** certaines surfaces sont blanches ou grises faute de texture dans les données de
  2005 ; quelques sons et icônes d'interface manquent ; les bouches ne bougent que dans certains dialogues ;
  certaines fonctions n'ont jamais été faites (écran partagé, la page *Extras*) et sont masquées ; la Capture du drapeau
  avec bots est rudimentaire.
- **L'histoire peut manquer de cohérence :** sept missions ne sont pas dans la version (la première, *Replicator
  Attack* à bord du vaisseau de Thor, a été coupée) : l'histoire saute d'une mission à l'autre, et certaines scènes
  enregistrées ne sont jamais jouées.

Voir [KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md#français) et le [CHANGELOG](CHANGELOG.md) (en anglais).

### ✨ Ce qu'apporte Redial

Quelques points forts (le [CHANGELOG](CHANGELOG.md), en anglais, donne la liste complète) :

**🔧 Nouveau dans la v0.2.3 : corrections**
- Base Tok'ra (mission 13, partie 3, M13C) : le Jaffa derrière le mur de cristal pouvait manquer le signal de Jacob, et le mur restait fermé pendant que Jacob attendait ; corrigé.
- En ligne : la 0.2.3 et la 0.2.2 ne peuvent pas jouer ensemble ; les serveurs officiels passent en v0.2.3. Si le jeu ne propose pas la mise à jour, téléchargez la v0.2.3 sur la [page Releases](https://github.com/Stargate-Redial/alliance-redial/releases/latest) et lancez son **Stargate Redial Setup.exe** sur votre installation (vos réglages et vos sauvegardes sont gardés).

**🔧 Nouveau dans la v0.2.2 : corrections**
- Mission 10 (M10D) : les portes de l'entrée de la mine s'ouvrent de nouveau après la mort du Goa'uld, même si l'on a passé la cinématique de l'entrée de la mine.
- Nouveau : le DHD s'allume pendant la composition, une touche par chevron, puis le dôme rouge au verrouillage (tous les modes, en ligne aussi).
- Les joueurs qui rejoignent une partie en réseau ont le bloom, la lueur émissive, la profondeur de champ de la lunette et le flou de la pause ; le bloom est plus léger pour tous.
- Multijoueur : ramasser une arme que vous avez déjà recharge ses munitions au lieu de vous en donner une seconde.
- En ligne : tout le monde entend le DHD, les chevrons, le kawoosh et la porte ouverte ; les tirs ennemis ne sont plus dessinés deux fois.
- Les tirs de l'IA (ennemis, équipiers, bots) s'entendent dans tout le combat.
- En ligne : le serveur maître OpenSpy, fermé, n'est plus listé.
- Discord affiche désormais « Stargate SG-1 The Alliance » pendant que vous jouez (menus, mission de la campagne, coop, multijoueur) au lieu d'Unreal Tournament 2004. Pour le désactiver : `DiscordPresence=False` sous `[SGRedial.Launcher]` dans `SGAlliance\System\SGAlliance.ini`.
- En ligne : la 0.2.2 et la 0.2.1 ne peuvent pas jouer ensemble ; les serveurs officiels passent en v0.2.2. Si le jeu ne propose pas la mise à jour, téléchargez la v0.2.2 sur la [page Releases](https://github.com/Stargate-Redial/alliance-redial/releases/latest) et lancez son **Stargate Redial Setup.exe** sur votre installation (vos réglages et vos sauvegardes sont gardés).

**🔧 Nouveau dans la v0.2.1 : corrections**
- Les téléchargements de l'installeur marchent de nouveau sur tous les PC (certains PC sous Windows fraîchement
  installé s'arrêtaient au premier téléchargement sur « CERTIFICATE_VERIFY_FAILED »).
- Un message clair, avec le lien de l'installeur complet d'OldUnreal, quand le dossier UT2004 choisi ne contient que
  le patch OldUnreal.
- Mission 4 (M04A, Vantage Point 2) : on peut de nouveau abattre au fusil de précision les servants des canons
  depuis le couloir du bunker, et les canons et leurs servants ne disparaissent plus quand on recharge le point de
  sauvegarde.
- Mission 4 (M04A) : l'embuscade des Jaffa au bout du couloir du bunker peut toujours être terminée ; la porte de
  sortie s'ouvre.
- En ligne : la 0.2.1 et la 0.2.0 ne peuvent pas jouer ensemble ; les serveurs officiels passent en v0.2.1. Si le jeu
  ne propose pas la mise à jour, téléchargez la v0.2.1 sur la
  [page Releases](https://github.com/Stargate-Redial/alliance-redial/releases/latest) et lancez son
  **Stargate Redial Setup.exe** sur votre installation (vos réglages et vos sauvegardes sont gardés).

**🤝 Nouveau dans la v0.2.0 : la mise à jour coop**
- **Campagne en coopération jusqu'à quatre joueurs** (pas dans le jeu de 2005 : Perception la prévoyait et n'en a
  laissé qu'un début inachevé) : menu principal → **Coop** → *Héberger une partie* (n'importe quelle mission de
  l'histoire, la difficulté, réseau local ou Internet, un mot de passe facultatif) ou *Rejoindre*. Un joueur par
  membre de SG-1, l'IA joue les membres libres ; rejoignez à tout moment en prenant un membre joué par l'IA, là où il
  se trouve. La page pour rejoindre indique qui dirige l'équipe et ne propose que les membres libres.
- **L'histoire ensemble** : tout le monde voit les cinématiques et les interludes en même temps et seul le chef
  d'équipe les passe ; n'importe quel joueur peut pirater, déchiffrer, poser le C4 et utiliser le DHD ; tout le monde
  peut être relevé, par un joueur ou un équipier IA, et l'équipe ne repart du dernier point de sauvegarde que quand
  tous les joueurs sont à terre. Les véhicules emmènent jusqu'à quatre joueurs, qui montent et descendent librement.
  À la fin, une page *Campagne terminée* montre le bilan de l'équipe.
- Chaque joueur lit la page Infos de mission à son rythme, et un joueur qui arrive en cours de partie la reçoit avec
  les objectifs en cours ; l'annonce du point de sauvegarde s'affiche sur chaque écran ; tout le monde lit une ligne
  de discussion quand un joueur arrive ou part ; l'hôte apprend une fois qu'il passe les cinématiques et relance ou
  change la carte depuis le menu Échap ; en M20A et M20B une aide indique où lancer le piratage de Carter.
- **Tout ce que l'histoire fait bouger bouge pour chaque joueur** : vaisseaux, avions, train, grilles, portes des
  capsules, mouvements de caméra des cinématiques et Hummvee conduits par une scène bougent de façon fluide sur chaque
  écran ; les canons ennemis visent les joueurs, et les armes fixes et celles des véhicules tournent pour tous ;
  votre membre ne vous est plus pris pour aller quelque part (vous y allez, l'histoire vous attend ou continue dès
  qu'un coéquipier y arrive) ; les joueurs qui arrivent voient tous les effets et objets placés.
- **La coop ressemble au solo, à l'image comme au son** : la musique de la mission, les chevrons et l'iris de la
  porte, les feux, les explosions, les capsules de Haaken, les panneaux d'alarme, les changements de brouillard et vos
  mains à la première personne s'entendent et s'affichent pour chaque joueur, et les messages arrivent dans la langue
  de chaque joueur. Sur un serveur, les objets mobiles bougent quand on leur tire dessus, et les secousses de la vue
  atteignent chaque joueur (coop et multijoueur).
- **La page Composition de SG-1 avant le départ** : la case *Attendre les joueurs* de la page d'hébergement (cochée
  par défaut) retient la partie sur une page à quatre cartes (O'Neill, Carter, Jackson, Teal'c), chacune avec son
  portrait et le nom de son joueur, ou « IA » ; on y discute par écrit ou à la voix, et le chef clique sur *Lancer*
  quand il le veut, seul s'il le souhaite. Décochée, la partie démarre tout de suite.
- **Tab** affiche la page d'escouade (portraits, joueur ou IA, état, ennemis tués, relevés, ping, voix) : un clic sur
  la ligne d'un joueur coupe sa voix, et la vue ne tourne jamais tant que la page est affichée. Viser un personnage
  affiche son nom, et le nom de chaque coéquipier s'affiche au-dessus de lui. L'hôte peut relancer ou changer la
  carte depuis le menu pause.
- **Chat vocal** en coop et en multijoueur (pas dans le jeu de 2005) : N maintenu pour parler, M maintenu pour parler
  à tous.
- **Héberger depuis le jeu, avec la voix** : *Héberger* lance un serveur caché sur votre PC, pour que l'hôte parle et
  entende lui aussi. **Mots de passe** facultatifs sur chaque page d'hébergement, retenus pour chaque serveur ; les
  parties verrouillées sont signalées dans la liste des serveurs.
- **Le serveur coop officiel** « Stargate Redial - Co-op » : la campagne depuis M02A jusqu'à quatre joueurs, avec le
  nombre de joueurs à jour dans la liste. Quand il était vide, le premier joueur a la page Composition de SG-1 et
  peut lancer seul ; le joueur présent depuis le plus longtemps dirige l'équipe (il en est averti) et le reste après
  un changement de carte ou une reprise, jusqu'à ce qu'il parte ; le serveur revient à M02A quand le dernier joueur
  part.
- **Envoyer le rapport** : quand une installation ou une mise à jour échoue, le rapport peut partir directement à
  l'équipe Stargate Redial, seulement après avoir coché la case d'accord (voir [NOTICE](NOTICE.md)).
- **Réessayer et Continuer après un point de sauvegarde** (solo et coop) : un point de sauvegarde pris au milieu d'un
  script du niveau n'en perd plus la suite : en M10D les portes des mines s'ouvrent de nouveau après Réessayer, et en
  M20C l'équipe n'est plus renvoyée à son point d'arrivée. La même correction couvre des points de sauvegarde de
  M10A, M15E, M16B, M16D, M20B, M21A, M21B et M21D.
- **Corrections pour tous** : le jeu ne se ferme plus en M12E après la cinématique de la fonderie, quand un cristal de
  capsule se brise en M21B ou M21D (la dernière mission peut être terminée), ni à certains changements de niveau ; le
  convoi de M16F part toujours ; Carter continue jusqu'à la salle de contrôle en M20A ; passer l'ouverture de M15A ne
  laisse plus de Jaffa bloqué derrière le champ de force ; les cibles du stand de tir de M00 sont de nouveau
  visibles ; l'annonce du point de sauvegarde ne disparaît plus quand une cinématique suit ; la touche de la console
  (² en AZERTY) ouvre aussi la console dans les menus ; une partie ne démarre plus en spectateur après un clic sur
  le bouton *Spectate* d'UT2004.
- Les **anneaux de transport** se déplacent de façon fluide (leur animation était saccadée), en solo et en
  coop.
- **Petits changements** (pas dans le jeu de 2005) : la salle de la porte de M15A est éclairée (l'éclairage de la
  plupart de ses modèles n'avait jamais été calculé dans la carte de 2005 : la porte et sa rampe étaient presque
  noires), les champs de force montrent la texture de bouclier goa'uld du jeu (la plupart étaient invisibles), les
  noms de l'équipe sont écrits normalement dans le HUD, plus en capitales, et les armes jaffas lâchées reposent au sol
  et restent 90 secondes dans la campagne.
- **Relecteurs allemands recherchés** : environ 220 textes allemands de cette version sont des premiers jets ;
  demandez le tableau de traduction sur [Discord](https://discord.gg/SgHPP4mZyB).

**🎨 v0.1.9 : la mise à jour graphique**
- **Textures HD facultatives, 2K ou 4K** (pas dans le jeu de 2005) : les textures de 2005 agrandies, pour un décor,
  des personnages, des armes, des véhicules et une interface plus nets. Elles sont publiées dans un dépôt séparé,
  [alliance-redial-hd](https://github.com/Stargate-Redial/alliance-redial-hd), et téléchargées seulement si vous les choisissez :
  la HD 2K est le choix par défaut de l'installeur (environ 1,2 Go à télécharger, 3 Go sur le disque), la HD 4K
  ajoute des textures quatre fois plus grandes pour les objets vus de près (1,5 Go de plus, 5,8 Go sur le disque),
  Originales ne télécharge rien. Changez de niveau à tout moment sans réinstaller (Options → Vidéo → Textures HD, ou
  *Changer seulement les textures* dans la fenêtre de l'installeur) : seuls les fichiers qui vous manquent sont
  téléchargés, et les corrections des fichiers HD arrivent d'elles-mêmes au lancement du jeu. En ligne, joueurs avec
  et sans textures HD jouent ensemble.
- **Une interface nette** avec les textures HD : HUD, menus, portraits, écrans de chargement et polices, à leur taille
  de 2005.
- **Préréglages Graphics Quality** Low / Medium / High / Extra (Custom dès qu'un réglage change) en haut d'Options →
  Vidéo, et une ligne **Grass** pour la mission 2 (Off / Near / Medium / Everywhere, sans réinstaller ; l'herbe
  préparée suit maintenant le réglage de la végétation).
- **Nos propres effets Direct3D 9** (pas dans le jeu de 2005) : anticrénelage (Auto : MSAA 4x avec des bords d'herbe
  lisses quand la carte graphique le permet, sinon notre lissage Post), netteté, occlusion ambiante (préréglage
  Extra) et éclairage par pixel des personnages, des armes et des véhicules avec leurs cartes de normales de 2005.
  L'installeur place notre `d3d9.dll` dans le dossier `System` de UT2004 (inactif hors de Stargate Redial) ; un
  `d3d9.dll` d'un autre outil (ReShade, dgVoodoo...) est gardé sous le nom `d3d9_sgaa_next.dll` et continue de
  fonctionner ; la désinstallation le remet en place.
- **Flou de mouvement** en option, avec un curseur d'intensité, désactivé par défaut (pas dans le jeu de 2005).
- **Une seule page Vidéo**, qui défile (molette, barre de défilement, touches, manette), avec une section Effets.

**🧩 Le jeu de 2005, restauré et corrigé**
- Last Man Standing est de retour dans la liste des modes multijoueur.
- Environ 150 répliques enregistrées que le jeu de 2005 ne jouait jamais reviennent dans les échanges de l'équipe.
- La synchro labiale de l'équipe SG-1 joue dans toutes les missions, alors que la version de 2005 ne l'avait que
  dans quelques-unes.
- Les codes de triche fonctionnent depuis la console en solo ([docs/CHEATS.md](docs/CHEATS.md#français)).
- Des fonctions de menu et d'interface laissées de côté sont de retour, comme les Options depuis le menu pause et l'affichage des jumelles.
- Le briefing de chaque chapitre (lieu, heure locale, objectif) s'affiche dans la sélection de chapitre.
- Les écrans de chargement utilisent l'image de chargement du jeu, comme la version PC de Perception, au lieu du
  schéma de la manette Xbox.
- Les personnages bougent de nouveau comme en 2005 : la pose du torse propre à chaque arme, les gestes d'attente,
  l'accroupi sur les jambes, les sauts et les réceptions, aussi pour les autres joueurs en ligne. Les personnages ne
  glissent plus debout avant de se mettre à marcher.
- Les personnages immobiles ne font plus de bruits de pas qui tenaient les ennemis en alerte : dans M13C, les Jaffas
  font sauter le mur de cristal après le « Incoming » de Carter, comme en 2005.
- Les corps sont de nouveau projetés par le coup qui les tue (renversés en arrière par une décharge de lance,
  repoussés par une rafale ou une grenade) au lieu de s'effondrer sur place.
- Tirer sur un corps le fait de nouveau bouger (une rafale le traîne, une décharge de lance le repousse), et un
  ennemi tué par la Main de lumière s'élève, lumineux, avant de disparaître au lieu de s'enfoncer dans le sol.
- Les corps ne glissent plus le long des pentes douces (frottement des corps relevé par rapport à 2005) ; ils
  roulent toujours le long des pentes raides.
- Correction d'un plantage en multijoueur quand une décharge de Zat touche un personnage au moment où il meurt.
- Listes de serveurs : une colonne Version indique la version de chaque serveur (ceux d'une autre version sont grisés), et la ligne
  sous la liste donne le nom complet du serveur pointé et la version qu'il demande. La colonne Joueurs compte aussi les bots (« 0+6/16 »).
- Aussi, sur le site (pas un changement du jeu) : un navigateur de serveurs en ligne sur Stargate Database montre
  les serveurs Redial ouverts, leur version, leur carte et leurs joueurs, et permet de copier l'adresse pour les
  rejoindre : https://stargatedatabase.link/fr/jeux/alliance/serveurs/
- La mission 10 (les mines) peut être terminée : le Super Soldat suit Teal'c sur la corniche servant d'appât au lieu
  de rester immobile après le dialogue.
- Trois autres blocages de la campagne corrigés : deux cinématiques à la fois en M12D ne laissent plus un écran noir,
  et le C4 posé trop tôt en M17D ou le dernier capitaine jaffa tué avant l'arrivée de Jacob en M13C ne bloquent plus
  le niveau.
- M13B (le hangar tok'ra) : si vous courez devant Jacob, il revient vous chercher au bout de 20 secondes au lieu de
  vous attendre pour toujours à l'entrée ; suivez-le et la mission continue. Reprendre au point de contrôle de M13B
  ou de M13C, ou de début de M19B, M19C ou M19D, ne bloque plus non plus ces missions, et « Réessayer » ou « Continuer » depuis la sauvegarde de début
  de niveau d'une mission (« Level start », faite à l'arrivée depuis la carte précédente) relance maintenant le
  niveau comme à l'arrivée (en M13C, vous ne restez plus figé).
- La frappe chargée de la lance de Teal'c ne vous laisse plus bloqué en l'air, un plantage pendant le combat au SGC
  de M17A est corrigé, et le stand de tir de M00 explique comment donner l'ordre de tir à l'équipe (un ordre donné
  pendant les explications de la doctoresse compte maintenant).
- Les personnages marchent de nouveau avec leur animation de marche au lieu de glisser en courant, et les petits
  sauts sur une marche ne ressemblent plus à des sauts.
- Les ordres Tenir la position (H) et Suivre (G), terminés en 2005 mais jamais reliés à une touche, ont maintenant
  leurs touches.
- Les coups de mêlée s'affichent de nouveau à la troisième personne, pour chaque personnage et chaque arme (aussi
  pour les autres joueurs en ligne), et le missile du Stinger s'arrête là où il touche au lieu de continuer sa route.
- Le Zat ne se bloque plus après un clic droit, et le balancement de la marche retrouve sa force de 2005.
- Lance en vue à la première personne : la main droite de Teal'c et des membres du SG-1 tient de nouveau la lance.
- M02D : le Semektet est de nouveau pilotable : il ne tourne plus en rond, son équipage est caché, un engin vide se gare au lieu de dériver ou de vous écraser, et en sortir ramène l'équipe.
- Le texte de débogage des véhicules (chiffres de physique affichés sur les véhicules) n'apparaît plus qu'avec la commande de débogage.
- Les servants de canon et de tourelle peuvent de nouveau être touchés (M04A et la tourelle de M16F), et leurs objectifs se terminent ; la lance de Teal'c ne traverse plus le toit du Hummvee.
- M07C : passer la cinématique d'introduction trop tôt n'ouvre plus tout seul le mur de l'énigme.
- Les icônes d'éditeur (marqueurs de musique, d'objectif et de son de véhicule) sont cachées dans le jeu.
- La page Mission Info de 2005 s'ouvre toute seule à la première arrivée dans une mission.
- Des douilles sortent des armes Tau'ri (P90, pistolet, fusil à pompe), comme en 2005 (celles du P90 tombent maintenant vers le bas, voir plus bas).
- Les roues du Hummvee tournent et touchent le sol pendant les trajets scriptés.
- Les personnages tués finissent toujours allongés ; aucun ne reste figé debout sur un rebord.
- Les changements de niveau ne font plus planter le jeu au hasard (signalé sur GitHub) : après un dialogue, le jeu pouvait libérer un objet de script que le nettoyage du changement de carte lisait encore, ce qui faisait planter en quittant un niveau ou en chargeant un point de contrôle (vu entre M02D et M04A). 56 des 73 cartes ont de tels dialogues.
- Mission 10 : le vaisseau-mère d'Anubis n'est plus coupé dans le ciel (la limite de vue lointaine d'UT2004 le tranchait ; les cartes portent maintenant une copie lointaine), le canon à lance n'affiche plus la tête de Teal'c à la première personne, et la visée du canon ne fait plus un tour complet.
- Mission 10 : le canon à lance abat de nouveau l'Al'kesh ; visé haut, il tirait ses décharges en arrière, sur Teal'c, au lieu de les envoyer vers le vaisseau.
- La page Mission Info de 2005 : les longs objectifs passent à la ligne au lieu de déborder, la page qui s'ouvre toute seule au début d'une mission affiche une invite Continue (Entrée, Utiliser, Échap, un clic ou A à la manette), elle s'ouvre une fois que vous avez la main, et l'onglet Briefing est caché quand il est vide.
- Les chevrons de la Porte des étoiles s'allument un par un pendant la composition, dans l'ordre de la série (premier verrou en haut à droite, celui du haut en dernier), avec une lueur sur le chevron et sa lampe, sur toutes les portes (aussi celle derrière le menu principal). La texture de lueur est fabriquée sur votre PC à l'installation à partir de votre propre copie du jeu ; rien du jeu n'est distribué.
- Les manettes de type Xbox marchent d'office : la manette est activée au démarrage du jeu, RT tire et LT déclenche le tir secondaire (quelle que soit la façon dont Windows signale les gâchettes), et les boutons ne se répètent plus tout seuls à l'ouverture d'un menu.
- Manette et clavier/souris marchent côte à côte : les invites de boutons à l'écran suivent le dernier périphérique utilisé.
- Les menus se jouent entièrement à la manette : stick gauche et croix pour bouger, A valide, B retour, Start pause, et les pages OUI/NON se parcourent à gauche et à droite.
- Les ordres d'équipe à la manette comme sur la Xbox de 2005 : maintenez RB, choisissez un équipier à la croix ou au stick gauche, relâchez sur la cible. Une ligne d'aide l'explique (clavier : maintenez X et utilisez la molette), et CLEAR ORDER n'est plus coupé au bord de l'écran.
- Options, Controls, Controller : Off / On / Detect (restart). Une manette allumée après le lancement du jeu n'est pas vue avant un redémarrage ; Detect relance le jeu pour la trouver.
- L'option d'installation --gamepad on|off enregistre maintenant aussi votre choix : la détection du jeu au démarrage ne rallume plus la manette après --gamepad off.
- En ligne : corrige le message « Ce serveur utilise une autre version de Stargate Redial » quand on rejoint les serveurs officiels après la mise à jour en 0.1.5. Les paquets du jeu sont maintenant compilés avec une configuration fixe : chaque installation correspond aux serveurs, quels que soient vos réglages d'UT2004. Mettez à jour et vous pouvez rejouer en ligne ; les serveurs officiels passent en v0.1.6.
- Les interludes et briefings entre les missions s'entendent dans la campagne : environ une demi-heure
  d'enregistrements de 2005 qu'aucune carte de 2005 ne joue, sur l'image de chargement de 2005 avec le nom et le
  portrait de celui qui parle, et sous-titrés (sous-titres écrits par le projet à partir des enregistrements,
  inclus). *New Game* commence par le prologue et la dernière mission finit par sa coda.
- Dans les intermèdes, Thor, Walter et le Gris affichent leur portrait de 2005 à côté de leur nom, comme l'équipe SG-1.
- Des modèles détaillés de 2005 qu'aucune carte n'utilisait remplacent maintenant les modèles simplifiés dans 28
  cartes (missions 10, 13 et 16, les scènes du SGC et cinq cartes multijoueur), avec les mêmes collisions : tuyaux et
  rambardes arrondis, vraies marches, machines rivetées, textures du SGC plus nettes. Les cartes multijoueur changent
  aussi : serveurs et joueurs ont besoin de la même version.
- Les restes de la mission 16 ont disparu : le planeur de la mort suspendu dans le ciel de M16C, les pins à moitié
  en l'air sur ses collines, et la caisse qui flottait au-dessus de la tente du camp de M16E.
- Les cinématiques gardent leurs bandes noires avec le bloom, les points de contrôle affichent « Checkpoint Saved »
  comme en 2005, et la lance montre ses arcs crépitants à la première personne pendant qu'elle se charge.
- Les murs et caisses destructibles sont éclairés comme en 2005 : le mur destructible de M17B ne brille plus en
  jaune vif et les caisses de M18A ne deviennent plus noires (les lumières d'appoint des personnages les
  atteignaient).
- Le filet de camouflage sur le toit du Hummvee est de retour : il s'affichait comme une simple grille grise.

**🛠️ Changements absents du jeu de 2005**
- Chaque personnage qui parle dans les intermèdes a un portrait (pas dans le jeu de 2005) : le général Hammond, Jacob
  Carter, Jonas Quinn, Oma Desala, Shifu, le sergent Siler, Anubis et le Premier Prime d'Anubis affichent une image
  de la série à côté de leur nom, cadrée comme les portraits de l'équipe SG-1 de 2005 (© MGM, crédits dans les
  mentions légales).
- L'horizon des événements est rond (pas dans le jeu de 2005). Dans les données de 2005, l'horizon est un ovale debout qui déborde sur l'anneau intérieur en haut et en bas de la porte ; c'est maintenant un cercle qui épouse l'ouverture.
- L'anneau de symboles de la porte est avancé (pas dans le jeu de 2005). Dans les données de 2005, l'anneau est enfoncé de 33 à 38 unités, derrière l'horizon ; il est avancé de 33 unités pour que les symboles se voient.
- Le sang (option DÉSACTIVÉE par défaut). Options, Video, Blood : flaques de sang sous les corps et éclaboussures sur les murs et le sol là où un personnage est touché. Le jet de sang d'un impact sur la chair, qui ressemblait à une fontaine, est aussi atténué (pas dans le jeu de 2005).
- Une main sur le Zat à la première personne (pas dans le jeu de 2005, où le Zat n'a pas de main). La main tient la poignée et se pose sur le modèle sans le traverser. Les Goa'uld utilisent le jeu de mains des Jaffas pour leur main sur l'arme.
- Des douilles sortent aussi des emplacements de M60 (M16A, M16B, M16G) et de la mitrailleuse gatling du Hummvee (pas dans le jeu de 2005).
- Les douilles du P90 tombent vers le bas, par le dessous de l'arme comme sur le vrai P90 (pas dans le jeu de 2005, où elles partaient vers le haut et la droite).
- Les corps et les traces de combat restent plus longtemps : en solo, un corps reste 120 secondes avant de pouvoir disparaître (2005 : 30), et les impacts de balles, traces d'explosion et flaques de sang restent 60 secondes, même quand on détourne le regard (2005 : 5 secondes, effacés une seconde après avoir quitté l'écran) ; 150 au plus en même temps (pas dans le jeu de 2005).
- Comme dans la vidéo de la version PC : de l'herbe à hauteur de genou sur les cartes de jungle de la mission 02, le
  faisceau de lumière des lampadaires jaffas de ces cartes, des anneaux de transport en métal sombre mat et les lames
  lumineuses du bouclier d'énergie Haaken, et des étincelles quand les balles touchent une grille métallique ou l'armure
  des Jaffas, des Haakens et des Kulls (l'armure touchée sonne aussi comme du métal au lieu de saigner).
- Mission 07 B : la tour du palais reste visible sur le chemin du palais au lieu de disparaître puis de réapparaître.

**🖥️ Pensé pour le PC**
- Souris et clavier, ou manette Xbox avec la disposition d'origine de 2005.
- Toutes les résolutions jusqu'à la 4K, champ de vision adapté au grand écran, sauvegarde rapide (F5) et chargement rapide (F9).
- Des menus utilisables à la souris, avec de vrais boutons sur chaque page, et des graphismes au maximum par défaut.
- De meilleurs graphismes qu'en 2005 : des ombres de personnages et de véhicules plus nettes, des ciels plus lisses, un
  bloom corrigé et plus propre, le retour des arcs électriques du Zat'nik'tel et du disrupteur Kull, et un décor qui ne
  clignote plus. Direct3D 9 est le moteur par défaut ; Direct3D 11 est proposé en option expérimentale, avec anticrénelage.
- Des ombres en temps réel que la version de 2005 n'avait pas : les arbres, rochers, statues, murs et autres éléments
  du décor extérieur projettent leur forme au sol, et chaque personnage a son ombre. La lueur émissive coupée sur Xbox
  revient sur les lumières et les consoles, les vitres éclatent de nouveau, et une profondeur de champ en option floute
  le décor autour de la cible de votre lunette.
- Distance d'affichage et ombres au maximum : le décor n'apparaît plus à quelques pas devant vous, l'herbe de la
  mission 02 pousse partout jusqu'au brouillard (préparée par l'installeur, en option), les ombres des arbres et du décor portent à environ 300 mètres
  (les quarante plus proches de chaque sorte) et apparaissent en fondu au loin au lieu de surgir, les ombres des
  personnages et des véhicules portent à 76 et 95 mètres, et le brouillard ne change plus d'un coup dans quelques
  recoins des cartes.
- Un préréglage clavier QWERTZ (claviers allemands, autrichiens, suisses et de la plupart de l'Europe centrale) en
  plus de QWERTY et AZERTY : se mettre à couvert est sur Y, à côté de X, et le chat d'équipe sur Z. Une nouvelle
  installation le choisit d'après la disposition du clavier Windows ; une installation existante garde ses touches
  (choisissez QWERTZ dans Options → Controls → Keyboard Layout, ou dans l'installeur).
- Une image de chargement plus nette en plein écran : l'installeur fabrique sur votre PC une copie 4 fois plus grande
  de l'image de 2005.
- Le panneau d'arme affiche le chargeur et la réserve (par exemple 30 / 250), et les personnages ne s'enfoncent plus
  dans certains sols.
- Des éléments provisoires de 2005 corrigés : plus de bras en trop autour du C4 en vue subjective, une icône grise
  pour le ruban au lieu du violet, de vrais modèles pour le ruban, la grenade et le C4 au lieu d'un P90, la lampe
  (L) sur tous les P90 de la campagne, et plus de bandeau « PLACE-HOLDER » sur les cinématiques inachevées.
- Des menus plus simples : des listes déroulantes lisibles, une proposition de redémarrage pour les réglages qui en ont
  besoin, et une liste des chapitres où un clic affiche le briefing et Start lance la mission.
- La pause arrête aussi les dialogues et la musique, et la règle d'une arme par emplacement de la campagne fonctionne de
  nouveau.
- Son propre nom et sa propre icône dans la barre des tâches, avec des raccourcis sur le bureau et dans le menu Démarrer.
- Discord affiche « Stargate SG-1 The Alliance » pendant que vous jouez (menus, mission de la campagne, coop,
  multijoueur), et non plus Unreal Tournament 2004. Pour le désactiver, ajoutez `DiscordPresence=False` sous
  `[SGRedial.Launcher]` dans `SGAlliance\System\SGAlliance.ini`.

**🌐 En ligne**
- **Des serveurs officiels en ligne 24 h/24** (Deathmatch, Team Deathmatch, Last Man Standing), avec des bots pour
  qu'il y ait toujours une partie en cours : *Multi-Player → Internet → Find Match*.
- **Le serveur coop officiel** « Stargate Redial - Co-op » : la campagne depuis M02A jusqu'à quatre joueurs, dans la
  liste Internet : *Coop → Rejoindre via Internet*.
- Parties Internet et en réseau local, et serveurs dédiés pour Windows et Linux.
- Des bots dans tous les modes multijoueur, et des bots loyaux : ils tirent à la cadence d'un joueur, et les coups de
  Zat, de grenade à choc et de ruban les touchent aussi.
- Un pack d'armes par camp, et un choix de *Change Character* en cours de partie.
- Le Zat'nik'tel et la grenade à choc doivent toucher deux fois pour tuer en multijoueur : le premier coup vous
  ralentit de moitié pendant 5 secondes, mais vous pouvez toujours tirer, et un second coup dans ce délai tue (en 2005,
  un seul coup de Zat tuait). Le ruban vous ralentit de la même façon au lieu de vous projeter, et un bouclier
  personnel chargé vous protège du ralentissement. Plus rien ne vous renverse en multijoueur : grenades, C4, Stinger
  et coups de lance ne font que leurs dégâts (les explosions vous poussent toujours comme dans UT2004, mais vous
  gardez le contrôle). La grenade à choc ne touche plus votre équipe ni à travers les murs, et l'invisibilité marche
  en ligne pour tous les joueurs, pas seulement pour l'hôte.
- Un menu vocal rapide (V) avec la voix d'origine de 2005 de chaque personnage, et un chat texte que les serveurs peuvent relayer vers Discord.
- **Chat vocal** (pas dans le jeu de 2005) : N maintenu pour parler, M pour parler à tous ; coupez la voix d'un joueur
  depuis le menu pause ou, en coop, d'un clic sur la page d'escouade (Tab). *Héberger* lance un serveur caché sur
  votre PC pour que l'hôte ait aussi la voix, et chaque page d'hébergement accepte un mot de passe facultatif.
- L'horizon des événements de la porte s'ouvre dans son anneau sur chaque PC, plus d'arcs de Zat à travers les murs,
  les sons de victimes et d'objectifs arrivent à l'heure, vous voyez les autres joueurs recharger, et viser un joueur
  affiche son nom.
- Vous réapparaissez avec l'arme principale de votre pack en main et toutes ses armes listées d'emblée. Les traçantes
  des autres joueurs arrivent sur votre écran, le flash de la grenade à choc n'inonde plus les pièces à travers les
  murs, chaque personnage tient son arme (Tok'ra compris), et les noms du Team Deathmatch ont la couleur de leur
  équipe.
- Le P90 du pack Assault s'affiche maintenant dans vos mains en ligne, avec ses traçantes.
- En ligne, le menu des armes liste toutes vos armes après une réapparition (le Zat pouvait manquer), et le % de
  charge de la lance Goa'uld revient à 0 après chaque tir.
- En ligne, vous voyez maintenant les autres joueurs réagir quand ils sont touchés, ce que le jeu de 2005 ne
  montrait que sur le serveur.
- Last Man Standing : les bots viennent vous chercher (mais jamais tous à la fois), un joueur qui rejoint une manche
  de bots la relance, et une manche s'arrête dès qu'il ne reste qu'un joueur. Les bots attendent le passage des
  trains de Langara, et le lance-missiles posé sur le train roule maintenant avec lui pour tout le monde.
- Des bots plus malins dans tous les modes : ils ne sautent plus dans le vide depuis le train kelownien, ne se font
  plus sauter avec une grenade lancée contre un mur tout proche ou une décharge de lance à bout portant, foncent sur
  un ennemi hors de portée au lieu de le canarder d'un pont à l'autre du Ha'tak, ne se poursuivent plus à travers les
  anneaux, et n'esquivent plus une grenade en se jetant sur la voie de Langara devant un train.
- Plus de plantage sur l'écran de chargement quand un serveur change de carte à la fin d'une partie (le joueur
  sortait alors du serveur).
- Les bots partent à la recherche des autres joueurs sur les grandes cartes (Deathmatch et Team Deathmatch) au
  lieu d'errer après les objets, et un bot coincé en haut d'une échelle la lâche.
- Les parties en équipe avec des bots ont des équipes égales : le Team Deathmatch de Subterranean se joue à 3
  contre 3 au lieu de 4 contre 3.
- Les sons perdus en ligne s'entendent sur chaque PC : les tirs en rafale des autres joueurs et des bots, les impacts
  de Zat, les explosions de grenade et votre propre tir de lance. Les impacts de balles des autres joueurs se voient
  et s'entendent maintenant chez vous, et le jeu mélange 128 sons à la fois par défaut (avec 32, les combats chargés
  perdaient des sons).

**⚙️ Simple au quotidien**
- **Français et allemand** : menus, HUD, sous-titres, objectifs, briefings et titres des interludes en français ou en
  allemand (les voix restent en anglais). Premières versions, ouvertes à la relecture par la communauté. Une nouvelle installation suit
  la langue de Windows ; Options → Language la change. En ligne, les messages du jeu s'affichent dans la langue
  de chacun.
- Mises à jour automatiques en un clic, avec vos réglages et vos sauvegardes conservés. La fenêtre de mise à jour
  montre vos options (herbe, textures HD, clavier, manette) avec vos choix précédents, et une mise à jour ne supprime
  plus l'herbe préparée de la mission 2.
- Votre progression solo d'un coup d'œil : un pourcentage dans le menu Solo, une coche sur chaque chapitre terminé,
  et la sélection de chapitre qui s'ouvre sur celui où vous en êtes.
- *Continue* aussi dans le menu Solo, et aucun profil à gérer : le jeu en crée un pour vous.
- Un premier lancement plus rapide : l'installeur prépare lui-même la liste des cartes du jeu, que le jeu ne
  construit donc plus sur l'écran du logo. Un UT2004 lancé depuis un autre dossier ne bloque plus l'installation.
- Un UT2004 incomplet est repéré avant le début de l'installation : l'installeur nomme tout de suite le fichier
  manquant au lieu d'échouer au bout de dix minutes.
- *Créer un rapport* quand une installation ou une mise à jour échoue : un zip sur votre Bureau avec les journaux et
  les informations de votre PC, à joindre à votre message (le créer n'envoie rien). Ou *Envoyer le rapport* :
  décrivez le problème, dites comment vous joindre, cochez la case d'accord, et il part directement à l'équipe
  Stargate Redial.

---

### 🔄 Mises à jour automatiques

- Lancer le jeu par son raccourci cherche une nouvelle version sur cette page GitHub : aucun compte, aucune donnée
  personnelle.
- Une fenêtre montre les nouveautés et met à jour en un clic ; le téléchargement est vérifié par signature.
- Vos réglages et vos sauvegardes sont conservés.
- Vous pouvez le désactiver dans l'installeur. Détails : [Mise à jour en détail](docs/GUIDE.md#mise-à-jour-en-détail).

### 💡 À savoir

- L'installeur n'est pas signé : SmartScreen peut vous avertir. Cliquez sur *Informations complémentaires*, puis
  *Exécuter quand même*.
- Le *Contrôle intelligent des applications* de Windows 11, s'il est activé, bloque les programmes non signés :
  l'installeur ne peut pas s'y exécuter.
- Prévoyez environ 10 Go d'espace libre (plus 3 Go pour les textures HD 2K, 6 Go pour la HD 4K) et une connexion
  Internet pendant l'installation.

Pour aller plus loin : [guide du joueur](docs/GUIDE.md#français) ·
[détails de l'installeur](docs/GUIDE.md#détails-de-linstalleur) (options, fichiers écrits, mise à jour,
désinstallation) · [problèmes connus](docs/KNOWN_ISSUES.md#français) · [triches](docs/CHEATS.md#français) ·
[serveurs dédiés](docs/SERVER.md#français) · [CHANGELOG](CHANGELOG.md) (en anglais)

---

### 🐞 Un problème ?

Ouvrez une [issue](https://github.com/Stargate-Redial/alliance-redial/issues) ou demandez sur
[Discord](https://discord.gg/SgHPP4mZyB). Indiquez la version, ce que vous avez fait et ce qui s'est passé, et
joignez `<UT2004>\System\UT2004.log` (voir [Signaler un problème](docs/GUIDE.md#signaler-un-problème)).

---

### 🗺️ Feuille de route (idées, sans promesse)

- **Traductions** : le français et l'allemand sont arrivés dans la v0.1.8 en premières versions ; la relecture par
  la communauté et d'autres langues sont les bienvenues. Germanophones : demandez sur
  [Discord](https://discord.gg/SgHPP4mZyB) le tableau de traduction, une feuille de calcul avec le texte anglais et le
  premier jet allemand côte à côte, à corriger et à nous renvoyer (environ 220 textes allemands de la v0.2.0 sont
  des premiers jets).
- **Réplicateurs** : la version de 2005 contient encore du code et des modèles de Réplicateurs inutilisés (le
  Réplicateur araignée, la reine, un Réplicateur jouable avec son propre HUD), issus d'une mission coupée. Nous
  regarderons s'il est possible de leur redonner vie.
- **Reetou** : la version de 2005 contient aussi le code des Reetou hostiles, des ennemis invisibles que seul le TER
  peut blesser, ainsi que les décors, les sons et la musique d'une mission coupée, « Reetou Infiltration ». Les
  Reetou que l'on croise dans la campagne sont des alliés. Nous regarderons si les hostiles peuvent eux aussi
  reprendre vie.
- **Créatures inutilisées** : des ptérodactyles (dont un « boss »), des scarabées et les Extrenites d'une mission
  coupée existent dans le code de 2005 mais n'apparaissent nulle part dans le jeu. Nous regarderons s'ils peuvent
  y trouver leur place.
- **Coop, la suite** : reprendre plus tard une campagne en coopération.
- **Disrupteur Kull en multijoueur** : dans la version de 2005, le disrupteur Kull (Disruptor MKI) n'existe que
  dans la campagne solo. Nous aimerions l'essayer en multijoueur, côté Tau'ri / Tok'ra, s'il trouve sa place dans
  l'équilibrage.
- **TER en multijoueur** : le TER (Transphase Eradication Rod) est une arme complète dans le code de 2005, mais
  aucune map ne la donne. Il a été réglé pour tuer des Reetou invisibles d'un seul tir, cinq tirs par seconde :
  il faudrait un vrai rééquilibrage avant de l'ajouter à un pack multijoueur.
- **Véhicules inutilisés** : la version de 2005 contient des véhicules qu'aucune map ne place : un blindé de
  transport (APC), un quad, une jeep, un aéroglisseur, un char à coussin d'air, le Warhawk, une grue à gravité et
  une console de tourelle Goa'uld. Leur code et leurs réglages sont là ; nous verrons lesquels pourraient rouler
  sur des maps multijoueur qui s'y prêtent.
- **Maps de la communauté** : un raccourci « éditeur de maps Stargate Redial » qui ouvre UnrealEd, l'éditeur
  fourni avec UT2004, avec Redial chargé, et un petit guide pour les mappeurs (quoi placer dans une map
  multijoueur, comment la partager). Les textures, modèles et sons du jeu sont déjà sur le PC de chaque joueur :
  une map de la communauté se partage donc en un seul fichier, sans aucun élément du jeu dedans.
- **Archives de l'histoire coupée** : un menu pour écouter les morceaux d'histoire que la version de 2005 contient
  mais ne joue jamais : les interludes entre les missions (environ 380 enregistrements de voix), les briefings
  audio, la fin avec Oma, Haaken et Thor, l'épilogue et d'autres répliques inutilisées, dans l'ordre de
  l'histoire, pour pouvoir suivre le récit en entier.
- **Succès** : une liste de succès à débloquer, dans la campagne (missions, niveaux de difficulté, secrets) et en
  multijoueur, enregistrés sur le PC du joueur.

### 🙏 Remerciements

- L'équipe **OldUnreal**, pour les patchs communautaires d'UT2004 et son installeur complet : sans eux, ce projet
  n'existerait pas. <https://www.oldunreal.com>
- **CVLT OF OSIRIS**, qui a extrait cette version Xbox et l'a publiée en 2019, et **Hidden Palace**, qui l'a
  documentée.
- **Perception**, qui a créé *The Alliance* sur l'Unreal Engine 2.5 d'**Epic Games**.
- **Gate Wanderers**, pour la traduction allemande, leurs serveurs et le paquet Arch Linux.
- **BlueAmulet**, **Kim2091** et **Helaman**, auteurs des modèles ESRGAN 1x-BC1-smooth2, 4x-UltraSharp et
  4xNomos8kSC, avec lesquels les textures HD facultatives ont été faites ([NOTICE.md](NOTICE.md)).

---

### ⚖️ Mentions légales

Stargate Redial est un projet de fans gratuit et non commercial de l'équipe Stargate Database, qui vise à préserver un prototype inédit. Il n'a
aucun lien avec MGM, Perception, JoWooD, Microsoft ou Epic Games, et aucune de ces sociétés ne l'a approuvé. Noms,
personnages et logos appartiennent à leurs propriétaires.

- **Ce que nous publions :** notre propre travail (installeur, outils, documents) et une image de titre créditée
  dans [NOTICE.md](NOTICE.md). L'installeur ne contient aucun fichier du jeu, rien qui en soit tiré. Cette page
  montre aussi une image de la bande-annonce de 2005 et des captures du jeu lancé avec Redial, à titre
  d'illustration uniquement.
- **Portraits des intermèdes :** les portraits du général Hammond, de Jacob Carter, Jonas Quinn, Oma Desala, Shifu,
  du sergent Siler, du docteur Fraiser, d'Anubis et du Premier Prime d'Anubis dans les intermèdes sont des images
  de la série télévisée *Stargate SG-1*, © MGM, utilisées dans ce projet de fans gratuit et non commercial ;
  retirées sur simple demande ([NOTICE.md](NOTICE.md)).
- **Textures HD facultatives :** les textures HD 2K et 4K sont des copies des textures de 2005, agrandies avec des
  modèles ESRGAN (crédits dans [NOTICE.md](NOTICE.md)). Elles sont publiées à part de ce dépôt, dans
  [alliance-redial-hd](https://github.com/Stargate-Redial/alliance-redial-hd), gratuites et réservées à un usage non commercial,
  téléchargées seulement si vous les choisissez, et retirées sur simple demande.
- **Ce qui reste chez vous :** l'installeur transforme *votre* copie de la publication de 2019 en un jeu PC sur
  *votre* PC. Les fichiers qu'il génère viennent du jeu : ne les mettez pas en ligne, ne les partagez pas, ne les
  incluez dans aucun paquet, ne les vendez pas, et ne laissez pas un serveur les distribuer (voir
  [docs/SERVER.md](docs/SERVER.md#français)).
- **Ayants droit :** pour une modification ou un retrait, ouvrez une issue ou contactez-nous sur Discord. Nous
  agirons rapidement.
- **Pas un avis juridique :** ce texte ne revendique aucun « usage équitable » dans aucun pays. Si vous
  redistribuez vous-même quelque chose, c'est sous votre responsabilité.

### 📜 Licence

Utilisation libre, non commerciale. Licences tierces : [NOTICE.md](NOTICE.md).

---

Réalisé par l'**équipe Stargate Database** · [stargatedatabase.link](https://stargatedatabase.link/fr/) · [Alliance sur Stargate Database](https://stargatedatabase.link/fr/jeux/alliance/) ·
[Discord](https://discord.gg/SgHPP4mZyB)

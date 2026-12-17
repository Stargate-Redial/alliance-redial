# Changelog — differences from the December 2005 Xbox build

This port aims to reproduce the 2005 prototype exactly. Everything below is a deliberate, documented difference.
Each entry says why it exists. No game data is in this repository; all fixes are applied locally by the installer.

## Version 0.2.3: fixes

### Highlights

- **Tok'ra base (mission 13, part 3, M13C): the crystal wall opens and Jacob moves on.** The Jaffa behind the crystal wall could miss Jacob's signal (for example when he had just heard shots during the dialogue): the wall stayed closed, Jacob kept waiting and the mission could not go on. The Jaffa now always gets the signal, shoots the wall open, and Jacob leads on.
- **Online**: 0.2.3 and 0.2.2 cannot play together. Update; the official servers move to v0.2.3. If the game does not offer the update when it starts, download v0.2.3 from the Releases page and run its **Stargate Redial Setup.exe**: it updates your install and keeps your settings and saves.

### En bref (français)

- **Base Tok'ra (mission 13, partie 3, M13C) : le mur de cristal s'ouvre et Jacob repart.** Le Jaffa derrière le mur de cristal pouvait manquer le signal de Jacob (par exemple s'il venait d'entendre des tirs pendant le dialogue) : le mur restait fermé, Jacob attendait et la mission ne pouvait plus continuer. Le Jaffa reçoit maintenant toujours le signal, ouvre le mur à coups de feu, et Jacob reprend la route.
- **En ligne** : la 0.2.3 et la 0.2.2 ne peuvent pas jouer ensemble. Mettez à jour ; les serveurs officiels passent en v0.2.3. Si le jeu ne propose pas la mise à jour à son lancement, téléchargez la v0.2.3 sur la page Releases et lancez son **Stargate Redial Setup.exe** : il met à jour votre installation et garde vos réglages et vos sauvegardes.

### Details

- **M13C crystal wall and Jacob** (change, not in 2005): at the first encounter, Jacob's script (`M13c_Jacob_Script02`) sends `M13c_First_Encounter_GO`, which the Jaffa behind the crystal wall (`M13c_First_Encounter_Medium_Script`, stays on his script) waits for before he shoots the wall open (`M13c_Break_Through_Door`), which Jacob waits for in turn. Both were plain waits: an event that arrives while the waiting character is suspicious (it heard SG-1, Jacob or gunfire) was lost, and when the Jaffa went back to his script he waited again for good. A new server-side helper (`SGTokraWaitsFix`, M13C only) makes these two waits check the level's recent events, as the map's other waits already do, so a signal sent during the suspicion is still seen. The Jaffa still shoots the wall open from his own script. Single player and co-op.

## Version 0.2.2: fixes

### Highlights

- **Mission 10 (M10D): the mine entrance doors open after the Goa'uld's death again.** When the mine-entrance cutscene was skipped early, the Jaffa squad that closes the doors stayed inside, so the doors were closed by the Goa'uld's death scene instead of opened, and "get to the mine entrance" could not be done. The doors now stay open from the Goa'uld's death until SG-1 enters the mines.
- **New: the DHD lights up as it dials.** One key lights per chevron, other keys at each dial, then the red dome lights when the gate locks; all go dark when the gate shuts. It uses a lit-keys texture of the 2005 build that nothing used. In every mode, online too.
- **Bloom for every player in network games, and cheaper.** Players who join a game (co-op and multiplayer) now get the bloom, the emissive glow, the scope's depth of field and the pause blur, like the host. The glow is now captured every other frame (every frame when the view moves fast), which makes the bloom cheaper for everyone.
- **Multiplayer (DM, TDM, CTF, LMS): no more duplicate weapons.** Picking up a weapon you already hold tops up its ammo instead of giving you a second copy; when you are full, the pickup stays where it is.
- **Online: everyone hears the Stargate.** When a dial runs on the server (another player's, an AI squadmate's), the DHD keys and the chevron locks were silent for the players who joined; they are now heard around the gate, and the kawoosh and the open gate carry across the gate area. On DM-Ha'tak the gate's symbol ring no longer looks too big for a player who joins.
- **Online: enemy shots are drawn once.** Projectile effects (the Kull's, staff blasts...) were drawn twice for players who joined: in a game hosted by a player, a glow stayed at the muzzle after every shot, and the server's impact was drawn over each player's own, right in the face of the player who was hit.
- **AI gunfire carries over combat range.** The shots of enemies, AI squadmates and bots were faint beyond a few metres; they are now heard across a fight. Your own shots and other players' are unchanged.
- **Online: the OpenSpy master server has closed for good**, so it is no longer in the game's or the dedicated servers' master server list (the five other master servers still list the games).
- **Discord now shows "Stargate SG-1 The Alliance" while you play** (menus, campaign mission, co-op, multiplayer) instead of Unreal Tournament 2004. To turn it off: `DiscordPresence=False` under `[SGRedial.Launcher]` in `SGAlliance\System\SGAlliance.ini`.
- **Online**: 0.2.2 and 0.2.1 cannot play together. Update; the official servers move to v0.2.2. If the game does not offer the update when it starts, download v0.2.2 from the Releases page and run its **Stargate Redial Setup.exe**: it updates your install and keeps your settings and saves.

### En bref (français)

- **Mission 10 (M10D) : les portes de l'entrée de la mine s'ouvrent de nouveau après la mort du Goa'uld.** Quand on passait tôt la cinématique de l'entrée de la mine, l'escouade de Jaffa qui ferme les portes restait à l'intérieur ; la scène de la mort du Goa'uld fermait alors les portes au lieu de les ouvrir, et « get to the mine entrance » devenait impossible. Les portes restent maintenant ouvertes de la mort du Goa'uld jusqu'à l'entrée de SG-1 dans la mine.
- **Nouveau : le DHD s'allume pendant la composition.** Une touche s'allume par chevron, d'autres touches à chaque composition, puis le dôme rouge s'allume quand la porte se verrouille ; tout s'éteint quand la porte se ferme. Il utilise une texture de touches allumées du jeu de 2005 que rien n'utilisait. Dans tous les modes, en ligne aussi.
- **Le bloom pour tous les joueurs en réseau, et moins coûteux.** Les joueurs qui rejoignent une partie (coop et multijoueur) ont maintenant le bloom, la lueur émissive, la profondeur de champ de la lunette et le flou de la pause, comme l'hôte. La lueur est maintenant capturée une image sur deux (à chaque image quand la vue bouge vite), ce qui allège le bloom pour tout le monde.
- **Multijoueur (DM, TDM, CTF, LMS) : plus d'armes en double.** Ramasser une arme que vous avez déjà recharge ses munitions au lieu de vous en donner une seconde ; si vous êtes plein, l'arme reste au sol.
- **En ligne : tout le monde entend la porte des étoiles.** Quand une composition tourne sur le serveur (celle d'un autre joueur, d'un équipier IA), les touches du DHD et le verrouillage des chevrons restaient muets pour les joueurs qui avaient rejoint ; on les entend maintenant autour de la porte, et le kawoosh et la porte ouverte portent sur toute la zone. Sur DM-Ha'tak, l'anneau de symboles de la porte n'est plus trop grand pour un joueur qui rejoint.
- **En ligne : les tirs ennemis ne sont plus dessinés deux fois.** Les effets des projectiles (ceux des Kull, les tirs de lance...) étaient doublés pour les joueurs qui avaient rejoint : dans une partie hébergée par un joueur, une lueur restait à la bouche du canon après chaque tir, et l'impact du serveur s'ajoutait à celui de chaque joueur, en plein visage du joueur touché.
- **Les tirs de l'IA s'entendent à portée de combat.** Les tirs des ennemis, des équipiers IA et des bots étaient faibles au-delà de quelques mètres ; on les entend maintenant dans tout le combat. Vos tirs et ceux des autres joueurs ne changent pas.
- **En ligne : le serveur maître OpenSpy a fermé pour de bon** ; il ne figure plus dans la liste des serveurs maîtres du jeu ni des serveurs dédiés (les cinq autres serveurs maîtres listent toujours les parties).
- **Discord affiche désormais « Stargate SG-1 The Alliance » pendant que vous jouez** (menus, mission de la campagne, coop, multijoueur) au lieu d'Unreal Tournament 2004. Pour le désactiver : `DiscordPresence=False` sous `[SGRedial.Launcher]` dans `SGAlliance\System\SGAlliance.ini`.
- **En ligne** : la 0.2.2 et la 0.2.1 ne peuvent pas jouer ensemble. Mettez à jour ; les serveurs officiels passent en v0.2.2. Si le jeu ne propose pas la mise à jour à son lancement, téléchargez la v0.2.2 sur la page Releases et lancez son **Stargate Redial Setup.exe** : il met à jour votre installation et garde vos réglages et vos sauvegardes.

### Details

- **M10D mine-entrance doors** (change, not in 2005): the doors (`MinesEntranceDoors`, a toggle mover) are only ever toggled by the map: opened by the mine-entrance cutscene, closed by the Jaffa squad of `IS_MinesEntrance_Jaffas_3` at the end of its move, opened by the Goa'uld's death scene, closed by Carter when SG-1 enters. A skip of the first cutscene can start the squad's move while the doors are still opening; the squad finds no path and its toggle never runs. A new server-side helper (`SGMineDoorsFix`, M10D only) opens a closed or closing door from the death scene until SG-1 enters the mines; in the normal order it does nothing.
- **Lit DHD keys** (new, not in 2005): a new actor (`SGDHDKeys`), spawned by the server at a DHD's first dial and replicated, draws the 2005 build's unused `DHD_symbols_glow` texture over the key of each locked chevron (seven random keys per dial) and lights the dome at the lock. Off after an aborted dial, a dialling error, or when the dialled gate shuts. Every map with a DHD that dials (M02A, M02D, M13D, M14A, M14C, M15A, M15F, DM-Ha'tak, DM-Tomb, SGCTF-AbydosVsSGC).
- **Screen effects on network clients** (fix, port): the camera effects (bloom, emissive glow, scope depth of field, pause blur) were made in the player controller's PostBeginPlay, where a network client's controller has no authority yet: clients never got them, and the server made them for every remote player for nothing. They are now made for each local player (InitInputSystem).
- **Cheaper bloom** (change, port): the bloom and emissive captures re-render the view; they now run every second frame, the frame in between reusing the last glow shifted by the camera's turn. A fresh capture is forced when the camera turns more than 12 degrees or moves more than 48 units, the view target or FOV changes, the scope's depth of field is on, or the last capture is older than 0.05 s. Measured with bloom on: frames 7-19 % shorter in heavy scenes.
- **Weapon pickups in multiplayer** (fix, port): the 2005 multiplayer rule "anyone can pick up anything" never asked the inventory. The 2005 engine swapped the weapon of the slot, UT2004 keeps both, so taking a weapon you held gave a second copy. A pickup of a weapon or ammo class you hold now goes through the 2005 inventory query (ammo topped up, the pickup keeps the rest).
- **Stargate sounds online** (fix, port): the DHD key sounds and chevron locks were played by the server from simulated code, which UT2004 does not send to clients, with the default radius. They are now played from server functions with radii 800 (DHD) and 1500 (chevrons); the kawoosh has radius 2000 and reaches every client, the open gate's loop radius 1000 (was 64). The client-side rescale of the gate's symbol ring keeps checking every 3 s for parts that arrive later (DM-Ha'tak's scaled gate).
- **Projectile effects online** (fix, port): a listen host's flight emitter is no longer replicated (on its clients it stayed at the muzzle), and a server's impact emitter is no longer replicated (each client draws its own by the 2005 rules, none on its own pawn). Single player is unchanged.
- **AI fire sound radius** (change, port): an AI shooter's fire sounds (projectile launch sounds, gun shots, fire loops and their tails) use a radius of at least 1000 units; they used the 2005 defaults (100 to 300), which Perception's engine read in other units (its own sound code used the radius x100). Players' shots, impacts, volumes and pitches are unchanged.
- **Discord Rich Presence** (new, not in 2005; launcher only, no game package changes): the small helper that the launcher already starts next to the game (taskbar name and icon) also talks to the Discord app on your PC through its local connection, at most once every 15 s: "In the menus", the campaign mission, co-op or multiplayer, read from the game's log. Nothing is sent anywhere else. Off with `DiscordPresence=False` under `[SGRedial.Launcher]` in `SGAlliance\System\SGAlliance.ini`; a game started without the launcher shows nothing.

## Version 0.2.1: fixes

### Highlights

- **The installer's downloads work on every PC again**: on some freshly installed Windows PCs, the first download
  (ffmpeg, from GitHub) stopped with "CERTIFICATE_VERIFY_FAILED" and the install could not go on. The installer and
  the game's update check now carry the root certificates of the authorities GitHub uses, so they no longer depend on
  Windows having them already. Every download is still checked against its pinned SHA-256.
- **A clear message when the chosen UT2004 folder holds only the OldUnreal patch**: the installer now says that the
  folder is the OldUnreal patch without the game, and links OldUnreal's full-game installer, instead of a long list
  of missing UT2004 files.
- **Mission 4 (M04A, Vantage Point 2): the staff-cannon gunners can be sniped from the bunker corridor again**, as in
  2005. The far cannon's gunner could not be hit: UT2004 stopped the shot on the cannon's collision box, which
  surrounds him. A shot that meets a manned cannon that cannot be damaged now goes on to its gunner, so "Snipe the
  Jaffa in staff cannons" completes and the corridor's exit door opens after the ambush.
- **Mission 4 (M04A): the cannons and their gunners no longer vanish when the checkpoint is loaded again.** Retry or
  Continue at the "Vantage Point 2" checkpoint brought the mission back without them, and the player stayed shut in
  the corridor. Checkpoints now keep the cannons placed during the mission and seat their gunners again.
- **Mission 4 (M04A): the Jaffa ambush at the end of the bunker corridor can always be completed; the exit door
  opens.** One of the three ambush Jaffa could turn suspicious on his way to the corridor and slide out of reach, and
  the exit door stayed shut. An enemy that turns suspicious in the middle of a move now stops where he is, and goes
  on with his orders once the suspicion fades.
- **Online**: 0.2.1 and 0.2.0 cannot play together. Update; the official servers move to v0.2.1. If the game does
  not offer the update when it starts (the update check of 0.2.0 can fail on the PCs where the installer's downloads
  failed), download v0.2.1 from the Releases page and run its **Stargate Redial Setup.exe**: it updates your install
  and keeps your settings and saves.

### En bref (français)

- **Les téléchargements de l'installeur marchent de nouveau sur tous les PC** : sur certains PC sous Windows
  fraîchement installé, le premier téléchargement (ffmpeg, depuis GitHub) s'arrêtait sur « CERTIFICATE_VERIFY_FAILED »
  et l'installation ne pouvait pas continuer. L'installeur et la recherche de mises à jour du jeu contiennent
  maintenant les certificats racines des autorités qu'utilise GitHub et ne dépendent plus de leur présence dans
  Windows. Chaque téléchargement est toujours vérifié par son empreinte SHA-256.
- **Un message clair quand le dossier UT2004 choisi ne contient que le patch OldUnreal** : l'installeur dit que le
  dossier est le patch OldUnreal sans le jeu et donne le lien de l'installeur complet d'OldUnreal, au lieu d'une longue
  liste de fichiers UT2004 manquants.
- **Mission 4 (M04A, Vantage Point 2) : on peut de nouveau abattre au fusil de précision les servants des canons
  depuis le couloir du bunker**, comme en 2005. Le servant du canon éloigné ne pouvait pas être touché : UT2004
  arrêtait le tir sur la boîte de collision du canon, qui l'entoure. Un tir qui rencontre un canon occupé et
  indestructible continue maintenant jusqu'à son servant : « Snipe the Jaffa in staff cannons » s'accomplit et la
  porte de sortie du couloir s'ouvre après l'embuscade.
- **Mission 4 (M04A) : les canons et leurs servants ne disparaissent plus quand on recharge le point de sauvegarde.**
  Retry ou Continue au point « Vantage Point 2 » relançait la mission sans eux, et le joueur restait enfermé dans le
  couloir. Les points de sauvegarde gardent maintenant les canons placés pendant la mission et y réinstallent leurs
  servants.
- **Mission 4 (M04A) : l'embuscade des Jaffa au bout du couloir du bunker peut toujours être terminée ; la porte de
  sortie s'ouvre.** L'un des trois Jaffa de l'embuscade pouvait devenir méfiant en chemin vers le couloir et glisser
  hors d'atteinte, et la porte de sortie restait fermée. Un ennemi qui devient méfiant au milieu d'un déplacement
  s'arrête maintenant sur place, puis reprend ses ordres quand le doute est passé.
- **En ligne** : la 0.2.1 et la 0.2.0 ne peuvent pas jouer ensemble. Mettez à jour ; les serveurs officiels passent
  en v0.2.1. Si le jeu ne propose pas la mise à jour à son lancement (la recherche de mises à jour de la 0.2.0 peut
  échouer sur les PC où les téléchargements de l'installeur échouaient), téléchargez la v0.2.1 sur la page Releases
  et lancez son **Stargate Redial Setup.exe** : il met à jour votre installation et garde vos réglages et vos
  sauvegardes.

### Details

- **Downloads** (installer: ffmpeg and 7-Zip's 7zr; game launcher: update check, updates, HD textures): the HTTPS
  connection uses Python's default checks (Windows certificate stores, host name check) plus six public root
  certificates from Mozilla's list (ISRG Root X1 and X2, USERTrust ECC and RSA, Sectigo Public Server Authentication
  Root E46 and R46). GitHub's release downloads now chain to ISRG Root X1, which a fresh Windows may not have yet.
- **UT2004 folder check**: a folder with no `Animations/*.ukx` and no `StaticMeshes/*.usx` is reported as "only the
  OldUnreal patch"; the list of missing files is still written to the installer's log for problem reports.
- **Shots through a manned gun emplacement** (fix, port): a hitscan shot that hits a vehicle that cannot be damaged
  (the M04A staff cannons) goes on along its line and hits the living gunner only where the line crosses him.
  Damageable vehicles, empty emplacements, projectiles and splash damage are unchanged. In 2005 the same shot reached
  the gunner through the cannon (PC playthrough of the 2005 build).
- **Checkpoints and emplacements** (fix, port): a checkpoint records the gun emplacements spawned during the mission
  and their seated gunners; loading it makes them again and seats each gunner before his script goes on. Saves made
  with 0.2.0 still load as before.
- **Enemies that turn suspicious during a move** (fix, port): an enemy that hears a noise in the middle of a scripted
  or ordered move now stops where he is; UT2004 kept the move's acceleration, so he slid on while standing
  suspicious. In M04A, one ambush Jaffa slid off the path network and never went back to his script, so the ambush
  never counted three deaths and the exit door stayed shut. Enemies that go and investigate a noise move as before.

## Version 0.2.0: the co-op update

### Highlights

- **Co-op campaign for up to four players** (change, not in 2005: Perception planned a four-player co-op and left an
  unfinished start of it in the build): one player per SG-1 member, the AI plays the free members. Host a game or
  join one from the new **Co-op** entry of the main menu (LAN or Internet, optional password); join at any time by
  taking over a member the AI plays. The join page says who leads the team and offers only the free members.
- **The story together**: cutscenes and interludes for everyone at once (the lead skips them), any player can hack,
  decipher, set C4 and use the DHD, everyone can be revived, the team restarts from the last checkpoint only when
  every player is down, and a *Campaign complete* page at the end. A player who joins late gets the Mission Info
  page with the current objectives, each player closes his own Mission Info page, the checkpoint notice shows on
  every screen, the host is told once that he skips the cutscenes and restarts or changes the map from the Esc menu,
  and in M20A and M20B a hint says where to start Carter's hack.
- **The SG-1 Team page before the start** (co-op; the 2005 lobby page, redesigned): with the Host page's *Wait for
  players* box (checked by default), the game waits on a page with four cards, O'Neill, Carter, Jackson and Teal'c,
  each with its portrait and the name of the player who holds it, or "AI"; the team lead is marked. Players can chat
  there, in text (with the history) or by voice. The lead clicks *Start* when he wants, alone if he likes; the others
  wait. Box unchecked: the game starts at once.
- **The squad page (Tab)** in co-op: each member's portrait, the player or "AI", state, kills, revives, ping and
  voice; a click on a player's row mutes or unmutes him. While the page is up, the mouse moves a cursor: the view
  does not turn and you do not fire.
- **Voice chat** (hold N to talk, M to talk to everyone), **game passwords** (Enter confirms, and the password is
  remembered for that server), and **hosting from the game** through a hidden server on your PC so the host has
  voice too, in co-op and multiplayer (changes, not in 2005).
- **The official co-op server**, "Stargate Redial - Co-op": the campaign from M02A for up to four players, in the
  Co-op server list, with a live player count. When it was empty, the first player gets the SG-1 Team page and can
  start alone. The player there the longest leads the team (he skips the cutscenes and restarts or changes the map
  from the Esc menu, and is told so) and stays the lead after a map change or a restart until he leaves; a line
  tells the others while they wait for him. The server goes back to M02A when the last player leaves.
- **Co-op, more**: everyone reads a chat line when a player joins or leaves; one click joins once ("Connecting to
  the server...", with Cancel); vehicles: get in and out freely (the M16F car leaves once a player is in it, the
  M16E APC once a player drives it); the M12E gliders fly smoothly; after a team restart, a player who takes his
  member back from the AI has all his weapons, and they fire.
- **Co-op: everything the story moves now moves for every player**: ships, planes, missiles, the train, grates,
  crates and pod doors moved by the level's scenes, cutscene camera pans and Hummvees driven by a scene move smoothly
  on every player's screen (they stayed frozen or jumped: the M10A planes never flew). Enemy cannons aim at the
  players, gun emplacements and vehicle guns turn on the other players' screens, and a SuperSoldier's grab plays
  for everyone. Your SG-1 member is no longer taken from you to walk somewhere: you walk there yourself, and the
  story waits for you, or goes on as soon as a teammate gets there (the M20C side grate no longer opens only for
  Carter's player).
- **Co-op, also fixed**: skipping a cutscene right away no longer leaves joining players outside the map (M07A),
  teammates shut in the start room (M20C) or enemies standing idle after a restart (M10D); enemy gunners (the M10B
  cannons and others) keep firing at the other players and the squad when one player hides; card readers, office
  props, fires, torches, smoke and other placed effects show for joining players, barrels, force fields, pipe
  glass and C4 charges keep their size and look, and the C4 countdown shows for everyone. In M10D Anubis's
  mothership is drawn whole in the sky, in single player too.
- **Co-op looks and sounds like single player**: every player now hears the mission music, sees the gate's chevrons
  light up and its iris open and close, and gets the same fires, explosions, Haaken pods, alarm panels, mind-control
  crystal, fog changes and first-person hands as in single player; the C4, card reader and Goa'uld console messages
  come in each player's own language. A player left behind a grate the story closes is brought past it (M10D), and the
  SuperSoldier blasts the M17A B-5 door as in single player.
- **Props react to shots on servers** (fix, co-op and multiplayer): crates, barrels, chairs and the other loose props
  of the maps move when shot on a dedicated server (the hidden server of *Host*, the official servers), as in single
  player; they stayed frozen.
- **Send the report** (installer and update window): after a failure, the report goes straight to the Stargate
  Redial team with your comment and a contact, only once you tick the consent box.
- **Retry and Continue after a checkpoint** (fix, single player and co-op): when a checkpoint falls in the middle of
  a level script, the rest of that script is no longer lost. In M10D the mines doors open again after a Retry at
  'SuperSoldier troubles', and in M20C ('More Vents') the squad is no longer sent back to its arrival point. In
  co-op, the M10D restart no longer gives a black screen.
- **Single-player fixes**: the game no longer closes in M12E after the smelter cinematic, when a pod crystal breaks in
  M21B or M21D, or at some level changes; the M16F convoy always leaves; Carter goes on to the control room in M20A;
  the M00 range targets are visible again; the checkpoint notice no longer vanishes when a cutscene follows the
  checkpoint; the console key (² on an AZERTY keyboard) also opens the console in the menus.
- **Transport rings** (fix, single player and co-op): the rings move smoothly; their animation was jerky.
- **M15A's gate room lit** (change, not in 2005): in the 2005 map the lighting of most models was never computed, so
  the gate, its ramp and the doorways were almost black; the installer computes it from the map's own lights.
- **Force fields** drawn with the game's Goa'uld shield texture, and **squad names in normal case** on the HUD
  (changes, not in 2005).
- **Multiplayer fixes**: the Stargate's event horizon opens in its ring on every PC, no Zat arcs through walls, kill
  and objective sounds on time, other players' reload animation, and names when you aim at a character.
- **Camera shakes online** (fix, co-op and multiplayer): explosions, hits and the levels' shakers now shake the view
  of every network player, not only in single player and on the host's screen.
- **No more spectator start** (fix): once UT2004's *Spectate* button had been used, every game (single player, co-op,
  multiplayer) could start as a spectator; the game now clears that saved option when its first menu opens.
- **German proofreaders wanted**: about 220 German texts of this version (co-op menus and messages, the report
  form) are drafts. Ask on Discord for the translation table.

### En bref (français)

- **Campagne en coopération jusqu'à quatre joueurs** (changement, absent du jeu de 2005 : Perception prévoyait une
  coop à quatre et en a laissé un début inachevé dans la version) : un joueur par membre de SG-1, l'IA joue les
  membres libres. Hébergez ou rejoignez une partie depuis la nouvelle entrée **Coop** du menu principal (réseau local
  ou Internet, mot de passe facultatif) ; rejoignez à tout moment en prenant un membre joué par l'IA. La page pour
  rejoindre indique qui dirige l'équipe et ne propose que les membres libres.
- **L'histoire ensemble** : cinématiques et interludes pour tous en même temps (le chef d'équipe les passe),
  n'importe quel joueur peut pirater, déchiffrer, poser le C4 et utiliser le DHD, tout le monde peut être relevé,
  l'équipe ne repart du dernier point de sauvegarde que quand tous les joueurs sont à terre, et une page *Campagne
  terminée* à la fin. Un joueur qui arrive en cours de partie reçoit la page Infos de mission avec les objectifs en
  cours, chaque joueur ferme sa propre page Infos de mission, l'annonce du point de sauvegarde s'affiche sur chaque
  écran, l'hôte apprend une fois qu'il passe les cinématiques et relance ou change la carte depuis le menu Échap, et
  en M20A et M20B une aide indique où lancer le piratage de Carter.
- **La page Composition de SG-1 avant le départ** (coop ; la page d'attente de 2005, redessinée) : avec la case
  *Attendre les joueurs* de la page d'hébergement (cochée par défaut), la partie attend sur une page à quatre cartes,
  O'Neill, Carter, Jackson et Teal'c, chacune avec son portrait et le nom du joueur qui la tient, ou « IA » ; le chef
  d'équipe est indiqué. On peut y discuter, par écrit (avec l'historique) ou à la voix. Le chef clique sur *Lancer*
  quand il le veut, seul s'il le souhaite ; les autres attendent. Case décochée : la partie démarre tout de suite.
- **La page d'escouade (Tab)** en coop : le portrait de chaque membre, le joueur ou « IA », l'état, les ennemis
  tués, les relevés, le ping et la voix ; un clic sur la ligne d'un joueur coupe ou rétablit sa voix. Tant que la
  page est affichée, la souris déplace un curseur : la vue ne tourne pas et vous ne tirez pas.
- **Chat vocal** (N maintenu pour parler, M pour parler à tous), **mots de passe** (Entrée valide, et le mot de passe
  est retenu pour ce serveur) et **hébergement depuis le jeu** par un serveur caché sur votre PC, pour que l'hôte ait
  aussi la voix, en coop et en multijoueur (changements, absents du jeu de 2005).
- **Le serveur coop officiel**, « Stargate Redial - Co-op » : la campagne depuis M02A jusqu'à quatre joueurs, dans
  la liste des serveurs coop, avec le nombre de joueurs à jour. Quand il était vide, le premier joueur a la page
  Composition de SG-1 et peut lancer seul. Le joueur présent depuis le plus longtemps dirige l'équipe (il passe les
  cinématiques, relance ou change la carte depuis le menu Échap, et en est averti) et le reste après un changement de
  carte ou une reprise, jusqu'à ce qu'il parte ; une ligne prévient les autres pendant qu'ils l'attendent. Le serveur
  revient à M02A quand le dernier joueur part.
- **La coop, en plus** : tout le monde lit une ligne de discussion quand un joueur arrive ou part ; un clic ne lance
  qu'une connexion (« Connexion au serveur... », avec Annuler) ; véhicules : montez et descendez librement (la
  voiture de M16F part dès qu'un joueur y est monté, le blindé de M16E dès qu'un joueur le conduit) ; les
  planeurs de M12E volent de façon fluide ; après une reprise de l'équipe, un joueur qui reprend son membre à l'IA a
  toutes ses armes, et elles tirent.
- **Coop : tout ce que l'histoire fait bouger bouge pour chaque joueur** : vaisseaux, avions, missiles, train,
  grilles, caisses et portes des capsules déplacés par les scènes du niveau, mouvements de caméra des cinématiques et
  Hummvee conduits par une scène bougent de façon fluide sur l'écran de chaque joueur (ils restaient figés ou
  sautaient : les avions de M10A ne volaient jamais). Les canons ennemis visent les joueurs, les canons et
  mitrailleuses fixes et les armes des véhicules tournent sur l'écran des autres joueurs, et l'empoignade d'un
  super-soldat se joue pour tous ; la vue du joueur saisi ne tremble plus. Votre membre de SG-1 ne vous est plus
  pris pour aller quelque part : vous y allez vous-même, et l'histoire vous attend, ou continue dès qu'un coéquipier
  y arrive (la grille latérale de M20C ne s'ouvre plus seulement pour le joueur de Carter).
- **La coop, autres corrections** : passer une cinématique tout de suite ne laisse plus les joueurs qui arrivent
  hors de la carte (M07A), ni des coéquipiers enfermés dans la salle de départ (M20C), ni des ennemis immobiles
  après une reprise (M10D) ; les tireurs ennemis (les canons de M10B et d'autres) continuent de tirer sur les
  autres joueurs et sur l'équipe quand un joueur se cache ; lecteurs de cartes, objets de bureau, feux, torches,
  fumées et autres effets placés s'affichent pour les joueurs qui arrivent, les barils, champs de force, verres
  des tuyaux et charges de C4 gardent leur taille et leur aspect, et le compte à rebours du C4 s'affiche pour
  tous. En M10D le vaisseau-mère d'Anubis est dessiné en entier dans le ciel, en solo aussi.
- **La coop ressemble au solo, à l'image comme au son** : chaque joueur entend maintenant la musique de la mission,
  voit les chevrons de la porte s'allumer et son iris s'ouvrir et se fermer, et a les mêmes feux, explosions, capsules
  de Haaken, panneaux d'alarme, cristal de contrôle mental, changements de brouillard et mains à la première personne
  qu'en solo ; les messages du C4, des lecteurs de cartes et des consoles goa'uld s'affichent dans la langue de chaque
  joueur. Un joueur resté derrière une grille que l'histoire ferme est amené de l'autre côté (M10D), et le
  super-soldat fait sauter la porte B-5 de M17A comme en solo.
- **Les objets réagissent aux tirs sur les serveurs** (correction, coop et multijoueur) : caisses, barils, chaises et
  autres objets mobiles des cartes bougent quand on leur tire dessus sur un serveur dédié (le serveur caché de
  *Héberger*, les serveurs officiels), comme en solo ; ils restaient figés.
- **Envoyer le rapport** (fenêtre d'installation et fenêtre de mise à jour) : après un échec, le rapport part
  directement à l'équipe Stargate Redial avec votre commentaire et un contact, seulement après avoir coché la case
  d'accord.
- **Réessayer et Continuer après un point de sauvegarde** (correction, solo et coop) : quand un point de sauvegarde
  tombe au milieu d'un script du niveau, la suite de ce script n'est plus perdue. En M10D les portes des mines
  s'ouvrent de nouveau après Réessayer à « Ennuis avec le super-soldat », et en M20C (« More Vents ») l'équipe n'est
  plus renvoyée à son point d'arrivée. En coop, la reprise de M10D ne donne plus d'écran noir.
- **Corrections en solo** : le jeu ne se ferme plus en M12E après la cinématique de la fonderie, quand un cristal de
  capsule se brise en M21B ou M21D, ni à certains changements de niveau ; le convoi de M16F part toujours ; Carter
  continue jusqu'à la salle de contrôle en M20A ; les cibles du stand de tir de M00 sont de nouveau visibles ;
  l'annonce du point de sauvegarde ne disparaît plus quand une cinématique suit le point de sauvegarde ; la touche de
  la console (² sur un clavier AZERTY) ouvre aussi la console dans les menus.
- **Anneaux de transport** (correction, solo et coop) : les anneaux se déplacent de façon fluide ; leur
  animation était saccadée.
- **La salle de la porte de M15A éclairée** (changement, absent du jeu de 2005) : dans la carte de 2005, l'éclairage
  de la plupart des modèles n'avait jamais été calculé, si bien que la porte, sa rampe et les embrasures étaient
  presque noires ; l'installeur le calcule à partir des lumières de la carte elle-même.
- **Champs de force** dessinés avec la texture de bouclier goa'uld du jeu, et **noms de l'équipe écrits normalement**
  dans le HUD, plus en capitales (changements, absents du jeu de 2005).
- **Corrections en multijoueur** : l'horizon des événements de la porte s'ouvre dans son anneau sur chaque PC, plus
  d'arcs de Zat à travers les murs, des sons de victimes et d'objectifs à l'heure, l'animation de rechargement des
  autres joueurs, et les noms quand vous visez un personnage.
- **Secousses de la vue en ligne** (correction, coop et multijoueur) : les explosions, les coups reçus et les
  secousses des niveaux font maintenant trembler la vue de chaque joueur en réseau, plus seulement en solo et chez
  l'hôte.
- **Plus de départ en spectateur** (correction) : après un clic sur le bouton *Spectate* d'UT2004, toutes les parties
  (solo, coop, multijoueur) pouvaient démarrer en spectateur ; le jeu efface maintenant cette option enregistrée à
  l'ouverture de son premier menu.
- **Relecteurs allemands recherchés** : environ 220 textes allemands de cette version (menus et messages de la coop,
  formulaire de rapport) sont des premiers jets. Demandez le tableau de traduction sur Discord.

### Details

- **Co-op campaign** (change, not in 2005). The 2005 build holds the unfinished start of a co-op story mode (a
  four-slot story game filled by the AI, a choice of SG-1 member, a lobby page that nothing opens); Redial completes
  it on PC.
  - **Menus**: main menu → **Co-op**, under Single Player. *Host a game*: any of the 61 story maps in campaign order,
    the difficulty, LAN or Internet, an optional password. *Join*: the LAN or Internet list shows the co-op games (its
    *All modes* button shows the others), then a page offers the SG-1 members still free. That page asks the server
    first: it says who leads ("The host plays ...", or "The team lead plays ..." on a dedicated server; on an empty
    dedicated server, "you will lead the team as ..."), and members other players hold are not offered. One click,
    double-click or Enter starts one connection: the page shows "Connecting to the server..." and its Back button
    becomes Cancel. On a locked game the password box accepts Enter, and the password is remembered for that server.
    Everything works with a mouse click.
  - **Players and members**: one player per SG-1 member, never two on the same one. The host plays the mission's lead
    (the member single player plays) and his difficulty is used. The AI plays the free members; a player who joins
    takes over a member the AI plays, where it stands, and the AI takes it back when he leaves. On maps without some
    members (M04A, M04B) the players fill the members present first. Everyone reads a chat line, in his own language,
    when a player joins (with his SG-1 member) or leaves; a map change shows none.
  - **Story moments**: everyone sees the cutscenes, interludes and briefings at the same time; only the host (the team
    lead on a dedicated server) can skip them, for everyone. When a scene or a map script moves a player's member, the
    player loses control for that action and cannot be hurt meanwhile; a conversation no longer holds him. A player
    whose member is not on stage yet watches through the lead's eyes until it arrives (Fire switches between first and
    third person).
  - **Mission Info page**: each player reads it at his own pace; his *Continue* closes only his page (in M12E it
    vanished before it could be read). A player who joins a running game gets it a few seconds after he arrives, with
    the objectives that are still current; it is not shown again after a team restart or a map change back.
  - **Every player can act**: any player can hack, decipher, set C4, use levers, doors and the DHD, and release a guide
    or a script that waits for "the player". The lead gives the squad orders (keys, menu, binoculars) to the members
    the AI plays; those members spread among the players and follow them.
  - **Down, revived, restarted**: everyone, the lead included, can be revived by another player or by an AI member. A
    downed player gets up by himself after 30 seconds; when every player is down the team restarts from the last
    checkpoint after 20 seconds, grouped around the lead. Checkpoints live in the session: nothing is saved on disk,
    and a co-op game cannot be resumed later yet. No friendly fire, as in single player. After a restart, a player
    who takes his member back from the AI has all his weapons, and they fire (in M10D the P90 could not fire). In
    M10D the level's opening scene no longer plays over the checkpoint's scene after a restart (the screen stayed
    black and the scene could not be skipped).
  - **Vehicles**: up to four players ride a Hummvee or a Semektet (wheel, gun and the two inside seats), and the riders
    are visible. Players get in and out freely: the scripted departures no longer seat anyone or lock anyone in; the
    M16F car leaves once a player is in it, the M16E APC once a player drives it, and the AI members board as in 2005.
    A hint shows the Use and seat keys.
  - **Moving scenery and cutscene cameras**: what a level scene moves now moves on every player's screen, every
    frame and on the server's clock, also for a player who joins during the scene: the M16F Ha'tak, the M07A
    Tel'tak, the M10A planes (they never flew) and their sounds, missiles, the M21C grates and crates, and the
    look-at points of cutscene camera pans (M15). They stayed at their map place or jumped about once a second.
    Also smooth now: a Hummvee driven by a scene (M04A, M16F), the M10C and M10D train with its wheels turning, the
    crates pushed in M10A, the doors of the M21 pods, and the M16C drop turret, which now lands and opens. The
    Death Gliders crossing the M12E sky fly smoothly too; they moved in jerks, the host's screen included.
  - **Your member stays yours**: a map script no longer takes a player's member just to walk him somewhere (a few
    steps, a pose, a look, or a walk to the place the story needs him; seen in M07A). The player walks there
    himself, and the story waits for him to arrive, about a minute at most, or goes on as soon as another player
    reaches the spot (the M20C side grate opened only for Carter's player). Cutscenes still move him.
  - **Skipping a cutscene right away** no longer leaves players who join outside the map (M07A) or teammates
    shut in the start room (M20C), and no longer leaves enemies standing idle after a team restart (the M10D
    SuperSoldier).
  - **Enemy gunners** (the M10B cannons and others) keep firing at the other players and at the squad when one
    player hides; they stopped firing at everyone.
  - **Placed effects and props for players who join**: card readers, office props, fires, torches, smoke and the
    other effects placed in the maps now show for them. Barrels, force fields, pipe glass and C4 charges keep their
    size and look, and the C4 countdown shows for every player.
  - **Cannons, gun emplacements and vehicle guns**: on the co-op server a manned enemy cannon never aimed (it fired
    straight ahead); it now aims at the players, as in single player. A gun emplacement, enemy or manned by a
    teammate, turns on the other players' screens, and so do the guns on vehicles: the Hummvee's top gun, and
    through the same code the Al'kesh bomber's gun and the Semektet's guns.
  - **SuperSoldier grab**: a SuperSoldier's grab now plays for every player, and a grabbed player's own view no
    longer shakes.
  - **Like single player, on every screen**: every player hears the mission music (players on a server heard none);
    the gate's chevrons light up (M02A) and its iris opens and closes (M17D); placed fires and braziers (M20C), the
    damage and blasts of explosive props, the Haaken pods (thaw, doors, launch), alarm panels, texture changes, the
    mind-control crystal's look and hum (M21A) and fog changes (M19C) show for every player; first-person hands are
    there after an opening scene (M02A); the C4, card reader and Goa'uld console messages come in each player's own
    language (they came in the server's).
  - **Gates and doors the story closes**: a player left behind a grate the 2005 flow closes is brought past it (M10D),
    and the SuperSoldier blasts the M17A B-5 door as in single player (it stayed intact).
  - **Tab, the squad page**: the mission and the current objective, then one row per member in the menus' style: his
    portrait, the player's name or "AI" (dimmed), the team lead, state (OK or down), enemies killed, revives, ping and
    voice (Audible or Muted). A click on a player's row mutes or unmutes his voice. While Tab is held the mouse moves a
    cursor on the page: the view does not turn and a click does not fire. Release Tab and you play on.
  - **Names**: aiming at a character shows its name for 2 seconds (the 2005 identify code, which Perception had
    commented out): "player - member" for a player, "member (AI)" for the AI. Each teammate's player name shows over
    his head.
  - **Voice lines**: every player has the quick voice menu (V) with his member's 2005 lines.
  - **The host's pause menu**: *Restart map* and *Change map*, each with a confirmation. *Change Character* is hidden in
    co-op. Once per session, when he first has control, the host reads a notice: he can skip the cutscenes for
    everyone, and the Esc menu lets him restart or change the map.
  - **Notices**: the checkpoint notice shows on every player's screen, in his own language (only the host saw it), and
    after the cutscene when one follows the checkpoint. In M20A and M20B, when a player plays Carter, every player gets
    once the hint "Press [E] at Carter's panel to start the hack" (with your Use key).
  - **End of the campaign**: after the last interlude, a *Campaign complete* page shows the squad's summary on every
    screen; the host chooses another mission or ends the session for everyone.
  - When the host quits, everyone goes back to the main menu with a notice. The loading screen says "Starting Co-op
    Story Mode Game".
- **Voice chat** (change, not in 2005; co-op and multiplayer): UT2004's push-to-talk voice chat. Hold **N** to talk
  (your team in Team Deathmatch and Capture the Flag, everyone in co-op, Deathmatch and Last Man Standing), hold **M**
  to talk to everyone; both keys can be changed in Controls. The pause menu's *Voice Chat* page mutes a player, and so
  does a click on his row of the co-op squad page. Game sounds are lowered a little (about 6 dB) while someone speaks
  (Voice Chat Volume 2 by default).
- **Hosting with a hidden server** (change, not in 2005; the co-op and multiplayer Host pages): the game starts a small
  dedicated server on your PC (UT2004's UCC.exe, no window) and joins it, so the host talks and hears like everyone
  else (UT2004 gives no voice chat to a listen-server host). It stops when your game quits. Our `d3d9.dll` (v1.3.3)
  starts it. A co-op game hosted for the Internet is always listed on the public server list; a LAN game never is.
  Windows may ask to let UCC.exe through its firewall.
- **Game passwords** (change, not in 2005): an optional password on every Host page (co-op and multiplayer). Locked
  games are listed with a lock, and joining one opens a password box (Enter confirms); the password is remembered for
  that server. Dedicated servers set it in their ini.
- **SG-1 Team page** (co-op; change, not in 2005: the 2005 lobby page, which nothing opened, redesigned): it holds a
  co-op game before its start. On the Host page, *Wait for players* (checked by default, remembered) makes the game
  wait there. Four cards across the page, always in the same order (O'Neill, Carter, Jackson, Teal'c): the member's
  portrait and name, the player's name with "(You)" on yours, "Team lead" on the lead's; a member no player holds is
  dimmed and marked "AI". Under the cards, a text chat: click the line, type, Enter; the messages scroll (mouse wheel
  or scroll bar) and players already in the level read them too. The voice keys work on the page. The lead clicks
  *Start* whenever he wants, alone or not; the others wait with a line saying for whom. Nothing of the level runs
  before *Start*. Esc opens the pause menu over the page. Box unchecked: the game starts at once, as before.
- **Official co-op server** "Stargate Redial - Co-op", next to the other official servers: the campaign from M02A for
  up to four players. A player who arrives on an empty server gets the SG-1 Team page and can start alone; the next
  ones wait for his *Start*. The lead is the player there the longest (then the next one when he leaves): he skips
  the cutscenes, has *Restart map* and *Change map* in the Esc menu, and is told so once. He stays the lead after a
  map change or a team restart, even when his PC loads the map last: the others wait for him (a minute at most)
  with the line "Waiting for the team lead (name)...". When the last player leaves, the server goes back to M02A
  after 3 seconds, for a fresh start. Dedicated servers turn this on in
  `UT2004\System\Tweak_MP_GameModes.ini`, section `[StargateGame.StoryModeGame]`: `bSGLobbyDedicated=True`,
  `bSGEmptyResetToFirstMap=True`, `SGEmptyResetMap=SGA-M02A`.
- **One server list for every mode**: the Internet and LAN lists also show co-op games (Mode "Coop", the mission as
  the map, players out of 4). The co-op player count stays live while the list is open (it showed the master
  server's old number); a player still choosing his member is not counted yet.
- **M12E no longer closes the game** (fix): about three minutes after the smelter cinematic the game closed without a
  message, in single player too (a crash of the sound library that comes with the OldUnreal patch, on a looping sound
  played faster than recorded). The three fans of M12E now play their sound at its recorded speed, lower than in 2005;
  every other sound is unchanged.
- **Breaking a pod crystal in M21B or M21D no longer crashes the game** (fix): an effect of the crystal asked for a
  sound that is not in the build. The installer removes that empty sound from three maps (M21B, M21D, M04B), so the
  last mission can be finished.
- **A crash at a level change** (fix): the game could crash while loading the next level (seen after M21D): a footstep
  or impact sound kept a link to a character of the level being left.
- **Retry, Continue and co-op restarts from a checkpoint** (fix, single player and co-op; in v0.1.9 too): a checkpoint
  reloads the level and starts its level scripts again from their first step. When the checkpoint was taken in the
  middle of a script started by something that cannot happen again (a one-time trigger, another script), that
  script waited forever and everything after the checkpoint was lost. Such a script now goes on from the step after
  its checkpoint. In M10D, after a Retry at 'SuperSoldier troubles', the mines entrance scene, the objectives and the
  mines doors play again (they never opened); in M20C, at 'More Vents', the squad is no longer sent back to its
  arrival point and Carter goes into the vents again. The same rule covers checkpoints in M10A, M15E, M16B, M16D,
  M20B, M21A, M21B and M21D, where the same loss could stop the mission. A level-start script no longer sends the
  squad back to the start of the level after a checkpoint load.
- **The checkpoint notice** (fix, single player and co-op): a checkpoint saved just before a cutscene (M10D
  'SuperSoldier troubles', for example) had its notice used up, unseen, during the scene. The notice now waits for the
  end of the scene and then shows for its full time.
- **The console key in the menus** (fix): with an AZERTY keyboard, ² opened the console in game but did nothing over
  a menu; it now opens and closes the console in the menus too.
- **Props react to shots on servers** (fix, co-op and multiplayer): the Karma props of the maps (crates, barrels,
  chairs, desk lamps and others, as in M17A, M17B, M18A, M18B and M18D) move when shot in single player, as in 2005,
  but stayed frozen on a dedicated server (the hidden server of *Host*, the official servers): the engine stops their
  physics there. The server now starts it again, and every player sees the props move.
- **No more spectator start** (fix): UT2004 rebuilds a missing Stargate Redial settings file from your UT2004
  settings, which keep the spectator option once UT2004's *Spectate* button was used; every game (single player,
  co-op, multiplayer) then started as a spectator. The game now clears that saved option when its first menu opens.
- **Transport rings** (fix, single player and co-op): the animation of the transport rings was jerky; the rings
  now move smoothly.
- **M10D: Anubis's mothership** (fix, single player and co-op): the mothership in the sky is drawn whole; pieces of it
  popped in and out.
- **M15A's gate room** (change, not in 2005): the 2005 map holds the lights of the SGC gate room but the lighting of
  465 of its models (the gate, its ramp and frame, the doorways) was never computed, so they were almost black in a
  lit room. The installer now computes it from the map's own lights, with a rule fitted on the models the 2005 tools
  did light (about 2 seconds more at install; an update reconverts the maps once).
- **M16F** (fix): the convoy did not leave when you bumped into the Hummvee before getting in; a seated AI driver now
  ignores a teammate's bump.
- **M16G** (fix): the M60 emplacement lying on its side could be taken but never left again.
- **M20A** (fix): Carter's script broke at the end of the vents and she never went on to hack the control room; a new
  script now always starts clean.
- **M21C** (fix): Carter's walk to her hacking spot counts as done when someone already stands on it (she waited
  forever).
- **M15A** (fix): skipping the opening cutscene left the alarm Jaffa it brings in outside the scene: he walked up to
  the gate room's force field after it had closed and stayed behind it for good, passive and out of reach. Skipping a
  cutscene now also fast-forwards the scripts of the characters it brought in.
- **M00** (fixes): the pistol and shotgun targets of the shooting range were not drawn (v0.1.9's fill-light fix also
  reached moving scenery); the doctor no longer stays stuck in her doorway when you walk through it before her.
- **Force fields** (change, not in 2005): the shields of M15A to M15F, M19A, M19D, M20A to M20C and DM-Ha'tak use a
  distortion material UT2004 cannot draw, so most were invisible. Those without a material of their own now show the
  game's translucent blue Goa'uld shield texture.
- **Squad names in normal case** (change, not in 2005): your portrait and the squad portraits show "Carter", "O'Neill",
  "Teal'c" written in the HUD font instead of the 2005 name pictures in capitals.
- **The Use prompt follows your aim** (fix): moving the aim straight from one usable object to another kept the first
  one's text (the C4, then the DHD).
- **Developer lines hidden** (fix): two 2005 test lines starting with "DEBUG" (M20B, M12E) are no longer shown on
  screen.
- **Dropped Jaffa weapons** rest on the ground instead of floating above it (fix). In the campaign they now stay 90
  seconds, at most 20 at once, so a staff weapon can be picked up after a fight (change, not in 2005: 7 seconds);
  multiplayer keeps 7 seconds.
- **Translations**: the squad's "I'm low on health" line, the co-op messages and the new co-op menus are in French and
  German. The German texts of this version (about 220: co-op menus and messages, the report form of the installer)
  are drafts. German speakers who want to proofread them can ask on [Discord](https://discord.gg/SgHPP4mZyB) for the
  translation table: a spreadsheet with the English text and the German draft side by side, to correct and send back.
- **Multiplayer**:
  - the Stargate's event horizon and its burst open inside the ring on every PC (on a client they could be tilted and
    off the ring, as on DM-Tomb);
  - the Zat's electric arcs no longer show through walls;
  - kill and objective notification sounds play once per event and on time (they queued up and played late);
  - other players see your reload animation;
  - aiming at a character shows its name, friend or foe (the 2005 identify code);
  - camera shakes (explosions, hits, the levels' shakers) reach every network player, not only the host's screen.
  Servers and players need v0.2.0.
- **Installer and launcher**:
  - *Create a report* after a failed install or update: a zip on your Desktop with the logs and your PC's details
    (UT2004, Windows, antivirus); nothing is sent. In the console installer: R at the end, or `sgredial.exe --report`;
  - *Send the report* (installer window and update window): the report goes to the Stargate Redial team with your
    comment and a contact, only after you tick the consent box; it is kept 90 days in a private place. If sending
    fails, the zip stays on your Desktop to attach on Discord or GitHub;
  - an update adds the voice chat keys (N, M) and Voice Chat Volume 2 to your settings;
  - our `d3d9.dll` v1.3.3 also starts the hidden server when you host; uninstalling also removes the hidden server's
    settings and logs.

## Version 0.1.9: the graphics update

### Highlights

- **Optional HD textures, 2K or 4K**, from a separate repository: a sharper world, characters, weapons, vehicles and
  interface. Change the level at any time; only the files you do not have are downloaded (change, not in 2005).
- **HD interface** with the HD textures: HUD, menus, portraits, loading screens and fonts drawn sharp at their 2005
  size (change, not in 2005).
- **Graphics Quality presets** Low / Medium / High / Extra, and a **Grass** row for Mission 2 (no reinstall).
- **Our own Direct3D 9 effects**: anti-aliasing (MSAA or Post, Auto by default), sharpening, ambient occlusion and
  per-pixel lighting from the 2005 normal maps (change, not in 2005).
- **Motion blur** as an option, off by default (change, not in 2005).
- **One Video page** that scrolls, with an Effects section.
- **Online sounds and hits**: automatic fire, Zat hits, grenade blasts and your own staff shot are heard on every PC,
  other players' bullet impacts show and sound on your screen, and 128 sound channels by default.
- **Fixes**: breakable walls and crates no longer glow bright yellow or go black under the characters' fill lights,
  the Hummvee's camouflage net is back, the interlude titles are in French and German too, and an update no longer
  deletes the baked Mission 2 grass.
- **Interlude portraits**: Thor, Walter and the Grey show their 2005 picture; nine other speakers show a picture from
  the TV series, credited to MGM (change, not in 2005).

### En bref (français)

- **Textures HD facultatives, 2K ou 4K**, depuis un dépôt séparé : décor, personnages, armes, véhicules et interface
  plus nets. Le niveau se change à tout moment ; seuls les fichiers qui vous manquent sont téléchargés (changement,
  absent du jeu de 2005).
- **Interface HD** avec les textures HD : HUD, menus, portraits, écrans de chargement et polices nets, à leur taille de
  2005 (changement, absent du jeu de 2005).
- **Préréglages graphiques** Low / Medium / High / Extra et une ligne **Grass** pour la mission 2 (sans réinstaller).
- **Nos propres effets Direct3D 9** : anticrénelage (MSAA ou Post, Auto par défaut), netteté, occlusion ambiante et
  éclairage par pixel à partir des cartes de normales de 2005 (changement, absent du jeu de 2005).
- **Flou de mouvement** en option, désactivé par défaut (changement, absent du jeu de 2005).
- **Une seule page Vidéo**, qui défile, avec une section Effets.
- **Sons et impacts en ligne** : les tirs en rafale, les impacts de Zat, les explosions de grenade et votre propre tir
  de lance s'entendent sur chaque PC, les impacts de balles des autres joueurs se voient et s'entendent chez vous, et
  128 canaux sonores par défaut.
- **Corrections** : les murs et caisses destructibles ne brillent plus en jaune vif et ne deviennent plus noirs sous
  les lumières d'appoint des personnages, le filet de camouflage du Hummvee est de retour, les titres des interludes
  sont aussi en français et en allemand, et une mise à jour ne supprime plus l'herbe préparée de la mission 2.
- **Portraits des interludes** : Thor, Walter et le Gris affichent leur image de 2005 ; neuf autres personnages
  affichent une image de la série, créditée à MGM (changement, absent du jeu de 2005).

### Details

- **Optional HD textures, 2K or 4K** (change, not in 2005). The 2005 textures, upscaled on our PC with publicly
  released ESRGAN models (credits in [NOTICE.md](NOTICE.md)) and written back in their original format with all
  their mipmaps; normal maps are untouched. They are published apart from this repository, as release assets of
  [alliance-redial-hd](https://github.com/Stargate-Redial/alliance-redial-hd), and downloaded only when you choose them; each file is
  checked against a list signed with the release key.
  - **HD 2K** (the installer's default): world textures at twice their size, sharper characters, weapons, vehicles
    and interface; about 1.2 GB to download and 3 GB on disk; about the same frame rate as the 2005 textures.
  - **HD 4K**: HD 2K plus four-times textures for close-up objects and the interface; about 1.5 GB more to download
    and 5.8 GB on disk; more video memory and a lower frame rate, worth it mainly on 4K screens.
  - **Original**: the 2005 textures, nothing to download.
  - **Change the level at any time**, without reinstalling: in the game (Options → Video → HD Textures, applied at the
    next start from the game's shortcut), in the installer window (*Change only the textures*: no rebuild and no game
    files needed), or with `--textures-only <level>` on the command line. Only the files you do not have yet are
    downloaded; going back to Original downloads nothing (your original files are kept and come back).
  - **HD fixes without a game update**: when the game starts from its shortcut (update check on, HD 2K or 4K
    installed) and a newer signed list exists, a small window downloads only the changed files, with a *Later* button
    that starts the game at once.
  - An HD file is used only when it was made from the original you have installed; otherwise that file is skipped
    and the original stays. A failed or interrupted download never breaks the game: the next run tries again.
  - Online, players with and without HD textures play together.
- **HD interface** (with HD 2K or 4K; change, not in 2005): the HUD (portrait frames, name bars, subtitle and
  notification boxes, weapon icons, controller prompts, order icons), the menus and their character pictures, the
  interlude and loading screens and the game's bitmap fonts use the HD pack's sharper copies, drawn at exactly their
  2005 size and place. Without HD textures the interface is drawn as before.
- **Graphics Quality presets** (PC settings): Low, Medium, High (default) or Extra, and Custom as soon as one setting
  is changed by hand, at the top of Options → Video. Low: near grass, character shadows only, no dynamic lights or
  detail textures, Post anti-aliasing, no per-pixel lighting. Medium: medium grass, fewer scenery shadows. High: the
  0.1.8 look plus anti-aliasing, sharpening and per-pixel lighting. Extra: High plus ambient occlusion. Every install
  starts on High. Details under *Additions*: *Graphics Quality presets*.
- **Grass row for Mission 2** (PC settings): Off, Near, Medium or Everywhere (the grass baked by the installer, up to
  the fog), applied at once without reinstalling. The baked grass now also follows the engine's foliage setting.
- **Our own Direct3D 9 effects** (change, not in 2005; Effects section of the Video page, applied at the next start):
  anti-aliasing (Auto = MSAA 4x with smooth grass and foliage edges where the graphics card supports it, else our Post
  smoothing; also Off, Post, MSAA 4x, MSAA 8x, Post + MSAA), sharpening (Auto: light with Post, none with MSAA),
  ambient occlusion (soft contact shadows; off by default, on in Extra) and per-pixel lighting (on by default):
  characters, first-person weapons and vehicles are lit per pixel by the level's lights with the relief and shine of
  their 2005 normal maps, instead of the engine's per-vertex lighting; the scenery keeps its baked lighting. They come
  from our own `d3d9.dll`, which the installer puts in UT2004's `System` folder (inactive outside Stargate Redial; a
  `d3d9.dll` of another tool is kept and keeps working; uninstalling puts it back).
- **Motion blur** (option, off by default; change, not in 2005): UT2004's own motion blur, with a strength slider;
  never in menus, the pause menu or the scope, and no preset turns it on. Our `d3d9.dll` keeps the grass from
  darkening under it and keeps the anti-aliasing.
- **One Video page** (PC settings): Graphics Quality at the top, the PC rows, then an *Effects* section (a 2005 menu
  line and title) with anti-aliasing, sharpening, ambient occlusion, per-pixel lighting, bloom, scope depth of field,
  motion blur and the HD texture level (with the level installed). The page scrolls with the mouse wheel, the game's
  scroll bar, the arrow keys, Page Up/Down, Home/End and the controller (d-pad, LB/RB); the *Effects...* sub-page is
  gone. The restart question after saving no longer runs over its *Quit now* and *Later* buttons.
- **Sounds that were lost online** (fix): network players did not hear other players' and bots' automatic fire (the
  P90's firing loop), Zat hits and grenade blasts, and a shooter did not hear his own staff shot on his PC. These
  sounds now play on every PC, each once (the shooter's Zat sound and a host's Zat hit were heard twice).
- **Other players' bullet impacts online** (fix): the dust, sparks, holes and impact sounds of other players' P90,
  pistol, shotgun and sniper rifle shots now show on every PC (only the shooter saw his); a listen server's impacts no
  longer show twice on its clients. Servers and players need the same version.
- **128 sound channels by default** (PC settings): with 32, busy fights ran out of voices and new sounds were dropped
  (online especially). New installs start with 128; an update moves a setting still at 32 to 128 once (64 or 128
  chosen by hand are kept). Options → Audio → Sound Channels.
- **Breakable walls and crates lit as in 2005** (fix): Perception lit the characters with special fill lights (415 of
  them, in M00, M10, M15A, M17 and M18) that the 2005 game never applied to the scenery. UT2004 also lit with them the
  scenery objects it lights while playing: the breakable wall of M17B glowed bright yellow and M18A crates went black.
  These fill lights light only the characters again.
- **The Hummvee's roof camouflage net** (restored): the 2005 camouflage cloth with its net holes is back instead of a
  plain grey grid (the converted package's lookup picked an unused grid of the same name). The HD Hummvee follows.
- **Interlude portraits**: Thor, Walter and the Grey show their 2005 picture from the game's menus next to their name;
  General Hammond, Jacob Carter, Jonas Quinn, Oma Desala, Shifu, Sgt. Siler, Dr. Fraiser, Anubis and the First Prime
  of Anubis show a picture from the *Stargate SG-1* television series, © MGM (change, not in 2005; see *A portrait for
  every interlude speaker* under *Additions*).
- **Interlude titles in French and German** (fix): the title of the interludes of missions 2, 5, 7, 10, 12, 13, 14,
  17, 18 and 20 stayed in English; it is translated like the chapter names now.
- **Installer and launcher**:
  - an update that converted the game's content again deleted the baked Mission 2 grass and stopped with "not built:
    grass"; fixed;
  - an update could fail while baking the grass when the game's scripts were extracted at the same moment; the grass
    now waits for them;
  - the update window shows the installer's options (grass, HD textures, keyboard, controller) with your previous
    choices;
  - the textures option says that the level can be changed at any time, and the hint of *Change only the textures*
    no longer runs off the window in French;
  - test versions (0.1.9-rc1, 0.1.9-rc2) update to 0.1.9 like any older version;
  - a repair puts our `d3d9.dll` back when it is missing (a `d3d9.dll` of another tool found there is kept and
    chained, as at install).

## Fixes to bugs present in the 2005 build (approved by the project lead)

- **Characters no longer slide upright for up to 2 seconds before their walk starts.** After a small drop (a step,
  a ledge, a bump in the ground) the engine holds the character's base animation for its landing, and the 2005
  scripts put the standing idle there at that moment (written for Perception's engine, which did not hold it): squad
  members and other characters then glided along in the idle pose until its 2-second cycle ended. A character that
  moves now gets its walk or run animation back at once.
- **Characters hold each weapon in its own pose again.** Perception's engine blended a second layer of animation
  over every character's upper body: the pose of the weapon in hand (staff, Zat, pistol, sniper rifle...), the
  idle fidgets, the crouch and sniper transitions and the alert gestures. The port's engine has no such layer, so
  none of it showed: everyone held every weapon in the P90 pose (Teal'c's staff stuck out sideways; online, staffs
  were carried upright like walking sticks). The layer works again as in 2005, for every character, on every PC
  of an online game; as in 2005 it steps aside in scripted scenes, vehicles and seats, and for the dead.
- **Characters standing still no longer make footstep sounds.** The upper-body layer above kept playing the run
  animation, unseen, on characters standing still, and its footstep marks went on sounding: every standing
  character made a step noise about every half second (earlier Redial releases only). Enemies heard those steps
  through walls and stayed suspicious instead of carrying on with their script: in M13C (*Attack on the Tok'ra Base
  III*) the Jaffa never blew the crystal wall open after Carter's "Incoming", so the passage stayed shut. Standing
  characters are silent again and the explosion comes; walking and running characters keep their 2005 footsteps.
- **First-aid prompt**: it names the teammate as the squad menu does ("Press [E] to administer first aid to
  CARTER") instead of the object name the 2005 code printed ("... first aid to Carter0"). Characters without a squad
  name show their class name without the number (JONAS).
- **2005 tuning values inherited again.** Perception's engine gave a class the values of its parent class's section
  of the game's tuning files (`Tweak_*.ini`) for every key its own section left out. The port's engine did that only
  when the parent class happened to be loaded first, so some values depended on the order the game loaded things
  in. Each class's tuning section now carries the keys it inherited in 2005, so it gets the 2005 values every time.
  The most visible case: the Assault pack's P90 (the P90 with torch) online was drawn below the screen, so you saw no
  gun in your hands, and it fired no tracers; it is now in your hands with its tracers, like the standard P90.
- **Characters leaving a vehicle walk off normally**: they no longer keep the seated pose until something else
  changes their stance (Perception's engine reset the animations when a character left a seat).
- **Characters jump and land with their 2005 animations again.** Perception's engine played a character's take-off
  animation when it jumped, kept it in the jump pose in the air and played its landing animation when it touched
  down standing still. The port's engine did none of it: squad members, enemies and, online, other players walked
  or ran in the air and ran on the spot for a moment after landing. They now take off, hang in the jump pose and
  land as in 2005.
- **Characters walk with their walking animation again.** Squad members, the M00 doctor, Jacob and other characters
  moving at walking speed played the run cycle (and sprinters the run cycle too), so they seemed to slide or
  "moonwalk", and tiny hops over a step played the jump take-off. They now pick the walk, run or sprint cycle from
  their speed as Perception's engine did, a hop over a small step no longer looks like a jump, and characters
  standing still turn on the spot with their idle pose instead of a missing turn animation.
- **Teal'c's charged staff strike no longer leaves you stuck.** After the melee dash (alt fire held, then released)
  the strike's landing animation restarted every few frames, so the dash never ended: the view stayed in third
  person, Teal'c hung in a landing pose and there was no control. The dash now ends after its strike, for the player
  and for an AI Teal'c (the port's engine replayed the landing animation where Perception's did not).
- **Melee swings show in third person again.** A quick melee (a short tap of alt fire, for every weapon: staff,
  P90, Zat, pistol...) played the weapon's fire animation on the character instead of its melee swing, for the
  player in third person, for squad members and enemies, and for other players online (the port's weapon attachment
  passed UT2004's plain "fired" flag instead of Perception's firing mode name, so the melee branch was never reached).
  The firing mode name is passed and sent to the other PCs again, so the swing plays on every PC of an online game.
  The SG-1 and SGC soldier meshes have no staff melee animations (a gap in the 2005 data); a character who swings a
  staff on such a mesh uses that mesh's own two-handed forward thrust (the sniper rifle's / SPAS-12's melee).
- **The Stinger missile stops where it hits.** After the explosion the spent missile carried on flying with its
  trail for the 5 seconds the trail fades out (the port's engine kept moving it); it now stops at the impact point,
  as in 2005. The missile's trail effect is also checked before use, which removes a flood of "Accessed None" log
  lines on dedicated servers.
- **The Zat no longer locks after a right click.** A quick right click (or the right button held through a shot)
  started a melee that never ended, because the Zat's first-person model has no melee animation (a gap in the 2005
  data) and only the end of that animation ended the melee: fire, a new melee and a weapon switch were then ignored
  for good. A melee that plays no animation now ends after half a second.
- **Walking bob is back at its 2005 level.** The weapon and camera sway of walking was three times stronger than in
  2005 (UT2004's own value, 0.006, instead of the game's 0.002), which made the Zat, whose model sits close to the
  eye, jump all over the screen. Fresh installs use 0.002, and an update sets it once on existing installs; a value
  you change afterwards in the game's options file is kept.
- Staff weapon, first person: Teal'c's and the SG-1 characters' right hand holds the staff again (the hand mesh had no matching right-arm bones).
- M02D: the Semektet is drivable again: it no longer spins in circles, its crew is hidden, an empty craft parks instead of drifting or running you over, and leaving it brings the squad back.
- Vehicle debug text (physics numbers drawn over vehicles) only shows with the debug command, not in normal play.
- Cannon and turret gunners can be shot again (M04A and the drop turret of M16F), so their objectives complete; Teal'c's staff no longer pokes through the Hummvee roof.
- M07C: skipping the intro cutscene early no longer opens the puzzle wall by itself.
- Editor icons (music, objective and vehicle-sound markers) are hidden in the game world.
- The 2005 Mission Info page opens by itself the first time you arrive in a mission.
- Mission Info: with no objective to show, the page shows only the BRIEFING tab; with neither objective nor briefing it does not open by itself.
- Shell casings fly out of the Tau'ri guns (P90, pistol, shotgun), as in 2005 (the P90's now drop downward, see the additions).
- Hummvee wheels turn and sit on the ground on scripted rides.
- Killed characters always end up lying down; none stays frozen standing on a ledge.
- **Crouching characters crouch on their legs too.** A character crouching in place (the player seen by others
  online or in third person, squad members, enemies) stood on straight legs, crouch-walked in the standing run and
  kept the crouch set after standing up: the port's engine played the standing idle and walk there. Crouching
  and standing up now set the 2005 crouch animations (kneeling idle, crouch walk) and the 2005 crouch and stand-up
  transitions play, on every PC of an online game.
- **Scripted dialogue no longer hangs a scene.** In the original code, a line that could not start (another line was
  still playing, or its sound file was missing) left the scene's script waiting forever, unless a timer happened to be
  running, in which case the line was skipped. A speaker removed mid-line also kept the dialogue channel busy for the
  rest of the level, so every later line failed the same way (seen in M07E, M10D, M18D, M19B). Such a line is now
  always skipped, and the channel is freed when the removed speaker's line ends. Nothing changes when dialogue plays
  normally.
- **M18D blast-door prompt** reads "Press [E] to use blastdoors" instead of the doubled "Press [E] Press [Fire] to use
  blastdoors".
- **A scripted teleport whose destination does not exist** (M12C after the hacking cinematic, M17D) no longer sends the
  character to the world origin; the character stays put and the script stops, as it did in 2005.
- **Scripts that wait in a loop without pausing** (M14A) no longer freeze the game: such a loop now checks its
  condition once per frame.
- **DM-KelownanTrain** no longer shows a debug "got it..." message to every player during the plane crash.
- **M19D**: the first Jaffa wave after the second wall now attacks (its two spawners carried a misspelled name the
  level's enemy script never called).
- **Mission 10 (mines, M10D)**: the SuperSoldier now follows Teal'c onto the bait ledge; it stood still after the
  dialogue and the level could not be finished (an enemy-tracking flag left set by a scripted state, apparently
  already in the 2005 build).
- **Two cutscenes at once no longer leave you without control.** The 2005 cutscene code kept one saved character
  per player for all cutscenes: when a second cutscene started while one was playing, both ended without giving the
  player their character back (black screen, the level could not go on). This happened in M12D when the Jaffa
  captain's cutscene was still playing as the outpost blew up. The player now gets control back when the last
  cutscene ends.
- **M17D: planting the C4 on the fake artifact early no longer blocks the level.** The C4 can be planted as soon as
  you reach the artifact, but the level only listened for it after Carter and Teal'c's lines: a C4 planted earlier
  went unheard and the level never ended. The level now remembers that the C4 was planted (and went off), with the
  2005 designers' own setting for such waits.
- **M13B: running ahead of Jacob no longer blocks the Tok'ra hangar.** At the start Jacob walks to his first post and
  waits there until you come within a few steps of him. A player who ran past him (to the bridge guards and on to the
  far end of the hangar) was waited for at that post for good: no ring reinforcements, no Tel'tak scene, no way on. A
  Tok'ra guide (Jacob here, the guard at the start of M13A) who has waited 20 seconds in vain at a post his script
  walked him to now comes to fetch you, as the 2005 guides already did at their other waits, then walks back to his
  post: follow him. Three more ways to get stuck there
  are fixed. Jacob, shoved off his path during the fight on the Tel'tak platform, found no route for his next move and
  his script stopped for good (no end scene, no way on to M13C): a guide with no route now first walks to the nearest
  path point in sight. Loading the mission's checkpoint (Retry, Continue, Load Game) left the opening script waiting
  for the level start, so the ring guards never came: the level-start checkpoints of M13B and M13C now load like a
  level start, and so do those of M19B, M19C and M19D (made as you arrive; loaded after a death, they left out the
  Jaffa waves that M19B's way on waits for). The same went for the "Level start" save written when you arrive from the previous map, in every
  mission: Retry or Continue from it left the opening scripts waiting (in M13C you stayed frozen, with no intro and
  Jacob idle); it now starts the level again as on that arrival, with the health and inventory you arrived with (in
  M13C the intro talk and Jacob's lead start again). And quick saves now also keep the level's events
  that have already happened (here the bridge guards' and the ring guards' deaths), so a quick load no longer makes
  the level's scripts wait for them again; a quick save made with an earlier version can still stop there: load the
  mission's checkpoint instead.
- **M13C: killing the last Jaffa captain before Jacob gets there no longer blocks the end.** Jacob is meant to
  remember that the captain is already dead, but the game only kept the last 64 events and the level's constant
  tremors used them up within minutes: Jacob then waited for good and the final scene never started. The game now
  keeps the last 1,024.
- **M17A: fixed a game crash in the SGC fight after the super soldier goes down.** The SGC soldiers ordered to
  charge toward the super soldier kept a link to it; once its body was removed, the game crashed. AI orders now drop
  a target that no longer exists, as the 2005 build did. The same fix covers every level where an AI order targets a
  character who can die (M17B, M17D, M18B and others), and a related crash risk in looping level scripts.
- **M00 firing range: a fire order given while the doctor is still explaining it now counts, and the hints say how
  to give it.** Ordering SG-1 to fire during her line made them shoot, but the tutorial only listened once she had
  finished. The hint and objective now name the target (the moving one in the P90 lane) and explain that a quick tap
  orders the team while holding the key opens the squad menu; Teal'c's hint explains the squad menu.
- **M07D**: the third Jaffa wave of the priests' puzzle comes when the team returns to the alcove after deciphering (its
  trigger was never switched on; it now arms together with the alcove trigger next to it).
- **M02A**: after the intro, Major Gray finishes his animation and walks off instead of standing frozen (he waited for
  a dialogue line that was cut from the game; he now waits for the line before it).
- **The "PLACE-HOLDER" banner is gone from story cutscenes.** Perception marked its unfinished cutscenes with a
  full-screen "PLACE-HOLDER" picture over the scene (M07, M10, M12, M13, M17, M18, M19, M21: 72 cutscene parts
  in 28 maps). The cutscenes now play without it; nothing else in them changes.
- **M17B**: the Jaffa squad north of the workshop advances once SG-1 has picked up the Kull disruptors (it waited for
  an event nothing fires; it now uses the workshop scene's go event).
- **Multiplayer Join with no server selected** no longer reloads the main menu.
- **HUD prompts**: the placeholder text "default" no longer shows under the crosshair after the M02A intro; a prompt
  hidden by a cinematic no longer comes back afterwards; prompts such as "Press [E] to start driving" are no longer
  drawn over the death camera and the MISSION FAILED page.
- **Menus that pointed to nothing**: Single Player → Load Game opens the saved-games page (2005 opened the chapter
  list); New Game → "Yes" and the Tutorial button start the tutorial (M00), "No" starts Mission 2 (both targets were
  missing from the build); Chapter Selection lists the 61 story maps of the build (its 2005 list named working copies
  and missing maps); Return to Main Menu returns to the menu (2005 quit the game); the Audio options page opens (a
  2005 typo) and its volumes are applied (a 2005 TODO).
- **MISSION FAILED**: Retry and Load Game are enabled when something can be loaded (2005 always disabled them).
- **Multiplayer "Instant Match" hint** no longer starts with a stray invisible character.
- **System Lord** is no longer listed among the multiplayer modes: its game code is not in the build, and choosing
  it loaded the map with the single-player rules.
- **Eight materials missing from the 2005 data** use the texture of the same name in the same package (Perception's
  `_S` / `_02` / `_PS2` variants): the Hummvee's camouflage net, the M60 tripod, the M13B ring platform and CTF
  bases, gun reflections and the M12 alarm panel (2005 drew the engine's default texture there).
- **Developer speed and teleport commands** (SetServerSloMo, AdjustSpeed, EditSpeed, SetWalkingPerc, UnStick) work only
  in single player; online, any client could have used them on a server (the Xbox had no console to type them).
- **Retrying from a checkpoint no longer replays the ambush or event laid over it.** Seven checkpoints sit inside a
  one-time trigger zone (M02B, M02C, M07D, M12C, M12F, M13D, M14B); in 2005 a Retry put the player back in the zone,
  which fired again: enemy waves were re-armed and M12C's command-centre doors closed again. A zone already used
  before the checkpoint now stays used; one whose sequence was still under way plays out as before.
- **The `ShadowLights` console command** no longer makes character shadows follow nearby lights, muzzle flashes or
  fill lights; as in 2005, character shadows always keep their fixed direction.
- **Menu lists** draw their text at the 2005 size (the list style's 85 % scale): long chapter names no longer run
  into the scroll bar.
- **On-screen keyboard** (player name): the Space key types a space and no longer presses the selected on-screen
  key (with *Done* selected it closed the keyboard).
- **`togglehud`** (console) also hides the shield, stamina and ammunition bars; in 2005 they stayed on screen.
- **Multiplayer Internet list**: servers returned by the master servers now appear in the list. In 2005 each new
  game-type query cancelled the previous server-detail requests, so late replies were dropped and the page showed
  "No matching games were found".
- **Ribbon device and frag grenade pickups** (multiplayer maps) no longer look like a P90: the 2005 build used P90
  meshes as placeholders for them. The ribbon device lies as the Goa'uld device the 2005 DM-Ha'tak ribbon pickup shows,
  frag grenade pickups show the frag grenade itself.
- **Ribbon device icon**: the Goa'uld ribbon device (and the Hand of Light, which shares its icon) showed a magenta
  placeholder in the HUD weapon box, the weapon list and the multiplayer pack contents; the same silhouette is now light
  grey, like the other weapon icons.
- **Pickups riding a moving object in network games**: on DM-Langara the missile launcher rides the train, but
  players saw it where it first was, even with no train there, and pressing Use on it did nothing. It now moves with
  the train on every screen and is picked up from the carriage.
- **Multiplayer: the Mission Information page can always be closed.** In 2005, dying with it open brought up the
  scoreboard over it and left the menus without input, so the page stayed on screen for the rest of the game. The
  scoreboard now waits until the page is closed.
- **Key rebinding** (Options → Controls) no longer binds the Enter that starts the change, and the new key replaces
  the chosen key instead of being added to it. Each action has two keys (Key 1 / Key 2, as the 2005 PC profile stored
  them), picked with Left/Right or a click; Delete clears the chosen key.
- **Chapter Selection**: every chapter name fits its row (the list draws them a little smaller), so the chapters of
  one mission can be told apart.
- **Solo progress at a glance (addition, PC convenience).** The Single Player menu shows "Progress: N % - chapter X/Y"
  and Chapter Selection marks each chapter: done chapters have a check mark and a green name, the current one (the
  furthest reached) a gold arrow and a gold name, chapters not reached yet a grey name (the icons are the 2005 GUI
  textures' check box mark and arrow); it opens on the current chapter, selected (2005: on the first). The progress
  line sits inside the menu panel, under the buttons. The furthest chapter is derived from the story progress record and
  checkpoint saves, the same data as Continue. Every chapter can still be picked, as in 2005.
- **First chapter renamed "Training (Tutorial)".** The 2005 chapter list names its first entry "Mission 1 Replicator
  Attack" and points it to a map that is not in the build (m01a); the port starts the tutorial (M00) from it, so it is
  shown under the name of what it starts (a localized string).
- **Mission briefings in Chapter Selection (addition, project lead's decision).** The left side of the page shows the
  selected chapter's 2005 mission briefing (Location, Local time, then the briefing text, as the in-game Mission Info
  BRIEFING tab shows it) above the chapter's name, in the 2005 briefing box, font and colour; it follows the selection
  like the name. The text is each map's own briefing, read from your copy of the game by the installer: 53 of the 61
  chapters have one (M17B and M17D keep theirs in another field of the map, used as is); M02A-D, M14A-C and M15A have
  none in the 2005 data and show only their name, as before.
- **Squad members no longer get stuck next to a parked Hummvee.** A team-mate left touching the Hummvee was nudged by
  the idling car without pause, hung in mid-step beside it, never got in and kept calling out friendly fire. A car
  moving too slowly to hurt anyone no longer pushes people; a real hit by a moving car works as before. A team-mate
  who was still crouching when you got in (for example after stepping out of your line of fire) could also stay wedged
  against the car body, unable to stand up; he or she now steps away from the car first.
- **Passengers of the Hummvee's back seats get out beside the car instead of inside it.** Their exit points were inside
  the car body, so they were left inside or under the car, sometimes falling through the ground. Those exit points are
  still tried first; when none is free, they use the car's side doors, like the driver (also the Semektet in M02D).
- **Team DeathMatch spawns**: on the six DeathMatch maps where one team has no start points of its own, that team now
  spawns at every start point, as in DeathMatch, instead of always at the same first one.
- **Multi-Player → Split-Screen and Edit Game Modes are hidden**: two 2005 Xbox leftovers with no page behind them
  (Split-Screen was local play on one console, never built; UT2004 has no split screen). As with Extras, no gap is left.
- **Hosted games are named after the host's multiplayer name** (2005 named LAN games "Unnamed" and Internet games
  after the profile).
- **M15E no longer blocks when Coulder arrives early**: if he reached O'Neill before Carter finished her line, the
  level waited forever (no talk with Coulder, no ring transport). His arrival is now remembered by that wait, with the
  designers' own flag already used on 207 other waits of the 2005 maps.
- **A new character starts the next mission with his or her own weapons.** Two level changes that switch the
  player's character kept the previous character's inventory, so the newcomer arrived with someone else's weapons:
  M07E → M10A (Teal'c arrived with Jackson's weapons and without his staff weapon) and M16G's second Hummvee exit
  → M17A (Carter with Jackson's). As at every other change of mission, the new character now arrives with that
  mission's own loadout.
- **Bodies no longer fall through floors made of static meshes** (the first mission's jungle ground pieces, stairs,
  stone blocks): the 2005 meshes have no simple physics shapes, so ragdolls sank through them standing upright.
  Static meshes that the maps leave blocking now use their triangles for physics; as a side effect, physics vehicles
  also collide with them.
- **Bodies are thrown by the hit that kills them, as in 2005.** When a character dies, the 2005 game pushes the
  body along the killing hit as it goes limp: in the 2005 playthrough videos a staff blast throws a Jaffa back and
  over and a P90 burst flings one about a metre. In the port's engine that push had no effect, so every body dropped
  straight down whatever killed it. The push now goes through UT2004's own way of starting a ragdoll: along the
  hit (a grenade pushes away from the blast), harder for heavier hits, turning the body about the point hit. Its
  strength is tuned on the 2005 videos and capped (a grenade throws a body a few metres), because the 2005 values
  do not carry over to UT2004's physics. Online, every player's PC throws the body the same way from the same hit.
- **Shooting a body moves it again, as in 2005.** The 2005 game pushes a dead body along every hit it takes; in the
  port's engine that push had no effect, so bodies lay still under fire. The push now goes through UT2004's ragdoll
  velocity: a burst drags a body along, a staff blast shoves it, a grenade nearby pushes it away. Its strength is
  tuned on the same scale as the killing hit and capped, so automatic fire never sends a body flying. Online, a hit
  moves the body on the PC that handles it, so other players may not see the same push.
- **A Hand of Light kill lifts the body again, as in 2005.** A character that dies burning under Daniel's Hand of
  Light is pulled up by the head for two seconds before it vanishes. In the port the pull had no effect and the
  glowing body, its collision off, sank through the ground. It now rises by most of its own height and drifts away
  from the viewer before it vanishes; the strength is tuned, the 2005 values do not carry over. Online, only the
  host of a listen server sees it; other players see a plain death, as in the 2005 code.
- **Dead bodies no longer creep down gentle slopes.** Ragdoll friction is raised from the 2005 value (0.4) to 0.8:
  on gentle ground a body now stops where it falls, and it still slides or rolls down steep slopes.
- **Characters no longer sink into some static-mesh floors.** A few collision models of the 2005 meshes are not
  solid under the floor their mesh shows, so characters stood or walked in it up to the waist: the grated walkway
  where the squad starts M20A, ground pieces of the M02A/M02B jungle and of the M13D caves, the M02B bridge, a log
  bridge and a watchtower floor in M14C. Shots and the camera already used the visible surface. When a level
  loads, the map's own paths are checked; a mesh with such a hole on a path now uses its visible surface for
  characters too (28 meshes in 14 missions; none in the multiplayer maps).
- **Headshot deaths**: a character killed by a headshot whose model has no headshot animation (SG-1, Goa'uld, NPCs,
  soldiers; only the Jaffa have one) stayed standing, frozen, forever. It now falls like any other death.
- **Stargate iris with an open wormhole** (main menu background, end of M17D): the scripts close the iris and then shut
  the wormhole down, but the 2005 gate ignored that second order. The event horizon stayed on in front of most of
  the closed iris, and the menu's gate never dialled again. A gate whose iris is closed now shuts down when its
  script asks; gates without an iris behave as in 2005.
- **Long "New Objective" notifications** shrink to fit their one-line frame (down to half size) instead of wrapping
  below it: 47 of the 228 objective names were too wide for the 2005 frame.
- **Long weapon names** (Ribbon Device, Missile Launcher, Shock Grenade) stay inside the HUD's weapon box: smaller
  text, cut with "..." when still too long.
- **Ammunition readout "clip / reserve"** (a PC convenience, not 2005): weapons with a magazine (P90, pistol,
  shotgun, sniper rifle) show the rounds in the clip and the spare rounds, for example `50 / 250`, under the
  weapon name. 2005 showed only the spare rounds (the clip was the bar, which stays). The Zat gun, ribbon device
  and staff weapon still show their charge in percent; grenades and C4 still show their count.
- **Select Team** shows which team is selected (2005 left the selection box to a list drawing UT2004 does not have).
- **Weapon effects in network games** (client of a server): the staff weapon's blasts are visible (2005 built their
  glow, impact and sound only where the shot was spawned, the server); bullet tracers show (online they start in the
  shooter's eye and destroyed themselves on the shooter at once; your own now leave your gun's muzzle as in single
  player); the other players see a human player's muzzle flash (2005 only counted the bots' shots); your own muzzle
  flash shows at the gun (it was spawned at the map's origin).
- **More weapon effects in network games**: the P90 with torch shows its tracers (its own torch light destroyed
  them at the muzzle); the staff weapon's charge counts (online every blast left with the smallest charge, glow and
  damage) and your own blast leaves the staff's tip; a staff blast or frag grenade that explodes close by shows its
  explosion to every player (it was removed on the server before anyone saw it); the P90 torch goes off when you
  switch weapons.
- **Staff weapon blasts in flight online**: your own blast leaves the staff's tip the moment you fire and flies all
  the way to its target, as in single player (online it appeared only after a round trip to the server, already
  about 350 units out, so close and medium shots showed little more than the impact); the other players' and the
  bots' blasts also fly from their weapon over their whole path. Damage, speed, charge and timing are unchanged.
- **Zat gun pulses in flight online**: the same for the Zat gun: your own pulse leaves at once as in single player,
  and the other players' and the bots' pulses fly over their whole path, close shots included (a pulse that hit
  within the server's first moment was never seen online). Damage and timing are unchanged.
- **Charge of the Zat gun, ribbon device and staff weapon in network games**: the HUD showed 0 and an empty bar on a
  client; it shows the charge. The 2005 charge itself is kept: about two Zat or ribbon shots on a full charge, full
  again in 6 seconds.
- **Staff weapon charge in network games**: the HUD's charge percentage goes back to 0 % after each shot, as in
  single player (online it kept the last charge until the next one). Damage, charge time and blasts are unchanged.
- **Sniper rifle and binoculars in network games**: after leaving the scope the weapon stayed raised to the eye until
  the next shot, and the scope toggle right after a shot was ignored. With the mouse scope, a right button still held
  when the scope animation ends no longer strikes with the weapon (single player too).
- **Weapon menu in network games**: each weapon you selected was greyed out a moment later (UT2004 reported it out of
  ammunition), until the mouse wheel and the number keys only opened the menu without switching.
- **Weapon menu in network games after a respawn**: two weapons of the same slot (the pistol and the Zat gun, the C4
  and the frag grenade) shared one menu entry, so one of them, often the Zat, could no longer be chosen from the
  menu while the HUD showed it in hand. Each weapon has its own entry again (single player was not affected).
- **Mouse wheel in network games with a weapon pack**: the weapons the server gives at spawn reached your game
  after the weapon menu was built, so no weapon was highlighted: the wheel could not leave the first weapon and the
  HUD showed no weapon (the number keys worked). The menu now follows the weapons you really hold (spawn, respawn,
  Change Character, pick-ups, weapons replaced or used up), and after your last grenade online the empty grenade
  leaves the menu and you switch to your best weapon, as in single player.
- **Weapon packs at the respawn in network games**: you could appear with a grenade (or the C4) in hand that was then
  swapped for your main weapon, the Marksman pack started on the pistol, and pack weapons could take a few seconds to
  appear in the weapon menu. You now appear holding the pack's main weapon (P90, shotgun, sniper rifle, Zat gun or staff
  weapon for the Tau'ri; staff weapon, Zat gun or ribbon device for the Goa'uld), every pack weapon already in the menu.
- **C4 in network games**: after the first charge the C4 stayed in its firing pose (it has no firing animation): no
  detonation and no weapon change until you died, and the detonator started a melee strike on the server. Placing
  and detonating now play as in single player; with every charge placed the C4 stays in hand until you detonate,
  then you switch to your best weapon.
- **C4 in first person**: two large dark sleeve pieces no longer cover the left and right edges of the screen.
  They were the upper arms of the first-person arms, which the 2005 C4 animations hang right in front of the eye.
  The upper arms are now kept out of view; the hands, forearms, charge and detonator move exactly as in 2005, in
  single player and online, at every screen shape.
- **Reload key (R)**: it did nothing, in single player and online (UT2004's own reload command is empty; Perception's
  engine passed it to the weapon). It reloads the weapon in hand again, with its reload animation, on a server too
  (P90, pistol, shotgun shell by shell, sniper rifle). An empty clip still reloads by itself.
- **Cloak and weapon change**: a weapon taken out while cloaked was fully visible, and the weapon put away came
  back see-through after the cloak ended. The cloak now passes to the weapon you take out, as in 2005.
- **Last weapon key (Q)** no longer takes the binoculars out again after you used them (2005 rule, lost in the
  port: the key only switches between real weapons).
- **Idle animations in single player**: characters standing still play their weapon's idle fidgets again (none
  ever played in the port), and Jaffa snipers keep walking while they aim, as in 2005.
- **One weapon per slot in the campaign**, as in 2005: the pistol and the Zat, the P90 and the shotgun, the sniper
  rifle, the staff weapon and the Stinger share a slot, and picking one up drops the one you carry there, as the
  prompt says ("Press [E] to drop P90 and pick up SHOTGUN"; the port kept every weapon). Binoculars, grenades, C4 and
  the Goa'uld devices have no slot. Multiplayer keeps every weapon (the packs give the pistol and the Zat together).
- **Pausing pauses the sounds**: the pause menu, Mission Info and hint pages pause the sounds, the dialogue and the
  music, which resume where they stopped, as in 2005 (in the port, dialogue and sounds went on under the pause).
- **Cloak online** (project lead's decision; it did not work in 2005 network games either): the cloak key works for
  a player connected to a server, not only for the host. As in single player it drains the shield, ends when you
  fire, and your weapon cloaks with you; other players see the cloak, the weapon in hand included.
- **Electric arcs on Zat, Kull disruptor and electrified-fence victims**: the thin cyan-to-magenta arcs that crawl
  from the hit point over the victim's whole body for about a second and a half never appeared in the port (their
  2005 code was part of the engine, which the build does not include). They are back as the 2005 code drew them, in
  single player and online, where every player who can see the victim sees them.
- **Chapter Selection no longer starts a chapter on one click.** In the PC port a single click on a chapter started it at
  once, so the 2005 briefing on the left could not be read. A click (or the arrow keys) now only selects the chapter and
  shows its briefing; the mouse over a row only lights it. A chapter starts with a double click, Enter (pad A) or the
  **Start** button at the bottom right.

- **Four small screen fixes.** The "Progress" line of the Single Player menu is drawn only once the panel has slid into
  place (it flashed in the middle of the screen). A long "Objective Complete" or "New Objective" notification stays on
  one line inside its box in a small window instead of wrapping under the frame. The text the server shows when you join
  (its message of the day) is wrapped to the window width instead of being cut at the left in a small window. In Team
  DeathMatch the in-game scoreboard shows the names in the team colours of the 2005 team scoreboard (red for team 0, blue
  for team 1).
- **Bullet tracers fired at you online**: in a network game the tracers of the P90, pistol and sniper rifle fired by
  other players and bots now leave the shooter's gun and fly their whole path, as in single player. Online they started
  at the shooter's eye and the server moved them before sending them, so a tracer fired at you arrived beside your face
  and showed for one frame at most, or never when the shot hit you at once (measured through our server: 0 of 36 P90
  shots at 600 units showed a tracer). Shots, damage and timing are unchanged. The shotgun has no tracers, as in 2005.
- **Goa'uld shock grenade flash through walls**: its white flash is drawn only while you can see the blast. Its large
  white sprites and rings face the camera at the blast's distance, so a grenade going off behind a wall at your side
  washed your whole room white, in single player and online. A blast in view looks as in 2005; the stun is unchanged.
- **Other players' poses online**: on a client of a server, the other players and bots playing an SG-1 character kept
  their character's default relaxed pose: a walking cycle at full running speed and the weapon held low, a staff
  upright at the side like a walking stick. They now move and stand as on the server and in single player, in the
  combat stance 2005 gives every character in multiplayer.
- **Tok'ra weapons**: the Tok'ra (multiplayer character; Jacob/Selmak and the armed Tok'ra of the campaign) aimed and
  fired with empty hands, because their skeleton has no weapon bone. Their weapon is now held in the right hand, where
  the other characters' weapon bone sits.
- **C4 in the hand**: a player holding C4 showed a P90 to the other players (2005 gave the C4 the P90's third-person
  model). The game's own C4 pickup model is now held instead, and it is gone from the hand once the last charge is placed.
- Level changes no longer crash the game at random (reported on GitHub): after a dialogue the game could free a script object that the map-change cleanup still read, which crashed the game when you left a level or loaded a checkpoint (seen going from M02D to M04A). 56 of the 73 maps have such dialogues.
- Mission 10: Anubis's mothership is no longer cut off in the sky (UT2004's far view limit sliced it; the maps now carry a distant copy of it), the staff cannon no longer shows Teal'c's head in first person, and the cannon's aim no longer rolls over a full turn.
- **Mission 10: the staff cannon shoots down the Al'kesh again.** Aimed high, the cannon fired its bolts backwards: they burst at Teal'c's feet (a charged shot could kill him) and never reached the Al'kesh, so it could not be destroyed. A shot goes to the point under the crosshair, found along a line from the camera; looking up, the cannon's camera drops behind the barrels and that line struck Teal'c himself, seated at the controls (Perception's engine left the gunner out of it). The line now starts level with the barrels: the bolts fly where the cannon points, five hits bring the Al'kesh down and the depot fight goes on. The same applies to every gun the player mans (cannons, turrets, gun seats).
- The 2005 Mission Info page: long objectives wrap instead of running off the page, the page that opens by itself at the start of a mission shows a Continue prompt (Enter, Use, Esc, a click or A on the controller), it opens once you have control, and the Briefing tab is hidden when it is empty.
- The Stargate's chevrons light up one at a time as the gate is dialled, in series order (first lock upper right, the top one last), with a glow on the chevron and its lamp, on every gate (also the one behind the main menu). The glow texture is built on your PC at install time from your own copy of the game; nothing from the game is shipped.
- Online: fixes "This server runs a different Stargate Redial version" when joining the official servers after updating to 0.1.5. The game's packages are now compiled with a fixed configuration, so every install matches the servers whatever your UT2004 settings. Update and you can play online again; the official servers move to v0.1.6.

- **No more crash when a mission part ends after a fight (reported going from M02A to M02B).** The
  squad's and enemies' spoken messages kept references to characters the game had already destroyed; when the next map
  loaded, UT2004's memory clean-up followed them into freed memory and the game closed. These references are now
  released at every map change (single player; online games are not affected).
- **Scripted scenes no longer wait for events nothing sends.** The M02A intro stood still for 20 seconds at its
  last wait, and M13A's execution scene for 5.5 seconds, because the 2005 data waits for events that no object of
  those maps ever sends; such waits now count as already received.
- **Vehicles stop at closed doors.** The Hummvee drove through the M02A stone door and the camp doors while they were
  closed (UT2004's vehicle physics ignores moving doors); a vehicle now stops against a door that is in the way, and
  passes once it is open.
- **No more coloured crosses where an effect has no picture.** UT2004 draws its editor icon, a coloured "+", for a
  particle effect that has no texture: it showed at the M10 hyperspace exit (Prometheus), on the M00 firing-range
  status lights and when the Haaken shield deploys (and in a few other effects). These effects now draw nothing, as
  on the Xbox, where those particles had no picture either.
- **The M00 firing-range lamps keep their grey arm.** The top lamp of each pair had a green arm and cap because the
  map data gives that lamp a green material that the 2005 game did not show (restored: the 2005 footage shows plain
  grey arms).
- **The tutorial's rotating red alarm beacons turn again (restored).** The three red beacons of the final alarm in
  M00 sat still because UT2004 does not turn an object that rides a moving lift; the red beam now sweeps walls, doors
  and characters as in 2005.
- Cutscenes: with bloom on, the black letterbox bars stay black (the glow of gates, chevrons and fires spread over them).
- Checkpoints show "Checkpoint Saved <place>", the 2005 text (was "Checkpoint reached: <place>").
- Staff weapon, first person: while it charges, its crackling arcs show around the staff's head, as in the 2005 PC footage, and the staff hides the parts behind it (only a glint showed in the gap). Third person is unchanged.
- **Mission 16 map leftovers.** In M16C, a Death Glider model left over from a cut fly-past no longer hangs
  motionless in the sky above the valley, and nine groups of pines that stood partly in the air on the
  hillsides are lowered so their trunks reach the ground (a few groups on the steepest slopes still stand
  partly above it: lowering them further would sink their uphill trees). In M16E, a box left high above
  the camp tent by an editor brush that was deleted without rebuilding the map is no longer drawn.
- **Online: no more crash when the server changes map.** At the end of a match a player's game could close on
  the loading screen of the next map (the player then dropped out of the server). On a client the menus and HUD of
  the level being left were never released, so they kept that level and characters already destroyed in memory,
  and UT2004's memory clean-up followed them into freed memory. They are now released whenever a client or a
  listen-server host leaves a level, as single player already did. Servers and players both need this version.
- **Online: no more crash when a Zat pulse is on a character at the moment it dies.** On a player's PC the pulse
  touched the body again while its ragdoll was being set up, and the Zat's disintegration of a fallen body removed
  it halfway through ("Assertion failed: ragIx != INDEX_NONE" or "!actor->bDeleteMe"). That touch is now ignored
  during the setup; a later Zat hit still makes the body disappear, as in 2005.
- **Bullets on armour hit metal.** The 2005 data marks the armour of the Jaffa (head, neck, shoulders, chest
  and feet, depending on the rank), of the Haaken (shoulders, arms, torso) and of the Kull (all over) as metal: a
  bullet there makes the metal impact sound and draws no blood. The port's engine never found which bone a bullet
  hit (its bone search finds nothing on the game's characters), so every hit counted as flesh: blood puffs and
  flesh sounds on solid armour. The port now finds the bone itself; unarmoured parts (legs, forearms...) still
  bleed. Damage is unchanged.

## Additions for PC playability and modern standards

- **Grass on the Mission 02 jungle maps.** The Xbox build has none there, the PC version's playthrough shows knee-high grass
  on the grassy ground of M02A to M02D. Grass clumps (the game's own M02_deco_grass_03_clamp mesh) now grow where the grass ground layers are
  painted. By default the installer bakes them, at full density, into large static meshes on your PC (about
  30 seconds; 2.4 GB on disk, 1 to 1.4 GB more memory on these maps): the grass covers every painted slope and
  clearing up to the fog, lit by the moon like the engine's grass, and the frame rate is higher than with the
  engine's grass (the M02A meadow on the test PC: 144 (about 210 without the cap) frames per second on foot, 144 (about 225 to 250 without the cap) in a vehicle, with the
  usual 144 cap). With the installer option *Grass everywhere in Mission 2 (+2.4 GB disk, +1.4 GB memory)* unticked (or `bBakedGrass=False` under
  `[SGBase.SGDrawDistance]` in `SGAlliance.ini`), the maps keep the engine's grass, which UT2004 draws one clump at
  a time: full height up to about 23 metres, gone by 30 on foot; in a vehicle (the camera sits 15 metres behind
  it) the grass around the vehicle stays as dense as on foot, a lighter edge reaches 53 metres and a sparse low
  carpet of wide clumps reaches 114 metres (about 130 frames per second in a vehicle in the meadow on the test PC).
- **Lamp beams and transport rings as in the PC version's playthrough.** The 63 Jaffa lamp posts of M02A to
  M02D send up their pale light beam (drawn unlit, at four times the texture's opacity; it did not show before).
  The transport rings are matte dark metal instead of bright chrome, with no reflection layer, as in the PC
  playthrough. Built on your PC from your own copy of the game.
- **Haaken energy shield as in the PC version's playthrough.** Both of the shield's materials are missing from
  the 2005 data, so the Xbox build drew six grey rods and no blades. The fan of 24 blades now glows white-violet
  and see-through on both sides (the game's own `GEN_shockwave` texture, drawn additively) and the six spines
  are black, close to the PC footage. Same for every Haaken shield, the player's included.
- **Sparks on armour and metal grates, as in the PC version's playthrough.** In the PC footage, bullets on Jaffa
  armour throw sparks; the 2005 data gives metal-grate surfaces no hit effect at all. Bullets on Jaffa, Haaken and
  Kull armour and on metal grates (the M12 smelter cladding, gratings...) now throw small metal sparks, the game's
  own hit effect for metal walls.
- **Mission 07 B: the palace tower stays in view on the way to the palace.** The 2005 map tells the yard south of
  the West Gate checkpoint not to draw the part of the city the tower is seen through, so the 300-metre tower
  vanished about 176 m from the palace objective and popped back in a few steps further on. That yard now draws it.
  Frame rate unchanged in the measured views.
- **Online, other players now visibly react to hits** (purely visual): in 2005 the hit reactions (the flinch when
  shot) played on the server only, so a network client saw the other characters stay upright. The server now tells the other
  machines about each hit and they play the same 2005 animations (at most one flinch every 0.3 s, so a burst of
  P90 fire does not make a character shiver). No change to damage, timing or the single-player campaign.
- **P90 torch: soft light and an on/off key** (deviation, project lead's decision): the torch projects the
  soft `Torch_Blob` of the same 2005 package instead of the lens photo the 2005 code named (rings and a seam).
  **L** (Controls row *Torch (P90)*) switches it off and on, online too; lit when raised, as in 2005, and off
  stays off while you keep that gun.
- **A torch on every P90 in the campaign** (project lead's decision): in the story missions the standard P90 has
  the same light as the P90 with torch on **L**; it stays off until you press the key. Multiplayer P90s are
  unchanged.
- **Real cinematic skip.** "Press [E] to Skip" ends the scene at once, using Perception's own hard-skip code, which no
  button reached in 2005 (only the cinematic's own scripts are fast-forwarded; the level ends up as after a full
  viewing). The original soft skip stays available: `[SGBase.SGSceneManagerBase] bHardSkip=False`.
- **Skip with your own Use key**: the prompt names the Use key ("Press [U] to Skip"), but a key bound to Use alone
  did not skip. Use now skips a cutscene whatever its binding, and Options → Controls lists such a key on the
  *Use / Skip Cutscene* row again.
- **Difficulty selector** on Options (Easy / Medium / Hard / Insane; default Hard, the 2005 default).
  The four levels are complete in the data, but no 2005 menu set them. As in the original code, the level also scales
  allied soldiers.
- **PC key names in prompts and hints** ("Press [E]" instead of Xbox buttons), following the player's bindings.
- **Keyboard and mouse controls**: rebindable actions, QWERTY/AZERTY presets chosen from the Windows keyboard layout,
  a Sprint key (Shift) in addition to the original double-tap.
- **QWERTZ keyboard preset** (German, Austrian, Swiss and most Central European keyboards). Y and Z swap places on
  these keyboards, so with the QWERTY keys *Take Cover* (Z) sat in the top row and *Team Chat* (Y) next to the
  movement keys. The QWERTZ preset puts Take Cover on Y, next to X, and Team Chat on Z; every other key is the QWERTY
  one. A new install picks it from the Windows keyboard layout. An existing install keeps its keys: choose QWERTZ
  under Options → Controls → Keyboard Layout, or in the installer's Keyboard option.
- **The game in French and German.** Menus, HUD, subtitles, objectives, briefings, hints, chapter names and the
  interlude subtitles can be shown in French or German; the voices stay in English. These are first drafts, open to
  proofreading by the community: the German one is by Gate Wanderers, the French one by the Stargate Redial project.
  A text that has no translation yet shows in English. A new install starts in your Windows display language when it
  is French or German (or in the language you chose in the installer window); an existing install keeps its language
  (English). Change it under Options → Language: the new language applies at the next start from the game's
  shortcuts. The installer and launcher window follows your Windows language too (English, French or
  German), with links to switch. Online, players with different languages still play together, and the messages
  the game sends (kills, flags, pickups, character changes) show in each player's own language; player names,
  the server name and its message of the day stay as written. A translated subtitle line that is one line too
  long for the box is drawn a little smaller, and long menu captions and key names are narrowed to fit.
- **Options from the pause menu** (Perception's commented-out button restored).
- **Any resolution and aspect ratio** (16:9, 21:9, 4K): the menus keep the 2005 4:3 layout, scaled, not stretched,
  centred over the full-width scene (no black bars on wide screens); Hor+ field of view; frame-rate cap up to 240 or unlimited; VSync; FOV setting.
- **Online play through OldUnreal's master server and LAN** in place of Xbox Live / System Link: games hosted from the
  System Link pages stay on the local network; games hosted from the Xbox Live pages, and dedicated servers, are listed
  on OldUnreal's master servers. The installer's `--server` option sets up dedicated servers for Windows and Linux
  ([docs/SERVER.md](docs/SERVER.md)).
- **Discord activity feed for dedicated servers** (optional, off by default; not in the 2005 build): with
  `Discord=True`, a server-side package (never downloaded by players) sends the server's events to a small relay that
  posts players joining and leaving, kills, match results and map changes in a Discord channel, with the server
  owner's own bot ([docs/SERVER.md](docs/SERVER.md)).
- **Graphics, audio and mouse options** on the game's own Options pages: renderer (Direct3D 9 / OpenGL / Direct3D 11),
  anti-aliasing 2x–8x (OpenGL / Direct3D 11), texture filtering (bilinear to 16x anisotropic), character shadows, world detail,
  bloom on/off (Direct3D 9 / Direct3D 11), scope depth of field (off by default), 3D audio (HRTF), sound channels, mouse smoothing. A new install starts with every graphics
  setting at its highest (UltraHigh textures, 16x anisotropic filtering, shadows, world detail, bloom), with only the 2005
  build's effects; an update keeps your own settings.
- **Graphics Quality presets (PC settings).** Options → Video → Graphics Quality: Low, Medium, High (default, the
  0.1.8 look) or Extra (High plus ambient occlusion), and Custom as soon as one setting is changed by hand. A preset
  sets the grass, the shadows (characters and scenery), the kept decals, dynamic lights and detail textures, and the
  Direct3D 9 effects (anti-aliasing, sharpening, ambient occlusion, per-pixel lighting); resolution, frame cap,
  texture detail, filtering, the motion blur, the HD texture level and the other rows stay as you set them. Every
  install starts on High. The Graphics Quality row is the first row of the Video page.
  - **Grass** row (no reinstall): Off, Near, Medium (the engine's grass near you) or Everywhere (the grass baked by
    the installer, up to the fog; Medium when it is not installed). The baked grass now follows the engine's foliage
    setting too: with foliage off (the Low preset keeps it on) it is neither loaded nor drawn.
  - **Effects** section of the Video page (one page, which scrolls with the mouse wheel, the scroll bar, the keys
    and the controller; the former *Effects...* sub-page is gone): Anti-Aliasing (Auto, Off, Post, MSAA 4x, MSAA 8x,
    Post + MSAA; Auto = MSAA 4x where the graphics card allows it, else Post), Sharpening (Off, Auto, Light, Strong;
    Auto = light with Post, none with MSAA), Ambient Occlusion (Off, On), Per-Pixel Lighting (On, Off), Bloom, Scope
    Depth of Field, **Motion Blur** (off by default and in no preset; a Motion Blur Alpha slider from 40 to 250:
    lower = stronger blur, 100 by default; applies at once, off in menus, the pause menu and the scope), and the HD
    texture level (Original / 2K / 4K, with the level installed; applied at the next start from the game's
    shortcut). Anti-aliasing, sharpening, ambient occlusion and per-pixel lighting apply at the next start from the
    launcher.
  - **Direct3D 9 effects file**: these effects come from our own `d3d9.dll`, which the installer puts in UT2004's
    `System` folder (it does nothing unless the game is started as Stargate Redial). A `d3d9.dll` of another tool
    found there (ReShade, dgVoodoo...) is kept as `d3d9_sgaa_next.dll` and keeps working through ours; an update
    or a repair replaces only our file, and uninstalling puts the other tool's file back.
- **Updates show the installer's options page** (grass, HD textures Original / 2K / 4K, keyboard, controller) with your
  previous choices ticked: clicking *Update* keeps them.
- **Bloom together with anti-aliasing**: the bloom, the pause-menu blur and the sniper scope's live lens now also
  work on the Direct3D 11 renderer, so its 2x–8x anti-aliasing no longer costs the 2005 glow. The glow now sits on
  its light and is blurred smoothly: before, it was pulled toward the middle of wide screens (a ceiling light's
  halo lay on the wall below it), too weak, and small lights left ghost copies around them.
- **Emissive glow** (Perception's PC effect; the Xbox build switched it off): lights, consoles, crystals and force
  fields of missions 15, 19, 20 and 21 glow softly, on top of the bloom; on with the Video page's Bloom row. The
  glowing materials are listed from your own copy of the game at install.
- **Scope depth of field** (Video row *Scope Depth of Field*, off by default; Perception's PC effect, absent from the
  Xbox build): in the sniper scope and the binoculars, what the crosshair points at stays sharp and nearer and
  farther things are softly blurred (Perception's code focused at a fixed distance per zoom step). Direct3D 9 and
  Direct3D 11; about 1.5 ms per frame while you look through the scope.
- **Restart prompt for settings that apply at the next start**: when you save the Video or Audio page after changing the
  Renderer, Anti-Aliasing, 3D Audio (HRTF) or Sound Channels row, a message offers *Restart now* or *Later* (also from the
  pause menu). *Restart now* starts the game again with the same shortcut options (the main menu opens again; a game in
  progress is not kept); *Later* keeps playing and the setting applies the next time you start. Nothing is shown when no
  such row changed.
- **Direct3D 11 safety net**: Direct3D 11 (an experimental choice on the Video page; Direct3D 9 stays the
  default) needs a Direct3D 11 graphics card (feature level 11_0). When it cannot start, the installer and the
  game's shortcut use Direct3D 9 (UT2004 would stop with an error), and a start that failed on Direct3D 11 makes
  the next one use Direct3D 9.
- **Sharper character and vehicle shadows**: the shadow texture is 512 x 512 instead of the engine's 128 x 128, so a
  shadow shows the outline of the body instead of a blurred blob. Same size, direction and darkness on the ground
  (Perception's own code listed 512 as the "High" shadow setting of a never-finished option).
- **Tree shadows** (addition; the 2005 build had none): trees cast a shadow on the ground, shaped like the
  tree and falling away from the sun (or the moon in the night jungle). In 2005 the jungle palms were left
  out of the maps' lighting, and terrain lighting is far too coarse to show a tree's shadow, so trees stood
  on evenly lit ground. The forty nearest trees within about 380 metres get a shadow; the *Shadows* row of
  the Video page turns them off together with the character shadows.
- **Shadows for every character** (addition): the SGC staff, the Tok'ra, Jacob and the other non-combat characters
  had no shadow in 2005 (their classes never asked for one), unlike SG-1 and the enemies. They now get the same
  shadow, switched by the *Shadows* row of the Video page. The invisible Reetou stays without one.
- **Shadows for rocks, statues, walls and other outdoor scenery** (addition): big rocks, statues, wall pieces,
  ruins, houses, tents, crates and similar scenery standing on open ground now cast a shadow on it too, like
  the trees (the forty nearest pieces within about 300 metres), in the campaign and in multiplayer. In 2005
  their shadow was baked into the map lighting, which on open ground is stored far too coarsely to show it.
  Same *Shadows* row of the Video page.
- **Shadows fade in and out with distance** (addition): tree and scenery shadows no longer appear or vanish at once
  at the edge of their range or when a nearer tree or piece takes a shadow over; they fade over the last 75 to
  115 metres, far out in the distance fog. Character shadows are drawn out to 76 metres and vehicle shadows out
  to 95 metres (23 metres for characters in 2005, 29 for vehicles in UT2004) and fade out over their last 30 %.
- **Draw distance at its maximum** (addition): the Xbox build stopped drawing each piece of scenery at its own
  distance, 20 to 400 metres (rocks, ruins, plants, walls, doors: 10,498 pieces in the 73 maps), and hid whole
  parts of a level depending on where you stood, so scenery appeared a short way ahead of you. Everything is now
  drawn as far as the map's own distance fog lets you see. No more sudden fog switch in a few map pockets: where
  a bit of a map belonged to no zone, the distance fog of the whole view went off and on in one step as you
  walked in and out of it (a far rock looked soft, then crisp a few steps later); those pockets now have the fog
  of the zones around them (16 maps where all zones share one fog: M02A-D, M07A-B, M13A, M13C, M14A-C and five
  multiplayer maps).
- **Smoother skies**: the 2005 skies are small compressed textures stretched over the whole sky, so their
  4x4 compression blocks showed as square steps. On your PC the installer decodes the 29 sky textures (domes,
  bands, clouds, mist), smooths the block steps while keeping stars and outlines sharp, and stores them
  uncompressed (8.5 MB more on disk). Star fields, planets and world textures stay as they are;
  `--skies keep` keeps the 2005 textures.
- **Scenery no longer blinks in and out**: with the static-mesh batching of OldUnreal's UT2004 engine, lamps, pipes,
  crates and desk objects of the 2005 maps disappeared and reappeared every few frames, even standing still (seen
  in the SGC levels). The batching is switched off for every install, including existing ones; the cost is a few
  percent of frame rate.
- **More resolutions** in Options > Video: 2880x1620, 3200x1800 and 5760x3240, the sizes NVIDIA DSR and AMD
  VSR offer, listed when the display driver supports them.
- **Readable drop-down lists** on the Options pages: an open list (Texture Filtering, Resolution, Sound Channels,
  Pad Look Speed, Outfit...) shows its items in the same font and size as its closed box. In small windows the
  items were tiny capitals about 6 pixels high, and one size smaller than the box at higher resolutions.
- **Game controller** (Xbox 360/One/Series, XInput) with the original 2005 Xbox layout: A jump, B cloak, X use / skip /
  reload, Y last weapon, RB concentrate fire, LB take cover, RT fire, LT secondary fire, d-pad weapon selection /
  binoculars, Start pause, Back mission information, stick clicks crouch / zoom; the 2005 stick response is reproduced.
  Options → Controls: Controller Off / On / Detect (restart) (turned on by the game at start when a controller is found), Pad Look Speed, Invert Pad Look.
  All menus work with the pad; prompts and hints name pad buttons while the pad is in use.
- **Multiplayer pages use PC terms**: "System Link" is now "LAN" and "Xbox Live" is now "Internet" in titles, buttons,
  hints and status lines.
- **Multiplayer bots** (DeathMatch, Last Man Standing, Team DeathMatch and Capture the Flag; not in the 2005 build):
  the host's map page has *Bots* (none to 15) and *Bot Skill* (0 Very Easy to 7 Elite, default 6 Expert) rows,
  remembered for the next game; a game with bots starts at once, without waiting for a second player. In Team
  DeathMatch and Capture the Flag the teams are SG-1 (O'Neill, Carter, Jackson, Teal'c) against the Jaffa. In Capture
  the Flag (CTF-Abydos, CTF-LostCity, SGCTF-AbydosVsSGC) bots attack the enemy flag, defend their base, bring their
  dropped flag back, escort their flag carrier and hunt the enemy's.
  Bots playing O'Neill, Carter, Jackson or Teal'c sometimes say one of their character's own game lines (a taunt or
  an "enemy down" line) after a frag, at most once every 25 seconds; the Jaffa and the other characters stay silent.
  Bots are hurt by the Zat gun, the shock grenade and the ribbon device as players are (all three slow, and the Zat
  and the shock grenade then kill, by the rule below; before, these three weapons did nothing to a bot, whoever fired
  them), and they use the Zat's and the ribbon device's 2005 charge as players do (about two
  shots, then another weapon, or a grenade, while it refills). Bots fire the pistol, the P90, the shotgun and the
  sniper rifle at a player's rate (they fired two shots per firing animation).
  Bots play with UT2004's bot AI on a navigation network the
  game builds when the map loads (the 2005 multiplayer maps have none), and they use the Stargates, rings and
  ladders. Servers: `?MinPlayers=N` / `?BotSkill=0-7`, and the console commands AddBots, KillBots and SetBotSkill.
  Players joining need nothing.
  In Last Man Standing a bot that sees nobody goes looking for the other players instead of waiting or
  wandering: it heads for roughly where one of them is (the nearest, players before bots; it still has to see him
  to shoot), never more than one bot after the same player while six or more are left, two with four or five, and
  everyone once three are left. A bot backs off only when badly hurt and only for a few seconds (two bots could
  keep backing away from each other for the rest of a round), and it charges an enemy it sees out of its weapon's
  reach. On DM-Langara bots step off the train track when a train comes and wait at the side until it has passed.
  On DM-KelownanTrain bots no longer jump or step off the cars into the void (no jump or drop whose arc comes
  down out of the world, the edges of the cars avoided when they can); in every mode they charge an enemy they see
  out of their weapon's reach and, when they and the enemy they were after have just swapped places through the
  rings or a Stargate, wait there a few seconds (Last Man Standing only before: two bots could swap places through
  Ha'tak's rings or shoot at each other from deck to deck for minutes); they throw no grenade that would come down
  next to them (thrown at cover a few steps away) and run from their own grenade, they let go of a staff charge
  when the blast would reach them, and on DM-Langara they no longer run from a grenade onto the track in front of
  a train.
- **Bots look for the other players on big maps** (DeathMatch and Team DeathMatch; not in the 2005 build). A bot
  that has had no enemy for a few seconds (and spawned at least 10 seconds ago) and has nobody within about 40 m
  heads for roughly where the nearest enemy is, instead of wandering after items: bots and players alike, at most
  two bots after the same one, and nobody is sought in his first 10 seconds after a spawn. It still has to see or
  hear him to fight. On small maps the bots nearly always have someone in sight, so nothing changes there; on
  DM-Hatak a player is no longer left alone for minutes, and bot Team DeathMatch matches there are about a third
  shorter. A server can leave Team DeathMatch out with `?SGBSoftTDM=0`. In every mode a bot stuck at the top of a
  ladder (it could not step off toward its next spot) now lets go of it.
- **Even teams with bots** (Team DeathMatch and the other team games; not in the 2005 build): the number of bots a
  server fills in is now always even, so both teams have as many. Team DeathMatch on DM-Subterranean, whose seven
  usable starts gave 4 against 3 in every match, is now 3 against 3. Deathmatch and Last Man Standing are unchanged.
- **Project label on the main menu**: "Stargate Redial V0.1" and "by the Stargate Database team - stargatedatabase.link"
  in the bottom-right corner of the screen (outside the original 4:3 art on wide screens). Not in the 2005 build.

- **Installer**: every tool it runs is the project's own code (no third-party decompilation tools are downloaded),
  and the game files are checked against the project's own hash list.
- **Faster first start**: at its first start UT2004 lists the maps of the mod by loading each one's summary, which
  kept the logo screen up for minutes on a slow disk. The installer now has UT2004's own tool write that list
  (`<UT2004>\System\<map>.ucl`, the same files the game writes) after each install or update, in a few seconds, so
  the first launch reaches the main menu about as fast as the next ones. A UT2004 never started before still lists
  its own maps once. Uninstalling removes these files.
- **Installer: a game running from another folder no longer blocks the install.** The installer refused to run
  ("close UT2004.exe, UCC.exe first") whenever any UT2004, UCC or UnrealEd ran on the PC, even from another UT2004
  folder. It now counts only the ones started from the UT2004 folder it installs into (and names that folder).
- **Installer: a failed compile says why.** When UT2004's compiler stopped early, the install log showed only
  "Exiting due to error". The log of that step (`compile.log`) now also holds the compiler's last messages and the
  end of its `UCC.log`, which name the file it could not load.
- **Installer: an incomplete UT2004 is found before the long steps.** Before it starts, the installer checks that
  every file UT2004's own packages load during the compile is in your UT2004 folder (about a second). A missing
  file, for example `Animations\ThunderCrash.ukx` (loaded by `XGame.u`), used to stop the install about ten
  minutes in with "Exiting due to error". The installer now stops at once, names each missing file and the
  package that needs it, and asks you to repair or reinstall UT2004, or to copy the file from another install.
- **Updates replace the update-check launcher**: an updated install kept the `SGAlliance\Launcher\Stargate
  Redial.exe` of its first version (the installer took it for unchanged: same size and same file date in every
  release zip). It is now compared by content and replaced when it changed.
- **Quick save and quick load** (F5 / F9; rows Quick Save and Quick Load on Options → Controls): Perception's own
  QuickSave/QuickLoad commands, which no key or menu reached in 2005, on the port's save system. A quick load puts you
  back where you saved, and the level's scripted events carry on from there. F9 also works on the pause menu and on
  the MISSION FAILED page, and Load Game lists the quick save and its backup. Refused during cutscenes and in
  multiplayer. Retry and checkpoint loads still restart the level's scripts, as in 2005. The screenshot key moves
  from F9 to F12.
- **Multiplayer scoreboard on Tab** (pad Back): hold it to show the game's own scoreboard page (players, ping, kills,
  deaths) instead of the empty Mission Information page, as in UT2004. In 2005 it appeared only after a death, at the
  end of a match, or on F1. Single player is unchanged.
- **The LAN server list updates itself** while it is open (in 2005 it asked the network once, when the page opened).
- **Server names in the server lists**: the LAN and Internet lists show each server's name in a first column, as
  UT2004's browser does (a long name ends with "..."); the column titles read Server, Map, Game Type, Players.
- **Version check in the server lists**: each server announces its Stargate Redial release; the LAN and Internet lists
  dim a server of another release; a Version column gives every server's release ("v0.1.8", or "?" for a server older
  than the rule), so the name stays readable; the line under the list gives the full name of the row you point at or
  select and, for another release, "This server requires v0.1.7."; joining one anyway says
  "This server runs Stargate Redial v... You have v..." instead of UT2004's "Server refused to send" message. The columns
  are sized to what the list holds (the server name gets the most room; the map is shown without its DM-/CTF- prefix
  and the game mode in the player's language). The Players column counts bots: "0+6/16" (UT2004 itself only counts
  humans), and the line under the list says "6 bots"; the server publishes the rules NumBots and BotNames for this.
- Also, on the website (not a game change): an online server browser on Stargate Database shows which Redial servers
  are up, their version, map and players, and lets you copy the address to join:
  https://stargatedatabase.link/en/games/alliance/servers/
- **Faster typed text**: tutorial hints and mission briefings type three times faster than in 2005
  (`[SGGUI.SGScrollText] TypeSpeed=1` restores the 2005 speed). As in 2005, Enter, pad A or a click shows the whole
  text at once, and a second press continues.
- **Sniper rifle and binoculars**: the right mouse button raises and lowers the scope (2005: the zoom key / middle
  button only); with the sniper scope up, the middle button steadies the aim (2005: the secondary fire). The pad keeps
  the 2005 buttons.
- **Shorter Internet menus**: Multi-Player → Internet opens the match menu at once (the Xbox Live sign-in page is
  skipped); it shows Create Match and Find Match, which opens the server list at once (Instant Match, which did the
  same, is hidden; the empty Match Filters page is skipped).
- **Window title and taskbar**: the game window is titled "Stargate Redial: The Alliance" instead of "Unreal
  Tournament 2004". Started from the Play shortcut, it also shows the Redial icon (title bar, Alt+Tab, taskbar) and
  gets its own taskbar button named "Stargate Redial: The Alliance", apart from any plain UT2004 window; pinning that
  button pins the Play shortcut.
- **Shortcuts**: the game's shortcut is named "Stargate Redial - The Alliance" (was "Play Stargate SG-1 The
  Alliance"). The installer always adds it to the Start menu, and puts it on the desktop unless the box is unticked
  (ticked for a new install; an update keeps the previous choice). An update removes the old-named shortcuts.
- **Sharper HUD text at high resolutions**: subtitles and HUD labels use a larger size of the same 2005 font (the game
  font up to its Huge size, Tahoma up to 36 px) instead of magnifying the small one; same size and layout.
  `[SGBase.SGHudScale] bSharpFonts=False` restores plain magnification.
- **Sharper loading picture**: the 2005 loading picture is a small 512x512 compressed texture stretched across the
  whole screen (5 screen pixels for each of its pixels at 2560x1440), so it looked blocky in full screen. The
  installer now makes a 2048x2048 copy of the same picture on your PC (the compression blocks smoothed, then
  enlarged 4 times; no new art) and the loading screen draws it, framed exactly as before. An empty
  `HDBackgrounds=` under `[StargateGame.SGServerLoading]` in SGAllianceUser.ini brings back the 2005 texture.
- **Menus work with the mouse**: one click chooses a map, chapter, team, game mode or server (as Enter); on the
  multiplayer character pages a click only selects the character (picture, Outfit and Pack rows follow), and the
  *Start* button at the bottom right (*Next* when hosting, Enter or a double-click) confirms;
  in the saved game and Controls lists a click selects the row and a second click or a double-click
  chooses it. One item is highlighted at a time, as usual on PC: the button, option or list row under the mouse
  takes the highlight (and the focus Enter acts on), and the arrow keys, Tab and the pad still move it; a list's
  selected row stays framed, dimmed, while another control has the focus. Up/Down also move between buttons, like
  the pad's d-pad.
- **Exit Game button** on the main menu, from Perception's earlier main menu in the 2005 data; it asks for
  confirmation, like Escape.
- **Console**: the key that opens it (² on AZERTY keyboards) closes it again, and one Escape closes it. Tab also
  closes the Mission Information page (Escape only before).
- **Multiplayer outfits**: Options → Multiplayer has an *Outfit* row (Standard / Desert / Black)
  that dresses O'Neill, Carter, Jackson, Teal'c and Graham Coulder in the 2005 build's unused desert and black
  SG-1 uniform textures; every player sees it, bots pick one at random. Team games stay readable (SG-1 against
  Jaffa).
- **Multiplayer player name**: the same page has a *Name* box (on-screen keyboard with Ins or pad Y) for the
  name other players and the game list see; the default is *Player*.
- **Outfit and Name when hosting or joining**: the character page of the host and join flows has the same *Outfit*
  and *Name* rows as Options → Multiplayer (and its *Player Name (Ins)* button); what is set there is kept for the next games.
- **Multiplayer weapon packs** (project lead's decision, a deliberate change of the 2005 balance): every player gets
  the pack chosen under *Outfit* on the character pages and Options → Multiplayer (its contents shown with their icons
  in a box under the rows; one pack is remembered per side). Tau'ri, who keep the 2005 pistol: Assault = P90 + frag
  grenades, Close Quarters = Shotgun + C4, Marksman = Sniper rifle + frag grenades, Zat = Zat gun + frag grenades,
  Staff = Staff weapon + frag grenades. Goa'uld, who start without the pistol: Warrior = Staff weapon + shock grenades,
  Zat = Zat gun + shock grenades, Lord = Ribbon device + personal shield (the shield belt of the map pickup) + Zat gun,
  no grenades. Grenades and C4 come in the amount of their 2005 map pickups. The side is the team in team games, else
  the character (Jaffa and Goa'uld are Goa'uld; the Tok'ra, allies of Earth, are Tau'ri). Bots take a random pack of
  their side. The Stinger and the shield stay map pickups. A server keeps the 2005 pistol-only start for everyone with
  `?SGPacks=0` or `[SGBase.SGPacks] bPacks=False` (see SERVER.md).
- **Joining a Last Man Standing round already under way** (project lead's decision): if no other player is in the
  round (bots only), the round starts again at once, lives and scores back to the start, so you play it whole against
  every bot; if other players are in it, you watch with the spectator camera and play the next round.
- **A Last Man Standing round ends when one player is left**, also when the second-to-last player dies without a
  killer (his own grenade, a fall, a train); before, the round went on with a single player until the time limit.
- **Zat'nik'tel and shock grenade in multiplayer: the first hit slows, the second kills** (project lead's decision,
  a deliberate change of the 2005 balance, where one hit killed a player at once): in every multiplayer game the
  first Zat hit or shock grenade blast that reaches a player slows them to half speed for 5 seconds. They can still
  fire, aim, jump and change weapons, and Zat arcs crawl over them so everyone sees who is slowed. A second hit, Zat
  or shock grenade, from anyone, within those 5 seconds kills, credited to whoever fired it; once the 5 seconds are
  over, the next hit slows again. Nobody is knocked down any more (earlier Redial releases knocked the player down
  at the first hit). A charged personal shield still absorbs the hit first and prevents the slow; a teammate's Zat or
  shock grenade does nothing while friendly fire is off (in 2005 both killed teammates, and the shock grenade its thrower too); your
  own grenade follows the same rule; the shock blast reaches only the players in its line of sight (in 2005 it went
  through walls and floors). Bots are slowed and killed the same way and follow a slow up with a second Zat shot.
  Servers can tune the slow under `[StargateGame.StargateDeathMatch]`: `ZatSlowPct=0.5` (speed factor) and
  `ZatSlowTime=5.0` (seconds). The single player game keeps the 2005 rule.
- **Ribbon device in multiplayer: it slows instead of throwing back** (project lead's decision, as for the Zat and
  the shock grenade): its ball still does its 150 damage at once, then slows the player hit to half speed for 5
  seconds, with the Zat arcs, instead of throwing them back and keeping them down for 2 to 3 seconds. Every ball
  starts the 5 seconds again; the ribbon device never kills by the two-hit rule itself, but a Zat hit or shock
  grenade blast on a player it slowed kills. A charged personal shield (any charge left) prevents the slow and still
  absorbs the damage. Bots are slowed the same way and follow the slow up with the Zat. The single player game keeps
  the 2005 knock-back.
- **No knock-back in multiplayer** (project lead's decision): in every multiplayer game nothing throws a player or a
  bot back, knocks them down or makes them stagger any more. The frag grenade, the C4, the Stinger, the staff
  weapon's strikes and the other 2005 knock-backs only deal their damage, unchanged (a C4 charge or a melee strike
  deals it at once instead of when the victim lands). Blasts still push you as in UT2004, but you keep control. The
  Zat gun, the shock grenade and the ribbon device slow, as above. The single player game keeps the 2005
  knock-backs.
- **Change Character in game** (PC convenience): Escape → *Change Character* opens the character page (character,
  outfit, name, pack; in team games your team's characters only); *Apply* respawns you at once at a spawn point with
  the new character and pack, with no death, score or life counted. If you were hit in the last 5 seconds, carry a
  flag, drive a vehicle or are dead, the change waits for your next respawn, and a message says so.
- **No visible profiles: the game uses one automatic profile** (project lead's decision; 2005's profiles were for
  several players sharing one console, and 2005 asked for one on the Single Player, Multi-Player and Options paths).
  It is made without any page at the first launch (named *Player*, also the default multiplayer name) and holds the
  saves, checkpoints, quick saves, story progress, settings, keys and the multiplayer name, outfit and packs. No
  button or page selects, creates or deletes profiles, and Options opens straight on its options (2005: "Edit
  Profile", with a Name box for the profile). An install that already had profiles uses the one played last (else
  the one with the most recent save); the others stay on disk, untouched.
- **Extras hidden**: the main menu's *Extras* opened an empty 2005 placeholder page ("Extras should go here"); the
  button is hidden and Exit Game takes its step.
- **Continue in the Single Player menu too** (project lead's decision): the Single Player menu's first button is the
  main menu's Continue, with the same action (the most recent checkpoint or quick save) and the same rule (greyed
  while there is no save, checked again each time the menu shows); the 2005 buttons move down one step.
- **Real buttons for the menu actions** (project lead's decision, PC convenience): the 2005 prompts at the bottom of the
  menu pages ("[Esc] Back", "[Enter] Select") are framed buttons in the frame of the main menu's buttons, with the
  action first and its key after it: **Back (Esc)** on the left, the page's action on the right (**Select (Enter)**,
  **Load (Enter)**, **Start (Enter)**, **Next (Enter)**...), the others between them (**Delete (Del)**, **Player Name
  (Ins)**...). The button under the mouse lights up and takes the highlight; a click or Enter presses it, and it acts
  on the row or item the page had selected. Keys and the pad work as before; while the pad is in use, the 2005 pad
  icons come back.
- **Internet page Back button**: the Internet page (Create Match / Find Match) has a Back button like the LAN page (on
  PC it opens straight from Multi-Player; 2005 came back to it from a sign-in page with its own Back).
- **Kill messages name the weapon** (project lead's decision): "X was killed by Y (Ribbon Device)." and "You were
  killed by Y (Shotgun)!", from the weapon in the killer's hands. Kills that have their own 2005 wording (Zat, melee,
  explosions) are unchanged.
- **Multiplayer HUD portraits** (project lead's decision): the Jaffa, the Goa'uld, the Tok'ra and Walter, who have no
  HUD portrait in the 2005 data, and Graham Coulder, who showed O'Neill's, use their 2005 picture from the character
  selection menu.
- **Jaffa holding the pistol** (project lead's decision): the Jaffa animations have no pistol set, so 2005 showed them
  holding it in the staff pose; they now hold it with their Zat animations.
- **Charge percentage**: the HUD's charge number of the Zat gun, ribbon device and staff weapon reads as a
  percentage (70%).
- **Multiplayer text chat**: **T** talks to everyone, **Y** to your team (UT2004's Talk / TeamTalk),
  new Controls rows *Chat* / *Team Chat* (and *Screenshot*, F12, so the screenshot key can be changed); new and
  existing players get T / Y where those keys are free. The 2005
  Xbox game used the headset; its PC code only sent the console's `say` lines to the dialogue box, one at a time for
  2 s. They are now a chat list under the portrait (names in team colour, fading after 10 s), and the typing line
  is drawn at the bottom left in the HUD's style.
- **Discord feed: public chat**: dedicated servers with the Discord feed also post players' public
  chat in the server's channel (sanitised, rate-limited; never team chat, never bots); the event log keeps those
  lines.
- **Quick voice menu** (user decision): in multiplayer, **V** (Controls row *Voice Menu*) opens a short list of
  lines your character says in its own 2005 voice (Taunt, Affirmative, Negative, Enemy spotted, Take cover,
  Concentrate fire, Ready: only those its 2005 voice pack has), heard by nearby players; the text shows in the chat
  list (team lines to the team). The 2005 Xbox game had only the headset; these lines were the story squad's.
  Deviation: the Jaffa (Horus, Serpent, Jackal) have no Taunt or Attack line in 2005, so their Taunt and Attack!
  entries play their own 2005 combat shouts (their attack recordings). Walter and Coulder, and the Goa'uld and Tok'ra,
  stay without lines (the SGC soldiers' voice pack is empty in the 2005 build).
- The event horizon is round (not in 2005). In the 2005 data the horizon is an upright oval that spills over the inner ring at the top and bottom of the gate; it is now a circle that fits the opening.
- The gate's symbol ring is brought forward (not in 2005). In the 2005 data the ring sits 33-38 units deep, behind the horizon; it is moved 33 units forward so the symbols show.
- Blood (option OFF by default). Options, Video, Blood: pools of blood under bodies and splats on walls and floors where a character is hit. The spray of the flesh-hit blood effect, which looked like a fountain, is also toned down (not in 2005).
- A hand on the Zat in first person (not in 2005, where the Zat has no hand). The hand holds the grip and sits on the model without clipping. The Goa'uld use the Jaffa hand set for their hand on the weapon.
- Shell casings also fly out of the M60 emplacements (M16A, M16B, M16G) and the Hummvee's gatling gun (not in 2005).
- The P90's shell casings drop downward, out of the bottom of the gun as on the real weapon, in first and third person (not in 2005: the 2005 casing data, shared with the pistol and the shotgun, which keep it, throws them up and to the right).
- **Bodies and battle marks stay longer.** In single player a body is removed only once it has been dead for 120 seconds and no one can see it (2005: 30 seconds; multiplayer is unchanged). Bullet holes, scorch marks and blood pools stay 60 seconds, even while you look away, instead of 5 seconds, and no longer vanish a second after they leave the screen; at most 150 stay at once and the oldest goes first (change, not in 2005).
- Xbox-style controllers work out of the box: the controller is turned on when the game starts, RT fires and LT uses the alternate fire (both ways Windows reports the triggers), and the pad buttons no longer repeat on their own when a menu opens.
- Controller and keyboard/mouse work side by side: the on-screen button prompts follow the last device you used.
- Menus are fully playable with the controller: left stick and d-pad move, A selects, B goes back, Start pauses, and YES/NO pages move left and right.
- Squad orders with the controller as on the 2005 Xbox: hold RB, pick a squad member with the d-pad or the left stick, release on the target. A hint line shows how (keyboard: hold X and use the mouse wheel), and CLEAR ORDER is no longer cut at the screen edge.
- Options, Controls, Controller: Off / On / Detect (restart). A controller switched on after the game started is not seen until the game restarts; Detect restarts the game to find it.
- The installer option --gamepad on|off now also records your choice, so the game's own start-up detection does not turn the controller back on after --gamepad off.
- **Music and speech are encoded at a higher quality**: Ogg Vorbis quality 7 instead of 5 (change, not in 2005, where the sound is 4-bit ADPCM). The installer re-encodes the music and speech of an install made at the old quality; the audio takes about 80 MB more disk space (38 %) and the same time to convert.

- **New option: Unlimited Sprint** (Options, Controls; Off by default). On: the sprint has no stamina limit and does not
  stop when you strafe or turn sharply; releasing forward or crouching still stops it. Single-player story mode only:
  online, the normal sprint rules always apply.
- **Loading screen with a controller**: while you play with a controller, the loading screen is the 2005 one with the
  controller layout (keyboard and mouse keep the PC screen). The first mission you load keeps that screen, paused,
  until you press A (or Enter, Space, Esc, a click), so the layout can be read (change, not in 2005).
- **The objective marker stays on its target while you drive.** In a vehicle the marker on the HUD turned with the
  vehicle instead of staying where the objective is (change, not in 2005).
- **Objectives without text are never shown**: no notification, no row in the list (their HUD marker stays). With no
  objective to show, Mission Info opens on the BRIEFING tab only (change, not in 2005).
- **Tutorial (M00)**: the final alarm is heard throughout the base, and a firing-range target that is hit always
  finishes falling and counts; a second bullet or pellet no longer sends it back up (change, not in 2005).
- **Shorter muzzle effects.** The muzzle light of the P90, pistol, sniper rifle, shotgun and Kull disruptor goes out
  0.08 second after each shot (it lingered), the flame lasts 0.1 second and the smoke 0.3 second (it hung in front of
  the weapon during bursts). The ribbon device keeps its 2005 timing (change, not in 2005).
- **A portrait for every interlude speaker.** The 2005 portraits cover the SG-1 team, Thor, Walter and the Grey;
  General Hammond, Jacob Carter, Jonas Quinn, Oma Desala, Shifu, Sgt. Siler, Anubis and the First Prime of Anubis
  showed their name only. They now have a picture from the *Stargate SG-1* television series next to their name,
  framed like the 2005 portraits (Dr. Fraiser has one too, for her lines that no interlude plays yet). © MGM, used
  in this free, non-commercial fan project and removed on request (NOTICE.md). The installer packs them on your PC
  into the mod's `Textures/SGInterludePortraits.utx` (change, not in 2005).

## Perception's own PC code used instead of the Xbox variant

The game's scripts contain both Xbox and PC variants of some passages; the port uses Perception's PC variants (project
decision), except where a PC line is broken. Visible differences from the 2005 Xbox build:

- The notification box (checkpoints, objectives) uses the PC version's default HUD font; the Xbox build used SmallFont.
- The binocular zoom shows the PC version's static fuzz, growing with the zoom step; the Xbox build had none.
- The loading screen (between levels and while joining a server) shows the game's own loading picture, a Horus
  guard in a Stargate with "LOADING . . .", across the whole screen width as Perception's PC build showed it, instead
  of the Xbox controller layout (user decision). The game type's line and the map name are written small under it.
- Debug messages the 2005 build showed on screen are not shown: a red chat line when a scripted sequence broke, and a
  placeholder text for an empty notification.

## Restored (present in the 2005 build but never wired)

- **Last Man Standing** (multiplayer): Perception's complete mode (five lives; the last player with lives left wins) was
  switched off in the 2005 game-mode list; it is listed again under Multiplayer → Host, plays on the seven deathmatch
  maps and appears in the Internet server list.
- **Build stamp**: the 2005 build date is no longer shown on the main menu; only the Stargate Redial label is (bottom right).
- **Original Xbox button icons in the menu prompt bar**, shown while the controller is in use.
- **Squad members crouch out of your line of fire** when you shoot past them (switched off for the May 2005 E3 demo).
- **P90 with torch**: Carter's and Daniel's P90 in M20C and the six SGCTF-AbydosVsSGC pickups shine their flashlight
  while raised (in 2005 they were a plain P90).
- **Bullet and grenade effects per material**: glass, metal, metal grates, sand, snow, carpet, ice, dirt and grass get
  their own marks, wood its wood chips, water its own splash.
- **Windows shatter**: a window that breaks (DM-WorstCaseScenario, SGCTF-AbydosVsSGC, mission 18) bursts into glass
  shards that fall, settle and vanish after 10 s; the 2005 effect was switched off and could not even be created.
  Online every player sees the shards (each PC draws them; nothing extra is sent), and the burst of any breakable
  object (the Lost City pots...) now shows for every player, not only for the host.
- **Hummvee door and ignition sounds** when you get in (the engine starts after it) and the door sound when you get out.
- **SGC card readers** buzz "access denied" with "This door has already been secured!".
- **M19 and M20 play their own music** (in 2005 they played M07B's and M01's).
- **Stinger launcher** can be raised, fired and switched away from: its own first-person animation set is linked when
  the mesh has none (in 2005 it was stuck and blocked weapon switching).
- **Team Deathmatch ends at its frag limit**: team kills count for the team, as in the UT2003/UT2004 TeamGame the mode
  was copied from (in 2005 it never ended). Capture the Flag is unchanged.
- **M02C**: the third positioning device plays its start sound and hum when Daniel activates it, like the first two
  (its sound script waited for an event nothing fires).
- **M07B**: after the palace talk, Carter walks to the last symbol and calls "Daniel, over here!" (her script waited
  for an end-of-talk event nothing fired).
- **M21D**: a picture-in-picture view shows the pod-room doors opening after the third crystal (the inset camera was
  placed, but no event matched its name).
- **M20A**: the air-filter door consoles beep when the doors are activated (their sound scripts waited for the wrong
  event names).
- **M16A**: SGC soldiers carry their P90 (six squad rosters misspelled the weapon class; in 2005 they were unarmed).
- **Map list filter**: the *Filter* box of the multiplayer host's map page is on screen, in the menus' own style, and
  keeps the maps whose name starts with what you type (2005: wired to nothing and placed below the screen).
- **Continue** (main menu) loads the most recent checkpoint or quick save, as its 2005 hint says ("Load the
  most recent saved game or checkpoint"); it is greyed when there is no save. In 2005 it opened a temporary
  list of every map file, multiplayer maps included.
- **Multiplayer Options** shows the selected character's picture: the 2005 page had it but never updated it.
- **Binocular target read-out**: looking at a character through the binoculars shows its range, its health and the
  order prompt again (2005 had commented out the HUD reference the read-out needs).
- **"No matching games were found"**: when an Internet search finds no game, the 2005 message box appears again
  (2005's Instant Match opened it); OK goes back to the previous page.
- **Lip sync in every mission**: the SG-1 crew's lip-sync tracks now play wherever their line is spoken. The 2005
  build loaded them only in M00, M07, M10, M13, parts of M15, M20 and M21, so 283 dialogue lines in 34 other maps
  (the first mission M02A–D, M04, M12, M14, M15A/E, M16, M17, M18 and M19) played with a still face. Characters with
  no lip-sync data (the doctor, Jonas, other NPCs, Jaffa) still don't move their lips, as in 2005.
  `bAllTracks=False` under `[StargateGame.SGLipSync]` in SGSpeech.ini brings back the 2005 behaviour.
- **About 150 recorded voice lines no voice set used** (the 2005 voice sets kept only some takes of each line):
  more variety in the Jaffa's attack shouts, pain and death cries, the Jaffa captain's own attack shouts, more takes of
  the crew's orders and replies ("Wait for my order" when you hold a concentrate fire, which was silent; "Target the
  Jaffa vehicle"; "Move in formation"...), and three moments that were silent: a Jaffa knocked out by a shock grenade
  screams (squad mates hit by one complain again, as the 2005 code intended), a fleeing Jaffa shouts, and a Jaffa
  running to sound the alarm calls out. The other unused lines belong to orders and situations the game does not
  have (attack, retreat, hold fire... orders were cut before 2005) and stay unused.
- **Squad orders Hold position and Follow me have keys**: **H** and **G** (Controls rows *Hold Position* and
  *Follow Me*, same keys on AZERTY). Both orders are in the 2005 game but had no key or button there (console
  commands only). Hold keeps each squad member where he or she stands, with the 2005 yellow arrow over each spot
  and the 2005 message; Follow me brings them back. A hold order is kept by saves and quick saves, as the 2005
  saves did. Existing players get H and G only where those keys are free. The GUIDE explains every squad order.
- **Ambient one-shot sounds (birds, drips, wind, machinery) play at the volume the level designers set for each of them.** UT2004 played every one at full volume. The 2005 maps hold a volume range per sound (most are at 100, some at 20 to 60); it is applied as a percentage of the full level, so quiet sounds are quiet again (the 2005 scale of this value is not known, so values above 100 stay at the full level and an unset 0 keeps the full level; change, not in 2005).
- **Interludes between missions** (about half an hour of recorded 2005 dialogue that no 2005 map plays): when a
  mission ends, its 2005 interlude or briefing plays before the next mission loads, over the 2005 loading art, with
  the speaker's name, the 2005 portrait of the SG-1 member speaking and the mission's music low underneath (missions
  2 to 4, 4 to 7, 7 to 10, 10 to 12, 12 to 13, 13 to 14, 16 to 17, 17 to 18, 18 to 19 and 19 to 20). New Game starts
  with the prologue's voices and the last mission ends with the coda. Missions 1 and 5, whose maps are missing from
  the 2005 archive, are audio chapters in Chapter Selection and play between the missions around them. Enter, Esc, a
  click or any controller button skips. With subtitles, written by the project from the 2005 recordings and
  included in the installer. (Change, not in 2005: the 2005 build has these recordings but never plays them; the PC build
  played at least the mission 2 one over a still image.)
- **Hi-detail 2005 models in place of the simple ones.** Next to the simplified models the maps place, the 2005
  build keeps the hi-detail versions they were made from (Mission 10, Mission 13, Mission 16 and the SGC sets, the
  SGC ones with full-size textures), placed by no map. In 28 maps (M00, M04a, M10A to M10D, M13A to M13C, M15A, M16A
  to M16G, M17A, M17B, M17D, M18A, M18B, M18D and the multiplayer maps Kelownan Train, Langara, Subterranean, Worst
  Case Scenario and Abydos vs SGC), 4,077 placed models now draw the hi-detail version, with the collision of the
  simple one (unchanged gameplay) and the 2005 baked lighting; 15 small *_PS2 textures give way to their 2005
  originals at 4x the resolution. Changes, not in 2005: their metal is drawn without its env-map gloss (UT2004 draws it
  unlit, so it glowed in dark corners), and the Mission 10 textures, brighter than the copies the maps were lit for,
  are toned to match. Left as they were: the Mission 13 crystals (their 2005 shader is missing, they came out darker),
  the main menu scene and five props whose hi-detail version has a wrong texture. The multiplayer maps change too:
  servers and players need the same version.

## Unavoidable differences

- Effects that needed the Xbox's pixel shaders are approximated: the bloom, the pause-menu blur and the sniper scope's
  live lens are reproduced on the Direct3D 9 and Direct3D 11 renderers (on by default, as in 2005; off on OpenGL);
  screen-space refraction is not: the particles that used it are invisible for fire and explosion heat, and show a
  faint, subtle haze for the sci-fi effects (the hyperspace exit in mission 10, the Haaken shield).
- Saves use the port's own format: Xbox saves are not imported; when a save is loaded, a scripted character restarts
  its current scripted action from its beginning (the Xbox resumed mid-action); saves from a newer version of the port
  are refused with a message.
- The developers' debug menu and pad rumble are not included. Perception's cheat codes work from the console in single
  player ([docs/CHEATS.md](docs/CHEATS.md)); the few that needed engine code UT2004 lacks are unavailable (astral
  sight's see-through-walls view, log filters, movie tests).
- OldUnreal reads controllers through DirectInput: LT and RT pressed together cancel out, there is no rumble, and a
  controller switched on after the game started is only seen after a restart (Options, Controls, Controller, Detect). The Xbox white/black buttons are LB/RB, as on the Xbox 360.

_Maintained by the port team: every new deviation from the 2005 build must be added here._

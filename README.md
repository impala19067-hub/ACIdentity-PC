# Assassin's Creed Identity — PC Edition

A self-contained Windows PC port of **Assassin's Creed Identity**. Download the packaged build from the [latest release](https://github.com/impala19067-hub/ACIdentity-PC/releases/latest).

I promise you that this port will give you the most authentic experience, I have added an custom Key Binding mechanism that will let u add any key to the game in order to make ur gameplay feel comfortable and as you know that in many PC Port the mouse/cursor is visible to screen and feels annoying So, I have solved that problem too as mouse blends with the game and helps you navigate the camera as in real PC games. Let me know if Port lacks something, I will try and update it again, I am currently trying to make it more modder friendly too which will help you add custom outfits and skins and graphics enhancements and I will keep trying to update it untill it is all set to enjoy and help u give more authentic PC game experience then it is giving right now, to the perfection!

This PC Port was only possible because of @ChinmayaGit So, Cheers to him and on Behalf of gaming community I thank him whole heartedly. If you want this game on android, I suggest that you check out his work too. 

## Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **GPU:** OpenGL ES 3.0+ capable driver (NVIDIA, AMD, or modern Intel)
- **No extra installs:** .NET runtime and game assets are bundled in the archive.

## Extract and Play (Single-Player)

1. Download [`ACIdentity_PC.zip`](https://github.com/impala19067-hub/ACIdentity-PC/releases/download/v1.0.0/ACIdentity_PC.zip) (about **815.6 MiB / 855.2 MB**) and extract the entire `ACIdentity_PC` folder anywhere on your PC. Avoid protected paths such as `C:\Program Files\`.
2. Optionally open `ACIdentity_KeyMapper.exe` first to customize controls, mouse sensitivity, or start-in-fullscreen, then select **Save & Launch Game**.
3. Or double-click `ACIdentity.exe` to launch the game directly.

> **Important:** Always launch through `ACIdentity.exe` or `ACIdentity_KeyMapper.exe`. Do not run `Engine\ACIdentity_Core.exe` directly; it will launch without `-force-gles` and the backend server.

## Default Controls

The default bindings are documented in `pc_keybinds.ini` and illustrated below.

![Default controls from pc_keybinds.ini](docs/default-controls.png)

## Co-Op / PvP Multiplayer (F9)

Each PC runs its own local `8080` server for campaigns and saves. One player hosts the shared real-time `8081` relay.

1. **Host:** Launch `ACIdentity.exe` normally. TCP `0.0.0.0:8081` opens automatically; allow Windows Firewall access if prompted.
   - For play across the Internet, forward TCP port `8081` on the router, or use a virtual LAN app such as ZeroTier, Tailscale, or Radmin VPN.
2. **All players (host and friends):** Press `F9` in-game, or preset the values in `ACIdentity_KeyMapper.exe`.
   - Set **Relay Host** to `127.0.0.1` for the host, or the host's LAN, VPN, or public IP for friends.
   - Set **Port** to `8081`, enter the same **Room** (for example, `rome-1`), set a **Name**, choose **Co-Op (Allies)** or **PvP Duel**, then select **Connect & Join Room**.
   - Load the same mission/location to see each other in-world.
3. **Optional online server:** Right-click `Host_Online_Server.bat` and choose **Run as administrator** if you want to host a visible console server that exposes HTTP `8080` externally alongside TCP `8081`.

## Known Limitations

- **AI and objectives in Co-Op:** Player transforms, animations, chat, PvP hits/HP/respawn, and Co-Op guard-damage assists sync over port `8081`. NPC guard spawns/AI and mission objectives remain local to each client.
- **No automatic matchmaking:** Players connect directly using the host's IP and a room name.
- **Weekly events:** Not implemented.
- **Cloud saves:** Saves are local in `Save\` and do not sync across PCs.
- **Friends, leaderboards, hirelings, and mail:** These only reflect profiles stored on the same HTTP `8080` server. Multiple remote PCs sharing one `Host_Online_Server.bat` host currently collide on the default `assassin` profile due to Unity's auto-GUID startup authentication.
- **Shared missions:** This currently posts a `Shared Contract` mail notice on the same HTTP server rather than transferring playable contracts between clients.

## Verification Scope

Verified: single-player cold boot, `GLES: 3` rendering, `Alt+Enter`/`F11`, splash/logo UI, server `--self-test`, ZIP CRC, and local Co-Op/PvP sync inside *Monteriggioni* using a simulated TCP peer on `127.0.0.1:8081`.

Not externally playtested across separate machines: multi-PC Internet NAT traversal, a complete end-to-end playthrough of all 21 missions, and interactive console-desktop cursor locking.

Once again, I only modified this content to run on PC and most of the work on it was done by @ChinmayaGit, Thank You.

## Inspired from

https://github.com/ChinmayaGit/AC_Identity-Rebuild

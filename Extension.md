# Extension

![banner](https://github.com/cloudlink-omega/cl5/assets/12957745/8995679f-450d-49e7-a26d-0f0267a87828)

These blocks are used for implementing the CL5 protocol.

## Loading the CL5 Extension
1. Download the latest copy of the extension [here](https://github.com/cloudlink-omega/cl5/blob/main/dist/index.global.formatted.js).
2. Open [Turbowarp Editor.](https://turbowarp.org/editor) (**Turbowarp Desktop is currently NOT supported**)
3. Open the Extensions menu:

![extension menu icon](https://github.com/cloudlink-omega/cl5/assets/12957745/e5a30c88-0633-4c87-9396-f4516123a658)

4. Click on Custom Extension:

![custom extension button](https://github.com/cloudlink-omega/cl5/assets/12957745/f13f796c-e2f5-46a5-90d1-1de8cd847044)

...and select the extension file. **Make sure that the extension is NOT sandboxed.**

![select extension menu](https://github.com/cloudlink-omega/cl5/assets/12957745/b640e7f0-730f-4784-99cd-63b90c6effa1)

5. Click load. You're done!

# Connecting to a server
CL5 requires connecting to a signaling backend to negotiate connections. Use this block to get started. This block will temporarily block your code, and will resume execution upon completion.

![connect to server block](https://github.com/cloudlink-omega/cl5/assets/12957745/69b29d66-ba8e-4631-b7bc-bc193ced0e0b)

This block can be used with the [CLΩ Extension's `Get game [] server URL` block.](https://github.com/cloudlink-omega/extension/wiki/Extension#getting-a-signaling-server-url)

Upon successful connection, the output of this reporter block will turn `true`:

![connect success reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/a66e07dc-512b-4985-aa64-740996c6925a)

# Authenticating your session
Before you can host/join a lobby, you must use this block. This block will temporarily block your code, and will resume execution upon completion.

This can be used with the [CLΩ Extension's `My Session Token` block.](https://github.com/cloudlink-omega/extension/wiki/Extension#login--getting-a-session-token)

![authenticate with token block](https://github.com/cloudlink-omega/cl5/assets/12957745/c9f03358-9120-4769-ab7e-e343db8709d6)

Upon successful authentication, the output of this reporter block will turn `true`:

![authentication success reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/8eae901a-0393-40ba-a830-d4dd2b68c6ba)

The values of the following reporters will be updated to represent your currently logged in account:

This reporter will show your current username. This is a user-friendly identifier for your session. **It is NOT used for sending messages.**

![username reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/9413fd4b-382b-4a5d-9169-70782fb08aff)

This reporter will show your current Peer ID. This is a machine-friendly identifier for your session. **This will be used for sending messages.**

![peer id](https://github.com/cloudlink-omega/cl5/assets/12957745/7aa58a6b-6704-42c9-a140-8102e4e198ec)

# Hosting a lobby
Before any connections can begin, a lobby must be created. Use this block to configure a lobby. This block will temporarily block your code, and will resume execution upon completion.

![host lobby block](https://github.com/cloudlink-omega/cl5/assets/12957745/3b11185c-bd88-4f97-b378-2de6557f30a5)

* **Name**: An identifier for your lobby. **Cannot be blank.**

* **Peer limit**: Sets the maximum number of concurrent players for your lobby. **If set to 0, the number of concurrent players will be unlimited.**

* **Password**: A password to protect your lobby. **If blank, anyone will be permitted to join.**

* **Reclaiming**: There are three possible modes for your lobby's reclaim settings: 

![modes](https://github.com/cloudlink-omega/cl5/assets/12957745/3c5ec359-5dea-4952-ba76-6abc8caba51c)

> **Don't allow this lobby to be reclaimed** - This tells the server to destroy the lobby and close all player connections when you disconnect.

> **Allow the server to reclaim the lobby** - The server will automatically choose a new lobby host when you disconnect.

> **Allow peers to reclaim the lobby** - The server will prevent any new incoming connections until a new lobby host is decided upon by existing peers. Determining who becomes the new lobby host is up to you.

Upon success, the value of this reporter block will become `host`.

![host or peer reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/840f4bcb-7b86-44ed-af96-56ffb1ce9958)

Once host mode is configured, the server will begin accepting new peers for your lobby given your specified settings. The lobby will remain active as long as your configured parameters remain satisfied. **If there are no connected peers in a lobby when you disconnect, the lobby will be destroyed.**

# Joining a lobby
Once a host is configured, another player can join the lobby using this block. This block will temporarily block your code, and will resume execution upon completion.

![block_2_21_2024-7_37_45 PM](https://github.com/cloudlink-omega/cl5/assets/12957745/d902f3e2-927a-4bcf-9abc-058264915374)

* **Name**: An identifier for the lobby. **Cannot be blank.**

* **Password**: A password to access the lobby. **If the lobby is set to public, leave this field blank.**


Upon success, the value of this reporter block will become `peer`.

![host or peer reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/840f4bcb-7b86-44ed-af96-56ffb1ce9958)

Once peer mode is configured, the server will automatically negotiate a connection between you and the host, as well as optimizing connections between you and existing peers. 

# New peer connected event
This event hat will run once every new peer is connected. It is recommended to hook this to a list block with it's respective reporter so that you can handle large influxes of incoming connections.

![block_2_21_2024-7_43_20 PM](https://github.com/cloudlink-omega/cl5/assets/12957745/2b31649e-d14d-460e-9435-e446dce6859e)

The value of this reporter will return the newest connected player's Peer ID.

![block_2_21_2024-7_44_11 PM](https://github.com/cloudlink-omega/cl5/assets/12957745/b3f08841-059f-4cda-8916-ad0bbaa1e83f)

> TODO: Consider modifying/cloning this for both Peer ID and Username?

# Global messages
Global messages are sent to all peers. **It is not recommended to use this for sending sensitive data as the extension will NOT encrypt these messages.** _Great for sending simple messages to everyone!_

![global message send block](https://github.com/cloudlink-omega/cl5/assets/12957745/f23881ad-e83d-49b3-888a-9c6759f81f1b)

By default, this block is asynchronous and will resume execution immediately; Messages will be broadcasted in the background. 

Setting the value of `wait for broadcast to finish sending? <>` to `true` will make this block synchronous, and will resume execution once the message finishes sending to each connected peer.

When a global message broadcast is received, this event hat will fire:

![global broadcast event hat](https://github.com/cloudlink-omega/cl5/assets/12957745/22aaf3af-2461-4b91-91e4-7b048385c87a)

The value of the global message broadcast can be read via this reporter block:

![global broadcast channel data](https://github.com/cloudlink-omega/cl5/assets/12957745/9a2177be-1610-47dd-a5ef-8e4ae57f71ec)

**If you are the sender of a broadcast, the value of this reporter will NOT change.**

# Private messages
Private messages send to a single peer. **By default, the extension will encrypt all messages.** _Use your imagination!_

![private message send block](https://github.com/cloudlink-omega/cl5/assets/12957745/6ad798c7-d8fe-469c-9230-a18fc10677ff)

The value of the `peer [ID]` argument must be a valid Peer ID. This can be used with the value provided by the `Newest peer connected` block.

By default, this block is asynchronous and will resume execution immediately; The message will be sent to it's intended recipient in the background.

Setting the value of `wait for message to finish sending? <>` to `true` will make this block synchronous, and will resume execution once the message finishes sending to the recipient.

When a private message is received, this event hat will fire:

![private message event hat](https://github.com/cloudlink-omega/cl5/assets/12957745/85a9e7ea-555b-4738-9989-6716d574dd8b)

> TODO: This could be modified so that the broadcast hat isn't semi hard-coded.

The value of the private message can be read via this reporter block:

![private message reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/a69fc07c-be1e-4b50-8c55-1cad09e61b03)

# Networked lists
To keep things short and simple: Scratch is slow as hell. Even with TurboWarp, it is not well suited for fast, asynchronous events. Sending lots of messages at a time and relying on event hats can lead to dropped messages. To combat this, CL5 implements support for sending/receiving lists. These are called "networked lists".

There are two kinds of networked lists: **Broadcast networked list**, and **Private networked list**. Like their names imply, one can be sent to all peers at once, while the other sends to a single peer. Similar to their single-message variants, private networked lists are encrypted by default.

Before sending/receiving networked lists, you must define them accordingly. A networked list can be bound to any global or private list in Scratch 3. 

**Be aware that you must manage your lists accordingly, as the extension cannot autodetect deletions.**

**Also be aware that the extension is NOT compatible with lists created by the `Runtime variables` extension.**

To create a broadcast networked list, use this block:

![create broadcast networked list block](https://github.com/cloudlink-omega/cl5/assets/12957745/31e3af29-2513-4529-9825-7466fc8f935c)

To create a private networked list, use this block instead:

![create private networked list block](https://github.com/cloudlink-omega/cl5/assets/12957745/f70034af-9d51-45bb-ac8d-ba58b9294f9e)

> TODO: maybe the lists should automatically update when changes are detected?
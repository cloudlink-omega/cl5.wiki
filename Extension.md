# Extension

![banner](https://github.com/cloudlink-omega/cl5/assets/12957745/8995679f-450d-49e7-a26d-0f0267a87828)

These blocks are used for implementing the CL5 protocol.

## Loading the CL5 Extension
1. Download the latest copy of the extension from this repo.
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
As a required security measure, CL5 mandates using a session token. Before you can host/join a lobby, you must use this block. This block will temporarily block your code, and will resume execution upon completion.

This can be used with the [CLΩ Extension's `My Session Token` block.](https://github.com/cloudlink-omega/extension/wiki/Extension/_edit#login--getting-a-session-token)

![authenticate with token block](https://github.com/cloudlink-omega/cl5/assets/12957745/c9f03358-9120-4769-ab7e-e343db8709d6)

Upon successful authentication, the output of this reporter block will turn `true`:

![authentication success reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/8eae901a-0393-40ba-a830-d4dd2b68c6ba)

The values of the following reporters will be updated to represent your currently logged in account:

This reporter will show your current username. This is a user-friendly identifier for your session. **It is NOT used for sending messages.**

![username reporter](https://github.com/cloudlink-omega/cl5/assets/12957745/9413fd4b-382b-4a5d-9169-70782fb08aff)

This reporter will show your current Peer ID. This is a machine-friendly identifier for your session. **This will be used for sending messages.**

![peer id](https://github.com/cloudlink-omega/cl5/assets/12957745/7aa58a6b-6704-42c9-a140-8102e4e198ec)
Note: WIP

## Abstract

Client-Authoritative logic is fundamentally flawed. In a perfect server-client modal, the client at best should only be handling the inputs and rendering of the provided server state.

By moving game logic from server-side to client-side, you are immediately plagued with the following:
- Increased codebase complexity
- Questionable P2P (Peer2Peer) sync logic
- Inherent increase of exploit capabilities
- The need for a complicated anti-cheat (duplicated logic)
- Impacted UX (User Experience) through factors such as lag

Some other arguments against such logic includes:
- Fundamentally impossible to hide latency
- Third Party Issues are not ours to compensate for

This paper will expose the flaws of Client-Authoritative logic, explain why Total Server Authoritative is inherently better, and provide solutions or compromises to problems that Client-Authoritative logic attempted to solve.
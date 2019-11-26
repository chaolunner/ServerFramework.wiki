New Server Project
---

Open the Visual Studio and Create a new project, select **Console App (.Net Framework)**.

Quick Custom Server
---

- Program - Application entry point.

- Message - Tools for packing and unpacking data.

- Server - Server entry point, Collection of clients.

- Client - Process messages from a connected client.

- Room - A collection of clients that need to interact with each other.

- Game - Used to record all lockstep inputs data of a game in a room.

- RequestCode - Define the type of requests that clients make to the server.

- ReturnCode - Define the type of results returned by the server in response to client requests.

- ControllerManager - The core of handling client requests.

- IInput - Interface for lockstep.

  - Use Fix64 replace float.

  - Use FixVector2 replace UnityEngine.Vector2.

  - Use FixVector3 replace UnityEngine.Vector3.

  - Use FixQuaternion replace UnityEngine.Quaternion.

  - Use SRandom replace UnityEngine.Random.

- LockstepController - The core of handling lockstep.

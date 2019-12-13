New Server Project
---

Open the Visual Studio and Create a new project, select **Console App (.Net Framework)**.

Add Common Submodule to Server and Client Project.
---

[Server] `git submodule add https://github.com/chaolunner/Common.git Common`.

[Client] `git submodule add https://github.com/chaolunner/UnityFramework.git Assets/UnityFramework`. (I suggest you use this framework instead of using it directly, unless you know it well enough.)


Add Common to ServerFramework
---

- Right-click ServerFramework Project and Select Add -> Reference.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/add_reference.png]]

- Add Common Project.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/reference_common_project.png]]

[pre-code generation section](https://github.com/neuecc/MessagePack-CSharp#aot)
---

**Do this before building!**

- cmd `cd <project root path>`.
  
- run `dotnet mpc -i ../Assets -o MessagePackGenerated`.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/message_pack_code_generation.png]]

Please refer to the title link about **dotnet**.

In Unity, you can use MessagePack CodeGen windows at Windows -> MessagePack -> CodeGenerator.

[[https://github.com/chaolunner/ServerFramework/wiki/images/message_pack_code_generator_window.png]]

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

  **We use MessagePack to optimize the size of message, so whenever we create a new Input class inherited from IInput, we need to add an UnionAttribute to IInput interface and redo pre-code generation.**

  [[https://github.com/chaolunner/ServerFramework/wiki/images/message_pack_union_attribute.png]]

  - Use Fix64 replace float.

  - Use FixVector2 replace UnityEngine.Vector2.

  - Use FixVector3 replace UnityEngine.Vector3.

  - Use FixQuaternion replace UnityEngine.Quaternion.

  - Use SRandom replace UnityEngine.Random.

- LockstepController - The core of handling lockstep.

Start Server
---

- Run Server in visual studio

  [[https://github.com/chaolunner/ServerFramework/wiki/images/run_server_in_vs.png]]

- Build and Run Server

  Right-click **ServerFramework** and select **Build**.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/build_server.png]]

  Below is the address of the built executable.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/build_server_path.png]]

Add Common to ServerFramework
---

- Right-click ServerFramework Project and Select Add -> Reference.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/add_reference.png]]

- Add Common Project.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/reference_common_project.png]]

Export Common dll
---

- Change Configuration to **Unity** in visual studio.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/configuration_unity.png]]

- Right-click **Common** Project select Build/Rebuild.

  [[https://github.com/chaolunner/ServerFramework/wiki/images/build_common.png]]

- Then you can find Common.dll in `ServerFramework/Common/bin/Unity/netstandard2.0/`.

- Finally, copy and paste it to `UnityFramework/Plugins/UniEasy/Net/Common/`.
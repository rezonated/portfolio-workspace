---
title: "Projects"
description: "A list of my past and current projects"
hideHeader: true
hideBackToTop: true
hidePagination: true
disableComment: true
---

{{< dropdown title="Coral Island" >}}

A farming and life sim, shipped on PC, PS5, Xbox and Nintendo Switch 2. I work on it at Stairway Games, first as Gameplay Programmer and now as Senior Gameplay Programmer.

**Contributions:**
- Crossplay across Steam and current-gen consoles via Epic Online Services
- Client-side prediction for interactions in Switch 2-hosted sessions, with host authority and rollback on refusal
- Multiplayer sync for cutscenes, dialogues and festivals, using ReplicationGraph and push-model networking
- 400+ live-title fixes: crashes, multiplayer desyncs, save corruption and UI
- Interior lighting pipeline extensions and in-game debug tools for artists and designers

**Technologies:**
- Unreal Engine 4
- C++
- Epic Online Services

[Steam](https://store.steampowered.com/app/1158160/Coral_Island/)

<p align="center">
  <img src="coral-island.jpg" alt="Coral Island" width="65%">
</p>

{{< /dropdown >}}

---

{{< dropdown title="VA_Swarmer" >}}

A co-op top-down musou game for 1 to 4 players, with up to 5,500 enemies in the arena at once. One Windows player hosts, and the others join from Windows or from Chrome.

**Contributions:**
- Enemies simulated as Mass entities on the host, updated in batches on worker threads, with no actor per enemy
- Server-authoritative hits with same-frame hit feedback for the attacker
- Browser client built for Wasm on WebGPU

**Technologies:**
- Unreal Engine 5.9
- C++
- Mass Entity
- WebGPU

[GitHub repo](https://github.com/rezonated/VA_Swarmer)

{{< /dropdown >}}

---

{{< dropdown title="VA_CombatPlugins" >}}

Unreal Engine 5 plugins for melee combat.

**Contributions:**
- Weapon hit traces that sweep shapes along sockets during trace windows
- Graph-driven combo sequencer with input, tag and event transitions, targeting, motion warping and server-validated steps for online play
- Combo nodes run as locally predicted gameplay abilities
- Behavior Tree and StateTree nodes, and automation tests for each plugin

**Technologies:**
- Unreal Engine 5
- C++
- Gameplay Ability System
- StateTree

[GitHub repo](https://github.com/rezonated/VA_CombatPlugins)

{{< /dropdown >}}

---

{{< dropdown title="Haystack" >}}

A needle in 4 million pieces of hay. Every piece can be hovered, grabbed and thrown, replicated between a listen server and its clients at 60+ FPS.

**Contributions:**
- Took the pile from 2 FPS and 21 GB to 100+ FPS at 1080p, measured run by run
- Replicated digging between a listen server and clients
- Gauntlet performance and multiplayer tests

**Technologies:**
- Unreal Engine 5.8
- C++
- Nanite
- Gauntlet

[GitHub repo](https://github.com/rezonated/haystack)

{{< /dropdown >}}

---

{{< dropdown title="ue-restyle" >}}

My fork of [Restyle](https://github.com/AgitoReiKen/ue-restyle), an Unreal Engine 5 plugin that redesigns graph editors. My version keeps it working on new engine releases.

**Contributions:**
- Ported the plugin to UE 5.5.4 and 5.6 by replacing deprecated and removed engine APIs
- Fixed a crash when opening transition mode in Animation Blueprints
- Fixed compiler warnings that blocked plugin packaging

**Technologies:**
- Unreal Engine 5
- C++
- Slate UI

[GitHub repo](https://github.com/rezonated/ue-restyle)

{{< /dropdown >}}

---

{{< dropdown title="OpenAI Unreal" >}}

A plugin that wraps the OpenAI API and exposes it to Unreal Engine's Blueprint system.

**Contributions:**
- Covered the Completion, Edits, Files, Fine-tune, Image and Moderations endpoints
- Async Blueprint nodes and project settings for the API key and organization ID

**Technologies:**
- Unreal Engine 5
- C++
- HTTP
- JSON
- Unreal automation suite functional tests

[GitHub repo](https://github.com/rezonated/openai-unreal)

<p align="center">
  <img src="openai.jpg" alt="openai unreal" width="65%">
</p>

{{< /dropdown >}}

---

{{< dropdown title="Solelands" >}}

A 2D online educational game for mobile. Freelance project with a 9-person team (5 game programmers, 1 web developer, 3 artists).

**Contributions:**
- 8-direction sprite movement
- Quiz, prop hunt, and dialogue system modules
- Client-server communication for the modules via REST API

**Technologies:**
- Unity
- C#
- Mirror

[Google PlayStore](https://play.google.com/store/apps/details?id=com.solelands.solelands)

<p align="center">
  <img src="solelands.png" alt="solelands" width="65%">
</p>

{{< /dropdown >}}

---

## Earlier work

- **EPIC - Econolympics:** a networked Unity quiz game commissioned by the UNDIP Economic Student Association, built in a team of 2 with Photon PUN2.
- **PilahPilih:** my thesis project, a mobile game about sorting household waste. [itch.io](https://rezonated.itch.io/pilahpilih)
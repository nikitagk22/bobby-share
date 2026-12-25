### 🚀 Bobby Share v1.4.1 - Hot-Swap Invalidation Fix & Minecraft 26.4 Support

#### 🐛 Client Fixes
* **Fixed hot-swap updates on chunk invalidation:** Invalidations of already loaded fake chunks now actually save the fresh chunk data into Bobby's storage and hot-swap the active chunk in memory. Previously the pending response was consumed by the request future and the update was dropped, leaving distant chunks stale after block changes.
* **Safe storage handling:** Saving the refreshed chunk to Bobby storage is now guarded independently so hot-swap loading still works when no storage backend is present.

#### 🧩 Minecraft & Dependency Updates
* **Minecraft 26.4 / 26.4.1 support:** Added the `bobbyshare-1.4.1+mc26.4.jar` build (Fabric Loader 0.20.1, Fabric API 0.170.1+26.4.1, Bobby 5.2.18+mc26.4).
* **Minecraft 26.4 command permissions:** Updated to the new `CommandPermissionLevels.LEVEL_GAMEMASTERS` permission API.
* **Minecraft 26.3 dependencies updated:** Now uses Bobby 5.2.17+mc26.3 and Fabric API 0.170.0+26.3.
* **Build fix:** Updated the root build to Loom 1.19.7 / Gradle 9.9.4 so all 15 builds resolve Minecraft's newer LWJGL artifacts reliably.

#### ✅ Verification
* Rebuilt and verified all 15 version builds from **Minecraft 1.20.1 to 26.4.1**.
* Tested on a production Fabric 26.4.1 server and client (chunk streaming from live memory and disk, command registration, block changes, invalidation delivery and hot-swap updates).

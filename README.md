# Jolt Physics for Nane

Fixed-step worlds for spheres, boxes and suspended cloth. The DLL also publishes nane.hair for three head-space guides. The host keeps its own scene collision and character controller.

Exports nane.physics version 1 for Windows x64. No other project plugin is required.

## Install

Download the [1.0.0 package](https://github.com/nan-engine/nane-plugin-jolt/releases/tag/1.0.0) and extract it.
In Nane 0.1.8 or Launcher 0.1.5, open **Project plugins → + Add plugin** and paste the extracted directory
under **Prebuilt DLLs**. Click **Import package**, review the binaries, enable **jolt** and restart.
The package includes its dependencies. Only enable trusted native code.

## Build from source

Use the registry or Git URL in the same panel, then build and enable.
For a manual build with Visual Studio 2022 and CMake 3.22 or newer, run

~~~bat
cmake -S . -B build/windows-release -G "Visual Studio 17 2022" -A x64 -DNANE_PLUGIN_SDK=C:/nane/bin
cmake --build build/windows-release --config Release --target nane_plugin
~~~

## Game module

Include physics_simulation.hpp from the matching Nane SDK. Keep worlds in your game instance
and destroy them before the module unloads. This example uses the configure_module host.

~~~cpp
nane::PhysicsSimulation world(host.services);
if (!world) return false;
const auto ball = world.add_ball({0, 2, 0}, 0.25F, {0, 0, 1});
NaneVector3 center{};
return ball != world.invalid && world.advance(1.F / 60.F) && world.position(ball, center);
~~~

CMake fetches pinned Jolt and GLM archives. See Jolt-LICENSE.txt and GLM-LICENSE.txt.

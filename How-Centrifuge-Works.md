Centrifuge relies on a few core components to get up and running before loading and initializing your mods. This document aims to explain what those components are and how they all work together to provide you with a working environment.  

#### Spindle
Spindle is the assembly patcher for the entire Centrifuge project. It takes care of making the game assembly DLL aware of Centrifuge's existence in the first place by injecting a call to Centrifuge Bootstrapper into assemblies' module initializer. That entry point was chosen to provide the same well-known entry point in every Unity 5 game. As a bonus it helps ensure your code gets run after Unity initializes its own systems but before the actual game code is run. Spindle also supports injecting the call into any other library, including the `Assembly-CSharp-firstpass` or any Mono dependency assemblies the game might have.

#### Centrifuge
The Bootstrapper. It handles early system bring-up and relies on *Unity Interop* component which provides bridges. The bootstrapper is responsible for creating a console window when requested, creating a GameObject for mod loader to use as a starting point/frame update source and initializing the proxy component used by Reactor Manager to kickstart the mod loading process.

#### Centrifuge.UnityInterop
The Unity Interop component is the backbone of Centrifuge's game and Unity version agnosticism. It provides type bridges that resolve Unity types, methods, properties and fields at runtime using Reflection mechanism provided by .NET Framework. This component also creates Manager proxy type inheriting from MonoBehaviour. The type is generated at runtime in its entirity to free Centrifuge from hardlinking to any specific Unity assembly version.

#### Reactor
**TODO:** Write this.

#### Reactor.API
**TODO:** Write this.
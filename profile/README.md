<p align="center">
  <img src="./fomoxa-banner.svg" width="480" alt="Fomoxa">
</p>

# Multiplayer for Unity, with a server that can run without Unity

[`com.fomoxa.networking`](https://github.com/fomoxa/com.fomoxa.networking) is an open-source, server-authoritative networking package for Unity 6000.5 or later. You write your `NetworkBehaviour` classes once. The server then runs as a Unity dedicated server, or as a .NET console app that you can put in a Docker container.

**[Install](https://github.com/fomoxa/unity-docs/blob/main/getting-started/installation.md)** · **[Tutorial](https://github.com/fomoxa/unity-docs/blob/main/getting-started/tutorial/README.md)** · **[Console server](https://github.com/fomoxa/unity-docs/blob/main/console-server/overview.md)** · **[Documentation](https://github.com/fomoxa/unity-docs)** · **[Tiếng Việt](https://github.com/fomoxa/unity-docs/blob/main/vi/README.md)**

<p align="center">
  <a href="https://github.com/fomoxa/RedRunner"><img src="https://raw.githubusercontent.com/fomoxa/unity-docs/main/.gitbook/assets/redrunner-two-players.png" width="720" alt="Two players running side by side in the online version of Red Runner"></a>
</p>
<p align="center"><a href="https://github.com/fomoxa/RedRunner">Red Runner</a>, a single-player platformer ported to online play. Its server runs with or without Unity.</p>

## One class, two servers

This class compiles in the Unity project and in the console server (`using` lines left out):

```csharp
[NetworkStateModel("PlayerStats")]
public sealed partial class Player : NetworkBehaviour
{
    [NetworkState(OnChanged = nameof(OnJumpsChanged))]
    private uint jumps;

    [ServerRpc]
    private void Jump()
    {
        NetworkObject.Position += Vector3.UnitY;
        jumps++;
    }

    private void OnJumpsChanged(uint previous, uint current)
    {
        Log.Info($"jumps: {previous} -> {current}");
    }
}
```

Drawing, sound and input go in a second partial file that only Unity compiles.

| | Unity dedicated server | .NET console server |
|---|---|---|
| Server code can use | Any Unity API | The package's server API, .NET and your own code |
| Physics | Unity physics or [Rapier](https://github.com/fomoxa/networking-rapier) | Rapier |
| Needs on the host | The Unity server build | The .NET 8 runtime (not needed with Native AOT) |
| Idle memory, Red Runner server | 150 MiB | 51 MiB, or 19 MiB with Native AOT |

The memory figures are medians of 5 runs on WSL2 with no players connected, measured on a version before 0.12.1. The Unity server was a Mono build.

## Install

In Unity, open the Package Manager, choose **Install package from git URL** and enter:

```
https://github.com/fomoxa/com.fomoxa.networking.git
```

Then choose **Tools > Fomoxa > Setup** and follow the [tutorial](https://github.com/fomoxa/unity-docs/blob/main/getting-started/tutorial/README.md).

## Try the console servers without Unity

With the .NET 8 SDK, this starts four game servers and sends in a bot that plays over encrypted UDP:

```bash
git clone https://github.com/fomoxa/fomoxa-infra-demo.git
cd fomoxa-infra-demo
./scripts/run-mock-cluster.sh --bot-test
```

On Windows, replace the last line with `powershell -ExecutionPolicy Bypass -File scripts\run-mock-cluster.ps1 --bot-test`. The same repository runs the game on Kubernetes with Agones and Nakama.

## Repositories for Unity

| Repository | What it is |
|---|---|
| [com.fomoxa.networking](https://github.com/fomoxa/com.fomoxa.networking) | The networking package and the console server |
| [networking-rapier](https://github.com/fomoxa/networking-rapier) | Rapier physics for prediction and for console servers |
| [com.fomoxa.networking.steam](https://github.com/fomoxa/com.fomoxa.networking.steam) | Steam transport |
| [unity-docs](https://github.com/fomoxa/unity-docs) | Documentation in English and Vietnamese |
| [RedRunner](https://github.com/fomoxa/RedRunner) | Example: a platformer ported step by step |
| [fomoxa-infra-demo](https://github.com/fomoxa/fomoxa-infra-demo) | Example: a full cluster with login, rooms and matchmaking |

## The protocol underneath

The package is built on the Fomoxa protocol, a binary format in which the same value has the same bytes in every language. The [specification](https://github.com/fomoxa/specification) defines it, and [`fomoxac`](https://github.com/fomoxa/fomoxac) generates the code that encodes and decodes your models. You can use it without Unity through the runtimes for [C#](https://github.com/fomoxa/csharp), [Rust](https://github.com/fomoxa/rust), [Go](https://github.com/fomoxa/go), [C and C++](https://github.com/fomoxa/c) and [TypeScript](https://github.com/fomoxa/typescript).

Questions and ideas are welcome in [Discussions](https://github.com/fomoxa/community/discussions). Report bugs in the repository they belong to.

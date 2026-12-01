# Smart Home Control Center

**A smart home hub in C# that shows five object-oriented design patterns working together.**

The hub controls lamps, thermostats and door locks. Each pattern solves a real problem in the system: keeping devices decoupled from the UI, recording actions so they can be undone, switching the whole home between modes, and giving the program one simple entry point.

## Design patterns

| Pattern | Where | Problem it solves |
|:---|:---|:---|
| **Observer** | `Observer/` | When a device changes, the dashboard, the audit log and the mobile alert are notified automatically. The device doesn't know they exist. |
| **Command** | `Commands/` | Actions such as `TurnOnCommand` and `SetTemperatureCommand` are objects, so they can be stored in a history, undone and replayed. |
| **Strategy** | `Modes/` | `NormalMode`, `EcoMode` and `PartyMode` change how the whole home behaves without a wall of `if` statements. Modes can be swapped at runtime. |
| **Facade** | `SmartHomeFacade.cs` | `Program.cs` calls simple methods like `MorningRoutine()` instead of wiring up observers, commands and invokers itself. |
| **Singleton** | `Logger.cs` | One shared logger for the whole system, reached through `Logger.Instance.Log()`. |

## Class diagram

The diagram shows how `SmartHomeFacade` sits in front of the patterns, and how devices, commands and modes relate.

![Class diagram of the smart home hub](images/Smart_Home_Diagram.png)

## Demo output

What the console prints when the program runs (the program text is in Swedish):

```
--- Startar Morgonrutin ---
[LOG] 15:07:50: Kökslampa tändes.
[Dashboard] Live-uppdatering: Kökslampa har ändrats.
[Audit] Säkerhetslogg: Statusändring registrerad på 'Kökslampa'.
[LOG] 15:07:50: [Mobilapp] Pushnotis: Kökslampa ändrade status.
[LOG] 15:07:50: Vardagsrumstermostat ställdes in på 21°C.

*** Aktiverar Eco Mode ***
[LOG] 15:07:50: Kökslampa släcktes.
[LOG] 15:07:50: Vardagsrumstermostat ställdes in på 18°C.
[LOG] 15:07:50: Ytterdörr låstes.

--- Testar Undo via Facade ---
[LOG] 15:07:50: Ångrar senaste kommandot...
[LOG] 15:07:50: Kökslampa tändes.

Systemtest klart!
```

One device change reaches three observers at once. Eco mode switches off the lamp, lowers the temperature and locks the door in one call. Undo reverses the last command, so the lamp comes back on.

## Run locally

You need the .NET 10 SDK.

```bash
git clone https://github.com/Jocke-1994/Smart-Home-Control.git
cd Smart-Home-Control
dotnet run
```

## Structure

```
Smart-Home-Control/
├── Commands/   ICommand, SmartHomeInvoker, TurnOn, TurnOff, SetTemperature
├── Devices/    IDevice, Light, Thermostat, DoorLock
├── Modes/      ISmartHomeMode, Normal, Eco, Party
├── Observer/   IObserver, ISubject, Dashboard, AuditLog, MobileAppAlert
├── Logger.cs           singleton logger
├── SmartHomeFacade.cs  simple API over the whole system
└── Program.cs
```

## Reflection: when not to use design patterns

When the problem doesn't need them. A single lamp doesn't need a Command or an Observer, and adding them only adds code that serves no purpose. Patterns earn their place when a system grows and has to adapt to different situations. Before that, they add complexity that makes the code harder to read and maintain.

# Nebula mod API
## Setting up
1. Get the most up-to-date version of Dyson Sphere Program from Steam.
2. Install [BepInEx](https://github.com/BepInEx/BepInEx/releases) inside the Dyson Sphere Program Steam installation folder.
   - Download `BepInEx_x64_<version>.zip`
   - Unzip the content to `C:\Program Files (x86)\Steam\steamapps\common\Dyson Sphere Program\BepInEx`
   - Run the game once to activate BepInEx (new subfolders should appears in the BepInEx folder)
3. Download latest Nebula and API packages from Thunderstore.
4. Add a `Nebula` and `Nebula API` folders inside the `BepInEx\Plugins` folder
5. Install both plugins into created folders.
6. Use assembly in Nebula API folder as dependency in your mod project

## Example usage
### Mod plugin class
Implement `IMultiplayerMod` interface:
```cs
[BepInPlugin(GUID, NAME, VERSION)]
[BepInDependency(NebulaModAPI.API_GUID)]
public class YourMod : BaseUnityPlugin, IMultiplayerMod {

    public const string GUID = "your.plugin.guid";
    public const string NAME = "Example Name";
    public const string VERSION = "1.0.0";

    public string Version => VERSION;
    public bool CheckVersion => true;

    void Awake()
    {

        //...

        NebulaModAPI.RegisterPackets(Assembly.GetExecutingAssembly());
    }
}
```
If you need to sync mod settings on joining to server implement `IMultiplayerModWithSettings` instead of `IMultiplayerMod`. You only need to do this if your mod changes behavior drastically depending on config. 
```cs
[BepInPlugin(GUID, NAME, VERSION)]
[BepInDependency(NebulaModAPI.API_GUID)]
public class YourMod : BaseUnityPlugin, IMultiplayerModWithSettings {

    public const string GUID = "your.plugin.guid";
    public const string NAME = "Example Name";
    public const string VERSION = "1.0.0";

    public string Version => VERSION;
    public bool CheckVersion => true;

    void Awake()
    {

        //...

        NebulaModAPI.RegisterPackets(Assembly.GetExecutingAssembly());
    }

    public void Export(BinaryWriter w)
    {
        // Export data here
    }

    public void Import(BinaryReader r)
    {
        // Import data here
    }
}
```
### Creating packets
Create a class and follow this example:
```cs
public class YourCustomPacket
{
    // Only use auto properties here
    public int planetId { get; set; }

    // Save any primitive type here
    public int customValue { get; set; }
	
    // If you have data structures that are not primitives use Binary Reader and Writer provided by NebulaModAPI class and save data into bytearray
    public byte[] data { get; set; }
    
    public YourCustomPacket() { } //Make sure to keep default constructor

    public YourCustomPacket(int planetId, int customValue)
    {
        this.planetId = planetId;
        this.customValue = customValue;
		
	// Using Binary Writer
	using IWriterProvider p = NebulaModAPI.GetBinaryWriter();
        // Write to p.BinaryWriter here
        data = p.CloseAndGetBytes();
    }
}

[RegisterPacketProcessor] // This attribute lets Nebula know this packet proccessor exists
public class YourCustomPacketProcessor : BasePacketProcessor<YourCustomPacket>
{
    public override void ProcessPacket(YourCustomPacket packet, INebulaConnection conn)
    {
        PlanetData planet = GameMain.galaxy.PlanetById(packet.planetId);
        // Handle received packets here. You can look at packets in NebulaNetwork/PacketProcessors subfolder for more examples
		
	// Using Binary Reader
	using IReaderProvider p = NebulaModAPI.GetBinaryReader(packet.data);
            
        // Read from p.BinaryReader here
    }
}
```
### Access to some Nebula classes
You can access some classes from Nebula by using NebulaModAPI class getters. For more look at source code of Nebula API
```cs
NebulaModAPI.GetLocalPlayer().IsMasterClient
```

### Sending packets
When sending packets you need to know on which side code is running. To do that you can use LocalPlayer, FactoryManager and SimulatedWorld classes in your code. 
```cs
INebulaPlayer localPlayer = NebulaModAPI.GetLocalPlayer();

// Send packet to host (If running on client)
localPlayer.SendPacket(new YourCustomPacket(planetId, yourData));

// Send packet to all players within one star system
localPlayer.SendPacketToStar(new YourCustomPacket(planetId, yourData), GameMain.galaxy.PlanetById(planetId).star.id);
```

### Sync custom Factory Data
If your mod adds custom data that exists for each planet you can create a class implementing `IModData<PlanetFactory>` and register it:
```cs
public class CustomFactoryDataSerializer : IModData<PlanetFactory>
{
    public void Export(PlanetFactory inst, BinaryWriter w)
    {
        // Export your data
    }

    public void Import(PlanetFactory inst, BinaryReader r)
    {
        // Import your data
    }
}

// In your Plugin Awake call
NebulaModAPI.RegisterModFactoryData(new CustomFactoryDataSerializer());

```

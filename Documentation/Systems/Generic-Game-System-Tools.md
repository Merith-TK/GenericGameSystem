# Generic Game System (GGs) - Core System Design Document

## Overview

The Generic Game System (GGs) is a comprehensive framework built in Resonite using dynamic variables (dynvars) to create modular, reusable game systems. The core architecture revolves around a central `GGs.World` system that manages player data, body references, and provides a foundation for layer-based world management with development mode capabilities.

## Implemented Architecture

### Core System Structure

The system is built around two primary world-level dynamic variables:

1. **`World/GGs.World<slot>`** - References the main core system with its own variable space `GGs.World/`
2. **`World/GGs.DevMode<bool>`** - Global development mode flag affecting system behavior

### Player Data Management

#### GGs.Core.Player System
Creates and manages individual player data slots within the world, providing a structured approach to player-specific information storage and retrieval.

#### Player Data Variables
- **`World/GGs.PlayerData<slot>`** - Container for ALL player data in the world
- **`World/GGs.LocalPlayerData<slot>`** - Specific reference to the local user's (observer's) data

### Body Reference System (GGs.BodyRef)

A 9-point body reference system that dynamically tracks player body parts for avatar-agnostic interactions.

#### Body Reference Structure
Each of the 9 body reference points uses 3 dynamic variables:

```
Data/GGs.BodyRef.LimbName<slot>     // The actual slot reference
Data/GGs.BodyRef.Pos<float3>        // Position offset from joint origin
Data/GGs.BodyRef.Scale<float3>      // Scale offset adjustment
```

#### Joint Origin System
- **Forearm**: 0,0,0 positioned at elbow joint
- **Hand**: 0,0,0 positioned at wrist joint  
- **Fingertip**: 0,0,0 positioned at forward knuckle
- **Other limbs**: Follow similar joint-based origin system

## Technical Design

### Dynamic Variable Architecture

```protoflux
// Core World System
World/GGs.World<slot>               // Main system reference
GGs.World/                          // Variable namespace for core system

// Development Control
World/GGs.DevMode<bool>             // Global development mode flag

// Player Management
World/GGs.PlayerData<slot>          // All player data container
World/GGs.LocalPlayerData<slot>     // Local user data reference

// Body Reference (per limb × 9 limbs)
Data/GGs.BodyRef.{LimbName}<slot>   // Limb slot reference
Data/GGs.BodyRef.Pos<float3>        // Position offset from joint
Data/GGs.BodyRef.Scale<float3>      // Scale adjustment
```

### 9-Point Body Reference System

#### Standard Body Parts
1. **Head** - Head/helmet attachment point
2. **Chest** - Torso/chest attachment point  
3. **Hips** - Hip/belt attachment point
4. **UpperArmLeft** - Left shoulder/upper arm
5. **UpperArmRight** - Right shoulder/upper arm
6. **LowerArmLeft** - Left forearm/elbow
7. **LowerArmRight** - Right forearm/elbow
8. **HandLeft** - Left hand/wrist
9. **HandRight** - Right hand/wrist

#### Offset Calculation System
Since limb origins are positioned at joints, the system uses position and scale offsets to provide accurate attachment points:

- **Position Offset**: Adjusts from joint position to desired attachment point
- **Scale Offset**: Accounts for avatar size variations and proportions
- **Joint Origins**: Consistent reference points regardless of avatar type

### Development Mode Integration

The `World/GGs.DevMode<bool>` flag provides system-wide development capabilities:

#### Development Mode Effects
- **Slower Execution**: Systems detect dev mode and reduce speed for debugging
- **Enhanced Logging**: Additional debug information when dev mode is active
- **Override Bypasses**: Certain restrictions bypassed in development
- **Visual Debugging**: Debug visualizations enabled when appropriate

#### Usage Examples
```protoflux
// Check dev mode before execution
if (World/GGs.DevMode) {
    // Run at reduced speed for debugging
    ExecuteWithDelay(normalSpeed * 0.1f);
} else {
    // Run at normal speed
    ExecuteWithDelay(normalSpeed);
}
```

## Layer System Redesign

### Layer Template Architecture

#### Core Layer Components
- **Layer Template**: Bootstrap system for creating new layers with predefined assets
- **Auto-Centering**: Dynamic center of mass calculation to position layer at (0,0,0)
- **Asset Management**: Configurable asset loading and management per layer

#### Layer Template Variables
```protoflux
// Layer Configuration
Dynamic Music<slot>                 // Music system reference for layer
Dynamic Map<slot>                   // Map/environment reference
Shared Loot Table<slot>            // Loot system reference (future feature)
Layer Information<string>           // Player-visible layer description
```

#### Auto-Centering System
Each layer template includes Protoflux logic to:
1. Calculate the volumetric center of mass for all layer objects
2. Dynamically shift layer position to center at float3(0,0,0)
3. Prevent floating-point precision errors in large worlds
4. Maintain relative object positions within the layer

### Transitional Zone System

#### Zone Types

**Exit Zones**: Trigger areas that initiate layer transitions
**Entrance Zones**: Destination points in target layers
**Loading Zones**: Optional intermediate spaces for transition effects

#### Transition Flow
1. **Player enters Exit Zone** in current layer
2. **Optional Loading Zone** activates for configured duration
3. **Spatial fade effects** (configurable in/out timing)
4. **Transport to Entrance Zone** in target layer
5. **Layer activation** and asset loading

#### Loading Zone Features
- **Template Duplication**: Creates temporary loading space instance
- **Virtual Parenting**: Attaches loading zone to player with fade effects
- **Configurable Timing**: Adjustable fade in/out durations
- **Overlap Handling**: Prevents stuck states when zones overlap

### Integration Points

#### Player Data Integration
```protoflux
// Access player-specific layer data
var playerData = World/GGs.LocalPlayerData;
var currentLayer = playerData.GetVariable("CurrentLayer");
var layerHistory = playerData.GetVariable("LayerHistory");
```

#### Body Reference Integration  
```protoflux
// Attach layer-specific items to body points
var chestPoint = GetBodyReference(BodyPart.Chest);
var layerBadge = InstantiateLayerBadge(currentLayer);
AttachToBodyPoint(layerBadge, chestPoint);
```

#### Development Mode Integration
```protoflux
// Layer transition debugging
if (World/GGs.DevMode) {
    ShowTransitionDebugInfo(exitZone, entranceZone);
    LogLayerTransition(currentLayer, targetLayer);
}
```

## Implementation Considerations

### Performance Optimization

#### Dynamic Variable Management
- **Namespace Organization**: Use `GGs.World/` namespace for core variables
- **Variable Cleanup**: Proper cleanup of temporary player data variables
- **Batch Operations**: Group variable updates to reduce overhead
- **Cache Frequently Accessed**: Cache references to commonly used dynvars

#### Body Reference Efficiency
- **Update Frequency**: Balance accuracy with performance for body tracking
- **Joint Validation**: Verify joint references remain valid during avatar changes
- **Offset Calculation**: Optimize position/scale offset calculations
- **Fallback Systems**: Handle missing or invalid body references gracefully

### Network Synchronization

#### Variable Authority
- **World Variables**: Host authority for global system state
- **Player Variables**: Player authority for personal data
- **Dev Mode**: Host-controlled global development flag
- **Body References**: Individual player authority with validation

#### Conflict Resolution
- **Variable Ownership**: Clear ownership rules for each variable type
- **Update Ordering**: Prioritize critical system updates
- **Rollback Capability**: Restore previous state on sync failures
- **Validation**: Server-side validation of player variable changes

## Usage Examples

### Basic System Setup
```protoflux
// Initialize core system
var coreSystem = CreateCoreSystem();
World/GGs.World = coreSystem;

// Enable development mode
World/GGs.DevMode = true;

// Initialize player data for new user
var playerData = CreatePlayerDataSlot(userId);
World/GGs.PlayerData.AddUser(userId, playerData);

// Set local player reference
if (userId == LocalUser) {
    World/GGs.LocalPlayerData = playerData;
}
```

### Body Reference Configuration
```protoflux
// Configure body references for player
var bodyRef = new GGs.BodyRef();

// Setup head reference
bodyRef.HeadLimb = DetectHeadBone(player.Avatar);
bodyRef.HeadPos = CalculateHeadOffset(bodyRef.HeadLimb);
bodyRef.HeadScale = CalculateHeadScale(player.Avatar);

// Apply to player data
playerData.SetBodyReference(BodyPart.Head, bodyRef);
```

### Layer Template Usage
```protoflux
// Create new layer from template
var layerTemplate = LoadLayerTemplate("ForestLevel");
var newLayer = InstantiateLayer(layerTemplate);

// Configure layer properties
newLayer.DynamicMusic = LoadMusicSystem("ForestAmbient");
newLayer.DynamicMap = LoadMapAssets("ForestEnvironment");
newLayer.LayerInfo = "A peaceful forest clearing";

// Auto-center the layer
AutoCenterLayer(newLayer);
```

### Transitional Zone Setup
```protoflux
// Create transition between layers
var exitZone = CreateExitZone(currentLayer, "ForestExit");
var entranceZone = CreateEntranceZone(targetLayer, "CaveEntrance");

// Link zones
LinkTransitionZones(exitZone, entranceZone);

// Optional loading zone
if (useLoadingZone) {
    var loadingZone = CreateLoadingZone("CaveTransition");
    SetLoadingDuration(loadingZone, 3.0f);
    SetFadeEffects(loadingZone, fadeIn: 1.0f, fadeOut: 1.0f);
    
    exitZone.LoadingZone = loadingZone;
}
```

## Layer Terminology Standards

### Proposed Terminology

#### Core Terms
- **Layer**: A complete game area/level with its own asset set and boundaries
- **Template**: Reusable blueprint for creating layers with predefined configurations  
- **Zone**: Specific areas within layers (Exit, Entrance, Loading)
- **Transition**: The process of moving between layers
- **Auto-Center**: Dynamic repositioning to prevent floating-point errors

#### Zone Classifications
- **Exit Zone**: Trigger area for leaving current layer
- **Entrance Zone**: Arrival point in destination layer
- **Loading Zone**: Optional intermediate transition space
- **Play Zone**: Main interactive area of layer
- **Buffer Zone**: Boundary areas around layer edges

#### Layer States
- **Active**: Currently loaded and interactive layer
- **Inactive**: Unloaded or dormant layer
- **Loading**: Layer in process of asset loading
- **Transitioning**: Layer involved in player transition
- **Cached**: Layer kept in memory for quick access

## Future Enhancements

### Advanced Features
- **Layer Streaming**: Dynamic loading/unloading based on player proximity
- **Shared Loot Tables**: Cross-layer item and reward systems
- **Dynamic Music System**: Context-aware audio management
- **Layer Analytics**: Usage tracking and optimization data

### Development Tools
- **Layer Editor**: Visual tool for creating and configuring layer templates
- **Transition Debugger**: Real-time transition testing and validation
- **Performance Monitor**: Layer performance analysis and optimization
- **Body Reference Calibrator**: Tool for fine-tuning body reference points

### Integration Expansions
- **Physics Integration**: Layer-specific physics configurations
- **Lighting Systems**: Dynamic lighting per layer
- **Weather Systems**: Environmental effects per layer
- **Social Features**: Player interaction systems within layers

## Dependencies

### Required Systems
- Resonite Dynamic Variable system
- Protoflux visual scripting
- User session management

### Optional Integrations
- Audio system (for Dynamic Music)
- Physics system (for enhanced interactions)
- Networking system (for multiplayer layer management)

### Performance Considerations

#### Optimization Targets
- **Variable Access**: < 0.1ms for dynvar read/write operations
- **Body Reference Update**: < 1ms for 9-point body tracking
- **Layer Transition**: < 5 seconds for complete layer change
- **Auto-Centering**: < 100ms for layer repositioning

#### Scalability Limits
- **Concurrent Players**: 50 players with active body references
- **Active Layers**: 10 layers loaded simultaneously  
- **Variable Count**: 1000 dynamic variables per system
- **Transition Queue**: 20 simultaneous layer transitions

# System Specifications

## 1. Level/Map System Specification

### Core Components
- **LayerManager**: Manages multiple layers within a world
- **AutoCenteringEngine**: Calculates and applies volumetric centering
- **TransitionController**: Handles movement between layers/levels
- **BoundingCalculator**: Determines object boundaries for centering

### Data Structures
```
Layer {
  ID: string
  Objects: List<GameObject>
  Center: Vector3
  Bounds: BoundingBox
  IsActive: boolean
  TransitionTriggers: List<TransitionTrigger>
}

TransitionTrigger {
  TriggerZone: Collider
  TargetLayer: string
  TransitionType: enum (Fade, Teleport, Slide)
  Duration: float
}
```

### API Functions
- `CreateLayer(id: string) -> Layer`
- `AddObjectToLayer(layerId: string, object: GameObject)`
- `CenterLayer(layerId: string)`
- `ActivateLayer(layerId: string)`
- `CreateTransition(fromLayer: string, toLayer: string, trigger: TransitionTrigger)`

---

## 2. Tool Override System Specification

### Core Components
- **ToolMonitor**: Continuously checks user's equipped tools
- **ForceEquipper**: Manages forced tool equipment
- **InputInterceptor**: Captures and redirects user input
- **DebugModeController**: Manages debug mode state

### Data Structures
```
CustomTool {
  ID: string
  Name: string
  LeftHandPrefab: GameObject
  RightHandPrefab: GameObject
  InputMappings: Dictionary<InputType, Action>
  ContextMenuOverride: ContextMenu
}

DebugMode {
  IsEnabled: boolean
  AuthorizedUsers: List<UserId>
  ToggleKey: KeyCode
}
```

### API Functions
- `RegisterCustomTool(tool: CustomTool)`
- `ForceEquipTool(userId: string, toolId: string)`
- `EnableDebugMode(userId: string)`
- `OverrideContextMenu(menu: ContextMenu)`

---

## 3. Soft-Physics System Specification

### Core Components
- **CollisionDetector**: Handles collision detection between objects
- **PhysicsSimulator**: Manages physics-like behavior
- **ResponseHandler**: Processes collision responses
- **GodotBridge**: Interface for potential Godot integration

### Data Structures
```
PhysicsObject {
  ID: string
  GameObject: GameObject
  CollisionShape: CollisionShape
  Mass: float
  Velocity: Vector3
  IsKinematic: boolean
  CollisionLayers: int
}

CollisionEvent {
  ObjectA: PhysicsObject
  ObjectB: PhysicsObject
  ContactPoint: Vector3
  Normal: Vector3
  Impulse: float
}
```

### API Functions
- `RegisterPhysicsObject(obj: PhysicsObject)`
- `SetVelocity(objectId: string, velocity: Vector3)`
- `ApplyForce(objectId: string, force: Vector3)`
- `OnCollision(callback: Action<CollisionEvent>)`

---

## 4. Forced Locomotion System Specification

### Core Components
- **LocomotionMonitor**: Tracks user locomotion settings
- **LocomotionController**: Forces locomotion changes
- **PreferenceManager**: Stores and restores user preferences
- **TransitionManager**: Handles smooth locomotion transitions

### Data Structures
```
LocomotionSettings {
  Type: LocomotionType (Teleport, Smooth, Flying, etc.)
  Speed: float
  TurnType: TurnType (Snap, Smooth)
  Comfort: ComfortLevel
}

UserPreferences {
  UserId: string
  OriginalSettings: LocomotionSettings
  WorldSettings: LocomotionSettings
  IsOverridden: boolean
}
```

### API Functions
- `SetWorldLocomotion(settings: LocomotionSettings)`
- `ForceUserLocomotion(userId: string)`
- `RestoreUserPreferences(userId: string)`
- `OnUserJoin(callback: Action<string>)`

---

## 5. Generic Game System Tools Specification

### Core Components
- **ToolFactory**: Creates and manages custom tools
- **InteractionFramework**: Standardizes tool interactions
- **StateManager**: Manages tool states and persistence
- **FeedbackSystem**: Provides visual and haptic feedback

### Data Structures
```
GameTool {
  ID: string
  Type: ToolType (Grabber, Pointer, Activator, Custom)
  Model: GameObject
  Interactions: List<Interaction>
  State: ToolState
  Feedback: FeedbackConfig
}

Interaction {
  InputType: InputType
  Action: Action<InteractionContext>
  Requirements: List<Requirement>
  Cooldown: float
}

ToolState {
  Data: Dictionary<string, object>
  IsActive: boolean
  LastUsed: DateTime
}
```

### API Functions
- `CreateTool(type: ToolType, config: ToolConfig) -> GameTool`
- `RegisterInteraction(toolId: string, interaction: Interaction)`
- `SetToolState(toolId: string, key: string, value: object)`
- `ProvideFeedback(type: FeedbackType, intensity: float)`

---

## 6. HP/Armor System Specification

### Core Components
- **HealthManager**: Manages HP pools and calculations
- **ArmorSystem**: Handles damage reduction and absorption
- **DamageProcessor**: Processes incoming damage with resistances
- **DynamicResistanceIntegration**: Interfaces with existing resistance system

### Data Structures
```
HealthPool {
  EntityId: string
  MaxHP: float
  CurrentHP: float
  Regeneration: float
  Shields: float
  Armor: ArmorData
}

ArmorData {
  BaseArmor: float
  DamageTypeResistances: Dictionary<DamageType, float>
  DynamicResistances: DynamicResistanceData
  Durability: float
}

DamageEvent {
  Source: string
  Target: string
  Amount: float
  DamageType: DamageType
  IsCritical: boolean
  Modifiers: List<DamageModifier>
}
```

### API Functions
- `CreateHealthPool(entityId: string, maxHP: float) -> HealthPool`
- `ApplyDamage(target: string, damage: DamageEvent)`
- `HealEntity(target: string, amount: float)`
- `UpdateArmor(entityId: string, armor: ArmorData)`
- `OnEntityDeath(callback: Action<string>)`

---

## 7. Dynamic Avatar System Specification

### Core Components
- **BoneDetector**: Automatically finds avatar bone structure
- **PointCalculator**: Calculates 9-point deployment positions
- **OffsetManager**: Handles manual offset adjustments
- **CompatibilityChecker**: Verifies avatar compatibility

### Data Structures
```
AvatarMapping {
  UserId: string
  BoneMap: Dictionary<BodyPart, Transform>
  Offsets: Dictionary<BodyPart, Vector3>
  IsCalibrated: boolean
  LastUpdate: DateTime
}

BodyPart {
  Head, Chest, Hips,
  UpperArmLeft, UpperArmRight,
  LowerArmLeft, LowerArmRight,
  HandLeft, HandRight
}

DeploymentPoint {
  BodyPart: BodyPart
  Position: Vector3
  Rotation: Quaternion
  IsValid: boolean
  Confidence: float
}
```

### API Functions
- `AutoDetectAvatar(userId: string) -> AvatarMapping`
- `CalibratePoint(userId: string, bodyPart: BodyPart, position: Vector3)`
- `GetDeploymentPoint(userId: string, bodyPart: BodyPart) -> DeploymentPoint`
- `InstallAvatarCompatibility(avatarId: string)`
- `ValidateMapping(mapping: AvatarMapping) -> ValidationResult`

---

## Inter-System Communication Specification

### Event System
```
Event {
  Type: EventType
  Source: string
  Target: string
  Data: Dictionary<string, object>
  Timestamp: DateTime
}

EventBus {
  Subscribe(eventType: EventType, callback: Action<Event>)
  Unsubscribe(eventType: EventType, callback: Action<Event>)
  Publish(event: Event)
  PublishAsync(event: Event)
}
```

### Configuration System
```
Config {
  SystemSettings: Dictionary<string, SystemConfig>
  GlobalSettings: GlobalConfig
  UserSettings: Dictionary<string, UserConfig>
}

SystemConfig {
  IsEnabled: boolean
  Parameters: Dictionary<string, object>
  Dependencies: List<string>
}
```

### Debug Interface
```
DebugPanel {
  SystemStatus: Dictionary<string, SystemStatus>
  PerformanceMetrics: PerformanceData
  LogViewer: LogViewerPanel
  ConfigEditor: ConfigEditorPanel
}
```

# HP/Armor System Design Document

## Overview

The HP/Armor System provides comprehensive health and damage management for entities within Resonite worlds, featuring integration with the Dynamic Resistance System for sophisticated damage calculation and resistance mechanics. The system supports multiple damage types, armor mechanics, and complex health pool management.

## Problem Statement

### Damage System Complexity
Games require sophisticated damage calculations that account for different damage types, armor values, resistances, and modifiers, which can be complex to implement consistently.

### Health Management
Managing health pools, regeneration, shields, and temporary health effects across multiple entities requires a robust and flexible system.

### Integration Requirements
Need seamless integration with existing Dynamic Resistance System while maintaining compatibility with other game systems.

## Solution Architecture

### Flexible Health Pools
Support multiple types of health pools (HP, shields, armor points) with different behaviors and regeneration patterns.

### Advanced Damage Calculation
Implement sophisticated damage calculations that account for armor, resistances, damage types, and various modifiers.

### Dynamic Resistance Integration
Seamlessly integrate with the existing Dynamic Resistance System to leverage its resistance calculation capabilities.

## Technical Design

### Core Components

#### HealthManager
**Purpose**: Central management of all health-related operations
**Responsibilities**:
- Track health pools for all entities
- Coordinate health changes and notifications
- Manage health regeneration and decay
- Handle health pool interactions and overflows

#### DamageProcessor
**Purpose**: Calculate and apply damage with all modifiers
**Responsibilities**:
- Process incoming damage events
- Apply armor and resistance calculations
- Handle damage type interactions
- Calculate final damage values

#### ArmorSystem
**Purpose**: Manage armor mechanics and damage reduction
**Responsibilities**:
- Track armor values and durability
- Calculate damage reduction from armor
- Handle armor degradation and repair
- Manage armor type effectiveness

#### DynamicResistanceIntegration
**Purpose**: Interface with existing Dynamic Resistance System
**Responsibilities**:
- Query resistance values from Dynamic Resistance System
- Coordinate resistance calculations
- Handle resistance updates and changes
- Maintain compatibility with existing resistance mechanics

### Data Structures

```protoflux
HealthPool {
  EntityId: String               // Entity identifier
  PoolType: HealthPoolType       // Type of health pool
  MaxValue: Float                // Maximum health value
  CurrentValue: Float            // Current health value
  MinValue: Float                // Minimum value (usually 0)
  Regeneration: RegenerationConfig // Health regeneration settings
  Decay: DecayConfig             // Health decay settings
  Shields: ShieldConfig          // Shield mechanics
  Overflows: List<OverflowRule>  // How excess affects other pools
  Modifiers: List<HealthModifier> // Active health modifiers
  LastDamageTime: DateTime       // When last damage occurred
  IsInvulnerable: Bool           // Temporary invulnerability
  DeathThreshold: Float          // HP value considered "death"
}

DamageEvent {
  Source: String                 // Damage source identifier
  Target: String                 // Target entity identifier
  BaseDamage: Float              // Base damage amount
  DamageType: DamageType         // Type of damage
  ArmorPiercing: Float           // Armor penetration (0-1)
  CriticalHit: Bool              // Whether this is a critical hit
  CriticalMultiplier: Float      // Critical damage multiplier
  Modifiers: List<DamageModifier> // Additional damage modifiers
  Location: BodyLocation         // Where damage was applied
  Timestamp: DateTime            // When damage occurred
  ProcessingFlags: DamageFlags   // Special processing flags
}

ArmorData {
  BaseArmor: Float               // Base armor value
  ArmorType: ArmorType           // Type of armor (light, medium, heavy)
  DamageTypeResistances: Dictionary<DamageType, Float> // Specific resistances
  DynamicResistances: DynamicResistanceData // Integration data
  Durability: DurabilityConfig   // Armor durability mechanics
  Effectiveness: Float           // Current armor effectiveness (0-1)
  RepairRate: Float              // Armor repair rate
  Modifiers: List<ArmorModifier> // Active armor modifiers
  LayeredArmor: List<ArmorLayer> // Multiple armor layers
}

DynamicResistanceData {
  ResistanceSystemId: String     // Dynamic Resistance System ID
  ResistanceProfile: String      // Active resistance profile
  BaseResistances: Dictionary<DamageType, Float> // Base resistance values
  ModifiedResistances: Dictionary<DamageType, Float> // Current values
  ResistanceModifiers: List<ResistanceModifier> // Active modifiers
  LastUpdateTime: DateTime       // Last resistance update
  SyncEnabled: Bool              // Whether to sync with Dynamic Resistance
}

HealthModifier {
  ID: String                     // Modifier identifier
  Type: ModifierType             // Type of modification
  Value: Float                   // Modifier value
  Duration: Float                // How long modifier lasts
  ApplicationMethod: ApplicationMethod // How modifier is applied
  StackingBehavior: StackingBehavior // How multiple instances stack
  Source: String                 // What created this modifier
  StartTime: DateTime            // When modifier started
  Conditions: List<Condition>    // Conditions for modifier to work
}
```

### API Design

#### Health Management
```protoflux
// Health pool creation and management
CreateHealthPool(entityId: String, config: HealthPoolConfig) -> HealthPool
UpdateHealthPool(entityId: String, pool: HealthPool) -> Bool
DestroyHealthPool(entityId: String) -> Bool
GetHealthPool(entityId: String) -> HealthPool

// Health operations
SetHealth(entityId: String, value: Float) -> Bool
GetHealth(entityId: String) -> Float
GetMaxHealth(entityId: String) -> Float
GetHealthPercentage(entityId: String) -> Float
IsAlive(entityId: String) -> Bool
IsDead(entityId: String) -> Bool

// Health modification
HealEntity(entityId: String, amount: Float) -> Float
DrainHealth(entityId: String, amount: Float) -> Float
SetInvulnerable(entityId: String, duration: Float) -> Bool
IsInvulnerable(entityId: String) -> Bool
```

#### Damage System
```protoflux
// Damage application
ApplyDamage(target: String, damage: DamageEvent) -> DamageResult
ApplyRawDamage(target: String, amount: Float) -> DamageResult
ApplyDamageType(target: String, amount: Float, damageType: DamageType) -> DamageResult
ApplyAreaDamage(center: float3, radius: Float, damage: DamageEvent) -> List<DamageResult>

// Damage calculation
CalculateDamage(target: String, damage: DamageEvent) -> Float
GetDamageReduction(target: String, damageType: DamageType) -> Float
GetEffectiveArmor(target: String, damageType: DamageType) -> Float
GetCriticalChance(source: String, target: String) -> Float

// Damage events
OnDamageApplied(callback: Action<DamageResult>) -> Bool
OnEntityDeath(callback: Action<String>) -> Bool
OnEntityRevived(callback: Action<String>) -> Bool
OnCriticalHit(callback: Action<DamageResult>) -> Bool
```

#### Armor System
```protoflux
// Armor management
SetArmor(entityId: String, armor: ArmorData) -> Bool
GetArmor(entityId: String) -> ArmorData
UpdateArmorEffectiveness(entityId: String, effectiveness: Float) -> Bool
RepairArmor(entityId: String, amount: Float) -> Bool

// Armor calculation
CalculateArmorReduction(armor: ArmorData, damage: DamageEvent) -> Float
GetArmorEffectiveness(entityId: String) -> Float
GetArmorDurability(entityId: String) -> Float
IsArmorBroken(entityId: String) -> Bool

// Armor modification
AddArmorModifier(entityId: String, modifier: ArmorModifier) -> Bool
RemoveArmorModifier(entityId: String, modifierId: String) -> Bool
GetArmorModifiers(entityId: String) -> List<ArmorModifier>
```

#### Dynamic Resistance Integration
```protoflux
// Resistance system integration
ConnectToDynamicResistance(entityId: String, resistanceId: String) -> Bool
DisconnectFromDynamicResistance(entityId: String) -> Bool
SyncResistances(entityId: String) -> Bool
IsResistanceSyncEnabled(entityId: String) -> Bool

// Resistance queries
GetResistance(entityId: String, damageType: DamageType) -> Float
GetAllResistances(entityId: String) -> Dictionary<DamageType, Float>
UpdateResistance(entityId: String, damageType: DamageType, value: Float) -> Bool
GetResistanceModifiers(entityId: String) -> List<ResistanceModifier>

// Resistance events
OnResistanceChanged(callback: Action<ResistanceChangeEvent>) -> Bool
OnResistanceSyncUpdate(callback: Action<String>) -> Bool
```

### Implementation Strategy

#### Phase 1: Basic Health System
1. **Health Pools**: Basic health pool creation and management
2. **Simple Damage**: Basic damage application and calculation
3. **Death/Revival**: Basic death and revival mechanics

#### Phase 2: Armor and Resistance
1. **Armor System**: Complete armor mechanics implementation
2. **Damage Types**: Multiple damage types and resistances
3. **Dynamic Resistance**: Integration with existing resistance system

#### Phase 3: Advanced Features
1. **Complex Modifiers**: Advanced health and armor modifiers
2. **Area Effects**: Area-of-effect damage and healing
3. **Status Effects**: Damage over time, regeneration, and complex effects

### Protoflux Implementation Considerations

#### Performance Optimization
- **Damage Batching**: Group multiple damage events for efficiency
- **Resistance Caching**: Cache resistance calculations
- **Health Updates**: Efficient health pool updates and notifications
- **Modifier Management**: Optimize modifier application and removal

#### Network Synchronization
- **Health State**: Synchronize health pool states efficiently
- **Damage Events**: Replicate damage events across clients
- **Authority**: Clear authority for health and damage calculations
- **Prediction**: Client-side prediction for responsive feedback

#### Integration Complexity
- **Dynamic Resistance**: Seamless integration without breaking existing systems
- **Event Coordination**: Coordinate events between multiple systems
- **State Consistency**: Maintain consistent state across integrated systems
- **Migration**: Handle migration from existing health systems

### Integration Points

#### Dynamic Resistance System Integration
```protoflux
Integration Features:
- Automatic resistance value synchronization
- Real-time resistance updates
- Resistance profile management
- Backward compatibility with existing resistance data
```

#### Event System Integration
```protoflux
Events:
- HealthChanged(entityId: String, oldValue: Float, newValue: Float)
- EntityDied(entityId: String, cause: String)
- EntityRevived(entityId: String)
- DamageApplied(damageResult: DamageResult)
- ArmorDamaged(entityId: String, damage: Float)
- ResistanceChanged(entityId: String, damageType: DamageType, newValue: Float)
- CriticalHitOccurred(damageResult: DamageResult)
```

#### Configuration System Integration
```protoflux
Configuration Options:
- DefaultMaxHealth: Float
- HealthRegenerationEnabled: Bool
- ArmorDurabilityEnabled: Bool
- CriticalHitEnabled: Bool
- DynamicResistanceIntegration: Bool
- DeathEnabled: Bool
- RevivalEnabled: Bool
```

### Usage Examples

#### Basic Health Setup
```protoflux
// Create a basic health pool for an entity
var healthConfig = new HealthPoolConfig {
  MaxValue = 100.0f,
  RegenerationRate = 1.0f,
  RegenerationDelay = 5.0f,
  DeathThreshold = 0.0f
};

var healthPool = CreateHealthPool("player_001", healthConfig);

// Apply damage to the entity
var damage = new DamageEvent {
  Source = "enemy_sword",
  Target = "player_001",
  BaseDamage = 25.0f,
  DamageType = DamageType.Physical
};

var result = ApplyDamage("player_001", damage);
```

#### Advanced Armor Setup
```protoflux
// Create complex armor with multiple resistances
var armor = new ArmorData {
  BaseArmor = 50.0f,
  ArmorType = ArmorType.Heavy,
  DamageTypeResistances = {
    {DamageType.Physical, 0.3f},
    {DamageType.Fire, 0.1f},
    {DamageType.Ice, 0.5f}
  },
  Durability = new DurabilityConfig {
    MaxDurability = 1000.0f,
    RepairRate = 10.0f,
    BreakThreshold = 0.1f
  }
};

SetArmor("player_001", armor);
```

#### Dynamic Resistance Integration
```protoflux
// Connect to Dynamic Resistance System
ConnectToDynamicResistance("player_001", "player_resistance_profile");

// Enable automatic synchronization
SyncResistances("player_001");

// Handle resistance updates
OnResistanceChanged += (resistanceEvent) => {
  // Update UI or provide feedback when resistances change
  UpdateResistanceUI(resistanceEvent.EntityId, resistanceEvent.Resistances);
};
```

#### Complex Damage Scenario
```protoflux
// Create a complex damage event with multiple factors
var complexDamage = new DamageEvent {
  Source = "magic_spell",
  Target = "enemy_001",
  BaseDamage = 75.0f,
  DamageType = DamageType.Magic,
  ArmorPiercing = 0.5f,
  CriticalHit = true,
  CriticalMultiplier = 2.0f,
  Modifiers = {
    new DamageModifier {
      Type = ModifierType.Amplify,
      Value = 1.2f,
      Source = "weakness_debuff"
    }
  },
  Location = BodyLocation.Head
};

var result = ApplyDamage("enemy_001", complexDamage);

// Handle different damage results
if (result.WasCritical) {
  PlayCriticalHitEffect(result.Target);
}

if (result.WasKill) {
  HandleEntityDeath(result.Target);
}
```

### Testing Strategy

#### Functional Testing
- Health pool management accuracy
- Damage calculation correctness
- Armor reduction verification
- Dynamic Resistance integration validation

#### Performance Testing
- Damage processing speed
- Health update efficiency
- Memory usage with many entities
- Network synchronization overhead

#### Integration Testing
- Dynamic Resistance System compatibility
- Multi-entity damage scenarios
- Complex modifier interactions
- Event system coordination

### Advanced Features

#### Status Effects
- **Damage Over Time**: Poison, bleeding, burning effects
- **Healing Over Time**: Regeneration, healing spells
- **Temporary Modifiers**: Buffs and debuffs affecting health/armor
- **Conditional Effects**: Effects triggered by health thresholds

#### Complex Health Mechanics
- **Segmented Health**: Different health pools for different body parts
- **Overflow Damage**: Damage that spills between different pools
- **Adaptive Armor**: Armor that changes based on damage received
- **Learning Resistance**: Resistance that adapts to repeated damage types

#### Advanced Damage Types
- **Elemental Combinations**: Fire + ice = steam damage
- **Percentage Damage**: Damage based on current/max health percentage
- **True Damage**: Damage that ignores all resistances
- **Reflected Damage**: Damage reflected back to attacker

### Future Enhancements

#### Machine Learning Integration
- **Damage Prediction**: Predict damage patterns for balancing
- **Adaptive Difficulty**: Adjust damage based on player performance
- **Resistance Optimization**: Optimize resistance values automatically
- **Behavioral Analysis**: Analyze damage patterns for improvements

#### Advanced Visualization
- **Damage Numbers**: Floating damage numbers with visual effects
- **Health Bars**: Dynamic health visualization systems
- **Resistance Indicators**: Visual resistance feedback
- **Damage Heatmaps**: Visual representation of damage distribution

### Dependencies

#### Required Systems
- Event System (for health and damage events)
- Configuration System (for health and armor settings)

#### Integration Dependencies
- Dynamic Resistance System (for resistance calculations)

#### Optional Integrations
- Debug Interface (for health/damage monitoring)
- Analytics System (for damage statistics)
- Avatar System (for body location mapping)

### Performance Considerations

#### Optimization Targets
- **Damage Processing**: < 1ms per damage event
- **Health Updates**: < 0.5ms per health change
- **Resistance Queries**: < 0.1ms per resistance lookup
- **Memory Usage**: < 5MB for 1000 entities with health pools

#### Scalability Limits
- **Simultaneous Entities**: 2000 entities with health pools
- **Damage Events**: 500 damage events per second
- **Active Modifiers**: 50 modifiers per entity
- **Resistance Types**: 100 different damage/resistance types

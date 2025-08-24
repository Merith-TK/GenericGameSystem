# Resonite Generic Game System - Architecture Overview

## System Design Philosophy

This project aims to create a comprehensive, modular game system framework for Resonite worlds. Each system is designed to be:

- **Modular**: Can be used independently or combined with other systems
- **Reusable**: Easy for other developers to extract and adapt specific features
- **World-Based**: Designed for world creators, not requiring avatar modifications (where possible)
- **Protoflux-Native**: Built using Resonite's visual scripting system for maximum compatibility

## Core System Architecture

### 1. Level/Map System
**Purpose**: Manage game spaces with layer-based organization and automatic positioning

**Key Features**:
- **Layer-Based Architecture**: Organize world content into discrete layers
- **Auto-Centering**: Automatically calculate and set 0,0,0 to volumetric center of layer objects
- **Transition Management**: Handle movement between different map areas/levels
- **Floating Point Error Prevention**: Keep objects near world origin to avoid rendering issues

**Technical Considerations**:
- Calculate bounding boxes of all objects in a layer
- Automatically offset all objects to center the layer at origin
- Provide transition triggers between layers
- Store original positions for potential restoration

### 2. Tool Override System
**Purpose**: Force-equip custom tools and override default user interactions

**Key Features**:
- **Forced Equipment**: When world not in debug mode, override user's equipped tools
- **Input Hijacking**: Intercept and redirect user input to custom tool functions
- **Context Menu Override**: Replace default context menus with custom ones
- **Debug Mode Toggle**: Allow normal tool usage when in debug/development mode

**Technical Considerations**:
- Monitor user's equipped tools continuously
- Force-equip left and right hand tools when not in debug mode
- Intercept input events before they reach default handlers
- Provide clean fallback to normal tools for developers

### 3. Soft-Physics System
**Purpose**: Placeholder system for future physics integration

**Key Features**:
- **Collision Detection**: Basic collision detection between objects
- **Response System**: Handle collision responses (bounce, stop, trigger events)
- **Future Godot Integration**: Framework for potential external physics simulation
- **Host-Only Capabilities**: Leverage host-only mods if available

**Technical Considerations**:
- Design API that could be replaced with real physics later
- Basic collision shapes (box, sphere, capsule)
- Event-driven collision response system
- Consider Godot as external physics engine running parallel

### 4. Forced Locomotion System
**Purpose**: Ensure consistent locomotion experience across all users

**Key Features**:
- **Locomotion Detection**: Monitor user's current locomotion settings
- **Automatic Override**: Force-set locomotion to world-specified type
- **Smooth Transitions**: Handle locomotion changes without jarring user
- **Preference Restoration**: Restore user's original settings when leaving world

**Technical Considerations**:
- Continuously monitor user locomotion settings
- Queue locomotion changes to avoid conflicts
- Store and restore original user preferences
- Handle edge cases (user changing during gameplay)

### 5. Generic Game System Tools
**Purpose**: Custom tools designed to work with the Tool Override System

**Key Features**:
- **Interaction Framework**: Standardized interaction patterns
- **Tool Categories**: Different tool types (grabbers, pointers, activators)
- **State Management**: Tools that remember their state and context
- **Visual Feedback**: Clear indication of tool state and capabilities

**Technical Considerations**:
- Consistent tool interface/API
- Visual and haptic feedback systems
- Tool state persistence
- Integration with override system

### 6. HP/Armor System
**Purpose**: Health and damage management with resistance calculations

**Key Features**:
- **Health Points**: Configurable HP pools for entities
- **Armor System**: Damage reduction and absorption mechanics
- **Dynamic Resistance Integration**: Compatible with existing Dynamic Resistance System
- **Damage Types**: Support for multiple damage types and resistances
- **Death/Revival**: Handle entity death and respawn mechanics

**Technical Considerations**:
- Flexible HP calculation system
- Damage type enumeration and resistance mapping
- Integration points with Dynamic Resistance System
- Event system for damage/death/revival

### 7. Dynamic Avatar Systems
**Purpose**: Avatar interaction points without requiring avatar modification

**Key Features**:
- **9-Point Deployment**: Head, chest, hips, upper arms (2), lower arms (2), hands (2)
- **Auto-Detection**: Automatically find appropriate bone/position points
- **Offset Customization**: Allow manual adjustment for unusual avatar rigs
- **Non-Intrusive**: Work without modifying the avatar itself
- **Installer Option**: Provide avatar installer for pre-compatibility

**Technical Considerations**:
- Bone hierarchy detection algorithms
- Fallback positioning for unusual rigs
- Offset calculation and storage
- Optional avatar-side installer for complex cases

## System Integration

### Inter-System Communication
- **Event Bus**: Central event system for cross-system communication
- **State Management**: Shared state store for system-wide data
- **Configuration**: Centralized configuration system
- **Debug Interface**: Unified debug panel for all systems

### Modularity Guidelines
- Each system should function independently
- Clear APIs for system interaction
- Minimal dependencies between systems
- Easy enable/disable for individual systems

## Development Phases

### Phase 1: Core Infrastructure
1. Event system and state management
2. Configuration framework
3. Debug interface
4. Basic level/map system

### Phase 2: User Interaction
1. Tool override system
2. Generic game tools
3. Forced locomotion
4. Basic soft-physics framework

### Phase 3: Avatar Integration
1. Dynamic avatar system
2. HP/Armor system with Dynamic Resistance integration
3. Advanced soft-physics features

### Phase 4: Polish and Documentation
1. Complete documentation
2. Example implementations
3. Developer tutorials
4. Performance optimization

## Technical Constraints

### Resonite Limitations
- No native physics engine
- Limited control over user settings
- Protoflux performance considerations
- Network synchronization challenges

### Workarounds and Solutions
- Soft-physics using mathematical approximations
- Tool override for user control
- Efficient Protoflux patterns
- Smart network update strategies

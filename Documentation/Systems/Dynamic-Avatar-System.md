# Dynamic Avatar System Design Document

## Overview

The Dynamic Avatar System provides a non-intrusive framework for attaching game systems to user avatars through a 9-point deployment system. This system automatically detects avatar bone structures and provides reliable attachment points without requiring users to modify their avatars, while offering an optional installer for enhanced compatibility.

## Problem Statement

### Avatar Diversity
Resonite supports a vast array of avatar types with different bone structures, scales, and hierarchies, making it challenging to create universally compatible avatar-based systems.

### Non-Intrusive Requirements
Game systems should work without requiring users to modify their avatars or install avatar-specific components, ensuring broad compatibility and ease of use.

### Attachment Reliability
Need reliable attachment points that work consistently across different avatar types while maintaining proper positioning and orientation during avatar animations.

## Solution Architecture

### Automatic Detection
Implement intelligent algorithms to automatically detect appropriate attachment points on any avatar based on bone hierarchy analysis and heuristic positioning.

### 9-Point Standard
Define a standardized 9-point attachment system covering essential body locations: head, chest, hips, upper arms (2), lower arms (2), and hands (2).

### Optional Enhancement
Provide an avatar installer for users with problematic avatar rigs, allowing manual calibration and optimization for enhanced compatibility.

## Technical Design

### Core Components

#### BoneDetector
**Purpose**: Automatically analyze avatar bone structures
**Responsibilities**:
- Traverse avatar bone hierarchies
- Identify potential attachment points using naming conventions
- Analyze bone relationships and positions
- Score potential attachment points for reliability

#### PointCalculator
**Purpose**: Calculate optimal attachment positions for the 9-point system
**Responsibilities**:
- Determine best attachment positions based on avatar analysis
- Calculate appropriate offsets and orientations
- Handle scale variations and proportion differences
- Provide fallback positioning for unusual avatar rigs

#### OffsetManager
**Purpose**: Handle manual offset adjustments and calibration
**Responsibilities**:
- Store custom offset configurations per avatar
- Apply manual calibration adjustments
- Handle offset inheritance and templates
- Manage offset versioning and updates

#### CompatibilityChecker
**Purpose**: Assess and ensure avatar compatibility
**Responsibilities**:
- Evaluate avatar compatibility with the system
- Identify potential issues and limitations
- Suggest improvements and optimizations
- Generate compatibility reports and recommendations

### Data Structures

```protoflux
AvatarMapping {
  UserId: String                 // User identifier
  AvatarId: String              // Avatar identifier/hash
  BoneMap: Dictionary<BodyPart, BoneMapping> // Detected bone mappings
  Offsets: Dictionary<BodyPart, TransformOffset> // Position/rotation offsets
  Scale: Float                   // Avatar scale factor
  IsCalibrated: Bool            // Whether manually calibrated
  LastUpdate: DateTime          // Last detection/update time
  Confidence: Dictionary<BodyPart, Float> // Detection confidence (0-1)
  Metadata: AvatarMetadata      // Avatar information and properties
  Version: Int                  // Mapping version for updates
}

BoneMapping {
  BoneName: String              // Detected bone name
  BoneTransform: Slot           // Reference to bone transform
  DetectionMethod: DetectionMethod // How bone was detected
  DetectionScore: Float         // Confidence score (0-1)
  AlternativeBones: List<String> // Backup bone options
  IsValid: Bool                 // Whether mapping is currently valid
  LastValidation: DateTime      // Last validation check
}

TransformOffset {
  Position: float3              // Position offset from bone
  Rotation: floatQ              // Rotation offset from bone
  Scale: float3                 // Scale adjustment
  IsRelative: Bool              // Whether offset is relative to bone
  IsManual: Bool                // Whether manually configured
  Priority: Int                 // Offset priority for conflicts
}

DeploymentPoint {
  BodyPart: BodyPart           // Which body part this represents
  WorldPosition: float3         // Current world position
  WorldRotation: floatQ         // Current world rotation
  LocalPosition: float3         // Position relative to avatar root
  LocalRotation: floatQ         // Rotation relative to avatar root
  IsValid: Bool                 // Whether point is currently valid
  Confidence: Float             // Reliability confidence (0-1)
  LastUpdate: DateTime          // Last position update
  AttachedObjects: List<Slot>   // Objects attached to this point
}

BodyPart {
  Head,                         // Head/helmet attachment
  Chest,                        // Chest/torso attachment
  Hips,                         // Hip/belt attachment
  UpperArmLeft,                 // Left upper arm/shoulder
  UpperArmRight,                // Right upper arm/shoulder
  LowerArmLeft,                 // Left forearm/elbow
  LowerArmRight,                // Right forearm/elbow
  HandLeft,                     // Left hand attachment
  HandRight                     // Right hand attachment
}

AvatarMetadata {
  Name: String                  // Avatar name
  Creator: String               // Avatar creator
  Scale: float3                 // Avatar dimensions
  BoneCount: Int                // Total number of bones
  HasHumanoidRig: Bool          // Whether uses standard humanoid rig
  RigType: RigType              // Type of rig detected
  SpecialFeatures: List<AvatarFeature> // Special avatar features
  Complexity: ComplexityLevel   // Avatar complexity assessment
}
```

### API Design

#### Avatar Detection and Mapping
```protoflux
// Avatar analysis
AnalyzeAvatar(userId: String) -> AvatarMapping
AutoDetectAvatar(userId: String) -> AvatarMapping
ValidateAvatarMapping(mapping: AvatarMapping) -> ValidationResult
RefreshAvatarMapping(userId: String) -> AvatarMapping

// Mapping management
GetAvatarMapping(userId: String) -> AvatarMapping
SaveAvatarMapping(userId: String, mapping: AvatarMapping) -> Bool
LoadAvatarMapping(userId: String) -> AvatarMapping
ClearAvatarMapping(userId: String) -> Bool

// Avatar queries
GetDetectedAvatars() -> List<String>
IsAvatarSupported(userId: String) -> Bool
GetAvatarCompatibility(userId: String) -> CompatibilityReport
```

#### Deployment Point Management
```protoflux
// Deployment points
GetDeploymentPoint(userId: String, bodyPart: BodyPart) -> DeploymentPoint
GetAllDeploymentPoints(userId: String) -> Dictionary<BodyPart, DeploymentPoint>
UpdateDeploymentPoint(userId: String, bodyPart: BodyPart, point: DeploymentPoint) -> Bool
IsDeploymentPointValid(userId: String, bodyPart: BodyPart) -> Bool

// Point tracking
StartPointTracking(userId: String, bodyPart: BodyPart) -> Bool
StopPointTracking(userId: String, bodyPart: BodyPart) -> Bool
IsPointTrackingActive(userId: String, bodyPart: BodyPart) -> Bool
GetPointTrackingAccuracy(userId: String, bodyPart: BodyPart) -> Float

// Attachment management
AttachToPoint(userId: String, bodyPart: BodyPart, object: Slot) -> Bool
DetachFromPoint(userId: String, bodyPart: BodyPart, object: Slot) -> Bool
GetAttachedObjects(userId: String, bodyPart: BodyPart) -> List<Slot>
ClearAttachments(userId: String, bodyPart: BodyPart) -> Bool
```

#### Calibration and Offsets
```protoflux
// Manual calibration
StartCalibration(userId: String) -> Bool
CalibratePoint(userId: String, bodyPart: BodyPart, position: float3, rotation: floatQ) -> Bool
FinishCalibration(userId: String) -> Bool
CancelCalibration(userId: String) -> Bool

// Offset management
SetOffset(userId: String, bodyPart: BodyPart, offset: TransformOffset) -> Bool
GetOffset(userId: String, bodyPart: BodyPart) -> TransformOffset
ClearOffset(userId: String, bodyPart: BodyPart) -> Bool
ResetAllOffsets(userId: String) -> Bool

// Calibration presets
SaveCalibrationPreset(userId: String, presetName: String) -> Bool
LoadCalibrationPreset(userId: String, presetName: String) -> Bool
GetAvailablePresets(userId: String) -> List<String>
DeleteCalibrationPreset(userId: String, presetName: String) -> Bool
```

#### Avatar Installer Interface
```protoflux
// Installer operations
GenerateAvatarInstaller(avatarId: String) -> AvatarInstaller
InstallAvatarCompatibility(userId: String, installer: AvatarInstaller) -> Bool
UninstallAvatarCompatibility(userId: String) -> Bool
IsAvatarInstallerAvailable(avatarId: String) -> Bool

// Installation management
GetInstallationStatus(userId: String) -> InstallationStatus
UpdateInstallation(userId: String) -> Bool
RepairInstallation(userId: String) -> Bool
GetInstallationVersion(userId: String) -> String

// Installation events
OnInstallationCompleted(callback: Action<String>) -> Bool
OnInstallationFailed(callback: Action<String, InstallationError>) -> Bool
OnInstallationUpdated(callback: Action<String>) -> Bool
```

### Implementation Strategy

#### Phase 1: Basic Detection
1. **Bone Detection**: Basic bone hierarchy analysis and naming convention matching
2. **Simple Positioning**: Basic 9-point positioning using heuristics
3. **Manual Calibration**: Basic offset adjustment capabilities

#### Phase 2: Advanced Detection
1. **Smart Analysis**: Advanced bone relationship analysis and scoring
2. **Fallback Systems**: Comprehensive fallback positioning for unusual rigs
3. **Automatic Validation**: Real-time validation and correction systems

#### Phase 3: Installer and Optimization
1. **Avatar Installer**: Complete avatar-side installation system
2. **Preset System**: Calibration preset sharing and management
3. **Performance Optimization**: Efficient tracking and update systems

### Protoflux Implementation Considerations

#### Performance Optimization
- **Bone Caching**: Cache bone references and mappings
- **Update Optimization**: Only update changed deployment points
- **Batch Processing**: Group multiple avatar analyses
- **LOD System**: Reduce tracking precision based on distance

#### Detection Algorithms
- **Naming Conventions**: Support multiple bone naming standards
- **Hierarchy Analysis**: Analyze bone parent-child relationships
- **Position Heuristics**: Use relative positioning for detection
- **Fallback Strategies**: Multiple detection methods for reliability

#### Real-Time Tracking
- **Animation Handling**: Track points through avatar animations
- **Scale Adaptation**: Handle avatar scale changes dynamically
- **Bone Validation**: Continuously validate bone references
- **Error Recovery**: Graceful handling of tracking failures

### Integration Points

#### Event System Integration
```protoflux
Events:
- AvatarDetected(userId: String, avatarId: String)
- AvatarChanged(userId: String, oldAvatarId: String, newAvatarId: String)
- DeploymentPointUpdated(userId: String, bodyPart: BodyPart, point: DeploymentPoint)
- CalibrationStarted(userId: String)
- CalibrationCompleted(userId: String)
- AttachmentAdded(userId: String, bodyPart: BodyPart, object: Slot)
- AttachmentRemoved(userId: String, bodyPart: BodyPart, object: Slot)
- TrackingLost(userId: String, bodyPart: BodyPart)
- TrackingRecovered(userId: String, bodyPart: BodyPart)
```

#### Configuration System Integration
```protoflux
Configuration Options:
- AutoDetectionEnabled: Bool
- TrackingUpdateRate: Float
- CalibrationModeEnabled: Bool
- InstallerEnabled: Bool
- FallbackPositioningEnabled: Bool
- BoneValidationEnabled: Bool
- PerformanceMode: PerformanceLevel
```

#### HP/Armor System Integration
```protoflux
Integration Features:
- Body part-specific damage applications
- Armor attachment to specific deployment points
- Health visualization at deployment points
- Damage effect positioning
```

### Usage Examples

#### Basic Avatar Detection
```protoflux
// Automatically detect avatar when user joins
OnUserJoined += (userId) => {
  var mapping = AutoDetectAvatar(userId);
  
  if (mapping.IsCalibrated) {
    // Avatar successfully detected
    EnableGameSystemsForUser(userId);
  } else {
    // Offer calibration or installer options
    OfferAvatarSetupOptions(userId);
  }
};

// Get deployment points for attaching objects
var headPoint = GetDeploymentPoint(userId, BodyPart.Head);
var chestPoint = GetDeploymentPoint(userId, BodyPart.Chest);

if (headPoint.IsValid && chestPoint.IsValid) {
  AttachHealthBarToPoint(userId, BodyPart.Head);
  AttachArmorIndicatorToPoint(userId, BodyPart.Chest);
}
```

#### Manual Calibration Process
```protoflux
// Start calibration mode
StartCalibration(userId);

// Guide user through calibration
ShowCalibrationUI(userId, "Please position your head at the target location");
WaitForUserInput();

// Calibrate each point
CalibratePoint(userId, BodyPart.Head, GetUserHeadPosition(), GetUserHeadRotation());
ShowCalibrationUI(userId, "Head calibrated! Now position your chest...");

// Continue for all 9 points...
foreach (var bodyPart in AllBodyParts) {
  CalibratePoint(userId, bodyPart, GetUserPosition(bodyPart), GetUserRotation(bodyPart));
}

// Finish calibration
FinishCalibration(userId);
ShowCalibrationUI(userId, "Calibration complete!");
```

#### Avatar Installer Usage
```protoflux
// Check if installer is available for current avatar
if (IsAvatarInstallerAvailable(GetUserAvatarId(userId))) {
  var installer = GenerateAvatarInstaller(GetUserAvatarId(userId));
  
  // Offer installation to user
  ShowInstallationDialog(userId, installer);
  
  // Install if user accepts
  if (UserAcceptsInstallation(userId)) {
    var success = InstallAvatarCompatibility(userId, installer);
    
    if (success) {
      ShowMessage(userId, "Avatar compatibility installed successfully!");
      RefreshAvatarMapping(userId);
    } else {
      ShowMessage(userId, "Installation failed. Using fallback positioning.");
    }
  }
}
```

#### Advanced Attachment System
```protoflux
// Create a complex attachment system
var healthDisplay = CreateHealthDisplay();
var armorDisplay = CreateArmorDisplay();
var weaponAttachment = CreateWeaponAttachment();

// Attach to multiple points with different behaviors
AttachToPoint(userId, BodyPart.Head, healthDisplay);
SetAttachmentBehavior(healthDisplay, AttachmentBehavior.Billboard); // Always face camera

AttachToPoint(userId, BodyPart.Chest, armorDisplay);
SetAttachmentBehavior(armorDisplay, AttachmentBehavior.Rigid); // Follow avatar exactly

AttachToPoint(userId, BodyPart.HandRight, weaponAttachment);
SetAttachmentBehavior(weaponAttachment, AttachmentBehavior.Grip); // Special grip behavior

// Handle attachment updates
OnDeploymentPointUpdated += (userId, bodyPart, point) => {
  var attachedObjects = GetAttachedObjects(userId, bodyPart);
  foreach (var obj in attachedObjects) {
    UpdateAttachmentPosition(obj, point);
  }
};
```

### Testing Strategy

#### Detection Testing
- Test with various avatar types and scales
- Validate bone detection accuracy
- Test fallback positioning systems
- Verify tracking stability during animations

#### Calibration Testing
- Test manual calibration workflow
- Validate offset application accuracy
- Test calibration preset saving/loading
- Verify calibration persistence

#### Performance Testing
- Measure detection algorithm performance
- Test tracking update overhead
- Analyze memory usage with many users
- Benchmark attachment system performance

### Advanced Features

#### Intelligent Detection
- **Machine Learning**: Train models on avatar bone patterns
- **Pattern Recognition**: Recognize common avatar archetypes
- **Adaptive Learning**: Improve detection based on successful mappings
- **Community Data**: Leverage community avatar mappings

#### Enhanced Tracking
- **Predictive Tracking**: Anticipate avatar movement for smoother tracking
- **Multi-Frame Analysis**: Use multiple frames for better bone detection
- **Animation Awareness**: Understand avatar animation states
- **Bone Interpolation**: Smooth tracking between animation frames

#### Social Features
- **Mapping Sharing**: Share successful avatar mappings with community
- **Avatar Database**: Crowdsourced avatar compatibility database
- **Rating System**: Community rating of avatar mapping quality
- **Automatic Updates**: Automatic updates to avatar mappings

### Future Enhancements

#### Advanced Avatar Support
- **Non-Humanoid Avatars**: Support for animal, robot, and fantasy avatars
- **Partial Avatars**: Support for avatars missing certain body parts
- **Dynamic Avatars**: Support for avatars that change shape/size
- **Multi-Character Avatars**: Support for complex multi-body avatars

#### Enhanced Installer
- **Visual Editor**: Visual tool for creating avatar compatibility
- **Automated Testing**: Automatic testing of avatar installations
- **Version Management**: Multiple versions of avatar compatibility
- **Conflict Resolution**: Handle conflicts between different systems

### Dependencies

#### Required Systems
- Event System (for avatar change notifications and deployment updates)
- Configuration System (for detection and calibration settings)

#### Optional Integrations
- HP/Armor System (for body part-specific health/damage)
- Tool Override System (for tool attachment to hands)
- Debug Interface (for calibration and testing tools)

### Performance Considerations

#### Optimization Targets
- **Detection Time**: < 2 seconds for complex avatar analysis
- **Tracking Update**: < 1ms per deployment point update
- **Memory Usage**: < 5MB per tracked avatar
- **Calibration Time**: < 30 seconds for full 9-point calibration

#### Scalability Limits
- **Tracked Avatars**: 200 avatars with active deployment point tracking
- **Attachments**: 100 attached objects per avatar
- **Detection Complexity**: Support for avatars with up to 500 bones
- **Update Frequency**: 60Hz tracking updates for smooth attachment movement

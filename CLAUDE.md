# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

esmini is a basic OpenSCENARIO player and environment simulator for autonomous driving research. It provides:
- OpenSCENARIO 1.0/1.1/1.2 XML scenario execution
- OpenDRIVE road network support
- 3D visualization (OpenSceneGraph-based)
- Python and C# bindings
- ROS/ROS2 integration support
- SUMO and Unity3D integration

## Architecture

### Core Components

1. **EnvironmentSimulator/Modules/RoadManager** - OpenDRIVE road network handling
   - Geometry calculations, lane queries, road sign support
   - Key classes: OpenDrive, Road, Lane, RoadManager

2. **EnvironmentSimulator/Modules/ScenarioEngine** - Core simulation engine
   - OpenSCENARIO parsing and execution
   - Entity management (vehicles, pedestrians, misc objects)
   - Trigger and action system
   - Key classes: ScenarioEngine, Entities, StoryBoard

3. **EnvironmentSimulator/Modules/ViewerBase** - 3D visualization
   - OpenSceneGraph-based rendering
   - Camera control and HUD overlay
   - Key classes: Viewer, EntityModel

4. **EnvironmentSimulator/Modules/Controllers** - Extensible controller system
   - External, follow, interactive, SUMO controllers
   - UDP/OSI communication support
   - Base class: Controller

5. **EnvironmentSimulator/Modules/PlayerBase** - High-level player API
   - Simplified scenario execution interface
   - State management and callbacks
   - Key class: ScenarioPlayer

6. **EnvironmentSimulator/Modules/CommonMini** - Shared utilities
   - UDP networking, OSI messaging, file utilities

### Key Patterns

- Factory pattern for entity/action creation
- Observer pattern for triggers
- State machines for scenario execution
- Plugin architecture for controllers

## Build Commands

```bash
# Configure and build (default)
mkdir build && cd build
cmake ..
cmake --build . --config Release

# Build with specific options
cmake .. -DUSE_OSG=ON -DUSE_OSI=ON -DUSE_SUMO=ON
cmake --build . --config Release --parallel 8

# Common CMake options:
# -DUSE_OSG=ON/OFF      - OpenSceneGraph support
# -DUSE_OSI=ON/OFF      - OSI support
# -DUSE_SUMO=ON/OFF     - SUMO integration
# -DBUILD_SHARED_LIBS=ON/OFF - Build shared libraries
# -DDYN_PROTOBUF=ON/OFF - Dynamic protobuf linking
```

## Test Commands

```bash
# Run all unit tests (GoogleTest-based)
cd build
ctest -C Release

# Run specific test suite
./bin/RM_test          # RoadManager tests
./bin/ScenarioEngine_test  # ScenarioEngine tests

# Run Python test scripts
cd test
python test_common.py
python test_end2end.py

# Run with verbose output
ctest -C Release -V

# Run tests matching pattern
ctest -R "RM_*"
```

## Development Workflow

### Adding New Actions
1. Define action class in EnvironmentSimulator/Modules/ScenarioEngine/OSCTypeDefs/OSCAction.hpp
2. Implement parsing in OSCAction.cpp
3. Add factory registration in ScenarioEngine.cpp
4. Add test case in test/ScenarioEngine_test.cpp

### Adding New Controllers
1. Inherit from Controller base class in EnvironmentSimulator/Modules/Controllers/
2. Implement Init(), Step(), Activate() methods
3. Register in ControllerFactory
4. Test with example scenario

### Working with OpenSCENARIO Files
- Schema files in resources/schema/
- Example scenarios in resources/xosc/
- Validate with: `xmllint --schema resources/schema/OpenSCENARIO_v1.2.xsd scenario.xosc`

### Working with OpenDRIVE Files
- Example roads in resources/xodr/
- Tools in EnvironmentSimulator/Applications/odrviewer/ for visualization

## Code Style

- C++ follows Google C++ Style Guide with modifications
- 4-space indentation (tabs converted to spaces)
- Opening braces on same line for functions/classes
- camelCase for variables, PascalCase for types
- Use `LOG()` macros for logging, not printf/cout

## Testing Approach

- Unit tests use GoogleTest framework
- Integration tests in Python (test/ directory)
- Performance tests track execution time
- Memory tests with Valgrind on Linux
- All new features require corresponding tests

## CI/CD Pipeline

GitHub Actions workflow (.github/workflows/):
- Builds on Ubuntu, macOS, Windows
- Runs unit tests and smoke tests
- Static analysis with cppcheck
- Memory testing with Valgrind
- Generates release packages

## Integration Points

### Python Binding
- Module: EnvironmentSimulator/Libraries/esminiLib/pyoscx/
- Built automatically if Python found
- Example usage in examples/esmini-player/

### ROS/ROS2
- Package: EnvironmentSimulator/Libraries/esminiROS2/
- Publishes vehicle states, subscribes to control commands
- Example launch files provided

### Unity
- C# wrapper: EnvironmentSimulator/Libraries/esminiUnityPackage/
- NuGet package generation supported
- Example Unity project included
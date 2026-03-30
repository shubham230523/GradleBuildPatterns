# GradleBuildPatterns: Advanced Gradle Architecture Patterns

A comprehensive demonstration of enterprise-grade Gradle build architecture showcasing scalable patterns for complex multi-module projects.

## 🎯 Project Overview

GradleBuildPatterns illustrates sophisticated build organization strategies using a game development scenario with three interconnected products:

- **Engine** - Core game framework and modeling components
- **Renderer** - Graphics rendering system using LWJGL
- **Jamcatch** - Complete game implementation built on the engine

This repository serves as a reference implementation for teams looking to adopt Gradle best practices in large-scale codebases.

## 🏗️ Architecture Highlights

### Modular Product Structure

Each product follows a clean modular architecture where business logic is separated into focused modules:

```
├── engine/
│   ├── javarca-engine/     # Core engine functionality
│   └── javarca-model/      # Shared domain models
├── renderer/
│   └── renderer-lwjgl/     # LWJGL-based graphics renderer
└── jamcatch/
    ├── jamcatch-actors/    # Game entity system
    ├── jamcatch-assets/    # Resource management
    └── jamcatch-stage/     # Game stage logic
```

### Build Organization Principles

- **Separation of Concerns**: Each module focuses on a single responsibility
- **Dependency Clarity**: All dependencies explicitly declared in `build.gradle.kts`
- **Convention-Driven**: Shared build logic centralized in convention plugins
- **Test Isolation**: Separate test suites for unit and end-to-end testing

## 🚀 Getting Started

### Prerequisites

- JDK 17 or higher
- IntelliJ IDEA (recommended) or any IDE with Gradle support

### Quick Start

Clone the repository and build from the command line:

```bash
git clone https://github.com/shubham230523/GradleBuildPatterns.git
cd GradleBuildPatterns
./gradlew build
```

### Running Applications

Execute the complete game application:

```bash
./gradlew :aggregation:app-jamcatch:run
```

For debugging and development:

```bash
./gradlew :aggregation:app-jamcatch-debug:run
```

## 📁 Project Structure Deep Dive

### Module Organization

Each module follows a standardized structure:

```
module-name/
├── src/
│   ├── main/java/          # Production code
│   ├── test/java/          # Unit tests
│   └── testEnd2end/java/   # Integration tests
└── build.gradle.kts        # Dependency declaration only
```

### Build Logic Centralization

All build configuration lives in [gradle-conventions](gradle-conventions/src/main/kotlin):

- **Java conventions**: Compilation, testing, and dependency management
- **Publishing conventions**: Maven publication setup
- **Testing conventions**: Custom test configurations for different test types

### Application Composition

The [aggregation](aggregation) layer contains composition modules that:

- Assemble complete applications from individual modules
- Generate comprehensive reports
- Provide different application variants (debug, release)

## 🛠️ Advanced Features

### Composite Build Architecture

This project demonstrates Gradle's composite build capabilities:

- **Dependency Management**: Centralized version catalogs
- **Plugin Development**: Custom convention plugins as separate builds
- **Multi-Product Coordination**: Coordinated builds across product boundaries

### Testing Strategy

- **Unit Tests**: Fast, isolated tests per module
- **Integration Tests**: Cross-module interaction testing
- **End-to-End Tests**: Full application scenario testing

### Publishing Strategy

Products are published to Maven repositories, enabling:
- **Independent consumption**: Use products in other projects
- **Version management**: Semantic versioning and compatibility
- **Dependency resolution**: External integration capabilities

## 🔧 Development Workflow

### Adding New Modules

1. Create module directory under appropriate product
2. Add standard `src/main/java`, `src/test/java` structure
3. Create `build.gradle.kts` with plugins and dependencies
4. Update product's `settings.gradle.kts` to include module

### Modifying Build Logic

1. Edit convention plugins in `gradle-conventions/src/main/kotlin`
2. Test changes with `./gradlew build`
3. For plugin changes, use `./gradlew :gradle-conventions:publishToMavenLocal`

### Running Tests

```bash
# All tests
./gradlew test

# Specific module tests
./gradlew :jamcatch:jamcatch-actors:test

# End-to-end tests
./gradlew :jamcatch:jamcatch-actors:testEnd2end
```
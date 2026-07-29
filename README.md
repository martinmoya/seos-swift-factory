````markdown
# SEOS Swift Factory Plugin

A SEOS plugin that acts as your autonomous iOS/macOS Developer. It generates modern Swift code for Apple platforms, focusing on type safety and protocol-oriented programming, writing it directly to your disk.

## 🚀 Features

- **Autonomous Execution:** Generates Swift code based on your description and writes it directly to disk. No copy-pasting required.
- **Smart File Naming:** Automatically parses the generated code to find `class xxx`, `struct xxx`, or `func xxx` and uses that name for the file (e.g., `UserManager.swift`).
- **Modern Swift:** Instructs the LLM to use optionals, `Codable`, and standard Swift features.
- **Project Structure:** Automatically creates a `swift_project/` directory in your active workspace.
- **Audit & Metrics:** Integrates natively with SEOS's `AuditService` and `MetricsService` to track file creation.

## 📦 Installation

Inside your SEOS console, run:

```text
/install https://github.com/martinmoya/seos-swift-factory.git
```

## 💻 Usage

Use the `/swift` command followed by a description of what you need.

### Syntax

```text
/swift <description>
```

## 📝 Examples

### 1. Generate a Data Model

```text
/swift A struct to handle user profile data with JSON decoding using Codable
```

**Result:** Creates `swift_project/UserProfile.swift`.

### 2. Generate a Network Manager

```text
/swift A class to handle REST API requests using URLSession with async/await
```

**Result:** Creates `swift_project/NetworkManager.swift`.

## ⚙️ How It Works

1. The agent receives your command and constructs a prompt asking for modern Swift code.
2. The LLM generates the code inside a Markdown block.
3. The agent extracts the code and uses a regular expression to find `class`, `struct`, or `func` definitions.
4. It saves the file in `swift_project/` with the `.swift` extension.
5. SEOS logs the action to the immutable audit trail.

## 🔧 Requirements

- SEOS v3.0.0 or higher.
- An active LLM provider configured in SEOS (LM Studio, Ollama, OpenAI, etc.).
````

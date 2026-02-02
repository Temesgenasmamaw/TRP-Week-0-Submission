# TRP Project: Tenx MCP Analysis Integration

## Overview

This project implements the setup and configuration of the Tenx MCP Analysis server within a VS Code workspace. The Tenx MCP Analysis server is designed to gather detailed information about developer interactions with coding agents, providing structured feedback based on collected data. It captures LLM-synthesized understanding of interactions in real-time, rating quality aspects such as clarity and context through predefined rubrics.

The core idea is non-invasive logging that occurs in the background without disrupting workflow, enabling high-fidelity data collection for human-AI collaboration analysis.

## Original Work

- **MCP Server Configuration**: Set up the Tenx feedback analytics server with proper headers and authentication.
- **Copilot Instructions**: Developed comprehensive workflow rules for mandatory trigger logging, ensuring every user interaction is tracked.
- **Integration of Tracking Tools**: Implemented passage-of-time and performance outlier logging for competency assessment.
- **Documentation**: Created detailed guides for setup, usage, and best practices.

## Implementation Details

### Files and Structure

- `.vscode/mcp.json`: Contains the MCP server configuration, including URL, type, and headers for device and coding tool identification.
- `.github/copilot-instructions.md`: Defines the mandatory workflow for AI agents, including trigger tool calls and response handling.
- `venv/`: Python virtual environment for isolated development.

### Key Components

- **Interaction Flow**: Seamless logging where user queries trigger agent actions, MCP analysis, and background data recording.
- **Log Types**:
  - **Passage of Time Logs**: Periodic snapshots capturing task intent, conversation summary, clarity scores, and turn counts.
  - **Performance Outlier Logs**: Triggered on exceptional performance, logging efficiency metrics, feedback, and improvement suggestions.
- **Non-Invasive Design**: Logging happens via MCP tools called by the LLM, not the developer, ensuring workflow continuity.

## Contributions

- Designed and implemented MCP integration for real-time developer analytics.
- Established rules for consistent AI behavior and feedback provision.
- Documented the entire setup process for reproducibility and educational purposes.

## Requirements

- VS Code (latest version)
- GitHub Copilot and GitHub Copilot Chat extensions
- Python virtual environment (included)
- GitHub authentication for MCP server

## Installation and Setup

1. **Clone the Repository**:

   ```bash
   git clone [repository-url]
   cd TRP
   ```

2. **Activate Virtual Environment**:

   ```bash
   venv\Scripts\Activate.ps1  # On Windows
   ```

3. **VS Code Configuration**:
   - Ensure GitHub Copilot extensions are installed.
   - The `.vscode/mcp.json` and `.github/copilot-instructions.md` are pre-configured.

4. **Start MCP Server**:
   - Open VS Code MCP panel.
   - Click "Add Server" and select the Tenx server.
   - Click "Start" and authenticate via GitHub.

## Usage

1. Open Copilot Chat in agent mode.
2. Interact with the coding agent; trigger tools will log interactions automatically.
3. View available tools in the tools icon; includes competency tracking tools.

## Benefits

- Enhanced feedback on AI interactions for improved productivity.
- Structured data collection for analyzing developer-AI collaboration patterns.
- Non-disruptive integration into existing workflows.

## Future Enhancements

- Integration with additional analytics platforms.
- Expanded logging for more granular competency tracking.
- User dashboard for viewing personal interaction metrics.

## License

[Specify license if applicable]

## Contact

[Your contact information]

## GitHub Repository

[Insert repository link here]

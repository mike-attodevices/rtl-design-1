# RTL Design Project - Spartan-7 SP701

This project targets the **AMD/Xilinx Spartan-7 SP701 Evaluation Board**.

## Target Device

- **FPGA**: XC7S100-2FGGA676C
- **Board**: SP701 Evaluation Kit
- **Package**: FGGA676
- **Speed Grade**: -2

## Using the atto CLI Tool

Use the `atto` CLI tool (v1.0.0) for all RTL design tasks in this project. The CLI requires authentication and connects to the AttoAI cloud service for design and verification workflows.

**Note:** Activate the virtual environment before using atto: `source .venv/bin/activate`

### Authentication

```bash
atto auth login          # Login to AttoAI
atto auth logout         # Logout from AttoAI
atto auth whoami         # Show current user information
atto auth status         # Check authentication status
```

### Project Management

```bash
atto project list        # List available projects
atto project select      # Select a project as current context
atto project info        # Show info about current project
atto project context     # Show current project context
atto project clear       # Clear current project context
```

### Block Management

```bash
atto block list          # List blocks in current project
atto block get <block>   # Get block details
atto block hierarchy     # Show block hierarchy with status and levels
atto block requirements <block>  # List requirements linked to a block
```

### Design Workflows

```bash
atto design block <block>              # Design a single block
atto design block <block> -p "prompt"  # Design with custom prompt
atto design leaves                     # Design all leaf blocks
atto design level <level>              # Design all blocks at a hierarchy level
atto design all                        # Design all blocks (full hierarchy)
atto design ready                      # Design all blocks ready for design
atto design status                     # Show design status across all blocks
```

### Verification Workflows

```bash
atto verify block <block>              # Verify a single block
atto verify block <block> -p "prompt"  # Verify with custom prompt
atto verify leaves                     # Verify all leaf blocks
atto verify level <level>              # Verify all blocks at a hierarchy level
atto verify all                        # Verify all blocks (full hierarchy)
atto verify ready                      # Verify all blocks ready for verification
atto verify status                     # Show verification status across all blocks
```

### Workflow Management

```bash
atto workflow list                     # List available workflows
atto workflow describe <id>            # Describe a workflow
atto workflow run <id> -b <block>      # Run workflow on a block
atto workflow run <id> -b <block> -w   # Run and wait for completion
atto workflow run <id> -p "prompt"     # Run with custom prompt
```

### Execution Management

```bash
atto exec list                         # List workflow executions
atto exec status <id>                  # Get execution status
atto exec wait <id>                    # Wait for execution to complete
atto exec wait --all                   # Wait for all running executions
atto exec result <id>                  # Get execution result
atto exec logs <id>                    # Get execution logs
atto exec cancel <id>                  # Cancel a running execution
atto exec files <id>                   # List or view files from execution
```

### Git Sync (Result Management)

```bash
atto sync status                       # Show sync status
atto sync fetch                        # Fetch result branches from remote
atto sync diff <id>                    # Show diff for an execution result
atto sync merge <id>                   # Merge result branch into current branch
atto sync merge <id> --squash          # Squash merge result
atto sync apply <id>                   # Apply changes as uncommitted
atto sync cleanup                      # Clean up AttoAI result branches
```

### Requirement Management

```bash
atto requirement list                  # List requirements in current project
atto requirement get <id>              # Get requirement details
atto requirement search <query>        # Search requirements
```

### AI Agent Integration

```bash
atto install claude                    # Configure Claude Code to use atto CLI
atto install codex                     # Configure Codex to use atto CLI
atto install opencode                  # Configure OpenCode to use atto CLI
```

## SP701 Board Resources

Key peripherals available on the SP701:

- 4 LEDs (directly accessible)
- 4 Push buttons
- 4 DIP switches
- 256 Mb DDR3L SDRAM
- 128 Mb Quad SPI Flash
- USB-UART bridge
- HDMI output
- FMC LPC connector
- Pmod connectors (4x)
- 100 MHz system clock

## Pin Constraints

When assigning pins, refer to the SP701 master XDC constraints file. Common pins:

| Signal | Pin | Description |
|--------|-----|-------------|
| CLK100MHZ | R2 | 100 MHz system clock |
| LED[0] | E13 | LED 0 |
| LED[1] | C13 | LED 1 |
| LED[2] | E16 | LED 2 |
| LED[3] | E17 | LED 3 |
| BTN[0] | J2 | Push button 0 |
| UART_TX | N4 | USB-UART TX |
| UART_RX | L4 | USB-UART RX |

## Workflow

1. Authenticate with `atto auth login`
2. Select a project with `atto project select`
3. View block hierarchy with `atto block hierarchy`
4. Design blocks with `atto design block <name>` or `atto design leaves`
5. Wait for execution with `atto exec wait <id>` or check status with `atto exec status <id>`
6. Review results with `atto exec result <id>` and `atto sync diff <id>`
7. Merge design results with `atto sync merge <id>`
8. Verify blocks with `atto verify block <name>` or `atto verify leaves`
9. Merge verification results with `atto sync merge <id>`
10. Check overall status with `atto design status` and `atto verify status`

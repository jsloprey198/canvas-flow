# CanvasFlow

CanvasFlow is a dynamic system designed for sophisticated event processing, session management, and rendering dynamic visual states through customizable command execution. It provides a robust framework for building interactive workflows and visualizing complex data flows in real-time.

## ✨ Features

*   **Dynamic State Rendering:** Systematically processes events and enables the rendering of evolving visual states based on managed sessions.
*   **Custom Command Execution:** Features a customizable execution pipeline, allowing users to define and execute specific commands to manipulate the canvas.
*   **Session Management:** Manages multiple user sessions and corresponding workflows, ensuring efficient state persistence across operations.
*   **Advanced Utilities:** Includes various utilities for data manipulation, logging/parsing, and real-time protocol handling (e.g., websocket management).
*   **Modular Components:** Built upon modular core functionalities that separate logic (condition evaluation, screen processing) from presentation (UI components).

## 🛠 Setup

### Prerequisites

To run this project, you will need:
*   Node.js and npm/yarn
*   Basic familiarity with TypeScript

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jsloprey198/canvas-flow.git
    cd canvas-flow
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Compile (if relevant to framework):** Follow platform-specific instructions (e.g., compiling the frontend Svelte components).

## 🚀 Usage

CanvasFlow operates by defining command-based interactions for rendering complex workflows:

1.  **Session Initiation:** Users define and manage distinct sessions.
2.  **Event Processing:** Events trigger processing through the core pipeline (`screen_processor.ts`).
3.  **Command Flow:** Customizable actions defined in `action_definitions.ts` are executed to change the dynamic visual state.
4.  **Visualization:** Resulting visual states are rendered using dedicated components (e.g., `chart-radial-text.tsx`).

The application integrates utility functions for interaction (dragging, searching), input formatting (`ansi_to_html`), and real-time communication protocols to provide a fluid, dynamic canvas experience.
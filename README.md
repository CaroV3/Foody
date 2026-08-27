# Foody

Foody is an offline-first mobile application suited for on-the-go grocery shopping and kitchen tracking, powered by React Native, SQLite, Expo, and React Navigation.

See [concept.md](concept.md) for a detailed breakdown of the application's features, logic, and architecture.

## Getting Started

Follow these steps to get your development environment set up and running.

### Prerequisites

Based on the **React Native + Expo** stack, you will need the following tools installed on your system:

- **Git:** For version control.
- **Node.js (v18+):** The JavaScript runtime required to run Expo tools and package bundlers.
- **npm (v9+):** Standard package manager packaged with Node.js.
- **Expo Go App:** Installed on your iOS or Android device (or have an emulator/simulator configured).

### Clone and Initialize the Repository

First, get the code. Then, it's highly recommended to initialize it as your own Git repository and connect it to a remote like GitHub.

```bash
# Initialize a new local repository
git init
git add .
git commit -m "Initial commit from boilerplate"
```

### Install Dependencies & Run

This project uses a `go.bat` script to streamline common tasks.

To install dependencies and run the application for the first time, execute:

```bash
go i
```

To start the application development server, run:

```bash
go dev
```

**What this does:**
- `go i` installs the local Node.js module dependencies including React Native, React Navigation, Expo SDK components, and the SQLite native wrappers.
- `go dev` initiates the local Metro bundler process, displaying an interactive terminal environment containing instructions for targeting physical hardware, simulators, or browser wrappers.
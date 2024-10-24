# **RykeShell Wiki**

Welcome to the RykeShell Wiki! This page provides detailed technical information about RykeShell, including its architecture, code organization, build instructions, and advanced usage.

---

## **Table of Contents**

- [Architecture Overview](#architecture-overview)
- [Code Organization](#code-organization)
- [Build Instructions](#build-instructions)
- [Detailed Feature Description](#detailed-feature-description)
- [Technical Implementation Details](#technical-implementation-details)
- [Contributing to RykeShell](#contributing-to-rykeshell)
- [Troubleshooting](#troubleshooting)

---

## **Architecture Overview**

RykeShell is designed with modularity and extensibility in mind. The shell is implemented in C++11 and follows a structured approach to handle user input, parse commands, execute them, and provide shell functionalities.

**Core Components:**

1. **Input Handling**: Captures user input, including handling special keys and auto-completion.

2. **Command Parsing**: Parses the input string into executable commands and identifies built-in commands, external commands, and their arguments.

3. **Command Execution**: Executes built-in commands directly and external commands via `execvp`, handling piping, redirection, and background processes.

4. **Utilities**: Provides utility functions for tasks like environment variable expansion, prompt generation, and signal handling.

---

## **Code Organization**

The codebase is organized into several files, each responsible for a specific aspect of the shell's functionality.

- **`main.cpp`**: The entry point of the application. Manages the main loop, reading input, and coordinating other components.

- **`ryke_shell.h`**: Header file containing declarations of functions, structures, and global variables used across the project.

- **`input.cpp`**: Handles reading user input character by character, manages terminal settings, and implements auto-completion logic.

- **`parser.cpp`**: Contains the `parseCommandLine` function, which parses the user input into command structures.

- **`executor.cpp`**: Executes parsed commands, handles built-in commands, external commands, piping, redirection, and background execution.

- **`utils.cpp`**: Provides utility functions such as displaying the splash art, setting up signal handlers, expanding environment variables, and generating the prompt.

---

## **Build Instructions**

### **Prerequisites**

- **Compiler**: A compiler that supports C++11 standards (e.g., GCC 4.8 or later).
- **CMake**: Version 2.8 or later.

### **Building RykeShell with CMake**

1. **Download the Source Code**

   You can download the source code using `wget`:

   ```bash
   wget https://github.com/bisocm/RykeShell/archive/main.zip
   unzip main.zip
   cd RykeShell-main
   ```

2. **Create a Build Directory**

   ```bash
   mkdir build
   cd build
   ```

3. **Generate Build Files with CMake**

   ```bash
   cmake ..
   ```

   This command will read the `CMakeLists.txt` file from the parent directory and generate the necessary build files.

4. **Compile the Source Code**

   ```bash
   make
   ```

   This will compile the source code and produce the `RykeShell` executable.

### **CMakeLists.txt**

The `CMakeLists.txt` file is included in the project root directory and contains instructions for building the project with CMake:

```cmake
cmake_minimum_required(VERSION 2.8)
project(RykeShell)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(RykeShell main.cpp parser.cpp executor.cpp utils.cpp input.cpp)
```

---

## **Detailed Feature Description**

### **1. Advanced Command Parsing**

RykeShell supports:

- **Piping (`|`)**: Chains commands by redirecting the output of one command to the input of another.

  Example:

  ```bash
  ls | grep '.cpp'
  ```

- **Input/Output Redirection**:

    - **Output Redirection (`>`)**: Redirects command output to a file, overwriting existing content.

      ```bash
      echo "Hello" > file.txt
      ```

    - **Input Redirection (`<`)**: Takes input for a command from a file.

      ```bash
      sort < unsorted.txt
      ```

    - **Append Output (`>>`)**: Redirects command output to a file, appending to existing content.

      ```bash
      echo "World" >> file.txt
      ```

### **2. Wildcard Expansion (Globbing)**

Supports matching filenames using wildcards:

- `*`: Matches any number of any characters.

  ```bash
  ls *.txt
  ```

- `?`: Matches any single character.

  ```bash
  ls file?.txt
  ```

### **3. Environment Variable Expansion**

Handles variables using `$VAR` and `${VAR}` syntax, including defaults:

- **Basic Expansion**:

  ```bash
  echo $HOME
  ```

- **Default Values**:

  ```bash
  echo ${UNSET_VAR:-default_value}
  ```

### **4. Auto-Completion**

Provides basic auto-completion when pressing `Tab`:

- **Command Auto-Completion**: Suggests commands available in the `PATH`.

- **Filename Auto-Completion**: Suggests files and directories in the current working directory.

### **5. Built-in Commands**

- **`cd [directory]`**: Changes the current directory. If no directory is provided, defaults to `HOME`.

- **`pwd`**: Prints the current working directory.

- **`history`**: Displays the history of executed commands.

- **`alias name='command'`**: Creates an alias for a command.

- **`theme [color]`**: Changes the prompt color. Available colors:

    - `red`
    - `green`
    - `yellow`
    - `blue`
    - `magenta`
    - `cyan`

### **6. Signal Handling**

- **SIGINT (Ctrl+C)**: The shell ignores `SIGINT` to prevent unintended termination. Running commands will still receive `SIGINT` unless they handle it themselves.

---

## **Technical Implementation Details**

### **Input Handling**

- **Terminal Manipulation**: Uses `termios` to set the terminal to non-canonical mode without echoing (`ICANON` and `ECHO` flags).

- **Character-by-Character Reading**: Reads input one character at a time to detect special keys like `Tab` for auto-completion.

- **Auto-Completion Logic**:

    - **Context Awareness**: Determines whether to complete commands or filenames based on the cursor's position.

    - **Matches Collection**: Retrieves possible matches and filters them based on the current input.

    - **Display of Matches**: Outputs possible matches in columns when multiple options are available.

### **Command Parsing**

- **Tokenizer**: Uses `std::istringstream` to parse the input string into tokens.

- **Command Structure**: The `Command` struct holds arguments, input/output files, append mode, and background execution flag.

- **Parsing Logic**:

    - Identifies special tokens like `|`, `<`, `>`, `>>`, and `&`.

    - Supports multiple commands connected via pipes.

### **Command Execution**

- **Forking Processes**: Uses `fork()` to create child processes for command execution.

- **Pipes Management**: Sets up pipes using `pipe()` and redirects input/output file descriptors with `dup2()`.

- **Redirection Handling**: Opens files for input/output redirection with appropriate flags and permissions.

- **Executing External Commands**: Uses `execvp()` to execute external commands.

- **Background Execution**: If a command ends with `&`, the shell does not wait for it to finish.

### **Utilities**

- **Prompt Generation**: Constructs a custom prompt showing the user, hostname, and current directory with color.

- **Environment Variable Expansion**: Implements variable expansion with support for default values.

- **Signal Handling**: Sets up `sigaction` to handle `SIGINT` safely.

- **Wildcard Expansion**: Uses `glob()` to expand wildcards in command arguments.

---

## **Contributing to RykeShell**

Contributions are welcome! Here's how you can contribute:

- **Fork the Repository**: Create a personal copy of the repository on GitHub.

- **Create a Branch**: Make a new branch for your feature or bug fix.

  ```bash
  git checkout -b feature/new-feature
  ```

- **Make Changes**: Implement your changes with clear and concise commits.

- **Submit a Pull Request**: Once your changes are ready, submit a pull request for review.

### **Coding Standards**

- **Follow Modern C++ Practices**: Utilize C++11 features and standard library components.

- **Code Style**: Maintain consistent indentation and naming conventions.

- **Error Handling**: Ensure robust error checking and meaningful messages.

- **Documentation**: Comment your code where necessary to explain complex logic.

### **Reporting Issues**

If you encounter bugs or have suggestions, please open an issue on the GitHub repository with detailed information.

---

## **Troubleshooting**

### **Compilation Errors**

- **Missing Headers**: Ensure all required headers are included. The compiler must support C++11.

- **Linking Issues**: Verify that you are linking against necessary libraries, though RykeShell primarily uses standard libraries.

### **Runtime Errors**

- **Command Not Found**: Check your `PATH` variable to ensure that the command exists and is executable.

- **Auto-Completion Not Working**: Ensure that the terminal supports the necessary features, and you are not running in an environment that restricts terminal capabilities.

### **Known Issues**

- **Limited Auto-Completion**: The auto-completion is basic and may not handle all cases, such as nested directories or complex patterns.

- **No Arrow Key Support**: Command history navigation using arrow keys is not implemented.

---

**For further assistance, please consult the project repository or contact the maintainers.**

---
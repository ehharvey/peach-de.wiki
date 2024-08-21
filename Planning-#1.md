# Mission and general goals
Peach DE is going to be a desktop environment aimed at technical people. It will be **cohesive**, **productive**, and **modular**.

## Goal descriptions
### Cohesive
Peach DE's components will work together. Its architecture will be such that existing features interop with each other, and new features can interop with existing features.

### Productive
Peach DE will work well out-of-box. While its design may be novel compared to existing desktop environments, users should find its controls intuitive. Peach DE will not require significant setup or other barriers to working.

### Modular
Peach DE's design will facilitate new features. New features can be first- or third-party.

# Use Cases
1. Launch Application
2. CRUD text file
3. Execute command(s)
4. Read output of command(s)
5. Add custom module
6. WM layouts

# Component brainstorm
## Controller
The Controller will provide administrative oversight over the DE.

## Text Manager
The Text Manager will handle the user's request to CRUD text files.

## Information Manager
The Information Manager will render information into HTML (like tables, etc.).

## Command Manager
The Command Manager will handle commands, like user-submitted shell commands. It will provide a job-like system.

## Module Manager
The Module Manager will handle core and third-party modules. Modules are currently planned to be general stateless input/output functions.

One anticipated module will be a layout manager that the WM will use to know where to draw windows.

## WM
The WM will be an X11 WM that can interop with the Controller.

![image](https://github.com/user-attachments/assets/989c9cf0-4e38-458a-b70d-0962be54f955)

Server Commands in Apollo are a set of customizable commands defined on the server side, which can be executed from the client-side back menu. They are provided to simplify frequent tasks and actions, offering users a more convenient experience.

### Command Structure

Each Server Command has three key components:

- **Command Name**: The name that appears on the client-side UI, allowing the user to easily identify the action.
- **Command Value**: The actual command executed on the client's system. If the command contains spaces (like a file path), it must be enclosed in double quotes.
- **Elevated**: A checkbox indicating whether the command needs to be run with administrator privileges (e.g., for tasks like modifying system settings or running certain applications that require admin rights).

### Example Commands

Here is a list of sample commands that can be configured in Apollo. You can easily modify or add more commands according to your needs.

| Command Name     | Command Value                                              | Elevated |
|------------------|------------------------------------------------------------|----------|
| Calculator       | `calc.exe`                                                 | false    |
| Sleep Computer   | `RUNDLL32.EXE powrprof.dll,SetSuspendState 0,1,0`          | false    |
| Shutdown         | `shutdown /s /f /t 0`                                      | true     |
| Restart          | `shutdown /r /f /t 0`                                      | true     |
| Task Manager     | `"C:\Windows\System32\Taskmgr.exe"`                        | false    |
| Open Notepad     | `notepad.exe`                                              | false    |
| Open File Explorer | `"C:\Windows\explorer.exe"`                              | false    |

### Notes on Sleep Command
To ensure your computer properly enters sleep mode while still allowing Wake-on-LAN (WOL), run the following command from an Administrator-privileged CMD or PowerShell once:
```
powercfg /hibernate off
```
This ensures hibernation is disabled, which is necessary for proper sleep functionality and WOL support.
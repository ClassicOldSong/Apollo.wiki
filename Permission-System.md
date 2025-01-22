The new permission system allows you to customize what a client can do individually. It may be very useful when you want to share play remotly with your friend or control screen time for your kids.

![image](https://github.com/user-attachments/assets/22b620bb-e9fc-4986-a2b6-056ca72dbc24)

Currently supported permissions:

| Action         | Operation        | Input                  |
|----------------|------------------|------------------------|
| List Apps      | Clipboard Set    | Controller Input       |
| View Streams (contains List Apps)   | Clipboard Read   | Touch Input |
| Launch Apps (contains View Apps)    | Server Command   | Pen Input   |
|                |                  | Mouse Input        |
|                |                  | Keyboard Input     |

> [!NOTE]
> The ***first client*** paired with Apollo will be granted with ***ALL*** available permissions, then ***other newly paired clients*** will only be granted with `View Streams` and `List Apps` permissions by default. If you want to launch apps with newly paired clients, you have to grant `Launch Apps` permission manually.

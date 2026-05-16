*This project has been created as part of the 42 curriculum by elkharti, khhihi, ykabili-*

## Description

**ft_irc** is a fully functional IRC (Internet Relay Chat) server implementation written in C++98. The project aims to create a real-time messaging server that allows multiple clients to communicate through channels or privately with one another, following the IRC protocol specifications.

### Project Goal

The objective is to build a robust IRC server from scratch that can handle multiple concurrent client connections, manage channels, and execute standard IRC commands. This project serves as an excellent introduction to network programming, socket management, and event-driven architecture.

### Overview

The server is built using:
- **C++98** for compatibility and portability
- **epoll** for efficient event-driven I/O multiplexing
- **Non-blocking sockets** for handling concurrent connections
- Object-oriented design with dedicated classes for Server, Client, Channel, and Bot

## Features

- **Multi-client support**: Handle multiple concurrent IRC client connections
- **Channel management**: Create, join, and manage IRC channels
- **Client authentication**: PASS, NICK, and USER commands for client registration
- **Messaging**: Private messages (PRIVMSG) and channel-wide messages
- **Channel operations**: JOIN, PART, TOPIC, INVITE, KICK, MODE commands
- **Bot support**: Built-in bot functionality for automated channel management
- **Non-blocking I/O**: Efficient event handling using epoll
- **Error handling**: Comprehensive error management and recovery

## Instructions

### Compilation

To compile the project, use the provided Makefile:

```bash
make
```

This will generate an executable named `ircserv`.

**Available make targets:**
- `make` or `make all` - Compile the project
- `make clean` - Remove object files
- `make fclean` - Remove object files and the executable
- `make re` - Clean and recompile

### Installation

No installation is required. Simply compile the project using the Makefile, and the executable will be ready to use.

### Execution

Run the server with the following command:

```bash
./ircserv <port> <password>
```

**Parameters:**
- `<port>` - The port number on which the server will listen (e.g., 6667 for standard IRC)
- `<password>` - The server password that clients must provide to connect

**Example:**

```bash
./ircserv 6667 mypassword
```

Once the server is running, clients can connect using any standard IRC client (such as `irssi`, `weechat`, or `netcat`) by connecting to the specified port and providing the password.

### Client Connection Example (using netcat)

```bash
nc localhost 6667
```

Then authenticate:
```
PASS mypassword
NICK username
USER username 0 * :Real Name
```

## IRC Commands Supported

### Authentication Commands

#### **PASS** - Server Password Authentication
Authenticate with the server using the password set during server startup.

**Syntax:**
```
PASS <password>
```

**Arguments:**
- `<password>` - The server password (must match the password provided when starting the server)

**Example:**
```
PASS mypassword
```

**Notes:**
- Must be sent before NICK and USER commands
- Sent only once at connection initialization

---

#### **NICK** - Set or Change Nickname
Set or change your nickname on the server.

**Syntax:**
```
NICK <nickname>
```

**Arguments:**
- `<nickname>` - The desired nickname (usually alphanumeric, no spaces)

**Example:**
```
NICK alice
```

**Notes:**
- Nicknames must be unique on the server
- Required for server connection to complete

---

#### **USER** - Register User Information
Register user information with the server.

**Syntax:**
```
USER <username> <mode> <unused> :<realname>
```

**Arguments:**
- `<username>` - The login username
- `<mode>` - User mode flags (typically 0 for normal users, 8 for invisible)
- `<unused>` - Unused parameter (usually *)
- `<realname>` - The user's real name (can contain spaces, preceded by colon)

**Example:**
```
USER alice 0 * :Alice Smith
```

**Notes:**
- Must be sent after NICK and PASS
- Required to complete registration

---

### Channel Management Commands

#### **JOIN** - Join a Channel
Join an IRC channel to start receiving and sending messages.

**Syntax:**
```
JOIN <channel> [<key>]
```

**Arguments:**
- `<channel>` - Channel name (must start with # or &, e.g., #general)
- `[<key>]` - Optional channel password (if the channel is protected)

**Example:**
```
JOIN #general
JOIN #private secretpassword
```

**Notes:**
- Creates channel if it doesn't exist
- First user to join becomes channel operator
- Channel names typically start with #

---

#### **PART** - Leave a Channel
Leave an IRC channel.

**Syntax:**
```
PART <channel> [:<message>]
```

**Arguments:**
- `<channel>` - Channel name to leave
- `[:<message>]` - Optional part message (reason for leaving)

**Example:**
```
PART #general
PART #general :Bye everyone!
```

**Notes:**
- Removes you from the specified channel
- Other users in the channel are notified

---

#### **TOPIC** - View or Set Channel Topic
View the current channel topic or set a new one (operators only).

**Syntax:**
```
TOPIC <channel> [:<new_topic>]
```

**Arguments:**
- `<channel>` - Channel name
- `[:<new_topic>]` - New topic (optional; if omitted, displays current topic)

**Example:**
```
TOPIC #general
TOPIC #general :Welcome to our chat room!
```

**Notes:**
- Only channel operators can set the topic
- Topic is displayed to users when they join

---

#### **INVITE** - Invite a User to Channel
Invite another user to join a channel (operators only).

**Syntax:**
```
INVITE <nickname> <channel>
```

**Arguments:**
- `<nickname>` - Nickname of the user to invite
- `<channel>` - Target channel

**Example:**
```
INVITE bob #general
```

**Notes:**
- Only channel operators can send invites
- User receives an invitation notification

---

#### **KICK** - Remove User from Channel
Remove a user from a channel (channel operators only).

**Syntax:**
```
KICK <channel> <nickname> [:<reason>]
```

**Arguments:**
- `<channel>` - Channel name
- `<nickname>` - Nickname of user to remove
- `[:<reason>]` - Optional reason for the kick

**Example:**
```
KICK #general bob
KICK #general bob :Spam not allowed
```

**Notes:**
- Only channel operators can use this command
- User is forcibly removed from the channel

---

#### **MODE** - Set Channel or User Modes
Modify channel or user modes.

**Syntax:**
```
MODE <channel_or_nick> <+/-><mode> [<nickname>]
```

**Arguments:**
- `<channel_or_nick>` - Channel name or nickname
- `<+/->` - Add (+) or remove (-) mode
- `<mode>` - Mode flag (e.g., o for operator, i for invite-only)
- `[<nickname>]` - Optional nickname (when assigning operator status)

**Example:**
```
MODE #general +o alice         # Make alice an operator
MODE #general -o alice         # Remove operator status
MODE #general +i               # Make channel invite-only
```

**Notes:**
- Common modes:
  - `o` - Give/remove operator status
  - `i` - Invite-only channel
  - `t` - Topic restricted to operators
  - `m` - Moderated channel

---

### Messaging Commands

#### **PRIVMSG** - Send Messages
Send a private message to a user or a message to a channel.

**Syntax:**
```
PRIVMSG <target> :<message>
```

**Arguments:**
- `<target>` - Target (nickname for private messages, #channel for channel messages)
- `<message>` - The message text (can contain spaces, preceded by colon)

**Example:**
```
PRIVMSG alice :Hello Alice!
PRIVMSG #general :Hello everyone in the channel!
```

**Notes:**
- Messages to channels are seen by all members
- Private messages are only seen by the recipient
- Colon before message is required

---

### Utility Commands

#### **MAN** - Display Help
Display help information about available commands.

**Syntax:**
```
MAN
```

**Example:**
```
MAN
```

**Notes:**
- Shows brief information about all supported commands

## Technical Architecture

### Directory Structure

```
ft_irc/
├── main.cpp              # Server entry point
├── Makefile              # Build configuration
├── README.md             # Project documentation
└── src/
    ├── server/           # Core server implementation
    ├── Client/           # Client connection management
    ├── Channel/          # Channel management
    ├── Commands/         # IRC command handlers
    └── Bot/              # Bot functionality
```

### Design Choices

1. **C++98 Compatibility**: Ensures portability across various systems and compilers
2. **epoll Event Multiplexing**: Provides efficient non-blocking I/O for handling numerous concurrent connections
3. **Object-Oriented Design**: Clean separation of concerns with dedicated classes
4. **Non-blocking Sockets**: Prevents blocking operations and improves responsiveness
5. **Command Handler Pattern**: Modular approach to implementing IRC commands

## Resources

### IRC Protocol References
- [RFC 2812 - Internet Relay Chat: Client Protocol](https://tools.ietf.org/html/rfc2812)
- [RFC 2813 - Internet Relay Chat: Server Protocol](https://tools.ietf.org/html/rfc2813)
- [IRC Commands Documentation](https://modern.ircdocs.horse/)

### Network Programming Resources
- [epoll man page](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Socket Programming in C](https://www.gnu.org/software/libc/manual/html_node/Sockets.html)
- [Non-blocking I/O in Unix](https://man7.org/linux/man-pages/man2/fcntl.2.html)

### IRC Client Tools
- [irssi - IRC client](https://irssi.org/)
- [weechat - IRC client](https://weechat.org/)

### AI Usage

AI was used to assist with the following tasks and project parts:

1. **Code Structure and Architecture** - AI provided guidance on organizing the project structure and designing the class hierarchy for Server, Client, Channel, and Bot components.

2. **IRC Protocol Implementation** - AI helped clarify IRC protocol specifications and provided implementation details for command parsing and response formatting.

3. **Socket and Network Programming** - AI provided educational guidance on epoll usage, non-blocking socket configuration, and event-driven architecture patterns.

4. **Debugging and Optimization** - AI assisted in identifying potential issues with concurrent client handling and suggested optimization strategies.

5. **Documentation** - AI helped create clear, comprehensive documentation for the project setup and usage instructions.

## Compilation Requirements

- **C++ Compiler**: g++ with C++98 standard support
- **System**: Linux/Unix-based systems with epoll support
- **Standard Libraries**: Only POSIX-compliant system libraries are used

## Notes

- The server uses epoll for efficient event handling on Linux systems
- All connections are handled asynchronously through the event multiplexer
- The project follows the 42 norm for code style and organization
- ## Notes

- The server uses epoll for efficient event handling on Linux systems
- All connections are handled asynchronously through the event multiplexer
- The project follows the 42 norm for code style and organization
- No external libraries or dependencies are required beyond standard POSIX libraries

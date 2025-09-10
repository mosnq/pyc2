# Python Remote Command Agent (Version 1.0)

This project is a simple Python-based agent designed to receive and execute basic commands through a TCP connection.
Version 1.0 is the initial release and will be expanded with additional features over time.

----------
## Features

- Accepts commands from a Command & Control console
- Supports a small set of useful switches
- Clean, modular structure that can be extended easily

----------
## Usage

1. Start the server:
        ```bash
            python server.py

2. The server will listen on the default port 4444 for incoming connections.
3. Once a client is connected, commands can be issued interactively through the console.

----------

## Available Switches
    Switch      	Description

--help          |	Display the help menu
--screenshot    |  	Capture a screenshot from the client
--information   |	Retrieve system information from the client
--file          |	Upload a file to the client

----------

## Version:
1.0
## Language:

Python 3


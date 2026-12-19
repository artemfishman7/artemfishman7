# maf1n · Systems & infrastructure

I like following a request all the way from a TCP socket to the response. Lately I’ve been looking at the same path from the Linux side, using processes, sockets and logs to figure out where a service gets stuck.

![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-252B33?style=flat&logo=linux&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1769AA?style=flat&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-BB432A?style=flat&logo=git&logoColor=white)

### Selected work

**[HTTP/1.1 server](https://github.com/IlyaNox/ws-http-server)** · C++20, POSIX sockets, CMake  
A server I built with a teammate. Each worker tracks its own sockets with `poll` and can take ready connections from another worker’s queue. The server supports keep-alive and pipelined requests.

**[Password manager](https://github.com/artemfishman7/manager_password)** · Python, SQLite  
An app for adding, editing and looking up saved logins. This project gave me practice separating application logic from persistent storage.

### In the lab

I’m working on running the HTTP server as a Linux service. My first check is simple. When the process is alive but the client gets no response, what can the service journal, listening socket and HTTP request each tell me?

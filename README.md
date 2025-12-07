CNProject

Computer Networks Lab Project

This project includes a simple client–server model made in C++ using sockets.
The server can handle multiple clients, monitor heartbeats, and also send broadcast messages on the network.

How I handled concurrency

I used std::thread to run different tasks at the same time on the server.
Each important function runs in its own thread, for example:

1. Heartbeat Listener Thread

This thread listens for heartbeat messages sent by clients.
Every client sends a heartbeat after a fixed time, and the server updates the timestamp.

2. Admin Console Thread

This thread handles admin-side commands like showing connected clients or sending broadcast messages.

3. Mutex for Shared Data

Because multiple threads read/write the same clients map, I used a std::mutex to make it thread-safe.
This stops data races when two threads try to update the same client info.

4. Multiple Client Handling

Each client is stored with:

its socket file descriptor

its last heartbeat time

The heartbeat thread keeps checking if any client becomes inactive. If a client stops sending heartbeats, the server removes it.

Files in the Project

server.cpp — main server logic (threads, heartbeat, broadcast)

client.cpp — client program that sends heartbeat and listens to broadcast

common.h — shared constants, ports, message sizes

How to Run

Compile both client and server (Linux example):

g++ server.cpp -o server -pthread
g++ client.cpp -o client -pthread


Run the server:

./server


Run clients on the same network:

./client

Purpose of the Project

This was made for my Computer Networks Lab to show:

multi-threaded server handling

UDP heartbeat mechanism

broadcast messages

thread-safe shared data structures

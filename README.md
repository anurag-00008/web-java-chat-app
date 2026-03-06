JavaSocket Chat 💬
A real-time multi-client chat application built with Core Java using Socket Programming and Multithreading. No external libraries — pure Java networking.

📌 Overview
JavaSocket Chat demonstrates core backend engineering concepts — a server listens for incoming TCP connections, spawns a dedicated thread per client (ClientHandler), and broadcasts every message to all connected clients in real time.

✨ Features

⚡ Multi-client support — multiple users can chat simultaneously
📡 Real-time broadcasting — messages are relayed to all connected clients instantly
🧵 Multithreaded server — each client gets its own handler thread
🔌 Clean client-server separation — only needs an IP and port to connect
🖥️ Console-based — lightweight, no GUI dependencies
🔒 Graceful disconnection — server detects and removes disconnected clients
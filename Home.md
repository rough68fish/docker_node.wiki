Welcome to the DON (Docker Ollama Node) wiki!

# Road Map

1. Add logging of chats

2025/03/02 The initial version of logging is done. It is less than ideal since it creates a new file each time, but it works. I added multi-user support by including the express-session middleware and moving the settings and chat history to the user session. 

2. Add some type of count for tokens
3. Add the ability to mark if the chat had a good or bad result and to record comments
4. Add DAD, the local watchdog model to prevent sensitive data from being sent to a cloud MML
5. Add the capability to call a cloud-based model

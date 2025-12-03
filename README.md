# 🚀 Concurrent TCP Server (Java)

This project demonstrates **Concurrent TCP Server architectures in Java** using two different approaches:

1. **Multithreaded Server (One Thread per Client)**
2. **ThreadPool Server (Fixed Thread Pool using ExecutorService)**

It also includes a **TCP Client** that spawns 100 threads to test server concurrency.

---

## 📌 Features

### **1️⃣ Multithreaded TCP Server**
- Handles each client using a **dedicated thread**
- Uses a `Consumer<Socket>` to process client requests
- Sends a simple greeting message back to the client
- Easy to understand and suitable for small-scale systems

### **2️⃣ ThreadPool-Based TCP Server**
- Uses **ExecutorService** with a fixed thread pool
- More scalable and prevents thread explosion
- Reuses threads efficiently
- Suitable for systems expecting frequent client connections

### **3️⃣ Multithreaded Client**
- Creates **100 concurrent client threads**
- Each client:
  - Connects to `localhost:8010`
  - Sends a greeting message
  - Reads server response

---

## 🧱 Project Structure

```
Concurrent-TCP-Server/
│
├── Multithreaded/
│   ├── Client.java     # Sends 100 concurrent client requests
│   └── Server.java     # Multi-threaded server (1 thread per client)
│
└── ThreadPool/
    └── Server.java     # Thread pool based concurrent server
```

---

## ⚙️ How it Works

### **Multithreaded Server**
- Listens on port `8010`
- For every incoming client:
  - Accept connection
  - Spawn a thread: `new Thread(() -> {...}).start();`
  - Respond to the client with a message

### **ThreadPool Server**
- Creates a thread pool with fixed size (e.g., 10 threads)
- Uses `threadPool.execute()` for client handling
- No unlimited thread creation → prevents system overload

### **Client**
- Creates 100 threads
- Each connects to the server at `localhost:8010`
- Sends message:
  ```
  Hello from Client <socket address>
  ```
- Reads server response and prints it

---

## ▶️ How to Run the Project

### **Start the Server**

#### Option A — Run Multithreaded Server
```bash
cd Multithreaded
javac Server.java
java Server
```

#### Option B — Run ThreadPool Server
```bash
cd ThreadPool
javac Server.java
java Server
```

---

## ▶️ Run the Client

```bash
cd Multithreaded
javac Client.java
java Client
```

This will spawn **100 client threads**, demonstrating concurrency.

---

## 📤 Output Example

### **Server**
```
Server is listening on port 8010
```

### **Client**
```
Response from Server Hello from server /127.0.0.1
Response from Server Hello from server /127.0.0.1
...
```

---

## 🧠 Key Concepts Demonstrated

- TCP/IP Networking in Java
- Multithreading using:
  - Thread class
  - ExecutorService (Thread Pool)
- Client-Server Architecture
- Concurrency & Scalability
- Socket Programming

---

## 📌 Why Two Server Implementations?

| Feature | Multithreaded | ThreadPool |
|--------|----------------|------------|
| Thread per client | Yes | No, uses worker threads |
| Risk of thread explosion | High | Low |
| Scalability | Medium | High |
| Implementation Complexity | Simple | Moderate |
| Real-world usage | Rare | Very Common |

This project helps you understand **why thread pools are essential** in backend systems.

---

## 🤝 Contributing
Pull requests are welcome!  
If you'd like to add:
- Logging support  
- NIO (Java Non-blocking IO) version  
- Benchmark tests  

Feel free to contribute.

---

## 📄 License
This project is licensed under the **MIT License**.

---

## ⭐ Support
If you like this project, consider giving the repo a **⭐ star** on GitHub!


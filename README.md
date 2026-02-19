# PortGuard

PortGuard is a lightweight Linux CLI tool that helps developers quickly
check whether a port or service is running.

Instead of manually running `lsof`, `ss`, or `pgrep`, PortGuard gives
you clean output with process details and a ready-to-use kill command.

------------------------------------------------------------------------

## 🚀 Features

-   Check if a port is in use
-   Check if a service/process is running
-   Display:
    -   Process name
    -   PID
    -   User
    -   Command
-   Generate instant kill command
-   Lightweight single binary (no runtime required)

------------------------------------------------------------------------

## 📦 Installation

### 1️⃣ Clone the repository

``` bash
git clone https://github.com/YOUR_USERNAME/portguard.git
cd portguard
```

2️⃣ Make it executable:

```bash
chmod +x portguard
```

### 3️⃣ (Optional) Install globally - Recommended

``` bash
sudo mv portguard /usr/local/bin/
```

You can also create a symlink:
```bash
sudo ln -s /home/[user]/portguard/portguard /usr/local/bin/portguard
```

Now you can run:

``` bash
portguard 8000
```

from anywhere.

------------------------------------------------------------------------

## 🛠 Usage

### Check a port

``` bash
portguard 8000
```

Example output:

    ⚠️ Port 8000 is in use
    Process: python
    PID: 1234
    User: yash
    Address: TCP *:8000 (LISTEN)
    Kill command: kill -9 1234

------------------------------------------------------------------------

### Check a service

``` bash
portguard postgres
```

Example output:

    ⚠️ Service postgres is running
    PID: 2341
    Command: /usr/lib/postgresql/14/bin/postgres
    Kill command: kill -9 2341

------------------------------------------------------------------------

## 🧠 How It Works

-   Uses `lsof` to detect port usage
-   Uses `pgrep` to detect running services
-   Parses command output and extracts structured information
-   Written in Go and compiled into a single executable

------------------------------------------------------------------------

## 🖥 Requirements

-   Linux
-   `lsof` installed
-   `pgrep` available (usually preinstalled)

Install `lsof` if missing:

``` bash
sudo apt install lsof
```

------------------------------------------------------------------------

## 🎯 Why PortGuard?

Developers frequently:

-   Forget which process is using a port
-   Manually run multiple commands to find PID
-   Waste time debugging port conflicts

PortGuard simplifies this into one command.

------------------------------------------------------------------------

## 📌 Future Improvements

-   `--kill` flag for direct termination
-   Support for `ss` instead of `lsof`
-   Cross-platform support (Windows/macOS)
-   Colored output
-   Packaging for apt/brew

------------------------------------------------------------------------

## 🧑‍💻 Author

Yash Gholap

------------------------------------------------------------------------

## 📄 License

MIT License

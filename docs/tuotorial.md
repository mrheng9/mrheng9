# Training Script Execution Guide

## Initial Setup

### Directory Structure
```bash
mkdir -p <your_base_path>/models/<experiment_name>
cd <your_base_path>
```

### Configuration
1. Open your training script with your preferred editor:
   ```bash
   nano train.py
   # or
   vim train.py
   # or
   code train.py
   ```

2. Update the model saving path to your designated directory
3. Configure log file paths as needed

## Execution Methods

### Method 1: nohup (No Hang Up)
**Best for:** Long-running processes that need to survive terminal disconnection

#### Basic Usage
```bash
nohup python3 train.py --mode <mode> --path <data_path> --name <experiment_name> &
```

#### With Custom Log File
```bash
nohup python3 train.py --mode <mode> --path <data_path> --name <experiment_name> > <log_filename>.log 2>&1 &
```

#### Key Features
- Processes continue running after terminal closure
- Default output goes to `nohup.out`
- Use `&` to run in background
- Check process with `jobs` or `ps aux | grep python`
- Kill process with `kill <PID>`

### Method 2: tmux (Terminal Multiplexer)
**Best for:** Interactive monitoring and session management

#### Session Management
```bash
# Create new session
tmux new -s <session_name>

# List all sessions
tmux ls

# Attach to existing session
tmux attach -t <session_name>

# Kill session
tmux kill-session -t <session_name>
```

#### Within tmux Session
```bash
# Run training command
python3 train.py --mode <mode> --path <data_path> --name <experiment_name>

# With logging
python3 train.py --mode <mode> --path <data_path> --name <experiment_name> > <log_filename>.log 2>&1
```

#### tmux Shortcuts
- `Ctrl+b, d`: Detach from session
- `Ctrl+b, c`: Create new window
- `Ctrl+b, n`: Next window
- `Ctrl+b, p`: Previous window
- `Ctrl+b, ,`: Rename window

### Method 3: screen (Alternative to tmux)
**Best for:** Simple session management

```bash
# Start new screen session
screen -S <session_name>

# Run your command
python3 train.py --mode <mode> --path <data_path> --name <experiment_name>

# Detach: Ctrl+a, d
# Reattach
screen -r <session_name>

# List sessions
screen -ls
```

### Method 4: tee (Real-time Monitoring)
**Best for:** Simultaneous console output and logging

```bash
python3 train.py --mode <mode> --path <data_path> --name <experiment_name> | tee <log_filename>.log
```

#### Advanced tee Usage
```bash
# Append to existing log
python3 train.py --args | tee -a existing_log.log

# Multiple outputs
python3 train.py --args | tee log1.log | tee log2.log

# With timestamps
python3 train.py --args | ts '[%Y-%m-%d %H:%M:%S]' | tee timestamped.log
```

### Method 5: systemd (Service Management)
**Best for:** Production environments and automatic restarts

Create service file: `/etc/systemd/system/training.service`
```ini
[Unit]
Description=Training Job
After=network.target

[Service]
Type=simple
User=<username>
WorkingDirectory=<your_base_path>
ExecStart=python3 train.py --mode <mode> --path <data_path> --name <experiment_name>
Restart=on-failure
StandardOutput=file:<log_path>/training.log
StandardError=file:<log_path>/training_error.log

[Install]
WantedBy=multi-user.target
```

Control service:
```bash
sudo systemctl start training
sudo systemctl stop training
sudo systemctl status training
sudo systemctl enable training  # Auto-start on boot
```

### Method 6: Docker (Containerized Execution)
**Best for:** Reproducible environments and resource isolation

```bash
# Run training in container
docker run -d \
  --name training-job \
  --gpus all \
  -v <data_path>:/data \
  -v <model_path>:/models \
  <image_name> \
  python3 train.py --mode <mode> --path /data --name <experiment_name>

# Monitor logs
docker logs -f training-job

# Execute commands in running container
docker exec -it training-job bash
```

## Summary Table

| Method | Pros | Cons | Best Use Case |
|--------|------|------|---------------|
| nohup | Simple, survives disconnection | Limited control | Fire-and-forget jobs |
| tmux | Interactive, multiple windows | Requires learning | Development, debugging |
| screen | Lightweight, simple | Basic features | Simple session management |
| tee | Real-time output | No disconnection survival | Interactive monitoring |
| systemd | Auto-restart, production-ready | Complex setup | Production environments |
| Docker | Reproducible, isolated | Overhead, complexity | Deployment, scaling |

## Process Management Commands

### Monitoring Processes
```bash
# List running processes
ps aux | grep python
htop
nvidia-smi  # For GPU monitoring

# Monitor specific process
watch -n 1 'ps -p <PID> -o pid,ppid,cmd,%mem,%cpu,etime'

# Real-time resource usage
top -p <PID>
```

### Process Control
```bash
# Send signals to process
kill -TERM <PID>  # Graceful termination
kill -KILL <PID>  # Force kill
kill -USR1 <PID>  # User-defined signal (if handled by script)

# Background/foreground control
jobs           # List background jobs
fg %<job_num>  # Bring to foreground
bg %<job_num>  # Send to background
```

## Logging Best Practices

### Log Rotation
```bash
# Using logrotate
sudo nano /etc/logrotate.d/training

# Content:
/path/to/training/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 644 user group
}
```

### Structured Logging in Python
```python
import logging
import sys
from datetime import datetime

# Setup logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler(f'training_{datetime.now().strftime("%Y%m%d_%H%M%S")}.log'),
        logging.StreamHandler(sys.stdout)
    ]
)

logger = logging.getLogger(__name__)
```

## Resource Management

### GPU Management
Learn how to monitor the GPU status before choose specific GPU
```
nvidia-smi (instantaneous monitoring)
watch -n 1 nvidia-smi (dynamic monitoring)
```
 Set specific GPU and only valid for current terminal
```bash
export CUDA_VISIBLE_DEVICES=0
python3 train.py --args
```
Or in Python script (recommended)
```
import os
os.environ['CUDA_VISIBLE_DEVICES'] = '0,1'
```

### Memory and CPU Limits
```bash
# Limit memory usage
ulimit -v 8000000  # 8GB in KB

# Nice priority (lower priority)
nice -n 10 python3 train.py --args

# CPU affinity
taskset -c 0-3 python3 train.py --args
```

## Troubleshooting

### Common Issues
- **Permission denied**: Check file permissions and ownership
- **Process killed**: Monitor memory usage, check OOM killer logs
- **GPU out of memory**: Reduce batch size or use gradient checkpointing
- **Connection lost**: Use tmux/screen or nohup for persistent sessions

### Recovery Commands
```bash
# Find and kill hung processes
pgrep -f "train.py" | xargs kill

# Check system resources
df -h           # Disk usage
free -h         # Memory usage
lscpu           # CPU information
nvidia-smi      # GPU status
```


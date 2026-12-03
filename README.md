# Log Archive Tool

A command-line utility built in Bash to compress and archive log directories into timestamped `.tar.gz` files while keeping an audit log of every archive created.

Project URL: https://roadmap.sh

## Features
- Accepts a target log directory via CLI argument (`log-archive <log-directory>`).
- Validates directory existence and read permissions before execution.
- Compresses logs into `logs_archive_YYYYMMDD_HHMMSS.tar.gz` inside an `archives/` directory.
- Appends execution timestamps and archive filenames to `archives/archive.log`.

## Installation & Usage

1. Clone the repository and make the script executable:
   ```bash
   git clone https://github.com<YOUR-USERNAME>/log-archive-tool.git
   cd log-archive-tool
   chmod +x log-archive
   ```

2. Run the tool by passing the path to a log directory:
   ```bash
   ./log-archive /var/log/apt
   ```

3. *(Optional)* Move or symlink the script to `/usr/local/bin` to run it globally:
   ```bash
   sudo ln -s "\$(pwd)/log-archive" /usr/local/bin/log-archive
   log-archive /var/log/apt
   ```

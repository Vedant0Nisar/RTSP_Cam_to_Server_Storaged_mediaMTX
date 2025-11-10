# RTSP Cam to MediaMTX Server Streaming Guide

This guide explains how to set up and stream RTSP camera feeds to a MediaMTX server.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Command Reference](#command-reference)
- [Video Storage Configuration](#video-storage-configuration)
- [Performance Monitoring](#performance-monitoring)
- [Backup and Recovery](#backup-and-recovery)

## Prerequisites

- Docker installed on your system
- RTSP camera stream URL
- Sufficient network bandwidth
- Port 8554 available for MediaMTX

## Installation

1. Install Docker:

```bash
# For Ubuntu/Debian
sudo apt update
sudo apt install docker.io

# For Windows
# Download and install Docker Desktop from https://www.docker.com/products/docker-desktop
```

2. Pull the MediaMTX Docker image:

```bash
docker pull bluenviron/mediamtx
```

## Configuration

1. Create a configuration directory:

```bash
mkdir mediamtx-config
```

2. Create mediamtx.yml configuration file:

```yaml
paths:
  cam1:
    source: rtsp://your-camera-ip:554/stream
    sourceOnDemand: yes
    sourceProtocol: tcp
  cam2:
    source: rtsp://your-second-camera-ip:554/stream
    sourceOnDemand: yes
    sourceProtocol: tcp
```

## Usage

1. Start MediaMTX server:

```bash
docker run --rm -it \
  -p 8554:8554 \
  -p 1935:1935 \
  -p 8888:8888 \
  -v $PWD/mediamtx.yml:/mediamtx.yml \
  bluenviron/mediamtx
```

2. Access your streams:

- RTSP: rtsp://server-ip:8554/cam1
- RTMP: rtmp://server-ip:1935/cam1
- HLS: http://server-ip:8888/cam1

## Stream Testing

Test RTSP stream using VLC:

1. Open VLC
2. Media > Open Network Stream
3. Enter: rtsp://server-ip:8554/cam1

## Troubleshooting

Common issues and solutions:

1. Cannot connect to camera:

- Verify camera IP and credentials
- Check network connectivity

```bash
ping your-camera-ip
```

2. Server not starting:

- Check if ports are available

```bash
netstat -an | grep 8554
```

3. Poor stream quality:

- Verify network bandwidth
- Check CPU usage

```bash
top
```

## Command Reference

### Starting the Server

```bash
# Start in foreground mode
docker run --rm -it --name rtsp-server \
  -p 8554:8554 \
  -p 1935:1935 \
  -p 8888:8888 \
  -v $PWD/mediamtx.yml:/mediamtx.yml \
  -v $PWD/recordings:/recordings \
  bluenviron/mediamtx

# Start in background mode
docker run -d --name rtsp-server \
  -p 8554:8554 \
  -p 1935:1935 \
  -p 8888:8888 \
  -v $PWD/mediamtx.yml:/mediamtx.yml \
  -v $PWD/recordings:/recordings \
  bluenviron/mediamtx
```

### Stopping the Server

```bash
# Stop the container
docker stop rtsp-server

# Stop and remove the container
docker rm -f rtsp-server
```

### Container Management

```bash
# View logs
docker logs rtsp-server

# View real-time logs
docker logs -f rtsp-server

# Restart the server
docker restart rtsp-server

# Check container status
docker ps -a | grep rtsp-server
```

## Video Storage Configuration

### Directory Structure

```
/recordings/
  ├── cam1/
  │   ├── YYYY-MM-DD/
  │   │   ├── HH-MM-SS.mp4
  │   │   └── ...
  └── cam2/
      └── YYYY-MM-DD/
          ├── HH-MM-SS.mp4
          └── ...
```

### Storage Configuration

Add the following to your mediamtx.yml:

```yaml
paths:
  cam1:
    source: rtsp://your-camera-ip:554/stream
    sourceOnDemand: yes
    sourceProtocol: tcp
    record: yes
    recordPath: /recordings/cam1
    recordFormat: mp4
    recordSegmentDuration: 60
    recordDeleteAfter: 72h
```

### Storage Management Commands

```bash
# Check storage usage
du -h /recordings

# Delete old recordings (older than 7 days)
find /recordings -type f -mtime +7 -name "*.mp4" -delete

# List all recordings
ls -R /recordings

# Backup recordings
tar -czf backup.tar.gz /recordings
```

### Automatic Cleanup Script

Create a cleanup script (cleanup.sh):

```bash
#!/bin/bash
find /recordings -type f -mtime +7 -name "*.mp4" -delete
find /recordings -type d -empty -delete
```

Add to crontab:

```bash
0 0 * * * /path/to/cleanup.sh
```

## Performance Monitoring

### Resource Usage

```bash
# Monitor container resources
docker stats rtsp-server

# Check disk usage
df -h /recordings

# Monitor system load
top -p $(pgrep mediamtx)
```

### Network Usage

```bash
# Monitor network traffic
iftop -i eth0

# Check bandwidth usage
nethogs eth0
```

## Backup and Recovery

### Backup Commands

```bash
# Backup configuration
cp mediamtx.yml mediamtx.yml.backup

# Backup recordings
rsync -av /recordings/ /backup/recordings/

# Create compressed backup
tar -czf recordings_backup_$(date +%Y%m%d).tar.gz /recordings/
```

### Recovery Commands

```bash
# Restore configuration
cp mediamtx.yml.backup mediamtx.yml

# Restore recordings
rsync -av /backup/recordings/ /recordings/

# Restore from compressed backup
tar -xzf recordings_backup_YYYYMMDD.tar.gz -C /
```

## Environment Variables

Optional environment variables for configuration:

```bash
RTSP_PROTOCOLS=tcp
MTX_PROTOCOLS=tcp
MTX_METRICS=yes
```

## Security Considerations

1. Change default passwords
2. Use secure networks
3. Implement firewall rules:

```bash
sudo ufw allow 8554/tcp
sudo ufw allow 1935/tcp
sudo ufw allow 8888/tcp
```

## Maintenance

Regular maintenance tasks:

1. Update Docker image:

```bash
docker pull bluenviron/mediamtx:latest
```

2. Check logs:

```bash
docker logs container_name
```

3. Monitor system resources:

```bash
docker stats
```

## Support

For issues and support:

- Check [MediaMTX Documentation](https://github.com/bluenviron/mediamtx)
- Submit issues on GitHub
- Check Docker logs for troubleshooting

## License

This project is licensed under the MIT License - see the LICENSE file for details.

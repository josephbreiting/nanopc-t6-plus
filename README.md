# FriendlyElec Desktop "vendor" Setup

rk3588-sd-ubuntu-noble-gnome-desktop-6.1-arm64-20280806.img

issue: missing nvme and mtdblock (why?, maybe try previous version?)
flaw: no desktop 3d support, WebGL in chromium, system limited to opengles
issue: mpv solid blue screen for over ½ of my video files, mabye compile myself?
issue: youtube browser video seeking hangs for a long time
issue: gnome-shell overview video freezes, mouse over may cause refresh

## Usage

vendor kernel for rkmpp based mediaplayer ( ffmpeg | mpv | kodi | jellyfin ) desktop
web browser for streaming (chromium-rkmpp)
frigate ai video recorder
jellyfin transcoding server
obs-studio rockchip
rockchip-vaapi for additional browser support
homeassistant

#### additional software required

```bash

sudo apt update

# nano desktop integration
tar -xf nano-desktop.tar.xz
sudo apt install nano -y
sudo cp nano.svg .usr/share/icons/hicolor/scalable/apps/nano.svg
cat << 'EOF' | sudo tee /usr/share/applications/nano.desktop > /dev/null
[Desktop Entry]
Type=Application
Version=1.0
Name=nano
GenericName=Text Editor
Comment=Tiny text editor
Icon=nano
Exec=nano %U
MimeType=text/plain;
Terminal=true
Categories=ConsoleOnly;
Keywords=edit;write;notepad;
EOF

# rkllm
tar -xf rktop.tar.xz
sudo apt install git -y
sudo cp librkllmrt.so /usr/lib/
sudo ldconfig

# rktop
sudo cp rktop /usr/local/bin
sudo cp rktop.svg .usr/share/icons/hicolor/scalable/apps/rktop.svg
cat << 'EOF' | sudo tee /usr/share/applications/rktop.desktop > /dev/null
[Desktop Entry]
Type=Application
Version=1.0
Name=rktop
GenericName=Rockchip Monitor
Comment=Resource monitor that shows usage and stats for cpu, memory, disks, gpu, npu, vpu and processes
Icon=rktop
Exec=sudo rktop
Terminal=true
Categories=System;Monitor;ConsoleOnly;
Keywords=system;process;task
EOF

# useful utilities
sudo apt install git nano curl gnome-disk-utility -y

# add software needed for mounting smb in user's filesystem
sudo apt install gvfs-fuse -y

# setup network time server for all local network segments
sudo apt install chrony -y
echo "allow 192.168.1.0/24" | sudo tee -a /etc/chrony/chrony.conf
echo "allow 192.168.2.0/24" | sudo tee -a /etc/chrony/chrony.conf
echo "allow 192.168.3.0/24" | sudo tee -a /etc/chrony/chrony.conf
echo "allow 192.168.4.0/24" | sudo tee -a /etc/chrony/chrony.conf

# install docker with overlayfs support
sudo apt install docker.io docker-compose-v2 fuse-overlayfs -y
sudo useradd -aG docker $USER
cat << 'EOF' | sudo tee /etc/docker/daemon.json > /dev/null
{
  "storage-driver": "fuse-overlayfs"
}
EOF
mkdir -p ~/frigate/cache
mkdir -p ~/frigate/storage

# setup docker compose yaml
cat << 'EOF' > ~/frigate/docker-compose.yml
services:
  frigate:
    container_name: frigate
    privileged: true # This may not be necessary for all setups
    restart: unless-stopped
    stop_grace_period: 30s # Allow enough time to shut down the various services
    image: ghcr.io/blakeblackshear/frigate:stable-rk
    shm_size: "512mb" # Update for your cameras based on SHM calculation
    security_opt:
      - apparmor=unconfined
      - systempaths=unconfined
    devices:
      - /dev/dma_heap # Rockchip DMA heap
      - /dev/rga # Rockchip RGA
      - /dev/mpp_service # Rockchip MPP service
      - /dev/dri # Intel/AMD GPU hardware acceleration
    volumes:
      - /etc/localtime:/etc/localtime:ro # Sync host time
      - /home/user/frigate/cache:/config # Config file directory
      - /home/user/frigate/storage:/media/frigate # Recording storage directory
      - type: tmpfs # 1GB in-memory filesystem for recording segment storage
        target: /tmp/cache
        tmpfs:
          size: 1000000000
      - /sys/:/sys/:ro # Rockchip system info
    ports:
      - "8554:8554" # Access RTSP feeds from go2rtc
      - "8971:8971" # Authenticated UI and API access (default HTTPS)
      - "8555:8555" # WebRTC over TCP
      - "8555:8555/udp" # WebRTC over UDP
    environment:
      TZ: "America/Chicago" # Timezone
EOF

# remember to reboot before starting frigate
#reboot

# pull and start frigate container
cd ~/frigate
docker compose up -d
docker logs frigate

```
⚠️ Install important chrome extensions: ublock origin lite  and tab-less

DRM ✅ - https://www.youtube.com/watch?v=lL_Q0VtrTxU&pp=sAQB

issue - seeking take a long time
issue - covering playing video with another tab in chromium caused video to freeze (tab-less)
issue - gnome-shell: overview not refreshing playing video properly

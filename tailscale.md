---------- 
install tailscale using Omarchy install

install moonlight
install sunshine


## Omarchy → phone (any Wi-Fi)

```bash
ssh -p 8022 <termux-user>@100.78.91.55
```

## Phone → Omarchy (any Wi-Fi)

```bash
ssh ayu@100.102.191.1
```

## Phone → Omarchy (same Wi-Fi)

```bash
ssh ayu@ayu-hp-victusby.local
```

## Phone setup (Termux)

```bash
pkg update -y && pkg install -y openssh
passwd
ssh-keygen -A
sshd
termux-wake-lock
whoami
```

## Omarchy checks

```bash
tailscale status
tailscale ip -4
tailscale up
systemctl status sshd
systemctl status tailscaled
```

## Omarchy setup (one-time)

```bash
sudo systemctl enable --now sshd
sudo ufw allow 22/tcp
sudo systemctl enable --now tailscaled
tailscale up
```

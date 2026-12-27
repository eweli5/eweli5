```text
$$$$$$\   $$\  $$\  $$\  $$$$$$\  $$\  $$\   $$$$$$$\ 
$$  __$$\ $$ | $$ | $$ |$$  __$$\ $$ | \__| $$  _____|
$$$$$$$$ |$$ | $$ | $$ |$$$$$$$$ |$$ | $$\  \$$$$$$\  
$$   ____|$$ | $$ | $$ |$$   ____|$$ | $$ |  \____$$\ 
\$$$$$$$\ \$$$$$\$$$$  |\$$$$$$$\ $$ | $$ | $$$$$$$  |
 \_______| \_____\____/  \_______|\__| \__| \_______/
```

**`eweli5`** — student | homelab tinkerer | learning in public

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/@eweli5)
[![GitHub followers](https://img.shields.io/github/followers/eweli5?style=for-the-badge&color=333&logo=github)](https://github.com/eweli5)

---

## `> whoami`

Just getting started with **HTML**, **CSS** and **Python**, while running a homelab that's probably more ambitious than it should be for a beginner. I daily drive **Arch Linux** with **Hyprland** and **Fedora**. I like breaking things, figuring out why they broke, and occasionally making them work better than before.

> *"The best way to learn is to build something you actually want to use."*

---

## `> projects`

Most of these run right in the terminal.

| Project | What it does |
|---|---|
| [**statusboard**](https://github.com/eweli5/Hyprland/tree/main/.config/statusboard) | Watches my homelab services and shows status, latency, uptime and history |
| [**Abyssal Depths**](https://github.com/eweli5/Hyprland/tree/main/.config/dungeoncrawler) | Dungeon crawler with random floors, loot, accounts and high scores |
| [**sortvis**](https://github.com/eweli5/Hyprland/tree/main/.config/sortvis) | Animates 10 sorting algorithms, from quicksort to bogosort |
| [**rain**](https://github.com/eweli5/dotfiles/tree/main/rain) | Makes it rain in your terminal |
| [**Linux**](https://github.com/eweli5/Linux) | The Linux commands I keep needing for my homelab |

More small terminal toys and my configs are in [**Hyprland**](https://github.com/eweli5/Hyprland) and [**dotfiles**](https://github.com/eweli5/dotfiles).

---

## `> desktop`

Both screenshots have `statusboard` and `rain` running on the right.

<div align="center">
<img width="1903" height="1020" alt="Dark tiled desktop on CachyOS with COSMIC: system info, music player, btop, a large clock, the homelab status board and terminal rain" src="https://github.com/user-attachments/assets/a67f4834-2b63-4a93-a53e-0634e254551e" />
<br>
<sub>CachyOS + COSMIC · October 2026</sub>
<br><br>
<img width="1920" height="1080" alt="Dark tiled desktop on Arch Linux with Hyprland: system info, music player, btop, a large clock, the homelab status board and terminal rain" src="https://github.com/user-attachments/assets/35f29301-551c-4822-a40f-79fa1d3ce300" />
<br>
<sub>Arch Linux + Hyprland · April 2026</sub>
</div>

---

## `> homelab`

A two-tier rack running self-hosted services 24/7. Yes, it's overkill. No, I don't regret it.

<div align="center">
<img src="https://github.com/user-attachments/assets/402089e4-9157-440e-98d1-5a6f8599c48e" width="600" alt="Homelab network diagram: the router connects to the UGREEN switch with four Futro nodes and a workstation, and through a firewall to the HP switch with the ThinkCentre and three NUCs" />
</div>

### Tier 1 — Edge / Cluster

| Hardware | Specs | Role |
|---|---|---|
| 10-Port Patch Panel | — | Network backbone |
| UGREEN 8-Port Switch | — | Layer 2 switching |
| Fujitsu Futro S720 ×4 | AMD GX-222GC · 8GB RAM · 8GB SSD | Cluster nodes |
| Raspberry Pi 4B | 1TB SSD | Nextcloud |

### Tier 2 — Services

| Hardware | Specs | Role |
|---|---|---|
| HP PS1810-24G | 24-Port | Core switch |
| Intel NUC (i3-4010U) | 16GB RAM · 4TB SSD | Jellyfin · Homarr · Apache · AdGuard |
| Intel NUC (i3-4010U) | 4GB RAM · 500GB SSD | Grafana |
| Intel NUC (i3-4010U) | 8GB RAM · 120GB SSD | General use |
| Lenovo ThinkCentre M800 | i5-6400 · 8GB RAM | CraftyController |

---

## `> tech_stack`

**Learning:**

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

**Daily use:**

![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-294172?style=for-the-badge&logo=fedora&logoColor=white)
![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=for-the-badge&logo=wayland&logoColor=black)

**Running in the lab:**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Raspberry Pi](https://img.shields.io/badge/-RaspberryPi-C51A4A?style=for-the-badge&logo=Raspberry-Pi)
![Apache](https://img.shields.io/badge/apache-%23D42029.svg?style=for-the-badge&logo=apache&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![AdGuard](https://img.shields.io/badge/adguard-%2366B574.svg?style=for-the-badge&logo=adguard&logoColor=white)
![Jellyfin](https://img.shields.io/badge/jellyfin-%23000B25.svg?style=for-the-badge&logo=Jellyfin&logoColor=00A4DC)
![Nextcloud](https://img.shields.io/badge/nextcloud-%230082C9.svg?style=for-the-badge&logo=nextcloud&logoColor=white)

```python
skills = {
    "now":  ["HTML", "CSS", "Python basics"],
    "next": ["JavaScript", "Networking fundamentals", "Docker"],
    "goal": "Turn homelab chaos into actual knowledge"
}
```

---

## `> when_im_not_coding`

Dark Souls I · II · III · Elden Ring · CS:GO · Valorant · Minecraft · Assassin's Creed · Batman: Arkham Knight · Cyberpunk 2077 · Doom · Forza Horizon 5 · Terraria

---

<div align="center">

📺 [youtube.com/@eweli5](https://youtube.com/@eweli5) · 🐙 [github.com/eweli5](https://github.com/eweli5)

<sub>Built with curiosity · Powered by too many NUCs · Learning every day</sub>

</div>

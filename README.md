# Evoxt VNC Complete Guide: What Is It, How to Access It, When You Actually Need It, and Which Plan to Pick

So you've got an Evoxt VPS, and something went sideways. Maybe you accidentally locked yourself out of SSH, or the firewall ate its own rules, or Windows just decided today was a great day to get stuck on a boot loop. You click around the control panel and notice a button labeled **VNC**. What is it, exactly? Do you need it? And how do you actually use it?

This article walks through everything about Evoxt VNC — from the basics of what it is to the step-by-step of connecting, plus a look at all the current Evoxt plans so you can pick the right one from the start.

---

## What Is VNC, and Why Does Evoxt's Implementation Matter?

VNC stands for **Virtual Network Computing**. It's a remote control protocol that lets you see and interact with a machine's screen from another device, using just a browser. Think of it as a live video feed of your server's monitor, with your keyboard and mouse events transmitted over the network.

Most VPS providers tack VNC on as an afterthought. Evoxt's implementation is different in one important way: **the VNC server runs on the host node, not inside your virtual machine**. That distinction matters more than it sounds.

Here's what it means in practice:

- If your VM's network goes down completely, you can still connect via VNC.
- If your VM is stuck in a boot loop or frozen at the GRUB menu, VNC still works.
- If you don't have an SSH client or RDP client installed on your computer (think: Chromebook, shared office computer, emergency access situation), VNC works from the browser.

Essentially, Evoxt VNC is your last resort that actually works when everything else fails — which is a much higher bar than most "VNC features" in the industry.

---

## When Should You Use Evoxt VNC?

Four situations come up most often:

1. **You accidentally disabled the network adapter** inside the VM. SSH won't help because you killed the thing SSH needs to work. VNC connects at the node level and bypasses this entirely.

2. **Your VM is stuck in a boot loop or GRUB**. You can watch exactly what's happening at boot and intervene — something no SSH session could ever do.

3. **You changed your primary IP address** accidentally via a proxy or VPN config, and now you can't reach the machine at its original address.

4. **You enabled the firewall but forgot to add RDP or SSH rules**. Locked yourself out. Classic. VNC bypasses it.

One honest note: VNC is slower than SSH or RDP. Since your connection goes to the host node first and then gets forwarded to your VM, there's extra latency. It's fine for troubleshooting. It's not great for daily use. Use RDP or SSH for normal work; reach for VNC when things break.

---

## How to Access Evoxt VNC: Step by Step

The process is straightforward, and everything happens inside the Evoxt control panel — no third-party software required.

**Step 1: Log in to your Evoxt account**

Head over to your Evoxt console and log in. If you don't have an account yet, you can 👉 [register and deploy a VM here](https://bit.ly/Evoxt).

**Step 2: Go to your VM dashboard**

From the main dashboard, click on the VM you want to access. This takes you to the individual VM control panel page.

**Step 3: Click "VNC"**

On the VM control panel page, you'll see a VNC option in the navigation. Click it.

**Step 4: Click "Connect VNC"**

On the VNC page, hit the Connect VNC button. A browser-based VNC window will open. You're now looking at your server's screen in real time.

---

### Logging In to Windows via VNC

If you're running a Windows Server VM, after the VNC window opens, you'll see the Windows lock screen. To send the Ctrl+Alt+Del key combo (which you can't do directly through most browsers), look for the **tab on the left side** of the VNC window. Expand it, then:

- Click **Show Extra Keys**
- Click **Send Ctrl-Alt-Del**

The Windows login screen will appear. Type your password and you're in.

---

### Logging In to Linux via VNC

Linux is simpler. Once the VNC window establishes connection, you'll see a terminal prompt. Type your username and password when prompted. Done.

---

## VNC vs SSH vs RDP: Which One for What

| Method | When to Use | Requires Network? | Speed |
|--------|-------------|-------------------|-------|
| SSH | Daily Linux server management | Yes | Fast |
| RDP | Daily Windows server management | Yes | Fast |
| VNC | Emergency access, broken network, boot issues | No (via host node) | Slower |

VNC is the safety net. If SSH and RDP are working fine, use those. But having VNC available in the background means a misconfigured firewall rule or a network adapter oopsie won't turn into a support ticket spiral.

---

## Evoxt Plans: Full Pricing Overview

Evoxt runs three network tiers. Here's the complete breakdown:

### Standard Network Plans

Available in: 🇺🇸 United States · 🇬🇧 United Kingdom · 🇨🇦 Canada · 🇩🇪 Germany · 🇵🇱 Poland · 🇳🇱 Amsterdam · 🇯🇵 Japan (Tokyo) · 🇲🇾 Malaysia · 🇦🇺 Australia

| Plan | CPU | RAM | Storage | Monthly Transfer | Price | Link |
|------|-----|-----|---------|-----------------|-------|------|
| VM-0.5 | 1 core (Up to 6.0 GHz) | 512 MB | 5 GB | 500 GB | $2.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (Up to 6.0 GHz) | 1 GB | 10 GB | 750 GB | $4.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (Up to 6.0 GHz) | 2 GB | 20 GB | 1000 GB | $5.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (Up to 6.0 GHz) | 2 GB | 20 GB | 1500 GB | $6.95/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (Up to 6.0 GHz) | 4 GB | 30 GB | 2000 GB | $11.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (Up to 6.0 GHz) | 4 GB | 30 GB | 3000 GB | $14.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (Up to 6.0 GHz) | 8 GB | 60 GB | 4000 GB | $23.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (Up to 6.0 GHz) | 8 GB | 60 GB | 5000 GB | $29.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (Up to 6.0 GHz) | 16 GB | 80 GB | 6000 GB | $47.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (Up to 6.0 GHz) | 16 GB | 80 GB | 8000 GB | $60.95/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (Up to 6.0 GHz) | 32 GB | 100 GB | 10 TB | $95.99/mo |  [Deploy](https://bit.ly/Evoxt) |

All standard plans include weekly offsite automatic backups at no extra charge.

---

### Premium Network Plans

Available in: 🇭🇰 Hong Kong · 🇯🇵 Japan (Osaka)

Same pricing structure as Standard, but with lower monthly transfer allowances (250 GB–5000 GB depending on plan) due to the premium connectivity. Ideal if you need Asia-Pacific latency with better routing.

| Plan | CPU | RAM | Storage | Monthly Transfer | Price | Link |
|------|-----|-----|---------|-----------------|-------|------|
| VM-0.5 | 1 core (Up to 6.0 GHz) | 512 MB | 5 GB | 250 GB | $2.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (Up to 6.0 GHz) | 1 GB | 10 GB | 250 GB | $4.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (Up to 6.0 GHz) | 2 GB | 20 GB | 500 GB | $5.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (Up to 6.0 GHz) | 2 GB | 20 GB | 500 GB | $6.95/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (Up to 6.0 GHz) | 4 GB | 30 GB | 1000 GB | $11.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (Up to 6.0 GHz) | 4 GB | 30 GB | 1000 GB | $14.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (Up to 6.0 GHz) | 8 GB | 60 GB | 2000 GB | $23.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (Up to 6.0 GHz) | 8 GB | 60 GB | 2000 GB | $29.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (Up to 6.0 GHz) | 16 GB | 80 GB | 3000 GB | $47.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (Up to 6.0 GHz) | 16 GB | 80 GB | 3000 GB | $60.95/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (Up to 6.0 GHz) | 32 GB | 100 GB | 5000 GB | $95.99/mo |  [Deploy](https://bit.ly/Evoxt) |

---

### Premium Plus Network Plans

Available in: 🇲🇾 Malaysia (Premium)

Lower transfer caps but optimized for Malaysian network quality. VM-0.5 is slightly more expensive here at $3.49/mo.

| Plan | CPU | RAM | Storage | Monthly Transfer | Price | Link |
|------|-----|-----|---------|-----------------|-------|------|
| VM-0.5 | 1 core (Up to 6.0 GHz) | 512 MB | 5 GB | 150 GB | $3.49/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-0.75 | 1 core (Up to 6.0 GHz) | 1 GB | 10 GB | 250 GB | $4.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-1 | 1 core (Up to 6.0 GHz) | 2 GB | 20 GB | 300 GB | $5.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-1.5 | 2 cores (Up to 6.0 GHz) | 2 GB | 20 GB | 300 GB | $6.95/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-2 | 2 cores (Up to 6.0 GHz) | 4 GB | 30 GB | 600 GB | $11.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-3 | 4 cores (Up to 6.0 GHz) | 4 GB | 30 GB | 700 GB | $14.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-4 | 4 cores (Up to 6.0 GHz) | 8 GB | 60 GB | 1000 GB | $23.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-6 | 8 cores (Up to 6.0 GHz) | 8 GB | 60 GB | 1250 GB | $29.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-8 | 8 cores (Up to 6.0 GHz) | 16 GB | 80 GB | 2000 GB | $47.99/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-12 | 16 cores (Up to 6.0 GHz) | 16 GB | 80 GB | 2500 GB | $60.95/mo |  [Deploy](https://bit.ly/Evoxt) |
| VM-16 | 16 cores (Up to 6.0 GHz) | 32 GB | 100 GB | 4000 GB | $95.99/mo |  [Deploy](https://bit.ly/Evoxt) |

---

## Add-On Resources

If you need to scale specific components without upgrading the entire plan, Evoxt sells individual resource add-ons through the VM control panel:

- **Extra IP address**: $3/month per IP
- **Extra vCPU core**: $3/month per core
- **Extra RAM**: $2/month per GB
- **Extra monthly transfer**: $3/TB (Standard), $12/TB (Premium), $24/TB (Premium Plus)

This kind of granular scaling is actually useful — you might just need more RAM for a database without wanting to double your CPU count.

---

## Current Discount Codes

The verified recurring discount code for Evoxt right now is **EVOXT595** or **BHW595**. Apply either at checkout for:

- VM-1 and above: **40% recurring discount** (applies every billing cycle, not just the first month)
- The VM-0.5 entry plan at $2.99 is already the lowest-priced entry point and isn't eligible for the percentage discount

So the VM-1 plan ($5.99/mo) drops to roughly $3.59/month permanently. For a plan that includes 2 GB RAM, 20 GB SSD, 1000 GB monthly transfer, and VNC access out of the box, that's a genuinely strong deal.

👉 [Check all current plans and deploy here](https://bit.ly/Evoxt)

---

## Why Evoxt's VNC Feature Makes a Practical Difference

A lot of budget VPS providers technically offer VNC but run the VNC server inside the VM itself. The moment your VM's OS is unreachable, so is VNC. Evoxt's host-node implementation sidesteps this entirely — if the physical server the VM lives on is online, VNC works, regardless of what's happening inside the VM.

For people running production servers without a dedicated ops team watching things 24/7, this is the difference between a 10-minute recovery and an hours-long support ticket. You log in through VNC, fix whatever's broken (re-enable the network adapter, get out of the GRUB rescue shell, re-add the SSH firewall rule), and you're back.

Pair that with Evoxt's automatic weekly offsite backups included on every plan, and the failure recovery story looks pretty reasonable for the price.

---

## Which Plan Should You Start With?

If you're unsure: **VM-1**. It's 2 GB RAM, 1 core at up to 6 GHz, 20 GB SSD, and 1 TB/month transfer. Use code EVOXT595 to bring it down to around $3.59/month. Evoxt also offers a 24-hour money-back window, so it's low-risk to try.

If you're running something heavier (multiple apps, a database, traffic-generating sites): **VM-2** or **VM-3** — both have 4 GB RAM and more transfer. VM-3 adds 4 CPU cores and 3 TB transfer for $14.99/mo before discount.

The 6.0 GHz CPU clock speed is Evoxt's main differentiator. For single-threaded workloads — web servers, bots, lightweight databases — it outperforms providers running at 2-3 GHz even when those providers have more cores on paper. Independent benchmarks from VPSBenchmarks have ranked Evoxt in the top three across multiple years and price brackets.

👉 [Start with a VM-1 or browse all plans](https://bit.ly/Evoxt)

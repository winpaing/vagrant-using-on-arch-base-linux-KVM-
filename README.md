# Vagrant on Arch Linux with KVM 🖥️

KVM machines for Vagrant on Arch Linux — a `Vagrantfile` that runs a CentOS 7
VM through the **libvirt/KVM** provider instead of VirtualBox.

## The machine

| Setting | Value |
|---|---|
| Box | `centos/7` |
| Provider | libvirt (KVM, `qemu:///system`) |
| Storage pool | `test-libvirt` (create it first) |
| Private IP | `10.10.10.11` |
| SSH forward | guest 22 → host `24011` |
| Resources | 1 GB RAM, 1 CPU, no graphics |

## Prerequisites

- Arch Linux with KVM/libvirt running
- Vagrant + `vagrant-libvirt` plugin
- A libvirt storage pool named `test-libvirt`

## Usage

```bash
vagrant up
vagrant ssh test_machine
vagrant halt
```

## Notes

- Synced folder is disabled; SSH key insertion is off (`config.ssh.insert_key = false`).
- This was an early home-lab experiment. My current lab work (Phase 0:
  Ubuntu master + worker on a MacBook Pro) is tracked on my portfolio roadmap:
  https://winpaing.pages.dev/#roadmap

## About me

Linux System Administrator & Cloud Infrastructure Engineer — core banking
(Temenos T24 / Oracle) background, building toward Cloud / DevOps / SRE in Japan.

- Portfolio: https://winpaing.pages.dev
- LinkedIn: https://www.linkedin.com/in/win-paing-soe-b53183100

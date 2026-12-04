# Jekyll Demo Deployment Example

## Quickstart

**Prerequisite:** Ansible (`sudo apt update && sudo apt install ansible-core`)

Deploy to the local machine:
```
ansible-playbook playbook.yaml -i inventory_localhost.ini
```

Deploy to a remote VM (fill in host, port and user from the SSH command shown in SimpleVM):
```
cp inventory.example.ini inventory.ini
ansible-playbook playbook.yaml -i inventory.ini
```

Set the subpath manually (see [Subpath](#subpath)):
```
ansible-playbook playbook.yaml -i inventory.ini -e "location_url=jekyll_300"
```

---

This repository contains two main parts:

- a **Jekyll application** located in the `app/` directory
- an **Ansible playbook** used to deploy that application to a virtual machine

The purpose of this repository is to provide a simple example of how a **Jekyll app** can be deployed automatically to a newly created instance.

After a new VM has been created, the included Ansible playbook can be used to:

- install the required software
- build the static webpages
- serve them with Nginx on port `3838` under a subpath (configurable via `app_port`)

This makes it possible to quickly provision a fresh machine and make the example application available.

## How it Works

The deployment process is straightforward:
1. Create a new instance in SimpleVM.
2. Connect to your VM with the given ssh command.
3. Run the ansible playbook.
4. Access the web site!

Once deployed, the application can be accessed through the corresponding link provided in **SimpleVM**, for example through the **Web Service** section.

## Subpath

The app is served under a subpath. The playbook reads it automatically from the SimpleVM metadata (`location_url` in `/etc/simplevm/metadata.json`), if the metadata propagation is active.

If no subpath is available, the playbook fails. In that case pass `location_url` via `-e` as shown in the [Quickstart](#quickstart). Passing it via `-e` also overrides the metadata.

## Notes

This repository is intended as a minimal demonstration example for automated deployment of an application in a VM-based environment.

It can be used as a starting point for testing, teaching, or extending similar deployment workflows in SimpleVM.

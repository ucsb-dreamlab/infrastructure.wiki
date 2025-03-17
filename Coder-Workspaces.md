Coder workspaces are virtual machines (VMs) running a Linux-based operating system on computing infrastructure provided by the [College of Letters and Science IT](https://www.lsit.ucsb.edu/). Anyone with an active UCSB Net ID may create a workspace.

## Creating a Workspace

- Visit https://coder.dreamlab.ucsb.edu. 
- Log in using UCSB single sign-on (via Google).
- After logging in, you should see a button to create a workspace. 
- Give your workspace a name, review the polices, and click "Create"
- It may take a few minutes to build the machine. 

![Coder Workspace Page](https://github.com/user-attachments/assets/ee6e620e-81a1-40cb-bde2-46ee85b24d69)


## Integrating with GitHub/GitLab

Your coder workspace is automatically configured with an ssh public key. Once you've logged in, you'll find the public key in your account settings, under [SSH Keys](https://coder.dreamlab.ucsb.edu/settings/ssh-keys). You can use the public key to authenticate with git-based services like GitHub and GitLab. 

## Special Use Cases

### Connecting Your Workspace to the Library VPN

> [!NOTE] 
> These instructions are for connecting to the *Library VPN*, used by library staff.

1. Login to the VPN portal (https://vpn.library.ucsb.edu) using your library account.
2. Near the bottom of the page, download the VPN connection profile. It's a file called `client.ovpn`.
3. Upload the `client.ovpn` file to your workspace. You can use the File Browser tool to do that.
4. Install the VPN client on the Workspace virtual machine: run the following commands in the terminal.

```sh
sudo apt install -y apt-transport-https curl
sudo mkdir -p /etc/apt/keyrings
sudo sh -c 'curl -sSfL https://packages.openvpn.net/packages-repo.gpg >/etc/apt/keyrings/openvpn.asc'
sudo sh -c 'echo "deb [signed-by=/etc/apt/keyrings/openvpn.asc] https://packages.openvpn.net/openvpn3/debian noble main" >>/etc/apt/sources.list.d/openvpn3.list'
sudo apt update
sudo apt install -y openvpn3
```

5. With `openvpn3` installed, you can import the previously uploaded connection profile.

```sh
openvpn3 config-import --config $client.ovpn
```

6. Start a VPN session with the following command. You will bve prompted to enter your library account credentials.

```
# start a vpn session
openvpn3 session-start --config client.ovpn

# disconnect the session
openvpn3 session-manage --disconnect --config client.ovpn
```

> [!WARNING]
> DNS name resolution seems to be broken after disconnecting. I got it working again with `sudo systemctl restart systemd-resolved`

## Administering The Service

The service is administered primarily by Seth Erickson, in the library. Members of LSIT also have admin privileges, allowing them to manage users and workspace templates. 

### Messaging Users

Currently, the easiest way to communicate with users is by generating a list of contacts and sending an email (with user addresses BCCed). Fortunately, the coder CLI makes it easy to generate a list of all users. If you have user admin privileges, you can:

```sh
# authenticate with the service:
coder login coder.dreamlab.ucsb.edu

# list emails
coder users list --column email
```

You can run these commands from a coder workspace to avoid installing the cli on your personal computer!

Here is an email template:

> Hello!
> You're receiving this email because you've logged in to the Dreamlab Coder workspace (https://coder.dreamlab.ucsb.edu/). 
> ...
> Please let me know if you have any questions or feedback. If you'd like to be more involved in this project you can [submit issues](https://github.com/ucsb-dreamlab/infrastructure/issues) on the GitHub repo, or suggest improvements to [the wiki](https://github.com/ucsb-dreamlab/infrastructure/wiki/Coder-Workspaces-Overview). This is very much work in progress!
> Thanks!
> Seth
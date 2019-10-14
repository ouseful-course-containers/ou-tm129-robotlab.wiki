
Experiments in running TM129 `Robotlab.exe` and `Neural.exe` applications under `wine` in various virtualised settings.

- *XPRA*: view the applications via a browser using an HTML rendered remote desktop;
- *noVNC*: view the applications via a browser using an HTML rendered remote desktop;
- *RDP*: view the applications via a remote desktop displayed using an RDP client such as the cross-platform [Windows RDP client](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-clients);
- *Virtualbox*: view the applications using Virtualbox and the Virtualbox desktop GUI.

The *XPRA*, *noVNC* and *RDP* solutions require using Docker.

Build files / scripts / Dockerfiles etc are available in the various branches of this repo.


### Issues

The builds are all experimental and should be considered as works in progress (*issues and PRs welcome*). Known issues include:

- when running `Robotlab` for the first time, you may be prompted *four times* to install various `wine` extensions. Accept each one (requires an internet connection).
- desktop icons / shortcuts are missing;
- the applications should be in a more traditional place (not `/opt/Apps`);
- file sharing (uploads / downloads) may be tricky, if not impossible;
- there is no auth so services run wide open.

## Running the Docker applications

*Assumes you have a docker service available. See below for some docker installation / hosted docker instructions.*

### XPRA Container

The XPRA container serves the application via an HTML user interface that you can access via a web browser.

The following commands will run a generic desktop, or the applications directly:

```
docker run --name tm129x --shm-size 1g -p 3395:10000 -d ousefuldemos/tm129robotics-xpra-html5
docker run --name tm129x --shm-size 1g -p 3396:10000 -e start=robotlab -d ousefuldemos/tm129robotics-xpra-html5
docker run --name tm129x --shm-size 1g -p 3397:10000 -e start=neural -d ousefuldemos/tm129robotics-xpra-html5
```

Using the above settings, the generic desktop will appear on `localhost:3395` or `IPADDRESS:3395`, Robotlab on `localhost:3396` or `IPADDRESS:3396` and Neural on `localhost:3397` or `IPADDRESS:3397`.

When using the generic desktop, the applications can be found in the directory `/opt/Apps`.

If you are running Docker on Digital Ocean and want to automatically install and run the container via the *User Data* text box, prefix the command with `#!/bin/bash` as in:

```
#!/bin/bash
docker run --name tm129x --shm-size 1g -p 3395:10000 -d ousefuldemos/tm129robotics-xpra-html5
```


### noVNC Container

*This is an old build using a [DIT4C container](https://github.com/dit4c/dockerfile-dit4c-container-x11). It's rather large, and may take up to 5 minutes to download and install...*

To install and run in Docker, run the command:

`docker run --rm -d -p 8085:8080 --name robotlab ousefulcoursecontainers/ou-tm129-robotlab:dit4c`

and then visit the homepage on `localhost:8085`.

If using Digital Ocean *User Data* to seed a droplet with the container, use:

```
#!/bin/bash
docker run --rm -d -p 8085:8080 --name robotlab ousefulcoursecontainers/ou-tm129-robotlab:dit4c
```

View the service in your browser at `IPADDRESS:8085`.

Here's a view of the home page:

<img class="wp-image-17837 aligncenter" src="https://ouseful.files.wordpress.com/2018/04/robotlab_dit4c.png" alt="" width="546" height="337" />

Files can be uploaded to / downloaded from the container using the <em>File Management</em> link:

<img class="wp-image-17836 aligncenter" src="https://ouseful.files.wordpress.com/2018/04/robotlab_dit4c_file.png" alt="" width="511" height="207" />

The <em>Linux Desktop Session</em> link takes you to a Linux desktop. Several tools are available in the toolbar at the top of the desktop, including a terminal and the RobotLab application.

<img class="wp-image-17835 aligncenter" src="https://ouseful.files.wordpress.com/2018/04/robotlab_dit4c_desktop.png" alt="" width="396" height="291" />

Clicking on the RobotLab icon runs it under wine - on first run we seem to get an update message. Maybe I need to run wine as part of the start-up procedure to handle this as part of the build process?

<img class="wp-image-17834 aligncenter" src="https://ouseful.files.wordpress.com/2018/04/robotlab_dit4c_wineupdate.png" alt="" width="331" height="220" />

As well as the RobotLab application, we can run other tools in the RobotLab suite, such as the <em>Neural</em> neural network package:

<img class="wp-image-17833 aligncenter" src="https://ouseful.files.wordpress.com/2018/04/robotlab_dit4c_desktopapps.png" alt="" width="515" height="293" />

Note that I haven't tested the student activities yet - this is still early days in just trying to work out what the tech requirements are and how the workflow / student user experience might play out...

### RDP Container

The RDP container runs an RDP service that you can connect to using an RDP client such as the Windows RDP client ([available for all platforms](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-clients)).


```
docker run --name tm129 --hostname tm129demo --shm-size 1g -p 3391:3389 -d ousefulcoursecontainers/tm129rdp
```

If installing the container automatically into a Digital Ocean container via the *User Data* setting, the command needs to be prefixed with a hashbang (`#!/bin/bash`):
```
#!/bin/bash
docker run --name tm129 --hostname tm129demo --shm-size 1g -p 3391:3389 -d ousefulcoursecontainers/tm129rdp
```

In the RDP client application, create a new connection on port 3391 (or whatever you mapped in the *docker run* command)  as per:

<img class="wp-image-20038 aligncenter" src="https://ouseful.files.wordpress.com/2019/04/rdp-connect.png" alt="" width="424" height="496" />

Login with user: *ubuntu*

The password seems optional but is also: *ubuntu*

If you need to <code>sudo</code> using the terminal on the remote desktop, the password is: *ubuntu*

The `RobotLab` and `Neural` apps are in the <code>/opt/Apps</code> directory.

<img class="wp-image-20037 aligncenter" src="https://ouseful.files.wordpress.com/2019/04/robotlab-desktop-rdo.png" alt="" width="426" height="231" />

## Virtualbox

The Virtualbox virtual machine runs the applications on a Linux desktop via the Virtualbox GUI.

To use the Virtualbox VM:

- [download and install `Virtualbox`](https://www.virtualbox.org/wiki/Downloads) (this will run the virtual machine);
- [download and install `vagrant`](https://www.vagrantup.com/downloads.html) (this application automates the launching and management of virtual machines according to a provided script);
- download [this `Vagrantfile`](https://raw.githubusercontent.com/ouseful-course-containers/ou-tm129-robotlab/vagrant/Vagrantfile.user) and save it with the filename `Vagrantfile` (no suffix);
- in a Windows Command prompt or  Mac / Linux terminal, change directory to the directory containing the `Vagrantfile` and run the command: `vagrant up`
- the virtual machine should start and you should see a Virtualbox GUI running the Linux desktop;
- login as user `vagrant` with password `vagrant`;
- the `RobotLab` and `Neural` apps are in the <code>/opt/Apps</code> directory.

*Windows users: note that Hyper-V needs to be disabled; if you still have trouble, see [here](https://github.com/innovationOUtside/virtually-yOUrs/wiki/Getting-Virtualisation-Working-on-Windows).*


## Using Docker Locally

Install docker on your own computer:

- [Windows 10 64-bit: Pro, Enterprise, or Education](https://docs.docker.com/docker-for-windows/install/) [preferred]
- [Windows 7 / 8 / 10](https://docs.docker.com/toolbox/toolbox_install_windows/) [Docker Toolbox - uses Virtualbox]
- [Mac 10.12 or newer](https://docs.docker.com/docker-for-mac/install/)
- [Chromebook](https://techanarchy.net/blog/dev-tools-on-a-chromebook)

## Using Docker on a Remote Host

Docker services are available on a wide variety of remote hosts.

### Using Docker on Digital Ocean

#### Step 1 (you only need to do this once)

Get a Digital Ocean account.

A downside of this is that you probably have to give you credit card details to get an account. The upside is that [this link](https://m.do.co/c/0dc8918c828f) should get you $50 free credit to spend over 30 days.

*At this point, I realise many people won't get past this step... If you're in HE, your institution should really be able to give you access to online servers that can spin up as required. If they don't, hassle the Library, because __they__ should be providing you access to this sort of environment if your department can't or won't.*

#### Step 2

Select your own Docker server environment type. Digital Ocean calls servers *droplets* and the *Docker server* can be found in the marketplace:

<img class="wp-image-19773 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou.png" alt="" width="511" height="377" />

#### Step 3

Select the server size. Some applications require grunt, but for now let's be a cheapskate with something that approximates an OU min spec machine.

<img class="wp-image-19772 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou2.png" alt="" width="468" height="226" />

#### Step 4

Select where in the world you want your server to start up.

<img class="wp-image-19771 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou3.png" alt="" width="514" height="203" />

#### Step 5

We can tell our server to automatically download and run a specific container (the screenshot below shows a generic example; use the *User Data* code provided elsewhere in the instructions to install and run a specific container):

<img class="wp-image-19767 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou4.png" alt="" width="535" height="116" />


#### Step 6

Optionally set a server name and then *create* your server:

<img class="wp-image-19770 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou5.png" alt="" width="500" height="236" />

#### Step 7

Wait for the server to boot...

<img class="wp-image-19769 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_psychemedia_project.png" alt="" width="492" height="205" />

When the *server* is launched, you should see a public IP address for it that you can copy if you hover your mouse cursor over it...

<img class="wp-image-19768 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou6.png" alt="" width="426" height="110" />

It's probably not quite ready to use yet, though... It will need a minute or two to download the Docker container we told it to start up with...

#### Step 8

In your browser, paste in the server IP address and any required port number if the service is running on a particular port. If you don't get a response, it's still sorting its bits out. Refresh the browser page every so often if the page load appears to stop.

After a minute or two, you should see your service.

#### Step 9

Play with your application...

#### Step 10

When you're done playing, you can delete the kill the server / droplet so you don't keep paying for it (it's metered by the hour or part thereof).

<img class="wp-image-19765 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou8.png" alt="" width="478" height="293" />

You'll lose everything inside the server, so the confirmation prompt is in your own best interest...

<img class="wp-image-19764 aligncenter" src="https://ouseful.files.wordpress.com/2019/03/digitalocean_-_create_droplets-ou9.png" alt="" width="400" height="318" />

And that's it...

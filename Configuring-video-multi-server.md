Welcome to the configuration guide to our multi server version.

This guide is strongly based in this documents 

https://code.google.com/p/bigbluebutton/wiki/InstallationUbuntu
https://code.google.com/p/bigbluebutton/wiki/Developing

First thing you need to rest assured is that your machine matches this requirements:

64-bits processor machine 
4 GB of memory (8 GB is better)
Quad-core 2.6 GHZ CPU (or faster)
Ports 80, 1935, 9123 accessible
Port 80 is not used by another application
500G of free disk space (or more) for recordings
100 Mbits/sec bandwidth (upstream and downstream)

For our purposes, we will use Linux Containers (lxc) instead of any sort of virtual machine.

https://linuxcontainers.org/

You do not need any special version of Ubuntu, only it must be a 64 bit version. This guide was created and tested with ubuntu 12.04.4 LTS (Precise Pangolin)

First thing you need to do is opening a terminal window and install linux containers using the following command:

`sudo apt-get install lxc`

BigBlueButton uses exclusivelly the ubuntu server 10.04 (Lucid Lynx) so, we will create two or more containers (in fact we will create one and clone it more ahead to spare us from repeating steps without necessity) with this command:

`sudo lxc-create -t ubuntu -n CNBBB1 -- -r lucid`

The command creates a container named CNBBB1

Now we enter this container with the command:

`sudo lxc-start -n CNBBB1`

It will prompt username and password, by default, lxc creates both ubuntu, and we will not change this.

The first thing we do is discover the IP of the machine using ifconfig:

`ifconfig`

It will return something like 10.0.3.xxx.

Since there is a problem with terminal window when using lxc when typing commands that exceeds one line we prefer to open a new terminal window (Shift+Ctrl+T open a new tab, if you prefer) and access the container by SSH with this command:

`ssh ubuntu@10.0.3.xxx`

Where xxx is the sufix you recieved in the previous ifconfig command.

Now we follow this guide:

https://code.google.com/p/bigbluebutton/wiki/InstallationUbuntu

You can also put this in a shell script file called installbbb.sh

`set -x`

`sudo apt-get -y install language-pack-en`

`sudo update-locale LANG=en_US.UTF-8`

`sudo apt-get -y install git-core ant openjdk-6-jdk `

`sudo apt-get -y install wget`

`sudo apt-get -y install ant`

`sudo apt-get -y install maven2`

`sudo apt-get -y install unzip`

`wget http://ubuntu.bigbluebutton.org/bigbluebutton.asc -O- | sudo apt-key add -`
`echo "deb http://ubuntu.bigbluebutton.org/lucid_dev_081/ bigbluebutton-lucid main" | sudo tee /etc/apt/sources.list.d/bigbluebutton.list`

`echo "deb http://us.archive.ubuntu.com/ubuntu/ lucid multiverse" | sudo tee -a /etc/apt/sources.list`

`sudo apt-get -y update`

`sudo apt-get dist-upgrade`

`wget http://bigbluebutton.googlecode.com/files/openoffice.org_1.0.4_all.deb`

`sudo dpkg -i openoffice.org_1.0.4_all.deb`

`sudo apt-get -y install python-software-properties`

`sudo apt-add-repository ppa:libreoffice/libreoffice-4-0`

`sudo apt-get -y update`

`sudo apt-get -y install libreoffice-common`

`sudo apt-get -y install libreoffice`

`wget https://bigbluebutton.googlecode.com/files/ruby1.9.2_1.9.2-p290-1_amd64.deb`

`sudo dpkg -i ruby1.9.2_1.9.2-p290-1_amd64.deb`

`sudo apt-get -y install -f`

`sudo update-alternatives --install /usr/bin/ruby ruby /usr/bin/ruby1.9.2 500 \`

                         `--slave /usr/bin/ri ri /usr/bin/ri1.9.2 \`

                         `--slave /usr/bin/irb irb /usr/bin/irb1.9.2 \`

                         `--slave /usr/bin/erb erb /usr/bin/erb1.9.2 \`

                         `--slave /usr/bin/rdoc rdoc /usr/bin/rdoc1.9.2`

`sudo update-alternatives --install /usr/bin/gem gem /usr/bin/gem1.9.2 500`

`sudo gem install hello`

`echo "`

`sudo apt-get -y install build-essential git-core checkinstall yasm texi2html libvorbis-dev libx11-dev libxfixes-dev zlib1g-dev pkg-config`

`LIBVPX_VERSION=1.2.0`

`FFMPEG_VERSION=2.0.1`

`if [ ! -d \"/usr/local/src/libvpx-\${LIBVPX_VERSION}\" ]; then`

  `cd /usr/local/src`

  `sudo git clone http://git.chromium.org/webm/libvpx.git \"libvpx-\${LIBVPX_VERSION}\"`

  `cd \"libvpx-\${LIBVPX_VERSION}\"`

  `sudo git checkout \"v\${LIBVPX_VERSION}\"`

  `sudo ./configure`

  `sudo make`

  `sudo checkinstall --pkgname=libvpx --pkgversion=\"\${LIBVPX_VERSION}\" --backup=no --deldoc=yes --default`

`fi`

`if [ ! -d \"/usr/local/src/ffmpeg-\${FFMPEG_VERSION}\" ]; then`

  `cd /usr/local/src`

  `sudo wget \"http://ffmpeg.org/releases/ffmpeg-\${FFMPEG_VERSION}.tar.bz2\"`

  `sudo tar -xjf \"ffmpeg-\${FFMPEG_VERSION}.tar.bz2\"`

  `cd \"ffmpeg-\${FFMPEG_VERSION}\"`

  `sudo ./configure --enable-version3 --enable-postproc --enable-libvorbis --enable-libvpx`

  `sudo make`

  `sudo checkinstall --pkgname=ffmpeg --pkgversion=\"5:\${FFMPEG_VERSION}\" --backup=no --deldoc=yes --default`

`fi`

`" > install-ffmpeg.sh `

`chmod +x install-ffmpeg.sh`

`./install-ffmpeg.sh`

`sudo apt-get -y install bigbluebutton`

`sudo apt-get -y install bbb-demo`

`sudo bbb-conf --clean`

`sudo bbb-conf --check`

Then change permissions and run:

`chmod 777 installbbb.sh`

`./installbbb.sh`

When it is done lets jump to the setup environment, which is based in the following document with some modifications.

https://code.google.com/p/bigbluebutton/wiki/Developing

The modification is instead of cloning the BigBlueButton we will use our branch multivideo of mconf.

`git clone -b multivideo https://git@github.com/username/https://github.com/mconf/bigbluebutton.git`

You can also put this in a shell script file called setupbbb.sh

`set -x`
`mkdir -p ~/dev/tools`
`cd ~/dev/tools`
`wget http://bigbluebutton.googlecode.com/files/gradle-0.8.tar.gz`
`tar xvfz gradle-0.8.tar.gz`
`wget http://bigbluebutton.googlecode.com/files/groovy-1.6.5.tar.gz`
`tar xvfz groovy-1.6.5.tar.gz`
`wget https://bigbluebutton.googlecode.com/files/grails-1.3.9.tar.gz`
`tar xvfz grails-1.3.9.tar.gz`
`wget http://fpdownload.adobe.com/pub/flex/sdk/builds/flex4.5/flex_sdk_4.5.0.20967_mpl.zip`
`mkdir -p ~/dev/tools/flex-4.5.0.20967`
`unzip flex_sdk_4.5.0.20967_mpl.zip -d flex-4.5.0.20967`
`sudo find ~/dev/tools/flex-4.5.0.20967 -type d -exec chmod o+rx '{}' \;`
`chmod 755 ~/dev/tools/flex-4.5.0.20967/bin/*`
`sudo chmod -R +r ~/dev/tools/flex-4.5.0.20967`
`ln -s ~/dev/tools/flex-4.5.0.20967 ~/dev/tools/flex`
`mkdir -p flex-4.5.0.20967/frameworks/libs/player/11.2`
`cd flex-4.5.0.20967/frameworks/libs/player/11.2`
`wget http://download.macromedia.com/get/flashplayer/updaters/11/playerglobal11_2.swc`
`mv -f playerglobal11_2.swc playerglobal.swc`
`echo "`

`export GROOVY_HOME=\$HOME/dev/tools/groovy-1.6.5`
`export PATH=\$PATH:\$GROOVY_HOME/bin`

`export GRAILS_HOME=\$HOME/dev/tools/grails-1.3.9`
`export PATH=\$PATH:\$GRAILS_HOME/bin`

`export FLEX_HOME=\$HOME/dev/tools/flex`
`export PATH=\$PATH:\$FLEX_HOME/bin`

`export GRADLE_HOME=\$HOME/dev/tools/gradle-0.8`
`export PATH=\$PATH:\$GRADLE_HOME/bin`

`export JAVA_HOME=/usr/lib/jvm/java-6-openjdk`
`export ANT_OPTS=\"-Xmx512m -XX:MaxPermSize=512m\"`
`" >> ~/.profile`
`source ~/.profile`
`sudo apt-get -y update`
`sudo apt-get dist-upgrade`
`cd ~/dev`
`git clone -b multivideo https://git@github.com/username/https://github.com/mconf/bigbluebutton.git`
`cd ~/dev/bigbluebutton`
`cp bigbluebutton-client/resources/config.xml.template bigbluebutton-client/src/conf/config.xml`
`MACHINE_IP="$(ifconfig | grep -A 1 'eth0' | tail -1 | cut -d ':' -f 2 | cut -d ' ' -f 1)"`
`sed -i s/HOST/$MACHINE_IP/g bigbluebutton-client/src/conf/config.xml`
`echo "`
`location /client/BigBlueButton.html {`
`root /home/ubuntu/dev/bigbluebutton/bigbluebutton-client;`
`index index.html index.htm;`
`expires 1m;`
`}`

`# BigBlueButton Flash client.`
`location /client {`
`root /home/ubuntu/dev/bigbluebutton/bigbluebutton-client;`
`index index.html index.htm;`
`}`
`" | sudo tee /etc/bigbluebutton/nginx/client_dev `
`ls -al /etc/bigbluebutton/nginx/client.nginx`
`sudo ln -f -s /etc/bigbluebutton/nginx/client_dev /etc/bigbluebutton/nginx/client.nginx`
`ls -al /etc/bigbluebutton/nginx/client.nginx`
`sudo service nginx restart`
`cd ~/dev/bigbluebutton/bigbluebutton-client`
`ant locales`
`ant`
`sudo bbb-conf --clean`

Then change permissions and run:

`chmod 777 setupbbb.sh`
`./setupbbb.sh`

If all is correct we have a BigBlueButton server with a development environment.

Now we close the container, for that we logout the ssh window:

`logout`

And then we finally close the container:

`sudo lxc-stop -n CNBBB1`

Let's now create some clones of this containers:

`sudo lxc-clone -o CNBBB1 -n CNBBB2`

It may take a while.
Log in the clone

`sudo lxc-start -n CNBBB2`

We must adjust the setup with the new clone IP.

`ifconfig`

Then we use:

`sudo bbb-conf --setip 10.0.3.yyy`

Finally build the client

`cd ~/dev/bigbluebutton/bigbluebutton-client`
`ant locales`
`ant`
`sudo bbb-conf --clean`


##
Falta o build do bbb-video

e rodar













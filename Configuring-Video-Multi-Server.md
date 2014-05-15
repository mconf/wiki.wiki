Welcome to the configuration guide to our Video Multi Server version of BigBlueButton.

This guide is strongly based in this documents 

https://code.google.com/p/bigbluebutton/wiki/InstallationUbuntu
https://code.google.com/p/bigbluebutton/wiki/Developing


## Before you begin


First thing you need to rest assured is that your machine matches this requirements:

64-bits processor machine.

4 GB of memory (8 GB is better).

Quad-core 2.6 GHZ CPU (or faster).

Ports 80, 1935, 9123 accessible.

Port 80 is not used by another application.

500G of free disk space (or more) for recordings.

100 Mbits/sec bandwidth (upstream and downstream).


## Setting up Linux Containers


For our purposes, we will use Linux Containers (lxc) instead of any sort of virtual machine.

For more information about it go to:
https://linuxcontainers.org/

You do not need any special version of Ubuntu, only it must be a 64 bit version. This guide was created and tested with ubuntu 12.04.4 LTS (Precise Pangolin)

First thing you need to do is opening a terminal window and install linux containers using the following command:

```bash
sudo apt-get install lxc
```

BigBlueButton uses exclusivelly the ubuntu server 10.04 (Lucid Lynx) so, we will create two or more containers (in fact we will create one and clone it more ahead to spare us from repeating steps without necessity) with this command:

```bash
sudo lxc-create -t ubuntu -n CNBBB1 -- -r lucid
```

The command creates a container named CNBBB1

Now we enter this container with the command:

```bash
sudo lxc-start -n CNBBB1
```

It will prompt username and password, by default, lxc creates both ubuntu, and we will not change this.

The first thing we do is discover the IP of the machine using ifconfig:

```bash
ifconfig
```

It will return something like 10.0.3.xxx.

Since there is a problem with terminal window when using lxc when typing commands that exceeds one line we prefer to open a new terminal window (Shift+Ctrl+T open a new tab, if you prefer) and access the container by SSH with this command:

```bash
ssh ubuntu@10.0.3.xxx
```
Where xxx is the sufix you recieved in the previous ifconfig command.


## Installing BigBlueButton


Now we follow this guide:

https://code.google.com/p/bigbluebutton/wiki/InstallationUbuntu

You can also put this in a shell script file called installbbb.sh

```bash
set -x
sudo apt-get -y install language-pack-en
sudo update-locale LANG=en_US.UTF-8
sudo apt-get -y install git-core ant openjdk-6-jdk 
sudo apt-get -y install wget
sudo apt-get -y install ant
sudo apt-get -y install maven2
sudo apt-get -y install unzip
wget http://ubuntu.bigbluebutton.org/bigbluebutton.asc -O- | sudo apt-key add -
echo "deb http://ubuntu.bigbluebutton.org/lucid_dev_081/ bigbluebutton-lucid main" | sudo tee /etc/apt/sources.list.d/bigbluebutton.list
echo "deb http://us.archive.ubuntu.com/ubuntu/ lucid multiverse" | sudo tee -a /etc/apt/sources.list
sudo apt-get -y update
sudo apt-get dist-upgrade
wget http://bigbluebutton.googlecode.com/files/openoffice.org_1.0.4_all.deb
sudo dpkg -i openoffice.org_1.0.4_all.deb
sudo apt-get -y install python-software-properties
sudo apt-add-repository ppa:libreoffice/libreoffice-4-0
sudo apt-get -y update
sudo apt-get -y install libreoffice-common
sudo apt-get -y install libreoffice
wget https://bigbluebutton.googlecode.com/files/ruby1.9.2_1.9.2-p290-1_amd64.deb
sudo dpkg -i ruby1.9.2_1.9.2-p290-1_amd64.deb
sudo apt-get -y install -f
sudo update-alternatives --install /usr/bin/ruby ruby /usr/bin/ruby1.9.2 500 \
                         --slave /usr/bin/ri ri /usr/bin/ri1.9.2 \
                         --slave /usr/bin/irb irb /usr/bin/irb1.9.2 \
                         --slave /usr/bin/erb erb /usr/bin/erb1.9.2 \
                         --slave /usr/bin/rdoc rdoc /usr/bin/rdoc1.9.2
sudo update-alternatives --install /usr/bin/gem gem /usr/bin/gem1.9.2 500
sudo gem install hello
echo "
sudo apt-get -y install build-essential git-core checkinstall yasm texi2html libvorbis-dev libx11-dev libxfixes-dev zlib1g-dev pkg-config

LIBVPX_VERSION=1.2.0
FFMPEG_VERSION=2.0.1

if [ ! -d \"/usr/local/src/libvpx-\${LIBVPX_VERSION}\" ]; then
  cd /usr/local/src
  sudo git clone http://git.chromium.org/webm/libvpx.git \"libvpx-\${LIBVPX_VERSION}\"
  cd \"libvpx-\${LIBVPX_VERSION}\"
  sudo git checkout \"v\${LIBVPX_VERSION}\"
  sudo ./configure
  sudo make
  sudo checkinstall --pkgname=libvpx --pkgversion=\"\${LIBVPX_VERSION}\" --backup=no --deldoc=yes --default
fi

if [ ! -d \"/usr/local/src/ffmpeg-\${FFMPEG_VERSION}\" ]; then
  cd /usr/local/src
  sudo wget \"http://ffmpeg.org/releases/ffmpeg-\${FFMPEG_VERSION}.tar.bz2\"
  sudo tar -xjf \"ffmpeg-\${FFMPEG_VERSION}.tar.bz2\"
  cd \"ffmpeg-\${FFMPEG_VERSION}\"
  sudo ./configure --enable-version3 --enable-postproc --enable-libvorbis --enable-libvpx
  sudo make
  sudo checkinstall --pkgname=ffmpeg --pkgversion=\"5:\${FFMPEG_VERSION}\" --backup=no --deldoc=yes --default
fi
" > install-ffmpeg.sh 
chmod +x install-ffmpeg.sh
./install-ffmpeg.sh
sudo apt-get -y install bigbluebutton
sudo apt-get -y install bbb-demo
sudo bbb-conf --clean
sudo bbb-conf --check
```
Then change permissions and run:

```bash
chmod 777 installbbb.sh
./installbbb.sh
```


## Setup Development Environment 


When it is done lets jump to the setup environment, which is based in the following document with some modifications.

https://code.google.com/p/bigbluebutton/wiki/Developing

The modification is instead of cloning the BigBlueButton we will use our branch multivideo of Mconf.

```bash
git clone -b multivideo https://github.com/mconf/bigbluebutton.git
```

You can also put this in a shell script file called setupbbb.sh.

```bash
set -x
mkdir -p ~/dev/tools
cd ~/dev/tools
wget http://bigbluebutton.googlecode.com/files/gradle-0.8.tar.gz
tar xvfz gradle-0.8.tar.gz
wget http://bigbluebutton.googlecode.com/files/groovy-1.6.5.tar.gz
tar xvfz groovy-1.6.5.tar.gz
wget https://bigbluebutton.googlecode.com/files/grails-1.3.9.tar.gz
tar xvfz grails-1.3.9.tar.gz
wget http://fpdownload.adobe.com/pub/flex/sdk/builds/flex4.5/flex_sdk_4.5.0.20967_mpl.zip
mkdir -p ~/dev/tools/flex-4.5.0.20967
unzip flex_sdk_4.5.0.20967_mpl.zip -d flex-4.5.0.20967
sudo find ~/dev/tools/flex-4.5.0.20967 -type d -exec chmod o+rx '{}' \;
chmod 755 ~/dev/tools/flex-4.5.0.20967/bin/*
sudo chmod -R +r ~/dev/tools/flex-4.5.0.20967
ln -s ~/dev/tools/flex-4.5.0.20967 ~/dev/tools/flex
mkdir -p flex-4.5.0.20967/frameworks/libs/player/11.2
cd flex-4.5.0.20967/frameworks/libs/player/11.2
wget http://download.macromedia.com/get/flashplayer/updaters/11/playerglobal11_2.swc
mv -f playerglobal11_2.swc playerglobal.swc
echo "

export GROOVY_HOME=\$HOME/dev/tools/groovy-1.6.5
export PATH=\$PATH:\$GROOVY_HOME/bin

export GRAILS_HOME=\$HOME/dev/tools/grails-1.3.9
export PATH=\$PATH:\$GRAILS_HOME/bin

export FLEX_HOME=\$HOME/dev/tools/flex
export PATH=\$PATH:\$FLEX_HOME/bin

export GRADLE_HOME=\$HOME/dev/tools/gradle-0.8
export PATH=\$PATH:\$GRADLE_HOME/bin

export JAVA_HOME=/usr/lib/jvm/java-6-openjdk
export ANT_OPTS=\"-Xmx512m -XX:MaxPermSize=512m\"
" >> ~/.profile
source ~/.profile
sudo apt-get -y update
sudo apt-get dist-upgrade
cd ~/dev
git clone -b multivideo https://git@github.com/username/https://github.com/mconf/bigbluebutton.git
cd ~/dev/bigbluebutton
cp bigbluebutton-client/resources/config.xml.template bigbluebutton-client/src/conf/config.xml
MACHINE_IP="$(ifconfig | grep -A 1 'eth0' | tail -1 | cut -d ':' -f 2 | cut -d ' ' -f 1)"
sed -i s/HOST/$MACHINE_IP/g bigbluebutton-client/src/conf/config.xml
echo "
location /client/BigBlueButton.html {
root /home/ubuntu/dev/bigbluebutton/bigbluebutton-client;
index index.html index.htm;
expires 1m;
}

# BigBlueButton Flash client.
location /client {
root /home/ubuntu/dev/bigbluebutton/bigbluebutton-client;
index index.html index.htm;
}
" | sudo tee /etc/bigbluebutton/nginx/client_dev 
ls -al /etc/bigbluebutton/nginx/client.nginx
sudo ln -f -s /etc/bigbluebutton/nginx/client_dev /etc/bigbluebutton/nginx/client.nginx
ls -al /etc/bigbluebutton/nginx/client.nginx
sudo service nginx restart
cd ~/dev/bigbluebutton/bigbluebutton-client
ant locales
ant
sudo bbb-conf --clean
```

Then change permissions and run:

```bash
chmod 777 setupbbb.sh
./setupbbb.sh
```
If all is correct we have a BigBlueButton server with a development environment.


## Installing Customized Red5 Client and Red5 Server


Go to home folder and download jajar, to make a build custom distribution:

```bash
cd ~
wget https://jarjar.googlecode.com/files/jarjar-1.4.jar
```

You can learn more about jarjar on:
https://code.google.com/p/jarjar/

Create a rules file to make a with Mconf's libs:

```bash
echo "
rule org.red5.server.** com.mconf.red5.server.@1
rule org.red5.spring.** com.mconf.red5.spring.@1
rule org.red5.logging.** com.mconf.red5.logging.@1
rule org.red5.classloading.** com.mconf.red5.classloading.@1
rule org.red5.client.** com.mconf.red5.client.@1
rule org.red5.proxy.** com.mconf.red5.proxy.@1
" > rules.txt 
```

Now we go to dev folder to clone Red5 Cliente source code.

```bash
cd ~/dev
git clone https://github.com/Red5/red5-client.git
cd red5-client
```

The commit version we are using is: **_ad98b0b681_**

Modify this line of pom.xml file from:

\<version>1.0.2\</version>

to:

\<version>1.0.2-RC2\</version>


You can now build Red5 Client using the following commands:

```bash
mvn clean
mvn -Dmaven.test.skip=true -Dclassifier=bootstrap install
mvn dependency:copy-dependencies
mvn -Dmaven.test.skip=true -Dclassifier=bootstrap package
```

Go to target folder and run jarjar to create a custom build:

```bash
cd target
java -jar ~/jarjar-1.4.jar process ~/rules.txt red5-client-1.0.2-RC2.jar red5-client-1.0.2-RC2-MOD.jar 
```

Now copy this bbb-video folder

```bash
cp red5-client-1.0.2-RC2-MOD.jar ~/dev/bigbluebutton/bbb-video/lib
```

Then we make the same thing with Red5 Server:

```bash
cd ~/dev
git clone https://github.com/Red5/red5-server.git
cd red5-server
```

modify this line of pom.xml file from:

\<version>1.0.3-SNAPSHOT\</version>

to:

\<version>1.0.2-RELEASE\</version>

The commit version we are using is: **_82c2b69f67_**

You can now build Red5 Server using the following commands:

```bash
mvn clean
mvn -Dmaven.test.skip=true -Dclassifier=bootstrap install
mvn dependency:copy-dependencies
mvn -Dmaven.test.skip=true -Dclassifier=bootstrap package
```

Go to target folder and run jarjar to create a custom build:

```bash
cd target
java -jar ~/jarjar-1.4.jar process ~/rules.txt red5-server-1.0.2-RELEASE.jar red5-server-1.0.2-RELEASE-MOD.jar
```
Now copy this bbb-video folder

```bash
cp red5-server-1.0.2-RELEASE-MOD.jar ~/dev/bigbluebutton/bbb-video/lib
```

Now we built the bbb-video component which containt the modifications for the multi server video works.

```bash
sudo service red5 stop
sudo chmod -R 777 /usr/share/red5/webapps
cd /home/ubuntu/dev/bigbluebutton/bbb-video/
gradle resolveDeps
gradle clean war deploy
```

Now we close the container, for that we logout the ssh window:

```bash
logout
```


## Clonning Containers


And then we finally close the container running this commando from the host machine:

```bash
sudo lxc-stop -n CNBBB1
```

Let's now create some clones of this containers:

```bash
sudo lxc-clone -o CNBBB1 -n CNBBB2
```

It may take a while.
Log in the new clone

```bash
sudo lxc-start -n CNBBB2
```

We must adjust the setup with the new clone IP.

```bash
ifconfig
```

Then we use:

```bash
sudo bbb-conf --setip 10.0.3.yyy
```

Finally build the client

```bash
cd ~/dev/bigbluebutton/bigbluebutton-client`
ant locales
ant
sudo bbb-conf --clean
```

Repeat this process for as many clones you want to create.


## Running Multiple Servers for Testing


Now we can run our multi server version of BigBlueButton.

In this demonstration we will use three BigBlueButton servers

First open three terminal windows, then we start each one of them:

```bash
sudo lxc-start -n CNBBB1
sudo lxc-start -n CNBBB2
sudo lxc-start -n CNBBB3
```

Now, with your browser, just open a session in the address of one of them to start a session. You just need to enter as URL the IP address of the machine where you want the session, then just go joining the same session with other machines. The Load Balancer should do the job of distributing the video connections among the servers.

We can also to run the debug on one of them.

```bash
sudo chmod -R 777 /usr/share/red5/webapps
cd /usr/share/red5
sudo -u red5 ./red5-shutdown.sh
sudo -u red5 ./red5.sh | tee /home/ubuntu/log.txt
```

This command besides run BigBlueButton servers still creates a log file in the home folder to analize the results.
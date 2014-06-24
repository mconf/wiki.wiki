Welcome to the configuration guide to our Video Multi Server version of BigBlueButton.


## Installing Customized Red5 Client and Red5 Server

First we clone the BigBlueButton Mconf’s fork multivideo branch.

```bash
cd ~/dev
git clone -b multivideo https://github.com/mconf/bigbluebutton.git
```

If you already have the source cloned, you can move to the branch:

```bash
cd ~/dev/bigbluebutton
git checkout multivideo
```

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

\<version>1.0.2-M2\</version>

to:

\<version>1.0.2-RC4\</version>

The commit version we are using is: **_16162e821b_**

You can now build Red5 Server using the following commands:

```bash
mvn clean
mvn -Dmaven.test.skip=true install
mvn dependency:copy-dependencies
mvn -Dmaven.test.skip=true -Dmaven.buildNumber.doUpdate=false package
```

Go to target folder and run jarjar to create a custom build:

```bash
cd target
java -jar ~/jarjar-1.4.jar process ~/rules.txt red5-server-1.0.2-RC4.jar red5-server-1.0.2-RC4-MOD.jar
```
Now copy this bbb-video folder

```bash
cp red5-server-1.0.2-RC4-MOD.jar ~/dev/bigbluebutton/bbb-video/lib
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

It's also necessary to change some IP references to make the client to work:

```bash
cd ~/dev/bigbluebutton/bigbluebutton-client
grep -rl "10.0.3.OLD" * | xargs sed -i 's/10.0.3.OLD/10.0.3.NEW/g'
```

Finally build the client:

```bash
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
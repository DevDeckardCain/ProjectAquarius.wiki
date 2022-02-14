To run Project Aquarius, you have to different options. The first option will allow you to run the system on a single machine. The second option allows you to break out each component to different machines for running at scale.

# Windows
First install the Java Development Kit (JDK) from: [Oracle JDK 17](https://download.oracle.com/java/17/latest/jdk-17_windows-x64_bin.msi)

Then you will need to install Maven. This process is more complicated.

1. Download the ZIP archive file from: [Apache Maven](https://dlcdn.apache.org/maven/maven-3/3.8.4/binaries/apache-maven-3.8.4-bin.zip)
2. Extract the ZIP archive as a single folder. I usually place my folder in C:/progs (where I keep all of my programs that have environment variables set for them).
3. Now we need to set an environment variable. This tells the computer that there are programs in that directory that we want to run from the command line. To do this, follow [this tutorial](https://www.architectryan.com/2018/08/31/how-to-change-environment-variables-on-windows-10/) when you click edit, paste in the directory path containing maven. Now open a terminal and you should be able to run maven by typing "mvn".
4. Profit.

Now you will need git, you can install it [Here](https://git-scm.com/download/win)

After that you can run: "git clone https://github.com/DevDeckardCain/ProjectAquarius.git" which will download the program. Then run: "mvn package" to build and package the program. Once that process completes it will have created a .jar file, which can be ran with: "java -jar ProjectAquarius.jar". The system should now be live, you can access it [here](http://localhost:8082)

# MacOS

# Linux

# FreeBSD
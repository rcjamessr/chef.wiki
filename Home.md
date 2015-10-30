Welcome to the HelloWorldJSP chef wiki!

Simple JSP Hello World page demo. What does this demo?

1. Automating build of tomcat and jdk installation with chef on linux
2. cloning HelloWorldJSP repo to local host using chef


##Instructions
1. update instance: apt-get update
1. install git: apt-get install git
2. init local repo inside etc: git init
3. clone chef repo: git clone [url for cloning this repo]
4. execute setup shell: sh /etc/chef/shell/setup.sh


Once complete, jdk/tomcat should be installed and HelloWorldJSP should be in /etc/repos/apps folder
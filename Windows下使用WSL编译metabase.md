## 一、安装WSL

```bash
C:\Program Files\Docker\Docker>wsl --install -d Ubuntu-22.04
正在安装: Ubuntu 22.04 LTS
已安装 Ubuntu 22.04 LTS。
正在启动 Ubuntu 22.04 LTS...
Installing, this may take a few minutes...
Please create a default UNIX user account. The username does not need to match your Windows username.
For more information visit: https://aka.ms/wslusers
Enter new UNIX username: root
adduser: The user `root' already exists.
Enter new UNIX username: cal
New password:
Retype new password:
passwd: password updated successfully
Installation successful!
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

Welcome to Ubuntu 22.04.3 LTS (GNU/Linux 5.15.133.1-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage


This message is shown once a day. To disable it please create the
/home/cal/.hushlogin file.
```

## 二、安装Ubuntu


### 2.1测试网络
cal@DESKTOP-P2INCU7:~$ curl https://www.baidu.com
<!DOCTYPE html>
<!--STATUS OK--><html> <head><meta http-equiv=content-type content=text/html;charset=utf-8><meta http-equiv=X-UA-Compatible content=IE=Edge><meta content=always name=referrer><link rel=stylesheet type=text/css href=https://ss1.bdstatic.com/5eN1bjq8AAUYm2zgoY3K/r/www/cache/bdorz/baidu.min.css><title>百度一下，你就知道</title></head> <body link=#0000cc> <div id=wrapper> <div id=head> <div class=head_wrapper> <div class=s_form> <div class=s_form_wrapper> <div id=lg> <img hidefocus=true src=//www.baidu.com/img/bd_logo1.png width=270 height=129> </div> <form id=form name=f action=//www.baidu.com/s class=fm> <input type=hidden name=bdorz_come value=1> <input type=hidden name=ie value=utf-8> <input type=hidden name=f value=8> <input type=hidden name=rsv_bp value=1> <input type=hidden name=rsv_idx value=1> <input type=hidden name=tn value=baidu><span class="bg s_ipt_wr"><input id=kw name=wd class=s_ipt value maxlength=255 autocomplete=off autofocus=autofocus></span><span class="bg s_btn_wr"><input type=submit id=su value=百度一下 class="bg s_btn" autofocus></span> </form> </div> </div> <div id=u1> <a href=http://news.baidu.com name=tj_trnews class=mnav>新闻</a> <a href=https://www.hao123.com name=tj_trhao123 class=mnav>hao123</a> <a href=http://map.baidu.com name=tj_trmap class=mnav>地图</a> <a href=http://v.baidu.com name=tj_trvideo class=mnav>视频</a> <a href=http://tieba.baidu.com name=tj_trtieba class=mnav>贴吧</a> <noscript> <a href=http://www.baidu.com/bdorz/login.gif?login&amp;tpl=mn&amp;u=http%3A%2F%2Fwww.baidu.com%2f%3fbdorz_come%3d1 name=tj_login class=lb>登录</a> </noscript> <script>document.write('<a href="http://www.baidu.com/bdorz/login.gif?login&tpl=mn&u='+ encodeURIComponent(window.location.href+ (window.location.search === "" ? "?" : "&")+ "bdorz_come=1")+ '" name="tj_login" class="lb">登录</a>');
                </script> <a href=//www.baidu.com/more/ name=tj_briicon class=bri style="display: block;">更多产品</a> </div> </div> </div> <div id=ftCon> <div id=ftConw> <p id=lh> <a href=http://home.baidu.com>关于百度</a> <a href=http://ir.baidu.com>About Baidu</a> </p> <p id=cp>&copy;2017&nbsp;Baidu&nbsp;<a href=http://www.baidu.com/duty/>使用百度前必读</a>&nbsp; <a href=http://jianyi.baidu.com/ class=cp-feedback>意见反馈</a>&nbsp;京ICP证030173号&nbsp; <img src=//www.baidu.com/img/gs.gif> </p> </div> </div> </div> </body> </html>

## 三、安装环境
### 3.1、安装git


```bash
cal@DESKTOP-P2INCU7:~$ sudo apt install git
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
git is already the newest version (1:2.34.1-1ubuntu1.10).
git set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

cal@DESKTOP-P2INCU7:/opt$ git config --global http.sslVerify false
```
#### 3.1.1 download source


```bash
cal@DESKTOP-P2INCU7:/opt$ cd ~
cal@DESKTOP-P2INCU7:~$ git clone https://github.com/caryoung/metabase.git
Cloning into 'metabase'...
remote: Enumerating objects: 388337, done.
remote: Counting objects: 100% (1095/1095), done.
remote: Compressing objects: 100% (712/712), done.
remote: Total 388337 (delta 379), reused 697 (delta 307), pack-reused 387242
Receiving objects: 100% (388337/388337), 355.04 MiB | 1.95 MiB/s, done.
Resolving deltas: 100% (254124/254124), done.
```
#### 3.2 download node

```bash
curl -k -o node-18.16.1-linux-x64.tar.gz https://github.com/actions/node-versions/releases/download/18.16.1-5342957492/node-18.16.1-linux-x64.tar.gz 
```

```bash
cal@DESKTOP-P2INCU7:~$ curl -k -o node-18.16.1-linux-x64.tar.xz https://nodejs.org/dist/v18.16.1/node-v18.16.1-linux-x64.tar.xz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 22.6M  100 22.6M    0     0  1409k      0  0:00:16  0:00:16 --:--:-- 1955k

```

```bash
cal@DESKTOP-P2INCU7:~$ tar -xf node-18.16.1-linux-x64.tar.xz
```

```bash
sudo ln -s ~/node-v18.16.1-linux-x64/bin/node /usr/local/bin/node
sudo ln -s ~/node-v18.16.1-linux-x64/bin/npm /usr/local/bin/npm
sudo ln -s ~/node-v18.16.1-linux-x64/bin/npx /usr/local/bin/npx
```

```bash

安装yarn

npm config set registry  https://mirrors.huaweicloud.com/repository/npm/

sudo ln -s ~/node-v18.16.1-linux-x64/bin/yarn /usr/local/bin/yarn
sudo ln -s ~/node-v18.16.1-linux-x64/bin/yarnpkg /usr/local/bin/yarnpkg
```


```bash
yarn config set registry https://mirrors.huaweicloud.com/repository/npm/
yarn config set disturl https://mirrors.huaweicloud.com/nodejs/
yarn config set electron_mirror https://mirrors.huaweicloud.com/electron/
yarn config set registry https://registry.npm.taobao.org
yarn config set disturl https://npm.taobao.org/dist
yarn config set electron_mirror https://npm.taobao.org/mirrors/electron/
```

```text
   Browserslist: caniuse-lite is outdated. Please run:
        npx browserslist@latest --update-db

        Why you should do it regularly:
        https://github.com/browserslist/browserslist#browsers-data-updating
        Browserslist: caniuse-lite is outdated. Please run:
          npx browserslist@latest --update-db
          Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
```

	```bash  
		  npx browserslist@latest --update-db
	```

#### 3.3 download JDK

```bash
cal@DESKTOP-P2INCU7:~$ wget --no-check-certificate -c https://mirrors.tuna.tsinghua.edu.cn/Adoptium/11/jdk/x64/linux/OpenJDK11U-jdk_x64_linux_hotspot_11.0.21_9.tar.gz
--2024-01-02 20:13:14--  https://mirrors.tuna.tsinghua.edu.cn/Adoptium/11/jdk/x64/linux/OpenJDK11U-jdk_x64_linux_hotspot_11.0.21_9.tar.gz
Resolving mirrors.tuna.tsinghua.edu.cn (mirrors.tuna.tsinghua.edu.cn)... 101.6.15.130, 2402:f000:1:400::2
Connecting to mirrors.tuna.tsinghua.edu.cn (mirrors.tuna.tsinghua.edu.cn)|101.6.15.130|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 194996192 (186M) [application/octet-stream]
Saving to: ‘OpenJDK11U-jdk_x64_linux_hotspot_11.0.21_9.tar.gz’

OpenJDK11U-jdk_x64_linux_hotspot_11.0.2 100%[============================================================================>] 185.96M  2.03MB/s    in 95s

2024-01-02 20:14:50 (1.95 MB/s) - ‘OpenJDK11U-jdk_x64_linux_hotspot_11.0.21_9.tar.gz’ saved [194996192/194996192]
```

```bash
sudo ln -s ~/jdk-11.0.21+9/bin/java /usr/local/bin/java
sudo ln -s ~/jdk-11.0.21+9/bin/javac /usr/local/bin/javac
sudo ln -s ~/jdk-11.0.21+9/bin/jar /usr/local/bin/jar
sudo ln -s ~/jdk-11.0.21+9/bin/javap /usr/local/bin/javap
sudo ln -s ~/jdk-11.0.21+9/bin/jconsole /usr/local/bin/jconsole
sudo ln -s ~/jdk-11.0.21+9/bin/jinfo /usr/local/bin/jinfo
sudo ln -s ~/jdk-11.0.21+9/bin/jmap /usr/local/bin/jmap
sudo ln -s ~/jdk-11.0.21+9/bin/jps /usr/local/bin/jps
sudo ln -s ~/jdk-11.0.21+9/bin/jstack /usr/local/bin/jstack
```


#### 3.4download clojure

```bash
下载shell
curl -k -O https://download.clojure.org/install/linux-install-1.11.1.1262.sh
```

```bash
cal@DESKTOP-P2INCU7:~$ chmod +x linux-install-1.11.1.1262.sh
cal@DESKTOP-P2INCU7:~$ ll
-rwxr-xr-x  1 cal  cal       1831 Jan  2 20:34 linux-install-1.11.1.1262.sh*
```

```bash
cal@DESKTOP-P2INCU7:~$ vim linux-install-1.11.1.1262.sh

修改为 -k

echo "Downloading and expanding tar"
curl -k -L -O https://mirrors.nju.edu.cn/pub/macports/distfiles/clojure/clojure-tools-1.11.1.1262.tar.gz
tar xzf clojure-tools-1.11.1.1262.tar.gz
```


#### 3.5download lein

```bash
下载shell
curl -k -O  https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein

设置权限
chmod +x lein

修改下载脚本
export HTTP_CLIENT="wget --no-check-certificate -O"

./lein

cal@DESKTOP-P2INCU7:~$ ./lein
Downloading Leiningen to /home/cal/.lein/self-installs/leiningen-2.10.0-standalone.jar now...
--2024-01-02 21:38:22--  https://github.com/technomancy/leiningen/releases/download/2.10.0/leiningen-2.10.0-standalone.jar
Resolving github.com (github.com)... 20.205.243.166
Connecting to github.com (github.com)|20.205.243.166|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://objects.githubusercontent.com/github-production-release-asset-2e65be/356756/49c7dd17-e022-43f0-a1d0-d52ffbe68da4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240102%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240102T133823Z&X-Amz-Expires=300&X-Amz-Signature=9b65bd59d6c564441b598a348af7f8722955a9f45a70b9dfba3d4f4a05b7762d&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=356756&response-content-disposition=attachment%3B%20filename%3Dleiningen-2.10.0-standalone.jar&response-content-type=application%2Foctet-stream [following]
--2024-01-02 21:38:23--  https://objects.githubusercontent.com/github-production-release-asset-2e65be/356756/49c7dd17-e022-43f0-a1d0-d52ffbe68da4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240102%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240102T133823Z&X-Amz-Expires=300&X-Amz-Signature=9b65bd59d6c564441b598a348af7f8722955a9f45a70b9dfba3d4f4a05b7762d&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=356756&response-content-disposition=attachment%3B%20filename%3Dleiningen-2.10.0-standalone.jar&response-content-type=application%2Foctet-stream
Resolving objects.githubusercontent.com (objects.githubusercontent.com)... 185.199.108.133, 185.199.111.133, 185.199.110.133
Connecting to objects.githubusercontent.com (objects.githubusercontent.com)|185.199.108.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 12758097 (12M) [application/octet-stream]
Saving to: ‘/home/cal/.lein/self-installs/leiningen-2.10.0-standalone.jar.pending’

/home/cal/.lein/self-installs/leiningen 100%[============================================================================>]  12.17M  35.5KB/s    in 7m 54s

2024-01-02 21:46:19 (26.3 KB/s) - ‘/home/cal/.lein/self-installs/leiningen-2.10.0-standalone.jar.pending’ saved [12758097/12758097]

/home/cal/.lein/self-installs/leiningen-2.10.0-standalone.jar.pending: OK
Leiningen is a tool for working with Clojure projects.

Several tasks are available:
change              Rewrite project.clj with f applied to the value at key-or-path.
check               Check syntax and warn on reflection.
classpath           Write the classpath of the current project to output-file.
clean               Removes all files from paths in clean-targets for a project
compile             Compile Clojure source into .class files.
deploy              Deploy jar and pom to remote repository.
deps                Download and examine dependencies.
do                  Higher-order task to perform other tasks in succession.
help                Display a list of tasks or help for a given task or subtask.
install             Install jar and pom to the local repository; typically ~/.m2.
jar                 Package up all the project's files into a jar file.
javac               Compile Java source files.
new                 Generate scaffolding for a new project based on a template.
plugin              DEPRECATED. Please use the :user profile instead.
pom                 Write a pom.xml file to disk for Maven interoperability.
release             Perform release tasks.
repl                Start a repl session either with the current project or standalone.
retest              Run only the test namespaces which failed last time around.
run                 Run the project's -main function.
search              Search Central and Clojars for published artifacts.
show-profiles       List all available profiles or display one if given an argument.
test                Run the project's tests.
trampoline          Run a task without nesting the project's JVM inside Leiningen's.
uberjar             Package up the project files and all dependencies into a jar file.
update-in           Perform arbitrary transformations on your project map.
upgrade             Upgrade Leiningen to specified version or latest stable.
vcs                 Interact with the version control system.
version             Print version for Leiningen and the current JVM.
with-profile        Apply the given task with the profile(s) specified.

Run `lein help $TASK` for details.

Global Options:
  -o             Run a task offline.
  -U             Run a task after forcing update of snapshots.
  -h, --help     Print this help or help for a specific task.
  -v, --version  Print Leiningen's version.

These aliases are available:
downgrade, expands to upgrade

See also: readme, faq, tutorial, news, sample, profiles, deploying, gpg,
mixed-source, templates, and copying.
```
#### 3.6download maven

```bash
cal@DESKTOP-P2INCU7:~$ curl -k -O https://repo.huaweicloud.com/apache/maven/maven-3/3.8.2/binaries/apache-maven-3.8.2-bin.tar.gz

cal@DESKTOP-P2INCU7:~$ tar -xzvf apache-maven-3.8.2-bin.tar.gz
apache-maven-3.8.2/README.txt
apache-maven-3.8.2/LICENSE
... ...
apache-maven-3.8.2/lib/maven-slf4j-provider-3.8.2.jar
apache-maven-3.8.2/lib/jansi-2.3.4.jar
apache-maven-3.8.2/lib/plexus-cipher-1.8.jar

cal@DESKTOP-P2INCU7:~$ sudo ln -s ~/apache-maven-3.8.2/bin/mvn /usr/local/bin/mvn
```


```text
编辑~/.m2/settings.xml
```

```text

<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <mirrors>
          <mirror>
                <id>huaweicloud</id>
                <mirrorOf>central</mirrorOf>
                <url>https://mirrors.huaweicloud.com/repository/maven/</url>
        </mirror>

        <mirror>
                <id>clojar</id>
                <mirrorOf>clojars</mirrorOf>
                <url>https://mirrors.tuna.tsinghua.edu.cn/clojars/</url>
        </mirror>

   </mirrors>

</settings>

```

## 四编译

```bash
cal@DESKTOP-P2INCU7:~$ cd metabase/bin/
cal@DESKTOP-P2INCU7:~/metabase/bin$ ll
total 104
drwxr-xr-x  8 cal cal 4096 Jan  2 16:31 ./
drwxr-xr-x 28 cal cal 4096 Jan  2 16:31 ../
-rwxr-xr-x  1 cal cal 3713 Jan  2 16:31 athena.bb*
drwxr-xr-x  5 cal cal 4096 Jan  2 16:31 build/
-rwxr-xr-x  1 cal cal  469 Jan  2 16:31 build-driver.sh*
-rw-r--r--  1 cal cal  880 Jan  2 16:31 build-drivers.md
-rwxr-xr-x  1 cal cal  341 Jan  2 16:31 build-drivers.sh*
-rwxr-xr-x  1 cal cal 1344 Jan  2 16:31 build-for-test*
```

```bash
cal@DESKTOP-P2INCU7:~$ cd metabase/bin/
cal@DESKTOP-P2INCU7:~/metabase/bin$ ll
total 104
drwxr-xr-x  8 cal cal 4096 Jan  2 16:31 ./
drwxr-xr-x 28 cal cal 4096 Jan  2 16:31 ../
-rwxr-xr-x  1 cal cal 3713 Jan  2 16:31 athena.bb*
drwxr-xr-x  5 cal cal 4096 Jan  2 16:31 build/
-rwxr-xr-x  1 cal cal  469 Jan  2 16:31 build-driver.sh*
-rw-r--r--  1 cal cal  880 Jan  2 16:31 build-drivers.md
-rwxr-xr-x  1 cal cal  341 Jan  2 16:31 build-drivers.sh*
-rwxr-xr-x  1 cal cal 1344 Jan  2 16:31 build-for-test*
```

```bash
cal@DESKTOP-P2INCU7:~/metabase/bin$ ./build.sh
```

## 五、关闭WSL


```bash

wsl --terminate Ubuntu-22.04

```


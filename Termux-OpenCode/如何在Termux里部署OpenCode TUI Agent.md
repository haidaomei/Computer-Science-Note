# 前言

主播穷得没钱买笔记本电脑,阿里云最便宜的轻量应用服务器也要一年四百,四年都够我捡垃圾配一台比那更好的了,我还懒得ssh过去,更不用说ssh还要看网络质量;遂想如何通过手机部署agent,首先尝试deepseek harness,发现许多依赖没有提供安卓的预编译版本(部署失败不止这个原因),并且相对笨重(本质nodejs,原来的手机是2021年的cpu虚焊送修重新植球无数次的转转垃圾二手华为p50pro,最近(2026-12-18)爆大米一千四换了12G内存的全新红米note13pro(那旧的大家都是怎么处理的?当然是...拿来当试验田(广告位招租)));遂想到tui,叫大肥鱼找了star高的对安卓兼容性好的项目,便是opencode,部署到termux上;多的不说少的不唠(弗雷尔卓德口音),主播纯手敲(2027年很难得吧)

btw,这篇文档的ref全都是official文件,没有第三方,脚本原样附带,一切过程公开透明可溯源(这也是我不想用第三方一步到位包的原因,万一被夹带私货怎么办)

至于如何用opencode tui,那不是这篇document(article?!)的重点

# 过程

## 环境

首先安装termux:

https://github.com/termux/termux-app/releases

检查环境:

``` sh
uname -m
getprop ro.build.version.release
df -h ~
```

分别看架构(aarch64,也就是arm64),android版本(本次文档参考的操作环境把android12、16都试了,都可行),检查可用空间(留多一点)

~表示linux里的家目录,指$HOME这个环境变量所指地址(linux也有环境变量的,有时间详谈,系统内有文件可以配置它)

## 依赖

执行

``` sh
pkg install proot-distro curl tar gzip
```

proot-distro是termux提供的工具,用于在android上安装管理各种linux发行版;可以把它理解为py venv,但是它比venv重;可以把它理解为vm,但是它比vm轻

之后检查

``` sh
proot-distro list
```

新建一个文件夹下载alpine最小根文件系统(alpine是linux的一个发行版,和ubuntu平行的那种)

``` sh
cd ~/downloads
curl -fL --retry 3 -O https://dl-cdn.alpinelinux.org/alpine/v3.25/releases/aarch64/alpine-minirootfs-3.25.1-aarch64.tar.gz
```

-fL是-f -L的合并;f(fail)表示遇到http错误码时视为失败返回非0退出码并且不把错误页面当正常内容输出;-L(location)表示自动跟随地址进行重定向;--retry 3表示失败后最多重试3次;-O表示把下载内容保存到本地文件

为什么是alpine?因为opencode release里有叫musl的、musl和glibc都是linux里对c标准库的实现、alpine底层用musl、某标准库实现编译出来的软件不好在底层标准库不对应的os运行

用了alpine,就可以直接用opencode官方musl编译出来的二进制

那为什么不能直接是termux基于的android?android不也是linux底层吗?因为它c库实现叫bionic

如果愿意,也可以sha256试一下校验和

``` sh
curl -fsSL -O https://dl-cdn.alpinelinux.org/alpine/v3.25/releases/aarch64/alpine-minirootfs-3.25.1-aarch64.tar.gz.sha256
sha256sum -c alpine-minirootfs-3.25.1-aarch64.tar.gz.sha256
```

-s是silent的意思,静默下载不显示进度条和一般错误信息;-S是show-error的意思,与-s配合使用表示不显示进度条但是显示错误信息

-c是check的意思;`.sha256`文件不只是一串sha256数字,它是一个预期校验和+文件名的表,sha256sum -c要看这个文件里所指的被校验对象的文件名

回家`cd ~`,之后安装alpine容器

``` sh
proot-distro install -n alpine ~/downloads/alpine-minirootfs-3.25.1-aarch64.tar.gz
proot-distro list
```

应看到alpine

如果直接跑`proot-distro install alpine`会去docker hub抓依赖,但是有可能访问失败

进入alpine

``` sh
proot-distro login alpine --shared-home
```

控制台会变成alpine环境的,后续命令在alpine里执行

--shared-home的意思是将宿主环境(termux)的home目录直接挂载到alpine容器内部,两个环境无缝共用同一份文件(具体来说是宿主的~和容器的/root平行)

更新包索引

``` sh
apk update
```

安装runtime和工具

``` sh
apk add --no-cache bash git curl ca-certficates libstdc++ libgcc tar gzip xz ripgrep openssl vim
```

bash是普通控制台的拓展,它可以批处理(有管道和重定向功能,还可以做判断和循环)(当年第一次认识计算机语言就是看批处理到管道之后看不懂了)

libstdc++是gnu c++的runtime,libgcc是gcc的runtime(用这些编译器编译不是直出可执行文件吗?为什么还要像dotnet一样有runtime?因为它们本身也提供了动态链接的能力)

ca-certificates包含mozilla等机构维护的通用的根ca证书;openssl提供tls/ssl协议实现及其命令行工具,可以生成密钥、创建证书签名请求、测试ssl连接等(网络安全学有时间再提,这里知道是opencode依赖就行)

tar、gzip、xz是解压缩工具

ripgrep用于搜索(看名字就知道跟grep差不多)

vim众所周知的嘉豪编辑器(专指本专科生情况下)

## 下载安装

仍在alpine里

``` sh
cd /root/downloads
```

下opencode linux arm64 musl release

``` sh
curl -fL --retry 3 -o opencode-linux-arm64-musl.tar.gz https://github.com/anomalyco/opencode/releases/download/v2.6.3/opencode-linux-arm64-musl.tar.gz
```

用地址<https://opencode.ai/files/bin/2.6.3/opencode-linux-arm64-musl.tar.gz>也行

愿意也可以校验

``` sh
curl -fL --retry 3 -o SHA256SUMS https://github.com/anomalyco/opencode/releases/download/v2.6.3/SHA256SUMS
```

找`SHA256SUMS`这个文件里对应opencode release文件的校验和并提取

``` sh
grep 'opencode-linux-arm64-musl.tar.gz' SHA256SUMS > opencode.sha256
```

校验

``` sh
sha256sum -c opencode.sha256
```

预期看到

``` text
opencode-linux-arm64-musl.tar.gz: OK
```

接下来安装opencode(今天制作鸡粑小饼干)

``` sh
tar -xzf opencode-linux-arm64-musl.tar.gz -C /tmp
```

-x表示解包,-z表示用gzip解压缩(tar依赖gzip),-f表示指定压缩包文件名,后面就是它指定的压缩包

-C表示解压到命令行所指示路径下的哪个路径

``` sh
install -m 0755 /tmp/opencode /usr/local/bin/opencode
```

install这里直接表示复制文件并设置权限了,因为二进制是给好的,没有真正的像windows里的安装一说

-m 0755表示设置目标文件权限为0755,linux的权限有一套数字表示体系,有时间详谈,这里表示所有者可以读写执行、组用户可以读执行、其他用户可以读执行

删临时目录`rm -f /tmp/opencode`后即可

验证

``` sh
opencode --version
```

可以看到版本号

创建opencode配置

``` sh
mkdir -p /root/.config/opencode
```

cd到那里,`vim opencode.json`,输入

``` json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "deepseek/deepseek-flash",
  "shell": "/bin/bash",
  "update": "disable"
}
```

/$schema是自动校验和补全,给vscode这类编辑器看的,它的ai自动补全会去这个地址看对应json格式,然后预判我们接下来要写什么,我们写的格式差不多也是这个地址里的文件,当然vim下没用

update是disable,避免在proot环境中替换二进制,确保稳定性

之后可以`exit`退出alpine

## 直接在termux启动opencode

将以下内容保存到`$PREFIX/bin/opencode`

``` bash
#!/data/data/com.termux/files/usr/bin/bash
set -e

PREFIX="${PREFIX:-/data/data/com.termux/files/usr}"
HOME="${HOME:-/data/data/com.termux/files/home}"

export TERM="${TERM:-xterm-256color}"

ENV_FILE="$HOME/.opencode.env"
if [ -f "$ENV_FILE" ]; then
  set -a
  . "$ENV_FILE"
  set +a
fi

case "$PWD" in
  "$HOME")
    WORK_DIR="/root"
    ;;
  "$HOME"/*)
    RELATIVE_PATH="${PWD#"$HOME"}"
    WORK_DIR="/root$RELATIVE_PATH"
    ;;
  *)
    WORK_DIR="$PWD"
    ;;
esac

ARGS=(
  login
  alpine
  "--shared-home"
  "--work-dir" "$WORK_DIR"
  "-e" "HOME=/root"
  "-e" "SHELL=/bin/bash"
  "-e" "TERM=$TERM"
  "-e" "LANG=C.UTF-8"
  "-e" "TMPDIR=/tmp"
  "-e" "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
)

if [ -n "${DEEPSEEK_API_KEY:-}" ]; then
  ARGS+=("-e" "DEEPSEEK_API_KEY=$DEEPSEEK_API_KEY")
fi

case "$PWD" in
  "$HOME"|"$HOME"/*)
    ;;
  *)
    ARGS+=("-b" "$PWD:$PWD")
    ;;
esac

exec proot-distro "${ARGS[@]}" -- opencode --standalone "$@"
```

/$PREFIX是termux特有的环境变量,启动后才产生,一般指向usr目录,加上bin就是pkg把对象安装到的目录

注意opencode直接是一个可执行文件,不是文件夹,vim的时候不需要加后缀,保存到这个地方的时候允许直接通过`软件名 参数`调用,也即就像装了一个软件

这个软件的功能就是把termux里的命令映射到alpine执行,可以把它理解为一个转发命令请求的路由

对其赋权(这步要做,不然直接点termux进app后输入opencode无权限)

```
chmod 755 $PREFIX/bin/opencode
```

在home下创建`.opencode.env`文件,注意是`.opencode.env`不是`opencode.env`(谁看不爽也可以自己去termux的opencode可执行文件改读取的对象)

写入

```
DEEPSEEK_API_KEY=你的apikey
```

大功告成desu

来看看效果

![alt text](Screenshot_2026-12-19-10-39-03-711_com.termux.jpg)

![alt text](Screenshot_2026-12-19-13-59-14-145_com.termux.jpg)

如果上面的依赖包、软件抓取都很慢,中国大陆似乎都有镜像源,可以去搜搜,感谢这些机构和组织为软件生态的付出

## 额外的解读

### 脚本

termux opencode脚本:

``` bash
#!/data/data/com.termux/files/usr/bin/bash
# 这句话叫shebang,意思为工作、事情,bash里它用于指示脚本用哪个解释器执行;不能写成含$PREFIX的,因为shebang不展开变量

set -e
# 任何一步出错就停止

PREFIX="${PREFIX:-/data/data/com.termux/files/usr}"
HOME="${HOME:-/data/data/com.termux/files/home}"
# 这步是保底,设置PREFIX和HOME环境变量,其实一般termux有,但是防止它没有还是手动一下

export TERM="${TERM:-xterm-256color}"
# 确保宿主环境变量TERM有值,如果没有就把它设为256色终端,之后存到变量TERM里后面传给alpine,opencode要用它画tui

ENV_FILE="$HOME/.opencode.env"
# 定义apikey所在的文件的路径

if [ -f "$ENV_FILE" ]; then
  set -a
  . "$ENV_FILE"
  set +a
fi
# 检查ENV_FILE是否存在:不存在跳过,不影响opencode启动;存在的话让接下来被读入的变量自动export(添加环境变量,这里会添加一个名字为DEEPSEEK_API_KEY,值为你的apikey的环境变量);之后恢复普通的变量赋值行为;最后结束if

case "$PWD" in
  "$HOME")
    WORK_DIR="/root"
    ;;
  "$HOME"/*)
    RELATIVE_PATH="${PWD#"$HOME"}"
    WORK_DIR="/root$RELATIVE_PATH"
    ;;
  *)
    WORK_DIR="$PWD"
    ;;
esac
# $PWD环境变量指向当前控制台工作目录,这里有三个case:第一是pwd就在家,设置WORK_DIR为/root;第二是在家的子目录,设置RELATIVE_PATH为去掉home前缀的子目录,WORK_DIR为/root+子目录拼接;第三是在其他目录,把WORK_DIR设为当前目录;之后结束case判断;这部分服务于下一句ARGS的目录映射,之前提到过宿主的~和容器的/root平行,由于命令是转发给alpine的,alpine和termux各有工作目录,希望进入alpine后实际目录仍然和在termux的一样,就有了这套映射

ARGS=(
  login
  alpine
  "--shared-home"
  "--work-dir" "$WORK_DIR"
  "-e" "HOME=/root"
  "-e" "SHELL=/bin/bash"
  "-e" "TERM=$TERM"
  "-e" "LANG=C.UTF-8"
  "-e" "TMPDIR=/tmp"
  "-e" "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
)
# 一个名为ARGS的数组,有上面所指定的那些对象,这个数组后面会作为参数传给proot-distro命令;具体来说参数login alpine "--shared-home"之前讲过了;--work-dir设定alpine的工作目录(case判断已经保证termux与alpine平行);接下来设定一些环境变量:home、shell、terminal、language、temp directory、path(和windows一样,这里指定path是容器的哪里,优先用容器自己的bin里的软件,而不是来宿主机用)(可以看到环境变量确实有很多也有用,而不只是windows里常用的path,那是因为windows太智能都帮设好了)

if [ -n "${DEEPSEEK_API_KEY:-}" ]; then
  ARGS+=("-e" "DEEPSEEK_API_KEY=$DEEPSEEK_API_KEY")
fi
# 如果DEEPSEEK_API_KEY存在且不为空,把key作为alpine的一个环境变量传进去(放到ARGS数组)

case "$PWD" in
  "$HOME"|"$HOME"/*)
    ;;
  *)
    ARGS+=("-b" "$PWD:$PWD")
    ;;
esac
# 如果termux在非home和非home子目录,也即第一个case的第三种情况,之前把WORK_DIR设为pwd(宿主机的)了,这里做第二次判断:如果pwd是home或者home下,什么也不做,因为上面--shared-home已经把home下的文件设为同时可见,同时第一个case已经把目录平行同步好;如果在非home和非home下,之前的args把workdir=pwd已经传进去了,意思是想去那个目录,但是不代表它在容器里存在,加-b让其真的存在(这里没把整个termux都映射进去,也没必要,只是映射了home和所在目录(如果原本termux的工作目录就不在home和home下的话)),语法是-b 宿主目录名:容器目录名,表示把宿主的哪里映射到容器的哪里,相同的原因是之前直接传入了workdir=pwd,所以直接去容器的pwd就是去宿主的pwd

exec proot-distro "${ARGS[@]}" -- opencode --standalone "$@"
# 最终执行proot-distro命令,每次opencode其实都会转发到容器执行一次;--standalone表示使用opencode的私有server,不依赖后台常驻服务(opencode里tui/cli和tool call/请求的server解耦;默认情况下关了tui,server可能还在,它的环境变量不一定和当前termux shell一样,改了env那旧服务也可能拿着旧的key,--standalone表示一个server只服务于当前的命令,生命周期伴随当前命令的执行,确保配置同步);"$@"表示原样转发原命令参数,比如termux输入opencode run -m那就正常把run -m丢进来
```

这个脚本多么自然,是吧

### shell和terminal

shell是解释器,比如sh和bash;terminal是窗口,是负责IO的,是人机交互的容器、接口;shell不一定要在terminal运行,因为有脚本
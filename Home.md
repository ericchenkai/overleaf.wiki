The official [Quck Start Guide](https://github.com/overleaf/overleaf/wiki/Quick-Start-Guide) is almost good to follow. 

1. Quick Start
```
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

sudo curl -L "https://github.com/docker/compose/releases/download/1.25.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

mkdir LaTeX
cd LaTeX
wget https://github.com/overleaf/overleaf/blob/master/docker-compose.yml

# I would like to make a little bit changes
mkdir sharelatx_data mongo_data  redis_data

vim docker-compose.yml
## 1. add PATH under 'enviroment', getting prepared for upgraded to TeX 2020
###  PATH: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/texlive/2020/bin/x86_64-linux/
## 2. use local folders as volumes
###  - ./sharelatex_data:/var/lib/sharelatex
###  - ./mongo_data:/data/db
###  - ./redis_data:/data

docker-compose up -d
```

2. Upgrade to latest full LaTeX
```
# The upgrade takes very long time, so use tmux:
tmux

# Enter sharelatex container
docker exec -it sharelatex bash
```

**ALL THE FOLLOWING OPERATIONS ARE IN CONTAINER**


REF: https://www.tug.org/texlive/upgrade.html

```
cd /usr/local/texlive

# It is to re-create a container, so I choose to rename folder 2019 to 2020 to save space
mv 2019 2020

echo $PATH
# ensure the path contains 2020 instead of 2019

cd 2020
wget http://mirror.ctan.org/systems/texlive/tlnet/update-tlmgr-latest.sh

tlmgr update --self --all
# took me about 15 minutes

# Remake the lualatex/fontspec cache
luaotfload-tool -fu

# Install complete TeXLive
tlmgr install scheme-full
# This step took me 4.5 hours; Do it before going to sleep

```

3. First time start

Visit the /launchpad page to set up your first admin user.
`http://<IP|hostname>:<port>/launchpad`

4. Use of CJK
Refer to: https://github.com/sjtug/SJTUThesis/wiki/%E5%9C%A8%E7%BA%BF%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E 


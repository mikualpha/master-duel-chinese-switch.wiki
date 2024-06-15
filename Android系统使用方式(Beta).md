**PS：本页面所述方法仍处于测试阶段，对编程与操作系统知识有一定要求，且可能有一定风险。**

Android系统可借助`Termux`终端（见[Google Play](https://play.google.com/store/apps/details?id=com.termux)或[GitHub](https://github.com/termux/termux-app)）使用本项目：
```
#!/bin/bash

# 设置代理以提升pkg/pip install速度
# export http_proxy=http://127.0.0.1:8080

# 安装环境
pkg update -y
pkg install -y python3 git libjpeg-turbo tsu vim
pip install setuptools UnityPy tqdm requests # --proxy http://127.0.0.1:8080

git clone https://github.com/mikualpha/master-duel-chinese-switch
cd master-duel-chinese-switch

# 制作一个类似PC的目录结构(需要root权限)
sudo mkdir /data/data/jp.konami.masterduel/files/LocalData
sudo mkdir /data/data/jp.konami.masterduel/files/LocalData/12345678
sudo ln -s /data/data/jp.konami.masterduel/files/cache/0000 /data/data/jp.konami.masterduel/files/LocalData/12345678/0000

vi index.py

# 修改index.py __main__中main函数的参数:
    main(
        r"/data/data/jp.konami.masterduel/files",
        custom_trans=True,
# 把以下这些选项全部删掉或注释掉
#        custom_font=False,
#        fix_missing_glyph=False,
#        output_to_local=False,  # 是否仅输出到本地
#        search_card_obj=False,
#        dev_mode=False,
    )

# 执行
sudo python index.py
```

字体替换目前暂不支持。

后续更新方式：发现翻译因为更新被恢复后，打开`Termux`执行：
```
cd master-duel-chinese-switch

git pull  # 如果index.py有冲突，请选择用远程文件强制覆盖，再参考上面修改一次index.py中的参数

sudo python index.py
```
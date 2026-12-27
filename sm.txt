日本数字广播日文编码与 ARIB 外字支持

SF8008 / OpenATV 7.6 日文与 ARIB 外字支持恢复包

用于支持日本数字广播频道名称、EPG 节目标题和简介的日文显示，并补充节目表中使用的 ARIB 特殊符号。
恢复包整合了 SF8008专用 Enigma2 的 ARIB 文本解码功能、编码映射配置和外字字体，
用于解决编码不匹配造成的乱码，以及字体缺字造成的方框或符号缺失。它是广播文字显示支持，不是日文翻译插件。



需要OpenATV_7.6系统
(已测试SF8008机子，要使用原官方自带皮肤）其他机子未测试。

-----------------------------------------------------------------


SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run
SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run.sha256
把上面2个文件上传到E2机的tmp目录

SHA-256：
f4193b7351bd0a466437322b8c3c498125518ec03afbbe0117d6a58ff956beed




cd /tmp
sha256sum -c SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run.sha256
chmod 755 SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run
./SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run --verify
./SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run --preflight
./SF8008_OpenATV_7.6_ARIB_Full_Recovery_r1.arib15-r2.run




----------------------------------------------------------------
安装前删除EPG缓存
删除124128所有频道（收藏夹那边频道不要不要不要删除）然后重新扫台

安装完成后，保持直收日本频道至少约 60 秒，让 EPG 重新生成



----------------------------------------------------------------。

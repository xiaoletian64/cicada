# 鱼塘美图池（打进 APK 的 assets/art/）

来源：机主手机 /sdcard/Download/DSH-Go/fish-pool/（27 张，共 1.2MB）
画风：DeepSeek 蓝发女仆娘拟人（画师 koharunee，CC BY-NC-SA）——机主 2026-11-30 拍板为「张悦做的总结器」指定形象
用法：日报卡头图（按日期 hash 挑一张）+ 小结卡角标（固定用 baozhe-jingyu-shuijiao）

场景索引（文件名 → 场景）：
- baozhe-jingyu-shuijiao 抱鲸鱼睡觉（默认/睡觉）
- baozhe-beizi-kan-token 抱杯子看 token（听直播/认真）
- baozhe-saozhou 扫地（勤劳/整理）
- baozhe-wanfan 做晚饭（做饭/日常）
- baozhe-dayao-wan 打盹完（刚睡醒）
- baozhe-xigua 西瓜（夏天/休闲）
- baozhe-nangua-tangtong 南瓜糖果（节日）
- baihua-shengri 百花生日（生日）
- baotou-daku 抱头大哭（吐槽/翻车）
- bao-tou-wei-qu 抱头委屈（受委屈）
- bao-bi-jujue 捂脸拒绝（拒绝/防骗！）
- bao-shoubing 抱生病（生病提醒）
- bao-xi-chuang-ban 抱窗边（安静/傍晚）
- baozhe-wanou-xuyao 抱玩偶「老大我想要这个」（想要东西）
- bao-glm-wanou-bash 抱 GLM 玩偶 bash（技术/终端）
- baozhe-pangyu 抱胖鱼（鱼鱼互动）
- baopingbanip 抱平办（收藏）
- baobi-zuo-zai-pingguan-jian 背靠坐在瓶罐间（日常）
- baozhe-weiba 抱尾巴（撒娇）
- 其余为同系列补充场景

挑图规则：date.hashCode() % 27 取模（App 内实现），防骗类内容（checks 非空）优先 bao-bi-jujue。
落款出处：日报页底部「形象：鱼塘美图池 · 画风 koharunee（CC BY-NC-SA）」。

# 自用规则

供 AdGuard Home 使用。每天北京时间 04:17 计划更新，首次运行后可复制下面的订阅地址。

https://raw.githubusercontent.com/a17437/adguardhome-rules/main/adgh-self.txt

## 来源与许可

感谢以下项目的维护者及原始贡献者。

| 规则 | 项目 | 许可或上游说明 |
| --- | --- | --- |
| AWAvenue Ads Rule | [TG-Twilight](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) | [GPL-3.0](https://github.com/TG-Twilight/AWAvenue-Ads-Rule/blob/main/LICENSE) |
| anti-AD | [privacy-protection-tools](https://github.com/privacy-protection-tools/anti-AD) | [MIT，gently](https://github.com/privacy-protection-tools/anti-AD/blob/master/LICENSE) |
| AdRules DNS List | [Cats-Team](https://github.com/Cats-Team/AdRules#license) | [各上游作者及许可](https://github.com/Cats-Team/AdRules/blob/script/Source.md) |
| AdGuard DNS filter | [AdguardTeam](https://github.com/AdguardTeam/AdguardSDNSFilter) | [GPL-3.0](https://github.com/AdguardTeam/AdguardSDNSFilter/blob/master/LICENSE) |

## 合并方式

a17437 使用 [GitHub Actions](.github/workflows/adgh-daily.yml) 按表中顺序合并，移除空行、重复文件头和普通注释，去掉行首尾空白，保留相同规则首次出现的位置。保留例外规则和正则表达式，不按父域名裁剪。修改日期见 [提交记录](https://github.com/a17437/adguardhome-rules/commits/main/adgh-self.txt)。

工作流采用 [GPL-3.0](LICENSE)。第三方规则由原作者保留权利，各自适用原许可。订阅文件头列出来源及许可信息。独立白名单需在 AdGuard Home 中单独维护。

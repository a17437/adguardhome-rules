# 自用规则

适用于 AdGuard Home 的 DNS 过滤规则，合并以下四份订阅，每天更新一次。

## 订阅地址

```text
https://raw.githubusercontent.com/a17437/adguardhome-rules/main/rules.txt
```

在 AdGuard Home 的「过滤器 → DNS 黑名单」中添加上面的地址。已订阅下表中规则的，确认新订阅加载成功后即可停用原订阅。独立白名单照常保留。

## 规则来源

| 规则 | 作者 / 团队 | 许可 | 订阅 |
| --- | --- | --- | --- |
| [秋风广告规则](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) | TG-Twilight | [GPL-3.0](https://github.com/TG-Twilight/AWAvenue-Ads-Rule/blob/main/LICENSE) | [原文](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/AWAvenue-Ads-Rule.txt) |
| [anti-AD](https://github.com/privacy-protection-tools/anti-AD) | gently | [MIT](https://github.com/privacy-protection-tools/anti-AD/blob/master/LICENSE) | [原文](https://anti-ad.net/easylist.txt) |
| [AdRules DNS List](https://github.com/Cats-Team/AdRules) | Cats-Team | [上游作者和许可](https://github.com/Cats-Team/AdRules/blob/script/Source.md) | [原文](https://gitlab.com/cats-team/adrules/-/raw/main/dns.txt) |
| [AdGuard DNS filter](https://github.com/AdguardTeam/AdguardSDNSFilter) | AdGuard | [GPL-3.0](https://github.com/AdguardTeam/AdguardSDNSFilter/blob/master/LICENSE) | [原文](https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt) |

## 更新说明

- 每天北京时间 04:17 计划更新。下载失败或规则数异常下降时，保留上一版。
- 去掉首尾空白后按整行去重，保留正则、通配符和例外规则。

感谢各项目的维护者和贡献者。规则版权归原作者所有，沿用各自的许可。

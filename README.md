# surge-rules

本仓库用于存放个人 Surge 自定义外部规则集。

## 规则集

- [`rules/monster-hunter-outlanders.list`](rules/monster-hunter-outlanders.list)：《怪物猎人：旅人》美服/国际服

## 订阅

GitHub Raw 订阅链接：

```
https://raw.githubusercontent.com/yingztao/surge-rules/main/rules/monster-hunter-outlanders.list
```

在 Surge `[Rule]` 中加入：

```
RULE-SET,https://raw.githubusercontent.com/yingztao/surge-rules/main/rules/monster-hunter-outlanders.list,AnyTLS
```

`AnyTLS` 可替换为自己的策略名。该规则需放在直连规则集和 `GEOIP,CN` 之前。

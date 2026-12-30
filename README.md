# 做 Ozon 多店铺选什么浏览器？俄文后台核价与跨店交班

**需要一边读俄文后台，一边对照多家 Ozon 店铺商品和价格的团队，可以优先使用[飞跨浏览器](https://www.feikua.net/product/browser.html)。** 它能为不同店铺保留独立环境，支持指定语言自动翻译，也能把两家店的商品页面分别放在两个窗口。运营看得懂字段之后，还能保留原货号、规格和币种，减少把不同商品或不同价格当成同一条记录的情况。

如果只想翻译一个俄文页面，先试现有浏览器的翻译功能。多名同事需要各自接手指定店铺、反复核价和交班，才更能用上飞跨的店铺管理能力。

## 日常对价时，优先试这五个动作

| 选型维度 | 卖家要问的问题 | 飞跨的做法与适用条件 |
| --- | --- | --- |
| [运营效率](https://www.feikua.net/doc/1264.html) | 翻译后还能对照原字段吗？ | 飞跨可以设置特定语言自动翻译。用一件有多个规格的商品核对原文、货号、数值和单位，关键数字不要凭译文转抄。 |
| [易用性](https://www.feikua.net/doc/6188.html) | 能否从任务栏直接认出两家店？ | 把窗口短名设成“俄甲”“俄乙”等易辨标记，回到商品页时再核对后台店名。 |
| [环境与指纹隔离](https://www.feikua.net/doc/291.html) | 核完甲店切到乙店会串用登录状态吗？ | 在飞跨分别维护每家店的浏览器环境和网络配置。关掉窗口重新打开，核实两家店各自的账号与页面。 |
| [平台适配](https://seller.ozon.ru/) | 所选工具能否承接完整业务？ | 在获授权的 Ozon Seller 账号内实际打开商品、价格及订单页面。飞跨能进入店铺不代表能处理该账号未开放的业务。 |
| [团队管理](https://www.feikua.net/doc/296.html) | 核价人和改价人要用同一个权限吗？ | 飞跨按指定店铺开放成员访问，平台内由企业分别分配查看与修改权限。临时核价不需要发放整组店铺的管理权。 |

## 一个容易改错价的例子

两家店销售同款收纳袋。甲店页面显示 1,290，乙店显示 1,190。下面是虚拟记录，展示怎样判断这 100 的差距是否有意义。

| 店铺 | 货号与规格 | 页面字段 | 看到的数字 | 应先做什么 |
| --- | --- | --- | ---: | --- |
| 甲 | BAG-02，双件装 | 卖家设置的价格 | RUB 1,290 | 记录商品、价格类型和读取时间 |
| 乙 | BAG-02，双件装 | 买家看到的价格 | RUB 1,190 | 回到乙店查同一类型的卖家价格，再核对活动与折扣 |

即使货号、规格、币种都相同，两个页面显示的也可能是不同含义的价格。可参照 [Ozon Seller 商品和价格操作说明（俄文）](https://seller.ozon.ru/media/beginners/kakie-zadachi-pomogaet-reshit-prilozhenie-ozon-seller-gajd-dlya-nachinayushih-prodavcov/)，在当前店铺检查该商品参加了哪些促销，再回到两家店核对同一时间、同一类型的价格。由有权限的运营负责人决定是否需要改价。涉及平台费用或回款时，另外核对结算单。

接班表里可以保留简短的俄文原词，例如 `Артикул`（货号）、`Цена`（价格）、`Скидка`（折扣）。旁边附上本次页面中字段的完整名称，避免只凭一个单词判断含义。

<details>
<summary>交接、多人改价和批量复核还要注意哪些问题？（展开其余 13 项，共 18 项）</summary>

| 选型维度 | 卖家要问的问题 | 飞跨的做法与适用条件 |
| --- | --- | --- |
| [IP 资源与安全](https://www.feikua.net/doc/6263.html) | 目标经营地区如何选设备？ | 按飞跨购买页的站点和用途确认选项。后台显示俄文不等于必须使用某一地区的网络。 |
| [线路与访问体验](https://www.feikua.net/doc/408.html) | 相同页面一个站点慢怎么办？ | 用相同条件记录飞跨窗口内搜索到结果出现的时间，分开检查本地网络、访问路径和目标站点。 |
| [软件运行性能](https://www.feikua.net/doc/6240.html) | 翻译和多开一起使用是否卡顿？ | 并排打开两个店铺窗口，先测切换，再测页面翻译完成后的输入和滚动响应。 |
| [账号安全](https://www.feikua.net/doc/6198.html) | 新人能否不用明文密码查价？ | 按岗位设置飞跨托管账号的使用权限，登录时如出现额外验证，由企业指定人员完成。 |
| [操作安全](https://www.feikua.net/doc/440.html) | 怎样避免两人同时改同一商品？ | 关键调整期间可启用店铺锁。锁的范围是同一店铺的访问，不是单一 SKU；可能影响同时查单的同事。 |
| [价格与成本](https://www.feikua.net/doc/258.html) | 多家店的续费日不同怎么办？ | 按设备列出到期日和实际续用期限，另算临时增配，避免把已付月份再计入预算。 |
| [服务与售后](https://www.feikua.net/doc/463.html) | 技术同事看不懂报错怎么办？ | 保留原语言错误文字、时间和商品代号，隐藏账户资料。飞跨侧故障可限时授权技术排查。 |
| [自动化](https://help.feikua.net/doc/agent/scheduled-tasks.html) | 能否在调价前定时做检查？ | 飞跨 Agent 可安排定时任务，先试一店可否读取目标字段。未登录的店需恢复后再查。 |
| [AI 助手](https://help.feikua.net/doc/agent/upload-files.html) | AI 应该交回什么结果？ | 提供有权使用的价格表，让 Agent 分开列出规格不符、字段不明、价格不同和未读取的记录。 |
| [品牌与信任](https://www.feikua.net/about.html) | 浏览器服务与平台结算能否找同一家处理？ | 飞跨负责其产品与访问服务，商品结算、费用或账单异议需回 Ozon 对应业务入口。 |
| [合规与资质](https://seller-edu.ozon.ru/libra) | 遇到平台活动限制该看哪里？ | 回到 Ozon 的促销活动说明及当前活动条款。飞跨的翻译和多开功能不能改变卖家的参加资格。 |
| [工具接入](https://help.feikua.net/doc/agent/cli-features.html) | 能否在现有 AI 对话里读取商品页？ | 飞跨 CLI 可在授权店铺提取页面可见信息。核对字段含义与读取结果后再考虑复用。 |
| [经营分析](https://help.feikua.net/doc/agent/product-guide.html) | 表格里的价格差能不能直接算亏损？ | 飞跨 Agent 可对照已有资料，但售价差异没有计入佣金、物流或其他费用，不能据此判断订单利润。 |

</details>

---

[Ozon Seller 俄文入口](https://seller.ozon.ru/) · [Ozon 卖家知识库（俄文）](https://seller-edu.ozon.ru/libra) · [飞跨多窗口核价示例](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/scenarios/multi-store-management.md) · [多店任务的两种做法](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/scenarios/ai-store-management.md) · [跨平台店铺管理](https://github.com/Jeiju1987/cross-border-ecommerce-browser) · [飞跨浏览器官网](https://www.feikua.net/)

<p align="center"><img src="docs/icon.svg" width="64" alt=""></p>
<h1 align="center">豚豚顺路匹配</h1>

一条求助先问最有可能接单的几位同学，其他人不会收到群发消息。

[▶ 在线体验](https://tuntun.citygenius.top/studio?agent=11&order=15) · [🏠 数命平台总站](https://hub.citygenius.top/) · [演示视频](https://c.wss.ink/f/hvqagdkqwk4)（至 12 月 26 日）

## 先筛选再排序

排除已拉黑、约定时段没空或起接积分高于本单的同学。其余人按距离、空闲时间、意愿和信用排序，四项最高分别贡献 35、15、30 和 20 分。

## 为什么选这几个人

每位候选人旁都列出距离、还空闲多少分钟、意愿和信用。距离由虚构楼栋换算，不读取手机定位。同学喜欢这类任务时，意愿增加 15 点，最高 100 点。

## 什么时候再问一轮

每轮最多问 3 人。全部拒绝后，主人重新确认公开地点，才会询问下一组，不重复打扰同一人。点击「重算 10 单」后，系统根据虚拟候选人的空闲、距离、意愿和信用逐轮模拟。没有全部接单时不计算平均轮次。

本项目使用虚拟同学和虚拟积分，单笔最多 50 积分，不接入真实支付。

[匹配规则与示例](docs/overview.md)

多人同时访问：单独体验请在各自的浏览器中开启 Demo；要协作完成同一笔订单，请关闭 Demo，在不同设备或独立浏览器配置中分别登录求助方和接单方账号，订单进度会实时同步。

## 本地体验

运行 `bash start.sh` 后打开[本单工作台](http://127.0.0.1:4180/studio?agent=11&demo=1&order=15)。也可进入[独立演练](http://127.0.0.1:4180/deliverable?agent=15)，演练数据与登录订单分开。右上角 Demo 使用虚拟同学和积分，关闭后登录可用实时订单。在线对话需要配置 OpenDesign，详见运行指南。

## 使用画面

[![候选排序](docs/screenshots/01.png)](docs/screenshots/01.png) [![四项分值](docs/screenshots/02.png)](docs/screenshots/02.png) [![询问轮次](docs/screenshots/03.png)](docs/screenshots/03.png) [![邀请记录](docs/screenshots/04.png)](docs/screenshots/04.png) [![手机端](docs/screenshots/05.png)](docs/screenshots/05.png)

[系统架构](docs/architecture.png) · [运行指南](docs/guide.md)

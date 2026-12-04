# 跨境设备培训的双工位实操见证与补考

## 现场资料

cells 定义模拟练习台允许的环节、共用 instrument 和手盘协议。lab 的 panel 是按键来件，robot 是台架实况。legacy 的 seq 只在 boot 中有效。observed 的 teacher 是实际在场见证；passports 记录机构已签发的分项，skills 给资质和下一阶段前置项。

seating 的实际就坐和场次由签到终端提供，时刻为公共演练时标，区间末尾不含端点。不同台架资质不能自动通用。第三台有自己不共用的仪表，仅用单台练习。

## 本地终端

使用 Node.js 24，所有设备、工位及订单标识均为合成数据。启动将监听回环地址的临时端口，并输出含 port 的 JSON。需要固定本地端口时使用第二个参数。多个终端可以分别启动，可从下列现场资料拆分出各自所需的数据流。

    node tools/station.mjs inputs.json
    npm test

本地通讯使用 TCP 和逐行 UTF-8 JSON。按流名读取的请求包含 op=read、stream、cursor、size。游标是从 0 开始的数组位置，页长取 1 至 100。替身回复 kind=page、stream、next、end、records。一页读取未推进其他连接，游标不是业务时间。

送入替身的指令包含 op=submit、id 和 data。终端把收到的内容写到自己的标准输出，并回 kind=receipt 及原 id。收讫仅表示消息抵达终端，业务行为及设备结果由对应来件证明。

## 补办业务资料

appointments 为已确认时窗与可接受的重做或迁移。instruments 的 windows 为设备可供实际操作的时段，右端不含；无需更换系统时钟。stageDurations 给两类实操所需时段。witnessBridges 描述新台可接收的见证侧及检查条件，范围只对所列工位及原练习有效。late-witness 同时给实际发生与到达时刻。桥接时原侧见证必须仍能证明原学员与动作，下一次进一步资格只能依据教员确已见证并接受的实物结果。

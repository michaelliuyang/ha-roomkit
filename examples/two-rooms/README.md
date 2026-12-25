# Two rooms, two lights

[HA RoomKit](../../README.md) · [中文示例](#中文示例)

This is a design exercise. All dimensions and device names are fictional. You can do it on paper without Home Assistant.

## Sketch the rooms

Draw a 6 m × 3.2 m rectangle. North is up. Split it down the middle into a bedroom on the west and a study on the east. Ignore wall thickness. Each room has a 0.9 m doorway centered on its south wall. Mark a ceiling light in the center of each room.

Measure east and north from the southwest corner of the **whole plan**. Give both lights the display name “Ceiling”. Use separate fixture keys to tell them apart.

| Room | Position (east, north) | Fixture key | Fictional HA entity | Initial state |
| --- | --- | --- | --- | --- |
| Bedroom | 1.5 m, 1.6 m | `bedroom.ceiling` | `light.demo_bedroom` | On |
| Study | 4.5 m, 1.6 m | `study.ceiling` | `light.demo_study` | Off |

A fixture key identifies a spot in the model. The entity identifies the device reporting its state. Replacing a bulb can change the entity without moving the fixture.

## Optional prompt for a coding assistant

> Draw a standalone isometric preview using the dimensions and fixture table above. Cut away the south walls for visibility. Show the bedroom in warm light and the study in cool ambient light. Label both fixtures “Ceiling”. Add local test controls for each fixture. Keep the two states independent and use no network requests. List any dimensions you had to assume.

## Check the behavior

Start each check from the initial state in the table.

| Try this | Expected result |
| --- | --- |
| Receive an “on” update for the study | Both rooms are lit. The count rises from one to two. |
| Request “off” for the bedroom and delay the reply | The bedroom shows a pending action. Only a confirmed “off” update reduces the count to zero. |
| Mark the bedroom light unavailable | Show zero confirmed on and one unavailable. Disable its switch. |
| Rename both lights to “Main” | Each still updates its original room. |

If the wrong room changes, first compare the fixture key and entity in that row. A label alone cannot distinguish the two lights.

## 中文示例

这是纸上就能完成的设计练习。所有尺寸和设备名称均为虚构，无需连接 Home Assistant。

画一个东西宽 6 米、南北深 3.2 米的长方形，北朝上，从中间平分成西侧卧室和东侧书房。忽略墙厚。每间房的南墙正中留 0.9 米宽的门洞，在房间中心标一盏灯，两盏都叫「顶灯」。

以**整个户型的西南角**为原点，向东、向北量取坐标。

| 房间 | 坐标（东，北） | 模型灯位 | 虚构 HA 实体 | 初始状态 |
| --- | --- | --- | --- | --- |
| 卧室 | 1.5 米，1.6 米 | `bedroom.ceiling` | `light.demo_bedroom` | 开 |
| 书房 | 4.5 米，1.6 米 | `study.ceiling` | `light.demo_study` | 关 |

模型灯位代表空间中的位置，实体负责报告设备状态。将来换灯泡时，可能需要换实体，灯位可以保留。

### 可以交给 AI 编程助手的任务

> 按上面的尺寸和灯位表做一个独立的等轴测预览。隐藏南墙，方便观察室内。卧室用暖光照亮，书房只保留偏冷的环境光。两盏灯都标为「顶灯」，各有一个本地测试开关，状态互不影响。不要发起网络请求。列出你自行假设的尺寸。

### 如何检查

每次都从表格里的初始状态开始。

| 操作 | 预期结果 |
| --- | --- |
| 收到书房开灯的状态更新 | 两个房间都亮起，开灯数从 1 变成 2 |
| 请求关闭卧室灯，暂缓返回结果 | 卧室显示等待中，确认关闭后开灯数才变成 0 |
| 把卧室灯标为不可用 | 显示 0 路确认开启、1 路不可用，禁用卧室灯的开关 |
| 两盏灯都改名为「主灯」 | 每盏灯依然只影响原来的房间 |

如果亮错了房间，先核对该行的灯位和实体。仅靠显示名称无法区分这两盏灯。

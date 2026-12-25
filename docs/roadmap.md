# Roadmap

[HA RoomKit](../README.md) · [中文版](#中文版)

The first milestone is a small dashboard someone else can reproduce. These checks describe the public repository.

- [x] **Design preview.** Publish a [fictional floor plan](../examples/two-rooms/README.md) with a lighting state table and a modeling prompt.
- [ ] **Offline demo.** Run the two rooms from a clean checkout without an HA account. Each light should pass all four checks in the example.
- [ ] **Room customization.** Change the bedroom width, reposition the light, and verify that the study still responds to its own fixture key.
- [ ] **Read-only connection.** Link one light to Home Assistant. Verify updates from the wall switch and make unavailable states visible.
- [ ] **Single-light control.** Enable one verified light. Test confirmation, rejection, timeout, and reconnection. Never replay a missed command on reconnect.
- [ ] **First release.** Have a new user reproduce these steps on a phone or tablet using published instructions. Document installation, removal, and licensing.

Automatic reconstruction from photos, whole-home automations, and voice control are outside the first release.

## 中文版

首版目标是让第一次接触项目的人能独立搭起一个小面板。以下进度只对应公开仓库。

- [x] **设计预览。** 发布[虚构户型](../examples/two-rooms/README.md#中文示例)、灯光状态表和建模提示词。
- [ ] **离线演示。** 从干净的仓库副本启动双房间场景，无需 HA 账号，两盏灯通过示例中的四项检查。
- [ ] **户型定制。** 修改卧室宽度并移动灯位，确认书房仍响应原来的灯位标识。
- [ ] **只读接入。** 连接一盏 HA 灯，核对墙壁开关的状态回传和不可用提示。
- [ ] **单灯控制。** 逐灯授权，测试确认、拒绝、超时和重连。恢复连接后不重发旧指令。
- [ ] **首版发布。** 由新用户在手机或平板上按文档完成上述步骤，补齐安装、移除与许可说明。

照片自动重建全屋、全屋自动化和语音控制留待后续评估。

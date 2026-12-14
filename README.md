# AI Based Testing System Skills

这个仓库提供 SPECUS 受管角色可引用的技能。每项技能采用 Agent Skills 目录格式。`specus-skills.json` 声明包、角色、宿主和技能位置。角色模板引用已核验的仓库提交，运行时由 SPECUS 权限和当次装载清单控制访问。

| 技能包 | 角色／宿主 | 技能 |
|---|---|---|
| `master-intake-evidence` | Master／服务器同机宿主 | [钉钉提测依据](skills/dingtalk-evidence/SKILL.md) |
| `leader-planning-evidence` | Tester Leader／Runner | [TAPD 测试依据](skills/tapd-test-basis/SKILL.md) |

技能依赖项是受管能力标识。平台通过已登记的连接提供受限只读访问。仓库只存工作方法，不包含凭据、企业对象编号、私有业务数据或环境配置。内容可通过合成对端验收，与真实渠道和真实供应方连通性分别记录。

# azure-spot-vm-watchdog

[English](README.md)

这是一个 n8n 工作流，用于轮询一台现有 Azure VM 的电源状态。当状态符合条件时，它会在每日维护时段内解除分配 VM，并在维护时段外启动 VM。对于被驱逐后仍保留的 Azure Spot VM，后续轮询可以尝试重新启动。Spot VM 自动恢复不保证成功。本工作流无法恢复已删除的 VM，也无法检查应用程序健康状态。

## 核心功能

- 每日定时解除分配和启动，支持三个可配置的维护时段。
- 使用 n8n 宿主 VM 的系统分配托管标识，无密钥访问 Azure Resource Manager。
- 从单一配置节点构建动态 Azure URL，并在目标 VM 范围内分配自定义 RBAC 角色。
- 默认每分钟轮询一次，使用 UTC，导出的工作流处于未激活状态。

## 工作原理

1. **Schedule Trigger** 默认每分钟执行一次。**Workflow Configuration** 记录当前时间和目标配置。必填配置未通过校验时，**Validate Configuration** 在发出任何 Azure 请求前结束本次运行。
2. **Get Azure Token** 调用 Azure 实例元数据服务（IMDS），使用 `Metadata: true`、API 版本 `2018-02-01` 和资源 `https://management.azure.com/` 获取 ARM 访问令牌。随后 **Get VM Status** 使用该令牌读取 `instanceView`。
3. **Is Maintenance Time** 选择一条分支。无论走哪条分支，响应中都必须恰好有一条 `PowerState/` 记录，才可能发出电源操作请求。

| 采样时间 | Azure 电源状态 | 工作流操作 |
| --- | --- | --- |
| 任一维护时段内 | `running` 或 `stopped` | 请求解除分配 |
| 所有维护时段外 | `stopped` 或 `deallocated` | 请求启动 |
| 任一时间 | 其他状态，或缺失、格式异常、有歧义的状态响应 | 跳过电源操作 |

三个 ARM 请求均使用 Compute API 版本 `2025-04-01`。HTTP 请求失败时，本次运行结束，不会立即重试。随后的计划运行会重新读取状态。`202 Accepted` 表示 Azure 已接受请求，最终电源状态需在 Azure 中确认。 [实例视图](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/instance-view?view=rest-compute-2025-04-01) · [启动](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/start?view=rest-compute-2025-04-01) · [解除分配](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/deallocate?view=rest-compute-2025-04-01)

## 架构图

![控制 VM 上的 n8n 从本机 IMDS 获取令牌，并通过 Azure Resource Manager 管理独立的目标 VM](assets/architecture.svg)

真实的 n8n 编辑器截图待补充至 `assets/workflow.png`。

## 部署前提

- 在 Azure 公有云的一台独立、常驻运行的 Azure VM 上自托管 n8n。使用支持[工作流导出文件](workflow.json)所列节点版本的 n8n，并在自己的实例中确认可以导入。
- 执行工作流的 n8n 进程或工作进程能直连 `169.254.169.254`，并通过 HTTPS 访问 `management.azure.com`。使用容器时，应从实际执行工作流的容器验证连通性。IMDS 流量须绕过 HTTP 代理。
- 已存在的目标 VM。若希望在驱逐后尝试恢复 Spot VM，请将目标的驱逐策略设为 **Deallocate（解除分配）**。被 **Delete（删除）** 策略移除的 VM 无法启动。 [Azure Spot VM](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
- Azure 操作人员需要有权限启用控制 VM 的托管标识、在可分配范围内创建自定义角色，并在目标 VM 范围内分配该角色。下方命令使用已登录的 Azure CLI 会话和 Bash。

## 配置 Azure Managed Identity

1. 在 Azure 门户打开运行 n8n 的**控制 VM**，选择 **Identity（标识）**。
2. 在 **System assigned（系统分配）** 下将状态设为 **On（开启）**，然后保存。
3. 复制该标识的 **Object (principal) ID（对象/主体 ID）**，供分配角色时使用。工作流使用控制 VM 的 IMDS 端点，无需配置 n8n 凭据或客户端密钥。

[启用 VM 托管标识](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-configure-managed-identities) · [通过 IMDS 获取令牌](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)

## 配置 Azure RBAC 最小权限

[azure-role.json](azure-role.json) 仅授予以下 Azure 管理平面操作权限。

| 操作权限 | 用途 |
| --- | --- |
| `Microsoft.Compute/virtualMachines/instanceView/read` | 读取 VM 的运行时电源状态 |
| `Microsoft.Compute/virtualMachines/start/action` | 请求启动 |
| `Microsoft.Compute/virtualMachines/deallocate/action` | 请求解除分配 |

1. 在本地将 `azure-role.json` 复制为 `azure-role.local.json`。将 `AssignableScopes` 的占位符替换为目标 VM 所在的订阅和资源组。这个资源组决定角色可在哪个范围内分配。
2. 在项目目录中替换下方 Shell 命令的占位符并执行。角色分配以**目标 VM** 的资源 ID 为范围，授权给**控制 VM** 的托管标识。

~~~bash
subscription_id='YOUR_SUBSCRIPTION_ID'
resource_group='YOUR_RESOURCE_GROUP'
vm_name='YOUR_VM_NAME'
principal_id='YOUR_CONTROLLER_IDENTITY_PRINCIPAL_ID'
vm_scope="/subscriptions/$subscription_id/resourceGroups/$resource_group/providers/Microsoft.Compute/virtualMachines/$vm_name"

az account set --subscription "$subscription_id"
role_id=$(az role definition create --role-definition azure-role.local.json --query name --output tsv)
az role assignment create --assignee-object-id "$principal_id" \
  --assignee-principal-type ServicePrincipal --role "$role_id" --scope "$vm_scope"
~~~

等待角色分配生效后再测试。控制 VM 的托管标识只需要上述三项操作权限。 [Azure 自定义角色](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles) · [Compute 权限](https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/compute) · [使用 Azure CLI 分配角色](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-cli)

## 导入 n8n 工作流

1. 将 [workflow.json](workflow.json) 保存到本地。在 n8n 中新建工作流，从编辑器菜单选择 **Import from File（从文件导入）**。
2. 在 **Workflow Configuration** 中替换三个目标占位符，并检查下方的维护时段。
3. 在工作流设置中检查时区和执行历史选项。测试期间保持未激活或未发布状态。 [n8n 导入说明](https://docs.n8n.io/workflows/export-import/) · [工作流设置](https://docs.n8n.io/workflows/settings/)

## 配置参数

| 参数 | 默认值 | 修改位置 |
| --- | --- | --- |
| `subscriptionId` | `YOUR_SUBSCRIPTION_ID` | 在 **Workflow Configuration** 中填写目标订阅 UUID。 |
| `resourceGroup` | `YOUR_RESOURCE_GROUP` | 在 **Workflow Configuration** 中填写目标资源组名称。 |
| `vmName` | `YOUR_VM_NAME` | 在 **Workflow Configuration** 中填写目标 VM 名称。 |
| `window1Start` / `window1End` | `00:00` / `06:00` | **Workflow Configuration** |
| `window2Start` / `window2End` | `12:00` / `13:00` | **Workflow Configuration** |
| `window3Start` / `window3End` | `22:00` / `23:00` | **Workflow Configuration** |
| `currentTime` / `timezone` | 运行时计算 | 保留 **Workflow Configuration** 中的表达式。 |
| 时区 | `UTC` | **Workflow Settings（工作流设置）** |
| 轮询间隔 | 1 分钟 | **Schedule Trigger** |

## 时区与维护时段

- 使用补零的 24 小时制 `HH:mm`。开始时间计入时段，结束时间排除在外。`24:00` 仅可作为结束时间。
- 开始时间晚于结束时间时，时段跨越午夜。例如，`22:30`–`02:00` 包含 `22:30` 和 `00:00`，到 `02:00` 时结束。起止相同会禁用该时段。`00:00`–`24:00` 覆盖全天。
- 三个时段取并集。全部禁用时，每次轮询均处于维护时段外，仍可启动已停止或已解除分配的 VM。要暂停自动化，请停用工作流或取消发布。
- 判断以 **Workflow Configuration** 采样时的本地时钟为准，满足条件的轮询才会发出操作请求。在采用夏令时的时区，被跳过的本地时间没有对应的轮询，重复出现的本地时间可以再次匹配同一时段。 [n8n 定时触发器](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)

## 测试与激活

1. 使用非关键目标 VM，保持工作流未激活。暂时禁用 **Start VM** 和 **Deallocate VM**，手动执行工作流。确认 **Validate Configuration** 进入 true 分支，并检查 **Get VM Status** 是否返回电源状态。妥善保护令牌输出。
2. 在测试工作流中重新启用两个操作节点。让测试 VM 处于运行状态，配置一个包含当前时间的维护时段并手动运行。在 Azure 中确认最终状态为 **Deallocated（已解除分配）**。
3. 修改时段，使当前时间处于时段外，然后手动运行。在 Azure 中确认最终状态为 **Running（正在运行）**。禁用两个操作节点后，用权限范围外或不存在的 VM 验证状态请求会失败。启用定时执行前，验证开始边界、结束边界及跨午夜时段。
4. 恢复预期配置，启用两个操作节点，再根据 n8n 版本发布或激活工作流。首次定时改变电源状态后，检查 Azure 活动日志和 VM 的结果状态。

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| IMDS 请求失败或超时 | 检查控制 VM 是否已启用托管标识，以及执行环境能否直连 IMDS。检查代理和 n8n SSRF 设置。 |
| **Validate Configuration** 进入 false 分支 | 检查订阅 UUID、目标占位符、名称首尾多余的空白，以及全部六个时段参数。 |
| ARM 返回 `401` 或 `403` | `401` 检查令牌响应和 ARM 受众。`403` 检查主体 ID、角色权限、目标范围和权限是否已生效。 |
| ARM 返回 `404` | 检查订阅、资源组、VM 名称，以及该 VM 是否已在 Spot 驱逐时被删除。 |
| Spot VM 一直处于已解除分配状态 | 检查 Azure 活动日志中的启动失败，核查容量、配额、价格限制和当前维护时段。 |
| 手动停止的 VM 再次启动 | 维护时段外，满足条件的 VM 会被启动，停止原因不影响判断。如需持续保持停机，请先停用工作流或取消发布。 |

## 安全注意事项

- 限制对控制 VM 和 n8n 工作流编辑功能的访问。能访问 IMDS 的运行环境均可申请控制 VM 托管标识的令牌。避免向不受信任的用户或工作负载暴露 IMDS。
- 如果 n8n 的 SSRF 防护拦截了 IMDS，仅在允许该访问的可信专用实例上，将 `169.254.169.254/32` 加入 IP 允许列表。保留其他 SSRF 防护。 [n8n SSRF 防护](https://docs.n8n.io/hosting/securing/ssrf-protection/)
- 导出的工作流已关闭成功、失败和手动执行记录以及执行进度的保存。实时手动运行输出或诊断信息仍可能显示令牌。避免固定输出数据、启用详细请求日志或分享已填入真实配置的导出文件。请勿将目标资源标识和实际令牌提交到公开仓库。

## 已知限制

- 每个工作流只管理一台现有 VM。Spot 恢复依据观测到的电源状态，同一规则也适用于普通 VM 和手动停机。容量、配额或价格限制可能导致恢复失败。
- 每次运行最多发出一次电源操作请求。工作流的超时为 25 秒，未实现 ARM 操作结果轮询、分布式锁或退避。Azure 状态可能延迟更新，后续轮询、手动运行或多个工作流副本可能重复提交请求，或与尚未完成的操作冲突。每台目标 VM 只启用一份工作流，并避免并行手动运行。
- 电源状态本身无法反映来宾操作系统或应用程序的健康状态。VM 解除分配后，存储和其他附加资源仍可能产生费用。
- 导出的令牌请求使用 Azure VM 的 IMDS 和公有云 ARM 端点，运行工作流的 Azure VM 需要能直连 IMDS。该工作流暂不支持其他托管标识端点。

## 开源许可证

[MIT 许可证](LICENSE)适用于本项目自身的原创内容。Azure 和 n8n 保留各自的许可证和商标。

项目历史见[更新日志](CHANGELOG.md)。

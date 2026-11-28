# azure-spot-vm-watchdog

[简体中文](README.zh-CN.md)

An n8n workflow that polls the power state of one existing Azure VM, deallocates it during daily maintenance windows, and starts it outside those windows when its state qualifies. For an Azure Spot VM retained after eviction, a later poll can attempt to start it again. Spot recovery is best effort and may fail. The workflow cannot recover a deleted VM or check application health.

## Features

- Daily scheduled deallocation and startup, with three configurable maintenance windows.
- Keyless Azure Resource Manager authentication using the n8n host VM's system-assigned managed identity.
- Dynamic Azure URLs based on a single configuration node, with a custom RBAC role assigned to the target VM.
- One-minute polling, UTC, and an inactive workflow export.

## How it works

1. **Schedule Trigger** runs once a minute by default. **Workflow Configuration** captures the current time and target settings. **Validate Configuration** stops the run before any Azure request when required settings fail validation.
2. **Get Azure Token** requests an ARM access token from Azure Instance Metadata Service (IMDS) using `Metadata: true`, API version `2018-02-01`, and resource `https://management.azure.com/`. **Get VM Status** then reads `instanceView` with that token.
3. **Is Maintenance Time** selects exactly one branch. Each branch requires exactly one `PowerState/` entry in the response before it can request an action.

| Sampled time | Azure power state | Workflow action |
| --- | --- | --- |
| Inside any window | `running` or `stopped` | Request deallocation |
| Outside every window | `stopped` or `deallocated` | Request start |
| Either | Other states or a missing, malformed, or ambiguous status response | No power request |

The workflow uses Compute API version `2025-04-01` for all three ARM requests. It stops a run on HTTP failures, with no immediate retries. The next scheduled run reads the state again. A `202 Accepted` response means Azure accepted the request. Check the eventual power state in Azure. [Instance View](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/instance-view?view=rest-compute-2025-04-01) · [Start](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/start?view=rest-compute-2025-04-01) · [Deallocate](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/deallocate?view=rest-compute-2025-04-01)

## Architecture

![n8n on a controller VM reads a local IMDS token and manages a separate target VM through Azure Resource Manager](assets/architecture.svg)

A real n8n editor screenshot is pending at `assets/workflow.png`.

## Prerequisites

- A separate, always-on Azure VM in Azure public cloud running self-hosted n8n. Use an n8n version that supports the node versions in [the workflow export](workflow.json) and confirm import in your instance.
- The n8n process or worker executing the workflow can reach `169.254.169.254` directly and `management.azure.com` over HTTPS. For containers, verify reachability from the executing container. Keep IMDS traffic off the HTTP proxy.
- An existing target VM. To attempt Spot recovery after eviction, configure the target with the **Deallocate** eviction policy. Azure cannot start a VM that the **Delete** policy removed. [Azure Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
- An Azure operator with permission to enable the controller identity, create a custom role at its assignable scope, and assign the role at the target VM scope. The commands below use an authenticated Azure CLI session and Bash.

## Configure Azure Managed Identity

1. In Azure Portal, open the **controller VM** that runs n8n. Select **Identity**.
2. Under **System assigned**, set **Status** to **On** and select **Save**.
3. Copy the identity's **Object (principal) ID** for the role assignment. The workflow uses the controller's IMDS endpoint and requires no n8n credential or client secret.

[Enable a VM managed identity](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-configure-managed-identities) · [Acquire a token through IMDS](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)

## Grant least-privilege Azure RBAC

[azure-role.json](azure-role.json) grants only the following Azure management-plane actions.

| Action | Purpose |
| --- | --- |
| `Microsoft.Compute/virtualMachines/instanceView/read` | Read the VM's runtime power state |
| `Microsoft.Compute/virtualMachines/start/action` | Request startup |
| `Microsoft.Compute/virtualMachines/deallocate/action` | Request deallocation |

1. Copy `azure-role.json` locally to `azure-role.local.json`. Replace the placeholders in `AssignableScopes` with the target VM's subscription and resource group. This resource group determines where the role is available for assignment.
2. In the project directory, replace the shell placeholders below and run the commands. The assignment uses the resource ID of the **target VM** as its scope and grants the role to the **controller VM** identity.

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

Allow time for the assignment to propagate before testing. The controller identity needs only the three actions above. [Azure custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles) · [Compute permissions](https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/compute) · [Assign roles with Azure CLI](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-cli)

## Import the n8n workflow

1. Save [workflow.json](workflow.json) locally. In a new n8n workflow, use the editor menu and select **Import from File**.
2. In **Workflow Configuration**, replace the three target placeholders and review the windows below.
3. In workflow settings, check the timezone and execution history options. Keep the imported workflow inactive or unpublished while testing. [n8n import instructions](https://docs.n8n.io/workflows/export-import/) · [Workflow settings](https://docs.n8n.io/workflows/settings/)

## Configuration

| Setting | Default | Where to change it |
| --- | --- | --- |
| `subscriptionId` | `YOUR_SUBSCRIPTION_ID` | **Workflow Configuration**. Enter the target subscription UUID. |
| `resourceGroup` | `YOUR_RESOURCE_GROUP` | **Workflow Configuration**. Enter the target resource group name. |
| `vmName` | `YOUR_VM_NAME` | **Workflow Configuration**. Enter the target VM name. |
| `window1Start` / `window1End` | `00:00` / `06:00` | **Workflow Configuration** |
| `window2Start` / `window2End` | `12:00` / `13:00` | **Workflow Configuration** |
| `window3Start` / `window3End` | `22:00` / `23:00` | **Workflow Configuration** |
| `currentTime` / `timezone` | Computed at run time | Keep these expressions in **Workflow Configuration**. |
| Timezone | `UTC` | **Workflow Settings** |
| Poll interval | 1 minute | **Schedule Trigger** |

## Timezone and maintenance windows

- Use zero-padded 24-hour `HH:mm` values. A start is inclusive and an end is exclusive. `24:00` is valid as an end boundary only.
- A start later than the end spans midnight. For example, `22:30`–`02:00` includes `22:30` and `00:00`, and excludes `02:00`. Equal bounds disable that window. `00:00`–`24:00` covers the full day.
- The windows are combined as a union. When all three are disabled, every poll is outside maintenance and can start a stopped or deallocated VM. To suspend automation, deactivate or unpublish the workflow.
- The decision uses the local clock time sampled by **Workflow Configuration**. Actions occur on eligible polls. With a DST-observing timezone, skipped local times have no corresponding poll and repeated local times can match the same window again. [n8n Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/)

## Test and activate

1. Use a non-critical target VM and keep the workflow inactive. Temporarily disable **Start VM** and **Deallocate VM**. Execute the workflow manually and check that **Validate Configuration** takes its true branch and **Get VM Status** returns a power state. Keep token output private.
2. Re-enable both action nodes on the test workflow. With the test VM running, configure a window that includes the current time and run manually. Confirm that Azure eventually reports **Deallocated**.
3. Change the windows to exclude the current time and run manually. Confirm that Azure eventually reports **Running**. Check an out-of-scope or missing VM with the power nodes disabled and confirm the status request fails. Exercise the inclusive start, exclusive end, and an overnight window before relying on the schedule.
4. Restore the intended configuration, enable both action nodes, and publish or activate the workflow as required by your n8n version. Check Azure Activity Log and the resulting VM state after the first scheduled change.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| IMDS fails or times out | Check that the controller identity is enabled and the executing runtime reaches IMDS directly. Check proxy and n8n SSRF settings. |
| **Validate Configuration** takes its false branch | Check the subscription UUID, target placeholders, extra whitespace in names, and all six window values. |
| ARM returns `401` or `403` | For `401`, check the token response and ARM audience. For `403`, verify the principal ID, role actions, target scope, and propagation. |
| ARM returns `404` | Verify the subscription, resource group, VM name, and whether a Spot eviction deleted the VM. |
| A Spot VM stays deallocated | Check the Azure Activity Log for failed start requests and verify capacity, quota, price limits, and the current maintenance window. |
| A manually stopped VM starts again | Outside maintenance, the workflow starts eligible VMs regardless of what stopped them. Deactivate or unpublish it before a manual stop that must persist. |

## Security

- Restrict access to the controller VM and n8n workflow editing. Any runtime with IMDS access can request a token for the controller identity. Avoid exposing IMDS to untrusted users or workloads.
- If n8n SSRF protection blocks IMDS, use an explicit `169.254.169.254/32` IP allowlist entry only on a trusted, dedicated instance where that access is authorized. Keep other SSRF protections enabled. [n8n SSRF protection](https://docs.n8n.io/hosting/securing/ssrf-protection/)
- The export disables saved successful, failed and manual executions and execution progress. Tokens can still appear in live manual output or diagnostics. Avoid pinning outputs, enabling verbose request logging, or sharing a configured export. Keep the target identifiers and rendered tokens out of the public repository.

## Known limitations

- One existing VM per workflow. Spot recovery relies on observed power state, so the same rules also apply to regular VMs and manual stops. An unavailable allocation, quota, or price constraint can prevent recovery.
- Each run issues at most one power request. The export has a 25-second workflow timeout and performs no ARM operation polling, distributed locking, or backoff. Azure state may lag, and later polls, manual runs, or multiple workflow copies may repeat or conflict with an in-flight operation. Use one active workflow per target and avoid concurrent manual runs.
- Power state alone does not establish guest OS or application health. While deallocated, storage and other attached resources can still incur charges.
- The exported token request uses Azure VM IMDS and the public ARM endpoint. It needs an Azure VM runtime with direct IMDS access. The supplied workflow does not support other managed identity endpoints.

## License

[MIT License](LICENSE) applies to this project's original content. Azure and n8n retain their respective licenses and trademarks.

Project history is recorded in the [changelog](CHANGELOG.md).

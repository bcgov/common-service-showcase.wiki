# Transferring Files to Azure VMs Using Azure Bastion

This guide explains how to securely transfer files to Azure Virtual Machines that are behind Azure Bastion, which doesn't natively support file transfers.

## Option 1: Use a Local SSH Tunnel via Azure Bastion + SCP

This method creates a secure tunnel through Azure Bastion to your VM and uses SCP for file transfer.

### Step 1: Create an SSH Tunnel

First, establish an SSH tunnel using the Azure CLI:

```bash
az network bastion tunnel \
  --name d94cca-dev-vwan-spoke-bastion \
  --resource-group d94cca-dev-networking \
  --target-resource-id /subscriptions/56358ccd-64df-4586-98cc-f472e4c7323f/resourcegroups/d94cca-dev-networking/providers/Microsoft.Compute/virtualMachines/css-ai-dev-linux \
  --resource-port 22 \
  --port 50022
```

This command:
- Creates a tunnel through the specified Azure Bastion host
- Connects to the target VM identified by its resource ID
- Maps the VM's SSH port (22) to your local port 50022

### Step 2: Transfer Files Using SCP

Once the tunnel is active, use SCP to transfer files through it:

```bash
scp -i keys/<key />.pem -P 50022 <local_file> azureuser@127.0.0.1:<remote_path>
```

Replace:
- `<local_file>` with the path to the file you want to upload
- `<remote_path>` with the destination path on the VM (e.g., `/home/azureuser/`)

### Example

To upload a configuration file to the VM's home directory:

```bash
scp -i keys/<key />.pem -P 50022 <local path to the file> azureuser@127.0.0.1:/home/azureuser/
```

## Security Considerations

- Keep your SSH private key secure and never share it
- Consider using key rotation for better security
- The tunnel is only active while the `az network bastion tunnel` command is running
- All traffic is encrypted through the SSH tunnel

## Troubleshooting

- If connection fails, verify the Bastion service is running
- Ensure your SSH key has the correct permissions (`chmod 600` for the .pem file)
- Check that your user account has proper access to the VM
- Verify the target VM is running and accepts SSH connections


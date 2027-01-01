# Deploying Public and Private Virtual Machines with Azure Bastion Access

## Objective

Create a segmented Azure virtual network with a public Linux virtual machine reachable by SSH, a private Linux virtual machine with no public IP address, and Azure Bastion for browser-based access to the private virtual machine.

## Resources Created

- Virtual network `dev-vnet1` in East US with address space `10.0.0.0/16`
- Subnets `publicsubnet` (`10.0.1.0/24`), `privatesubnet` (`10.0.2.0/24`), and `AzureBastionSubnet` (`10.0.3.0/26`)
- Ubuntu 24.04 LTS virtual machine `publicvm`, Standard B1s, private IP address `10.0.2.5`, public IP address `20.124.190.129`
- Ubuntu 24.04 LTS virtual machine `privatevm`, Standard B2s, private IP address `10.0.2.4`, no public IP address
- Azure Bastion host `dev-vnet1-bastion`, Standard tier, with public IP address `dev-vnet1-IPv4`
- Network security groups `publicvm-nsg` and `privatevm-nsg`, network interfaces, and SSH keys `publicvm_key` and `privatevm_key`

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Create the virtual network

Created `dev-vnet1` in East US with address space `10.0.0.0/16` and Azure provided DNS, with separate subnets for public, private, and Bastion traffic.

![Virtual network overview](images/02-virtual-network-overview.png)

### 2. Deploy the public virtual machine

Deployed `publicvm` running Ubuntu 24.04 LTS on Standard B1s, with private IP address `10.0.2.5` and an associated public IP address for SSH access.

![Public virtual machine](images/03-public-virtual-machine.png)

### 3. Deploy the private virtual machine

Deployed `privatevm` running Ubuntu 24.04 LTS on Standard B2s in `privatesubnet` with private IP address `10.0.2.4` and no public IP address.

![Private virtual machine](images/04-private-virtual-machine.png)

### 4. Configure Azure Bastion

Deployed `dev-vnet1-bastion` in `AzureBastionSubnet` on the Standard tier across availability zones 1, 2, and 3, providing browser-based access to virtual machines on private IP addresses.

![Azure Bastion host](images/05-azure-bastion-host.png)

### 5. Restrict the SSH private key permissions

Used `icacls` in PowerShell to remove inherited permissions on `publicvm_key.pem` and grant read access only to the current user, so the SSH client accepts the private key.

![SSH key permissions](images/06-ssh-key-permissions.png)

## Validation

Connected to `publicvm` by SSH over its public IP address and reached the Ubuntu 24.04.4 LTS shell with private IP address `10.0.2.5` on `eth0`. Then connected to `privatevm` through Azure Bastion and reached its shell at private IP address `10.0.2.4`, confirming access to the private virtual machine without a public IP address.

![Connect to public VM](images/07-connect-to-public-vm.png)

![Connect via Bastion](images/08-connect-via-bastion.png)

## Key Learnings

- Segmenting a virtual network into public, private, and Bastion subnets
- Deploying Linux virtual machines with SSH key authentication
- Keeping a virtual machine private by giving it no public IP address
- Azure Bastion for browser-based access to private virtual machines
- Restricting SSH private key file permissions with `icacls`

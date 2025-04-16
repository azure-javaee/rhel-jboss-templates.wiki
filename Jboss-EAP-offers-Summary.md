
## Notice
> rhel-jboss-templates vmss offers have been hided in Azure Portal since [25-03](https://issues.redhat.com/browse/COMPAZ-160).

## Images used in offer(until 2025-2-18)

**URL pattern to create offer** 

```
https://portal.azure.com/#create/<publisher>.<offer>
https://portal.azure.com/#create/<publisher>.<offer><plan>
```

### Images used by BYOS offers

|Publisher | Offer     | JDK Version                 | SKU                  | Version | 
|-----------|----------|----------------------------|----------------------|---------|
| RedHat   | rhel-byos | eap8-openjdk17, eap8-openjdk11 | rhel-lvm94-gen2 | latest  |
| RedHat   | rhel-byos | Others                     | rhel-lvm86-gen2 | latest  |

### Images used by PAYG offers

| Publisher | Offer     | JDK Version                 | SKU                  | Version | 
|-----------|----------|----------------------------|----------------------|---------|
| RedHat    | rh-jboss-eap    | eap74-openjdk8   | rh-jboss-eap74-jdk8-rhel8       | latest         |
| RedHat    | rh-jboss-eap    | eap74-openjdk11  | rh-jboss-eap74-jdk11-rhel8      | latest         |
| RedHat    | rh-jboss-eap    | eap74-openjdk17  | rh-jboss-eap74-jdk17-rhel8      | latest         |
| RedHat    | rh-jboss-eap    | eap8-openjdk11   | rh-jboss-eap8-jdk11-rhel9       | latest  |
| RedHat    | rh-jboss-eap    | eap8-openjdk17   | rh-jboss-eap8-jdk17-rhel9       | latest  |



## Offers and links
|OfferTType   | Publisher | Offer            | SKU                          | Portal |
|------------|-----------|------------------|------------------------------|--------|
|EAP on ARO  | Redhat    | jboss-eap-aro    | jboss-eap-aro                | [Link](https://portal.azure.com/#create/redhat.jboss-eap-aro) |
|Payg-single | Redhat    | eap-single-server| eap7-rhel-payg-single-server | [Link](https://portal.azure.com/#create/redhat.eap-single-server) |
|Byos-single | Redhat    | eap-single-server| eap7-rhel-byos-single-server | [Link](https://portal.azure.com/#create/redhat.eap-single-server) |
|~~Payg-VMSS~~   | ~~Redhat~~    | ~~eap-vmss~~         | eap7-rhel-payg-vmss          | [Link](https://portal.azure.com/#create/redhat.eap-vmss) |
|~~Byos-VMSS~~   | ~~Redhat~~    | ~~eap-vmss~~         | eap7-rhel-byos-vmss          | [Link](https://portal.azure.com/#create/redhat.eap-vmss) |
|Payg-multivm| Redhat    | jboss-eap-rhel   | eap7-rhel-payg-multivm       | [Link](https://portal.azure.com/#create/redhat.jboss-eap-rhel) |
|Byos-multivm| Redhat    | jboss-eap-rhel   | eap7-rhel-byos-multivm       | [Link](https://portal.azure.com/#create/redhat.jboss-eap-rhel) |



## FAQ
1. How to list redhat images

    Use [az-vm-image-list](https://learn.microsoft.com/en-us/cli/azure/vm/image?view=azure-cli-latest#az-vm-image-list)
  
    ```
    az vm image list --offer rhel-byos --publisher RedHat --all --output table
    
    az vm image list --location westus --publisher RedHat --offer RHEL --sku 9_1 --all --output table

    ```

2. How to debug **### Microsoft.Resources/deploymentScripts**
3. How to debug **Microsoft.Compute/virtualMachines/extensions**



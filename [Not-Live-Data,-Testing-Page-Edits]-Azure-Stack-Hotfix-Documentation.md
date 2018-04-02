## Hotfix to prevent an issue where the Network Controller API Service fails to start due to an excessively large object store.

**Issue:** During the Update process for Azure Stack, the Network Controller may crash and cannot be started.  When this happens, network resources and functions in the Azure Stack deployment are unavailable, and new resources cannot be created.

**Applies to:** [1711](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-update-1711), [1712](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-update-1712), [1802](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-update-1802), [1803](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-update-1803)

**Cause:** The In-Memory Object Store (IMOS) database, which the Network Controller uses to store it’s state, can grow to a size larger than the memory available to load it.  When this occurs, the Network Controller is unable to start.

**More information:** This Hotfix is proactive and is designed to prevent the Network Controller from getting into this state.  Failure to apply to apply this Hotfix could result in Network Controller failure and data loss.  It is not meant to remediate environments where this issue has already occurred.  This Hotfix should take a few minutes per physical node to complete.

**Hotfix package properties and download:**
* 1711 (TBD)
* 1712 (TBD)
* 1802 [AzS Hotfix 1.0.180302.3](https://azurestack.azureedge.net/hotfixes/PUPackageHotFix_20180329.1.zip) 
* 1803 (TBD)

# Azure Stack Update Resources
[Manage updates in Azure Stack overview](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-updates)

[Apply updates in Azure Stack](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-apply-updates)

[Monitor updates in Azure Stack using the privileged endpoint](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-monitor-update)
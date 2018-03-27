# March 2018

## Prevent issue where Network Controller API Service fails to start due to excessively large object store

### Issue
During the Patch and Update process for Azure Stack, the Network Controller may crash and cannot be started.  When this happens, network resources and functions in the Azure Stack deployment are unavailable, and new resources cannot be created.

### Cause
The In-Memory Object Store (IMOS) database, which the Network Controller uses to store it’s state, can grow to a size larger than the memory available to load it.  When this occurs, the Network Controller is unable to start.

### Hotfix Information
This patch is proactive, and is meant to prevent the Network Controller from getting into this state.  Failure to apply to apply this patch may result in catastrophic Network Controller failure and data loss.  It is not meant to remediate environments where this issue has already occurred.

### Applies to
1711, 1712, 1802, 1803

### Download 
Insert link here
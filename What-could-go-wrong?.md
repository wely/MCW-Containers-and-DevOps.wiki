Azure services is very fast moving, in fact we have updates weekly or even daily.
Though we're keeping the documentation and hands-on-lab instruction as soon as we could, there could be times where delayed, which results inconsistency with the UI or even raising issues or error.

This wiki page captures several issues that we've encountered during this hands-on-lab:
1) Creating AKS cluster: https://github.com/wely/MCW-Containers-and-DevOps/blob/master/Hands-on%20lab/Before%20the%20HOL%20-%20Containers%20and%20DevOps.md#task-10-create-an-azure-kubernetes-service-cluster
It's recommended to disable RBAC in Authentication section when creating AKS cluster in this lab.
Enabling it would raise additional complexities / issues on the other steps (such as accessing the dashboard, initiating helm, etc.)
# Initial Troubleshooting
Questions to start working a PVC cases. 
Troubleshooting ECS cases is hard. It’s comprised of so many components that it’s difficult to know where is it failing at first glance. Sometimes the customer provides an error message stating that longhorn or vault failed, and you have something to focus on. Some other times you need to dig further and involve ECS Engineering to assist. 

Identify if it’s an ECS issue 
There are several components involved in Private Cloud that can work together with ECS cluster however are not part of ECS , it’s important to know which components is affected since are worked by different Pillars. You may find a quick reference in the following table: 

While opening CDP Management Console(ECS) you will have a look of the different components and can be used in ECS Cluster.  Some of the following components are not directly related to ECS ( like CDE/CML/CDW ) . 

## ECS Overview 
What is CDP Data Services (aka ECS)

CDP Private Cloud Data Services works on top of CDP Private Cloud Base and is the on-premises offering of Cloudera Data Platform (CDP) that brings many of the benefits of the public cloud deployments to on-premises CDP deployments. CDP Private Cloud Data Services lets you deploy and use the Cloudera Data Warehouse (CDW), Cloudera Machine Learning (CML), and Cloudera Data Engineering (CDE) Data Services.

Ref: [https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.1/overview/topics/cdppvc-data-seservices-overview.html](https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.1/overview/topics/cdppvc-data-services-overview.html)

## General outputs to help in the troubleshooting 
Besides asking above questions, you can ask for below outputs to dig further into the issue.

`# alias kubectl='/var/lib/rancher/rke2/bin/kubectl --kubeconfig /etc/rancher/rke2/rke2.yaml'`
`# kubectl get pods -A -o wide --kubeconfig /etc/rancher/rke2/rke2.yaml > /tmp/pods_status_all.txt`

`# echo "+++PODS cdp+++" >> /tmp/pods_status.txt`

`# kubectl -n cdp get pods --kubeconfig /etc/rancher/rke2/rke2.yaml >> /tmp/pods_status.txt`

`# echo "+++PODS kubernetes-dashboard+++" >> /tmp/pods_status.txt`

`# kubectl -n kubernetes-dashboard get pods >> /tmp/pods.txt`

`# echo "+++EVENTS +++" >> /tmp/pods_status_all.txt`

`# kubectl get event -n kubernetes-dashboard >> /tmp/pods.txt`

`# kubectl get pods -A | grep -vai 'running' | grep -vai 'completed'`

If see any issue with an specific pod collect .
`# kubectl logs <POD_NAME> -n <Namespace> --all-containers=true`

`# kubectl describe pod <POD_NAME> -n <Namespace>`

`# kubectl get events -n <Namespace>`

Analyzing the above outputs requires K8s knowledge to identify a root cause. The idea is to analyze only the pods that are not in running or completed state. 
`# kubectl describe and`

`# kubectl log pod `

In order to find out what’s wrong on that pod. The “kubectl get events” output will also help to correlate the messages.

## ECS Cluster and Regular CDP Base Cluster 
What is similar 
    • All nodes in ECS cluster also have AGENTS 
    • All nodes will have a parcel ( ECS cluster nodes will have a parcel for ECS - like 1.5.0, ,  1.5.1 …. ) 
    • PVC Base cluster can collect a BUNDLE . In  ECS cluster you will have a BUNDLE also . 
What is Different 
    • New concept: ECS nodes can be WORKER or MASTER. 
    • You cannot Co-locate Master and worker role on the same ECS host. 
    • Master Node will have ECS SERVER 
    • Worker node will have ECS AGENT 

## ECS Installation 
https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.0/installation-ecs/topics/cdppvc-ecs-install.html
ECS Installation Requirements 
ECS Version 1.5.3 - [https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.](https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.0/installation-ecs/cdppvc-installation-ecs.pdf)[3/installation-ecs/cdppvc-installation-ecs.pdf](https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.0/installation-ecs/cdppvc-installation-ecs.pdf)

## Hardware Requirements for ECS 1.5.0
![Requirements ECS 1.5.0](https://github.com/fgutierrezz/cloudera/blob/main/4.jpg)
*  At least 300GB are needed in /var/lib
*  When observing network issues, you may need to validate firewalld is not running . 
*  When specifying subnet CIDR ranges specify “/20” or “/16” size, we have seen that using “/24” will not work. 

Ref: 
[Known issues rke2](https://docs.rke2.io/known_issues)
[HW requirements](https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.0/installation-ecs/topics/cdppvc-installation-ecs-hardware-requirements.html)

## Compatibility 
Click on “CDP Private Cloud Data Services” to obtain the compatibility between Runtime + ClouderaManager + ECS version 
CDP / CM / ECS version compatible - https://docs.cloudera.com/cdp-private-cloud-upgrade/latest/release-guide/topics/cm-cdh-runtime-versions.html
https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.0/installation-ecs/topics/cdppvc-installation-software-support-matrix-base-and-ds-ecs.html
https://supportmatrix.cloudera.com/

## Known issues and limitations
ECS 1.5.3 - [https://docs.cloudera.com/machine-learning/1.5.3/release-notes-privatecloud/topics/ml-pvc-known-issues-limitations.html](https://docs.cloudera.com/machine-learning/1.5.1/release-notes-privatecloud/topics/ml-pvc-known-issues-limitations.html)?

## Logs location and what data should be collected 
Diagnostic Bundles.
The diagnostic bundle can be collected if the ECS cluster is already installed. You may need to collect the ECS Cluster Bundle, sometimes it also helps to collect the regular cluster bundle (Base Cluster ) .

    1. Diagnostic Bundle from Base Cluster :
From CM UI > Support > Send Diagnostic Data > Target Maximum size 5000(MB) (selecting the ECS cluster)

    2. Diagnostic Bundle from ECS Cluster:
            From DataServices > ManagementConsole > Administration > Diagnostic Data > Run

Additionally, Longhorn also has its own Support Bundle to troubleshoot volumes issues.From CM UI > ECS UI > Storage UI > In the bottom bar, click the "Generate Support Bundle" link. The resulting zip file can be attached to the case.

    • Longhorn / volumes failing. 

## Obtain a bundle
Go to ECS Cluster > Login to the Console Management 


## Known issues 
ECS 1.5.0 - https://docs.cloudera.com/data-warehouse/1.5.0/release-notes/topics/dw-private-cloud-known-issues-general.html

ECS 1.5.1 - https://docs.cloudera.com/management-console/1.5.1/private-cloud-release-notes/topics/mc-private-cloud-known-issues.html

ECS 1.5.2 - https://docs.cloudera.com/management-console/1.5.2/private-cloud-release-notes/topics/mc-private-cloud-known-issues.html

ECS 1.5.3 - [https://docs.cloudera.com/management-console/1.5.](https://docs.cloudera.com/management-console/1.5.2/private-cloud-release-notes/topics/mc-private-cloud-known-issues.html)[3/private-cloud-release-notes/topics/mc-private-cloud-known-issues.html](https://docs.cloudera.com/management-console/1.5.2/private-cloud-release-notes/topics/mc-private-cloud-known-issues.html)

https://docs.rke2.io/known_issues

Requirements for ECS 1.5.0 - https://docs.cloudera.com/cdp-private-cloud-data-services/1.5.0/installation-ecs/topics/cdppvc-installation-software-support-matrix-base-and-ds-ecs.html

## Longhorn issues
You may want to collect the following logs from longhorn . 

`kubectl get pvc -n <namespace>`
On an ECS host, you can find the mounts: 
`mount | grep longhorn`

The devices are under /dev/longhorn/pvc-*

Look at the longhorn-manager-* pod logs, especially for a node that may be hosting failed replicas: 
`kubectl logs longhorn-manager-<pod_name> -n longhorn-system`

## Collect a Longhorn Bundle - 
Can be obtained from the UI from 
LonghornUI > bottom link "Generate Support Bundle".
![Longhorn Bundle](https://github.com/fgutierrezz/cloudera/blob/main/5.jpg)
[https://www.suse.com/support/kb/doc/?id=000020145](https://www.suse.com/support/kb/doc/?id=000020145)

## Upgrade Issues
When upgrading from 1.5.1 to 1.5.2 you may find “ErrImagePull” 

https://community.cloudera.com/t5/Internal/Upgrade-to-ECS-1-5-2-Failing-with-pods-in-quot-ErrImagePull/ta-p/382427
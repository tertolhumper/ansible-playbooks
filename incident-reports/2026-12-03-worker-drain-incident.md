Sentinel-NSM Kubernetes incident summary
December 3, 2026
1. What happened
The cluster was stable before we drained rhel-worker1.

Following the drain, workload rescheduling and resource pressure triggered a cascade of failures. pfBlock in pfSense also contributed to the disruption.

Symptoms observed:
- etcd heartbeat delays and slow WAL fdatasync.
- Kubernetes API requests timing out.
- NFS provisioner repeatedly losing leader-election leases.
- Cilium agent socket failures during pod sandbox creation.
- Jenkins repeatedly restarting due to startup probe failures.
- Severe Proxmox storage I/O pressure.
2. Root causes and contributing factors
Finding	Evidence
Storage latency	High I/O wait, saturated device queues
etcd delays	WAL sync delays up to 1.265 seconds
API instability	etcdserver: request timed out
Resource constraints	Limited VM RAM and CPU allocation
Network interference	pfBlock impact and Cilium socket failures
Jenkins probe configuration	Startup allowance insufficient for initialization

The worker drain was the operational trigger. Resource constraints, storage latency and network interference contributed to the resulting instability.
3. Solutions and changes implemented
Component	Action	Result
Kubernetes	Recovered cluster services	API responsive
etcd	Checked all three members	Healthy quorum
API server	Repeated /readyz checks	All checks passed
Jenkins	Updated helm/jenkins/values.yaml startup probe	Increased startup allowance to 5 minutes
Jenkins	Verified pod status	2/2 Running
NFS provisioner	Investigated leader-election failures	Identified API lease-renewal timeouts
NFS provisioner	Monitored restart count	Stable at 61 restarts
Proxmox	Investigated host I/O	Identified severe storage saturation

Jenkins configuration change:
controller:
  probes:
    startupProbe:
      failureThreshold: 30
      periodSeconds: 10
      timeoutSeconds: 5


This gives Jenkins approximately five minutes to initialize before startup-probe failure causes a restart.
4. Current recovery status
Recovered — monitoring
- All three etcd members healthy.
- API readiness checks passing.
- No failing or unready pods in the last reported check.
- NFS provisioner 1/1 Running, 61 restarts, last restart 51 minutes ago.
- Jenkins 2/2 Running.
Sustained stability has not yet been established.

5. Short-term recommendations
1. Uninstall pfBlock while preserving pfSense routing and firewall rules.
2. Review VM CPU and RAM allocations.
3. Work toward at least 5 GB RAM for worker and storage nodes, subject to Proxmox host capacity.
4. Establish a documented, safe node-drain procedure.
5. Monitor etcd latency, API readiness, storage I/O and NFS provisioner restarts.
6. Review startup, readiness and liveness probes in other Helm packages.
Helm probe review
Apply the same investigation to:
Helm package	What to review
Jenkins	Startup allowance — already adjusted
Vault	Startup and readiness behavior
MariaDB	Initialization and recovery time
Prometheus	Startup and query-load behavior
Grafana	Startup and database availability
Argo CD	Controller and server health probes
External Secrets	API connectivity and readiness

Important: Do not blindly increase probe thresholds or add startup probes everywhere. Base changes on actual initialization times and failure events. The NFS provisioner's crashes, for example, were caused by API lease-renewal timeouts, not missing startup probes.
6. Long-term improvements
Priority	Improvement
1	Better per-node CPU and RAM headroom
2	Reliable storage for Kubernetes workloads
3	Ceph when hardware and budget permit
4	Redundant ISP connectivity
5	Prometheus/Grafana alerts for etcd, API latency and node pressure
6	Automated backups and tested etcd recovery
7	Documented maintenance and drain procedures
8	Helm probe and resource configuration standards
9	Kubernetes security with Trivy, Kubescape, kube-bench and Falco

7. Lessons learned
This incident demonstrated that:
- Healthy pods do not necessarily mean a healthy cluster.
- etcd latency can affect the entire Kubernetes control plane.
- Node draining can trigger workload rescheduling and resource pressure.
- Network and storage problems can cascade into seemingly unrelated application failures.
- Probe configurations must account for real initialization times.
- Host-level monitoring is just as important as Kubernetes-level monitoring.
Final assessment: We recovered the cluster, identified several contributing factors, corrected Jenkins' startup-probe allowance and verified API and etcd health. The next priority is preventing recurrence through resource planning, safer maintenance procedures, Helm configuration reviews and improved monitoring.

.. meta::
   :description: How to install and configure the software stack that turns AMD Instinct hardware into a working AI or HPC cluster, covering provisioning, Slurm, Lmod, and the monitoring stack.
   :keywords: AMD Instinct, AI cluster, HPC, installation, provisioning, Slurm, Lmod, ROCm, Prometheus, Grafana, monitoring

************************************************************************************************************************
AMD Instinct Software Installation Guide for AI Clusters
************************************************************************************************************************

Introduction
~~~~~~~~~~~~

Purpose and Scope
^^^^^^^^^^^^^^^^^

Modern AI and machine-learning systems demand infrastructure that is fast, predictable, reproducible, and easy to
operate at scale. This guide describes how to install and configure the software that turns AMD hardware into a working
AI or HPC cluster. It consolidates the provisioning workflow, the Slurm workload manager, the Lmod environment module
system, and the monitoring stack into a single installation reference.

Provisioning is the process that transforms bare-metal hardware into ready-to-use compute nodes. In AMD based HPC and AI
clusters, effective provisioning ensures that every node boots with the correct OS image, ROCm driver stack, firmware,
BIOS configuration, networking, and the security policies needed for high-performance GPU workloads. Without
provisioning, node configurations diverge over time, performance degrades, and failures become harder to diagnose.

As organizations shift to on-premises AI training and inference workloads, the cluster lifecycle becomes increasingly
important. From day zero bring-up, to day one configuration, to day two operations and updates, administrators must
maintain absolute consistency across hundreds or thousands of nodes, ensuring each system operates with the same
optimized software stack and validated driver bundles. Unlike cloud environments, where node images and orchestration
frameworks are tightly integrated by the provider, on-premises clusters require administrators to build and maintain
their own provisioning workflow. This distinction makes automation essential, because the goal is to guarantee that
every compute node, login node, and management node behaves identically and can be rebuilt or reconfigured to a known
good state on demand.

Intended Audience
^^^^^^^^^^^^^^^^^

This guide is written for site reliability engineers, system engineers, and administrators who implement and maintain
AMD AI and HPC clusters. It assumes familiarity with Linux system administration, networking, and cluster operations.

How This Guide Is Organized
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The guide follows the order in which a cluster is built. The sections that follow describe the cluster architecture and
its components, the requirements and prerequisites that must be satisfied before installation, provisioning the cluster,
installing and configuring Slurm, installing Lmod, and installing the monitoring stack. A references section and the
legal information appear at the end.

.. note::

   Day-to-day usage of Slurm and Lmod, including submitting and managing jobs and loading environment modules, is
   documented separately in the companion AMD Instinct User Guide for AI Clusters.

Cluster Architecture Overview
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A typical AMD AI cluster combines a management or provisioning node, compute or GPU nodes, storage systems, networking
fabrics, and a set of workload management and monitoring services. This section introduces each component so that the
installation sections that follow can be read in context. Figure 1 shows the relationship between these components.

Figure 1: Basic Cluster Architecture

.. image:: data/basic-cluster-architecture.jpeg
   :alt: Basic cluster architecture showing the management node, compute or GPU nodes, storage systems, and networking fabrics

Management or Provisioning Node
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The management or provisioning node is the control center for the cluster. It handles OS image deployment, BIOS and
firmware configuration, and enforces configuration consistency across all nodes. It also manages PXE booting and
out-of-band (OOB) management for remote administration. Because these services are critical to cluster operation, AMD
recommends hosting the management node as a virtual machine or a redundant hypervisor infrastructure. Using virtual
machines provides high availability, snapshot backups and recovery, and improved resilience against hardware failures.

Compute or GPU Nodes
^^^^^^^^^^^^^^^^^^^^

Compute nodes run the actual HPC workloads. These nodes are equipped with GPUs optimized for parallel processing and
high-performance tasks.

Storage Systems
^^^^^^^^^^^^^^^

Storage systems deliver access to datasets using NFS or parallel file systems. They are typically connected by
InfiniBand or RoCE, which ensures fast data movement between compute nodes and persistent storage. Ethernet storage
systems hosted on mature file systems serve application and home directories.

Networking
^^^^^^^^^^

Cluster networking is generally divided into three roles. The management network carries administrative access and
control traffic. The compute network carries job execution and data transfer. The storage network provides file system
access and may overlap with the compute network. Low-latency, high-bandwidth networking, typically implemented using
InfiniBand or RoCE, enables efficient GPU-to-GPU communication across nodes during distributed training or inference.

Workload Management and Monitoring Components
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Slurm manages cluster resources and schedules jobs. It operates with three primary node types that work together:

-  The controller, which runs slurmctld and slurmdbd

-  Login nodes, which run sackd

-  Compute nodes, which run slurmd

Lmod provides an environment module system that lets users manage software versions and dependencies without conflicts.
These components are installed and configured in the :ref:`Slurm <installing-slurm>` and :ref:`Lmod <installing-lmod>`
sections.

Monitoring services track cluster health, resource utilization, and performance metrics using tools such as Grafana and
Prometheus. Continuous monitoring enables unhealthy nodes to be drained from the scheduling pool so they can be repaired
without affecting running jobs. The metric collection at the job and cluster level is used to discover performance
issues along with general cluster utilization. In a typical setup, compute nodes run metric exporters, a monitoring
virtual machine runs Prometheus, a login node runs Grafana, and network telemetry is collected from switches through
gNMIc. The monitoring stack is installed and configured in the :ref:`monitoring stack <monitoring-stack>` section.

.. _requirements:

AI Cluster Requirements and Prerequisites
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

AI clusters demand a highly optimized environment to support the complexity and scale of modern machine learning and
deep learning workloads. This section describes the hardware, software, and shared infrastructure requirements that must
be satisfied before installation, and it ends with a pre-installation checklist.

Hardware and GPU Software Stack Requirements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

AI clusters require an optimized GPU software stack that includes the right drivers, libraries, and frameworks to fully
leverage GPU acceleration for training and inference. Inconsistent drivers and firmware in the cluster can be a major
issue and may be very difficult to discover, so this stack must be consistently deployed across all compute nodes to
avoid performance variances and ensure reproducibility.

High-speed storage systems are essential for serving massive datasets into training pipelines without bottlenecks, which
is why parallel file systems and NVMe-based solutions are crucial for maintaining optimal throughput. Equally critical
is low-latency, high-bandwidth networking, typically implemented using InfiniBand or RoCE, to enable efficient
GPU-to-GPU communication across nodes during distributed training or inference.

Software and Operating System Requirements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Before deployment, confirm the operating system type and supported distribution, and validate a compatibility matrix for
all software components. Validate the storage client driver versions for compatibility, and determine the required data
throughput for workloads in advance. Establish a Best Known Configuration (BKC) for BIOS and hardware firmware alignment
so that every node is provisioned to the same validated baseline.

.. note::

   ** The AMD ROCm compatibility matrix is updated frequently. Consult the official matrix at
   https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html before deployment to confirm the
   currently supported combinations. The tables in this section reflect the validated versions at the time of writing.

For complete, up-to-date ROCm installation instructions for each supported platform, see the official ROCm installation
guide at https://rocm.docs.amd.com/projects/install-on-linux/en/latest/.

Supported AMD Instinct GPU models
"""""""""""""""""""""""""""""""""

This guide covers the AMD Instinct MI350 GPU family deployed in cluster configurations.

Table 1: Cluster Configuration

====== ============== ============= ============= ================
Model  Architecture   VRAM          Compute Units Form Factor
====== ============== ============= ============= ================
MI355X CDNA4 (gfx950) 288 GiB HBM3e 320 CUs       Server GPU (OAM)
====== ============== ============= ============= ================

MI355X is the recommended model for bare-metal HPC and AI training workloads that require maximum memory bandwidth and
capacity. It uses the CDNA4 architecture (gfx950 LLVM target) and ships in an OAM form factor for high-density server
deployments.

ROCm version requirements
"""""""""""""""""""""""""

AMD Instinct MI355X requires ROCm 7.0 or higher. Earlier ROCm versions do not support the CDNA4 architecture.

Table 2: ROCm version requirements

===================== =============== ===============================
ROCm Release Stream   Current Version Status
===================== =============== ===============================
ROCm 7.x stable       7.1.x           Recommended for new deployments
ROCm earlier than 7.0 Not applicable  Not supported for MI355X
===================== =============== ===============================

AMDGPU driver versions
""""""""""""""""""""""

The AMD GPU kernel driver is installed through the amdgpu-install package. The package version corresponds directly to
the ROCm release. All packages are hosted at https://repo.radeon.com/amdgpu-install/.

Table 3: AMDGPU Driver Versions

============ ==============================
ROCm Version amdgpu-install Package Version
============ ==============================
7.1.x        7.1.7010x-1
7.0.x        7.0.7000x-1
============ ==============================

Starting with ROCm 7.0, the AMD GPU driver provides forward and backward compatibility spanning approximately one year
of ROCm releases. For the full driver and user-space compatibility table, see
https://rocm.docs.amd.com/projects/install-on-linux/en/latest/reference/user-kernel-space-compat-matrix.html.

To verify the installed driver and ROCm version on a node, run the following commands.

.. code-block:: shell

   rocminfo | grep -A 2 "Agent Name"
   amdgpu-install --version

Supported Linux distributions
"""""""""""""""""""""""""""""

Kernel requirements vary by distribution. The following table lists the Linux distributions validated for AMD Instinct
MI355X, along with their supported kernel versions.

Table 4: Supported Linux Distributions

============ ======= ====================
OS           Version Kernel
============ ======= ====================
Ubuntu       24.04.3 6.8 (GA), 6.14 (HWE)
Ubuntu       22.04.5 5.15 (GA), 6.8 (HWE)
RHEL         10.0    6.12.0-55
RHEL         9.6     5.14.0-570
RHEL         9.4     5.14.0-427
Oracle Linux 10      6.12.0 (UEK)
Oracle Linux 9       5.15.0 (UEK)
============ ======= ====================

For bare-metal HPC clusters, RHEL 9.x and Ubuntu 22.04 and 24.04 LTS are common base operating systems, offering broad
ROCm compatibility and long-term support lifecycles.

Always verify the exact OS version and kernel against the official AMD ROCm compatibility matrix before provisioning
cluster nodes, as supported combinations are updated with each ROCm release.

Slurm and job scheduler compatibility
"""""""""""""""""""""""""""""""""""""

AMD does not publish a hard minimum Slurm version requirement. ROCm integrates with Slurm through the ROCm SMI library
(librocm-smi64), which the Slurm GRES plugin calls at runtime to enumerate AMD GPU resources. Any modern Slurm release
(20.11 or later) is compatible.

Configure the following settings for AMD GPU nodes.

In ``gres.conf``:

.. code-block:: shell

   AutoDetect=rsmi

In ``slurm.conf``:

.. code-block:: shell

   GresTypes=gpu

The following example shows slurmd -C output for an MI355X node with eight MI355X OAM GPUs and two EPYC sockets.

.. code-block:: shell

   NodeName=<hostname> CPUs=256 Boards=1 SocketsPerBoard=2 CoresPerSocket=64
   ThreadsPerCore=2 RealMemory=3095951 Gres=gpu:amd_instinct_mi355_oam:8
   Found gpu:amd_instinct_mi355_oam:8 with Autodetect=rsmi

For nodes where Slurm should set only AMD-native GPU visibility and not also set CUDA_VISIBLE_DEVICES, add
Flags=amd_gpu_env to the node GPU GRES definition in gres.conf. This prevents the ROCm runtime from receiving
conflicting CUDA variable assignments.

For MPI compatibility, OpenMPI 4.x and 5.x are supported with ROCm through UCX (version 1.17.0 or later recommended).
The ROCm Collective Communications Library (RCCL) handles multi-GPU and multi-node collective operations.

AMD also provides Spur, an open-source GPU-first job scheduler that provides CLI-level compatibility with Slurm. The
same commands, flags, and job-management workflows, including sbatch and srun, work as expected. Clients must be
recompiled against Spur's compatibility library (libspur_compat.so) or built against the native Spur API. The spurd
daemon can run alongside slurmd, and an Lmod module switches between Slurm and Spur. For more information, see the Spur
reference in the :ref:`References <references>` section.

Pre-Deployment software validation checklist
""""""""""""""""""""""""""""""""""""""""""""

Before provisioning cluster nodes into production, validate the following:

-  The target OS version and kernel are in the AMD ROCm compatibility matrix for the chosen ROCm version.

-  The amdgpu-install package version matches the target ROCm release.

-  The BIOS and firmware BKC baseline is applied uniformly to all nodes.

-  rocminfo runs without errors and reports all expected GPUs.

-  rocm-smi reports GPU temperature, power, and VRAM as expected.

-  The Slurm GRES plugin successfully enumerates AMD GPUs through rsmi AutoDetect.

-  A single-node RCCL all-reduce test passes before multi-node validation.

-  Kernel parameters are configured per the AMD System Optimization Guide.

.. note::

   For kernel tuning guidance, see the AMD MI355X System Optimization Guide in the :ref:`References <references>` section.

Shared Infrastructure Requirements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Several infrastructure services are shared across the cluster and underpin both provisioning and the Slurm workload
manager. Establish these before installing the scheduler.

User Management
"""""""""""""""

Identity management is preferred because Slurm relies on UID and GID for job ownership and permissions, and these values
must be identical across all cluster nodes. User consistency across the cluster can be achieved in two ways. The
recommended approach is identity management, which uses LDAP or Active Directory integration to provide a centralized
user database, automatic UID and GID synchronization, and simplified user provisioning. The alternative is manual user
synchronization, in which users are created with identical UID and GID on all nodes and passwords are synchronized
manually. Manual synchronization carries higher administrative overhead and is error-prone for large clusters.

SSH Configuration
"""""""""""""""""

Passwordless SSH is required for job execution across compute nodes, for file staging and cleanup operations, and for
administrative tasks and monitoring.

Shared Storage
""""""""""""""

Shared storage is essential for cluster operation. It hosts home directories for user data and job scripts, centrally
installed application software, scratch space for temporary job data, and aggregated logs for centralized monitoring.

Network Architecture
""""""""""""""""""""

Separate the cluster network by function as described in Cluster Architecture Overview. Confirm that management,
compute, and storage network segments are defined and that addressing is allocated for each before provisioning begins.

.. _pre-installation-checklist:

Pre-Installation Checklist for Day Zero
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Complete the following pre-deployment checklist before provisioning begins.

1.  Plan the IP address space and subnets for the management, compute, and storage networks, segmenting traffic by function.

2.  Provision the networking infrastructure, including switches, cabling, and bandwidth planning.

3.  Establish the Best Known Configuration for BIOS and hardware firmware alignment.

4.  Configure identity management and access control, including user and group management, role-based access control permissions for cluster resources, and proper access to GPU devices. Integrate with
    enterprise identity systems where possible.

5.  Validate storage client driver versions for compatibility.

6.  Confirm the operating system type and supported distribution.

7.  Prepare a compatibility matrix for all software components.

8.  Determine the required data throughput for workloads.

9.  Compile a MAC address inventory for all nodes.

10. Prepare the login node and provisioning infrastructure.

Provisioning the Cluster
~~~~~~~~~~~~~~~~~~~~~~~~

Provisioning transforms bare-metal hardware into ready-to-use compute nodes. Provisioning systems such as Warewulf,
xCAT, and MAAS, together with automation and infrastructure-as-code tools such as Ansible or Terraform, provide a single
control point for deploying images, orchestrating updates, enforcing BIOS settings, and rapidly recovering failed nodes.
This section describes the two primary provisioning models and the provisioning lifecycle.

Stateless and Diskful Provisioning Methods
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Cluster provisioning typically follows two primary models, stateless and diskful. Both approaches aim to deliver a
consistent operating environment across compute nodes, but they differ in how the operating system and software stack
are delivered and maintained.

Stateless Provisioning
""""""""""""""""""""""

In a stateless setup, compute nodes boot over the network using PXE and mount their root file system from a shared
source, often through NFS or an image served by the provisioning node. Increasingly, stateless environments leverage
in-RAM provisioning, where the OS image is loaded into memory at boot, which eliminates reliance on local disks. The
advantages are rapid rebuilds, uniform environments, dynamic scaling, and lower hardware complexity. The trade-offs are
network dependency, RAM overhead, and a single point of failure.

Diskful Provisioning
""""""""""""""""""""

Diskful provisioning installs the operating system and software stack onto local disks in each node. Nodes boot from
their own storage and maintain persistent environments. The advantages are reduced network load after the initial
install and local persistence. The trade-offs are slower updates, the risk of configuration drift, and higher hardware
complexity.

Comparison of Provisioning Methods
""""""""""""""""""""""""""""""""""

The following table compares the stateless and diskful provisioning models across the criteria that most affect cluster
operations.

Table 5: Comparison of Provisioning Methods

============== =============================================================================================== ==========================================================
Feature        Stateless Provisioning (In-RAM)                                                                 Diskful Provisioning
============== =============================================================================================== ==========================================================
Boot method    PXE boot, OS image loaded into RAM                                                              OS installed on local disk
Consistency    High, shared image                                                                              Lower, subject to configuration drift
Update speed   Fast                                                                                            Slow
Hardware       No local disk required. Image consumes node RAM; local disk can still be used for scratch.      Requires local disk
Failure points Network or provisioner                                                                          Local disk failures
Pros           Rapid rebuilds, uniform environments, dynamic scaling                                           Reduced network load after installation, local persistence
Cons           Dependency on the network and on the provisioning node, which becomes a single point of failure Slower updates, risk of drift, higher hardware complexity
Ideal use case Dynamic AI and HPC environments needing frequent reconfiguration                                Static clusters with minimal change
============== =============================================================================================== ==========================================================

Day Zero Pre-Deployment
^^^^^^^^^^^^^^^^^^^^^^^

Day zero covers the planning and preparation that precedes bring-up. Complete the :ref:`pre-installation checklist
<pre-installation-checklist>` described in the requirements section before proceeding to configuration.

Day One Configuration
^^^^^^^^^^^^^^^^^^^^^

Day one covers the initial bring-up of the cluster. This is when bare-metal systems are powered on and transformed into
usable compute nodes, and this stage typically consumes most of the deployment time.

On the provisioner, DHCP assignments must be in place along with TFTP and HTTP configurations. OS base images must be
available, and overlays, post-scripts, or Ansible orchestration must be prepared. Out-of-band access such as Serial over
LAN or KVM is critical for troubleshooting PXE failures, kernel panics, or missing drivers. The network must be defined
and tested, including the management, storage, and high-speed fabrics. Create and version a golden OS image. Since image
creation methods vary by provisioning system, document the method your site uses so that the image can be reproduced.

Customization
"""""""""""""

Customization takes a node from a successfully booted base image to full cluster integration, typically through
post-orchestration tooling such as post-scripts and Ansible. Tasks include full network configuration, file system
mounts, user authentication, time synchronization, scheduler registration, GPU visibility, and user environments through
Lmod.

Testing begins with basic connectivity and progresses through MPI, scheduler integration, GPU workloads, and storage
performance, following the guidance outlined in the AMD System Acceptance documentation. Baseline benchmarks should be
captured at this stage to provide a reference point for performance validation and future comparisons.

Day Two Cluster Maintenance and Lifecycle Management
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Once the cluster is operational, ongoing maintenance ensures consistency, security, and performance. Diskful
environments introduce higher risks of configuration drift. Tools such as **pdsh**, **pssh**, and **Ansible** provide
update mechanisms, though care must be taken to avoid widespread failures.

Version locking, reintegration checks, and compatibility validation are critical when nodes return from maintenance.
Stateless provisioning simplifies day two operations by centralizing updates and enabling rapid recovery through
reboots. Provisioning is not a one-time task but a foundational capability that supports long-term reliability,
reproducibility, and scalability across AMD AI and HPC clusters.

.. _installing-slurm:

Installing and Configuring Slurm
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Slurm is the workload manager that schedules jobs and manages resources across the cluster. This section describes the
Slurm components, the critical requirements they depend on, authentication, the configuration of login and compute
nodes, the key configuration files, configless operation, deployment patterns by cluster size, and how to verify the
installation. It serves as a foundation for understanding the architecture before detailed deployment procedures are
carried out.

For complete installation and administration instructions, see the official Slurm documentation at
https://slurm.schedmd.com/documentation.html.

Slurm Architecture and Core Components
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Slurm operates with three primary node types that work together to manage cluster resources, namely the controller, the
login nodes, and the compute nodes. The controller runs the central manager (slurmctld) and, typically, the accounting
daemon (slurmdbd) together with its backing MySQL or MariaDB database. Login nodes provide user access, and compute
nodes execute jobs.

The central manager, slurmctld, is responsible for job scheduling and resource allocation. It maintains cluster state
and the job queue, makes scheduling decisions based on policies, communicates with all compute nodes, and handles user
job submissions and status requests.

The database and accounting daemon, slurmdbd, is responsible for historical data and accounting. It stores job history
and usage statistics, supports fair-share calculations, enables resource utilization reporting, and manages user
accounts and associations.

Critical Requirements
^^^^^^^^^^^^^^^^^^^^^

The following requirements must be satisfied for Slurm to operate securely and reliably.

-  Both slurmctld and slurmdbd need access to shared configurations under /etc/slurm/. In a high-availability configuration this can be handled using rsync, scp, or configuration management.

   **Note**: The slurm.key file must be identical across all cluster nodes for secure communication.

-  Install and configure Slurm with host firewalls (UFW or firewalld) disabled, then open the required ports once the
   cluster is validated. See the `SchedMD Network Configuration Guide <https://slurm.schedmd.com/network.html>`__ for
   the ports Slurm uses. AppArmor and SELinux policies are site-specific, so implement the policies that fit your
   security and corporate requirements.

-  UID and GID values need to be in sync across all nodes.

-  Node clocks must be synchronized across the cluster, typically using an NTP client such as chrony.

-  The gres.conf file is required for GPU nodes, and slurm.conf requires GresTypes=gpu for GRES to work.

Authentication with auth/slurm and auth/munge
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This implementation uses auth/slurm, which is a Slurm native authentication mechanism, because it offers simpler
deployment, fewer moving parts, and adequate security for most environments. The auth/slurm method uses a shared secret
key, slurm.key, for node-to-node authentication, is integrated directly into the Slurm communication protocol, requires
no additional daemon, and has credential validation handled by the Slurm processes themselves.

The alternative, auth/munge, integrates an external authentication service. It requires a separate munge daemon on all
nodes, involves a more complex setup with additional service dependencies, and provides time-stamped, encrypted
credentials. It is often used in larger, more complex environments.

Login Node Configuration
^^^^^^^^^^^^^^^^^^^^^^^^

Login nodes handle user authentication and job submission through Slurm Auth and Cred Kiosk Daemon. The sackd daemon
authenticates users against the cluster, provides secure credential forwarding to the controllers, enables configless
operation in which nodes get their configuration from the controller, and supports PMIx for MPI job coordination.
Configless operation does not eliminate configuration files. The compute nodes retrieve slurm.conf automatically from
the controller, and the controller pushes updates whenever the configuration changes.

The login node uses the same --conf-server method with sackd. See the :ref:`Compute Node Configuration <compute-node-configuration>` example.

.. _compute-node-configuration:

Compute Node Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^

Each compute node runs slurmd, the compute node daemon responsible for job execution and resource management. The slurmd
daemon receives job assignments from slurmctld, manages job processes and resource enforcement, reports node status and
resource usage, and handles job cleanup and logging. Compute nodes use the --conf-server parameter to obtain their
configuration from the controllers, which enables easier cluster management. This can be provided in a service file with
a specific --conf-server line, or through the SLURMD_OPTIONS variable.

To set the controller using a service file, perform the following steps:

1. Create ``/etc/systemd/system/slurmd.service.d/conf-server.conf``:

   .. code-block:: shell

      [Service]
      ExecStart=
      ExecStart=/usr/sbin/slurmd -D --conf-server slurmctld01.cluster.local:6817,slurmctld02.cluster.local:6817

2. Reload and restart the daemon:

   .. code-block:: shell

      systemctl daemon-reload
      systemctl restart slurmd

Alternatively, set the controller using the SLURMD_OPTIONS variable.

On RHEL or Rocky Linux, edit ``/etc/sysconfig/slurmd``:

.. code-block:: shell

   SLURMD_OPTIONS="--conf-server slurmctld01.cluster.local:6817,slurmctld02.cluster.local:6817"

On Ubuntu or Debian, edit ``/etc/default/slurmd``:

.. code-block:: shell

   SLURMD_OPTIONS="--conf-server slurmctld01.cluster.local:6817,slurmctld02.cluster.local:6817"

The value after --conf-server is a comma-separated list of controller hostnames or IP addresses with the Slurm control
port (default 6817). For high-availability setups, list the primary controller first, followed by the backup. The
compute node fetches slurm.conf from whichever controller is reachable, so no local copy of slurm.conf is needed on
compute nodes when this method is used.

.. _gres-gpu-nodes:

GRES for GPU Nodes
""""""""""""""""""

Nodes with accelerators such as AMD Instinct GPUs use Generic RESource scheduling, or GRES. GPU nodes require a Gres
parameter in the service configuration. To determine the hardware configuration, use the output of slurmd -C.

.. code-block:: shell

   amd@GPU3D78:~$ slurmd -C
   NodeName=GPU3D78 CPUs=256 Boards=1 SocketsPerBoard=2 CoresPerSocket=64 ThreadsPerCore=2 RealMemory=3095951 Gres=gpu:amd_instinct_mi355_oam:8
   Found gpu:amd_instinct_mi355_oam:8 with Autodetect=rsmi
   UpTime=52-22:36:49

GPU nodes need an additional ``--conf "Gres=gpu:..."`` flag in the systemd service files. The following line is an
example taken from a GPU node service file.

.. code-block:: shell

   ExecStart=/usr/sbin/slurmd --systemd -Z --conf-server 172.18.170.11 \
       --conf "Gres=gpu:amd_instinct_mi355_oam:8"

Control Groups (cgroups)
""""""""""""""""""""""""

Control groups provide resource enforcement and isolation. They enforce CPU and memory limits per job, provide process
containment, apply I/O throttling, and control device access.

Key Configuration Files
^^^^^^^^^^^^^^^^^^^^^^^

The main cluster configuration file, slurm.conf, defines the cluster topology and policies, specifies the authentication
method with AuthType=auth/slurm, and contains the node definitions and partition setup. It is shared across all cluster
nodes, though it resides in different locations depending on the node role. On controllers, it is located at
/etc/slurm/slurm.conf, and on dynamic nodes, it is located at /run/slurm/conf/slurm.conf.

.. caution::

   The slurm.key authentication key must be identical on all nodes.

The slurm.key is used for secure inter-node communication, may be regenerated periodically for security, and should
ideally be distributed through secure configuration management.

Service configurations differ by node role. Controllers use standard Slurm service files. Login nodes include sackd with
the --conf-server parameter. Compute nodes use --conf-server for configuration. GPU nodes add the --conf "Gres=gpu:..."
parameter for hardware detection. GPU nodes also require gres.conf, and slurm.conf must set GresTypes=gpu.

Configless (Dynamic) Operation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This implementation uses configless operation, in which nodes retrieve their configuration from the controllers.
Configless operation simplifies cluster management, reduces configuration drift, and enables easier scaling.

Enable configless serving on the controller before starting the nodes. In the slurmctld server's
``/etc/slurm/slurm.conf``, set the following:

.. code-block:: shell

   SlurmctldParameters=enable_configless

With this parameter set, nodes started with ``--conf-server`` retrieve slurm.conf automatically from the controller.
After changing the configuration, apply it from the controller.

.. code-block:: shell

   # Run from the controller running slurmctld
   scontrol reconfigure

High Availability and Security
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For high availability, use multiple controller nodes for redundancy, shared storage for state persistence, database
replication for accounting data, and network redundancy where possible. For security, isolate the cluster network,
rotate keys regularly, enforce user access controls, and maintain audit logging and monitoring.

Deployment Patterns by Cluster Size
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The recommended deployment pattern scales with the size of the cluster.

-  For a cluster of fewer than 20 nodes, use a single controller with a backup, dedicated login nodes (which are not essential but are the best way to avoid breaking the controller), shared NFS
   storage (which can be exported from the controller), and a simple network topology.

-  For a cluster of 20 to 100 nodes, use a single controller with a backup, dedicated login nodes, shared NFS storage, and a simple network topology.

-  For a cluster of 100 to 1000 nodes, use an active-passive controller setup, multiple login nodes for redundancy, high-performance storage such as Lustre or BeeGFS, and a dedicated storage network.

-  For a cluster of more than 1000 nodes, use a multi-tier architecture, specialized GPU partitions, advanced scheduling policies, and a complex network topology.

Verifying the Slurm Installation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Confirm that GPU nodes are detected correctly by running slurmd -C on each node and checking that the reported hardware,
including the Gres line, matches the installed accelerators. The command prints the detected node configuration as shown
in the following example:

.. code-block:: shell

   ~]# slurmd -C
   NodeName=node01 CPUs=384 Boards=1 SocketsPerBoard=2 CoresPerSocket=96 ThreadsPerCore=2 RealMemory=2321750
   UpTime=11-01:56:47

On a GPU node, the output also includes a Gres line and an Autodetect line, as shown in the :ref:`GRES for GPU Nodes
<gres-gpu-nodes>` example. The autodetect line in the output confirms that Slurm recognizes the GPUs through rsmi. After
the daemons are running and the configuration has been applied with scontrol reconfigure, the cluster is ready for the
partition and node management, job submission, and monitoring tasks documented in the companion AMD Instinct User Guide
for AI Clusters.

.. _installing-lmod:

Installing Lmod
~~~~~~~~~~~~~~~

Lmod is a widely used environment module system for high-performance computing clusters and shared computing
environments. It helps users manage software versions and dependencies without conflicts. This section covers the
prerequisites for Lmod, the configuration of module paths and trees, the creation of custom modules, and verification of
the installation.

.. note::

   See the AMD Instinct User Guide for AI Clusters for additional day-to-day module commands.

Overview and Prerequisites
^^^^^^^^^^^^^^^^^^^^^^^^^^

Lmod must be installed and initialized on the system, and the module command must be working in the shell. To confirm
that Lmod is set up, run the module avail and the module --version commands. If these commands fail or show errors, Lmod
is not set up correctly and should be corrected before proceeding.

Why Lmod
""""""""

Lmod addresses several needs common to HPC environments. It manages software environments by allowing users to switch
between different versions of compilers, libraries, and applications and their dependencies, which matters because HPC
systems often have many software versions installed. It avoids conflicts by carefully managing the environment
variables, such as PATH and LD_LIBRARY_PATH, that tell the system where to find software, preventing situations where
two applications require different versions of the same library. It simplifies software access, because a user loads a
module instead of setting environment variables manually.

Lmod also supports hierarchical modules, enabling a base module such as a compiler to be loaded first and then modules
that depend on it, such as libraries compiled with that compiler. It can define dependencies between modules,
automatically loading a required module or warning when it is not available, and it can define conflicts between
modules, preventing a module from loading when it conflicts with an already loaded module.

Lmod is highly customizable, so system administrators can define modules for all installed software and users can create
their own modules for personal software. Finally, it supports performance considerations, because optimizations such as
compilation flags for instruction-level optimizations are handled by administrators rather than users.

.. _installing-lmod-1:

Installing Lmod
"""""""""""""""

Lmod is available through the default package repositories on most Linux distributions. Install the package for your
distribution, then initialize the shell so that the module command is available.

On RHEL, Rocky Linux, or AlmaLinux:

.. code-block:: shell

   sudo dnf install -y lua lua-posix Lmod

On Ubuntu or Debian:

.. code-block:: shell

   sudo apt install -y lmod

After installation, initialize Lmod in the shell:

.. code-block:: shell

   source /etc/profile.d/lmod.sh

Then confirm the setup:

.. code-block:: shell

   module --version
   module avail

For complete installation instructions and dependencies, see the official Lmod installation documentation at
https://lmod.readthedocs.io/en/latest/030_installing.html.

Configuring Module Paths and Trees
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Lmod locates module files through the MODULEPATH environment variable, which points to one or more module trees. A
configured system typically exposes several trees, such as the core Lmod modules under /usr/share/lmod/lmod/modulefiles
and administrator-managed trees such as /opt/modules/generic, /opt/modules/, and /apps/modules. Running module avail
lists the modules available in each tree in the current environment.

.. code-block:: shell

   $ module avail
   ------------------ /usr/share/lmod/lmod/modulefiles ------------------
   Core/lmod/6.6 Core/settarg/6.6
   ------------------------ /opt/modules/generic ------------------------
   anaconda3/latest cmake/3.29.2 cmake/3.30.2 (D) git/2.47
   go/1.23.2 openssl/3.4 python3/3.11.5
   ------------------------ /opt/modules -------------------------
   TransferBench/1.52 openmpi/5.0.5 (L) rocm/6.2.0
   TransferBench/1.58 (D) osu_micro/7.5-rocm6.2.2 rocm/6.3.0 (L,D)
   rocm/6.2.2 rocm/6.2.4 ucc/1.3 (L) ucx/1.15 (L)
   Where: L: Module is loaded D: Default Module

Creating Custom Modules
^^^^^^^^^^^^^^^^^^^^^^^

In addition to the system modules, a user can store personal Lmod modules in their home directory. Personal modules are
read from ~/.lmod, which Lmod creates automatically the first time the module command runs. To make this location
available, add it to the MODULEPATH environment variable and reload the shell configuration.

.. code-block:: shell

   echo 'export MODULEPATH=$MODULEPATH:$HOME/.lmod' >> ~/.bashrc
   source ~/.bashrc

After the path is added, running module avail lists the personal module tree alongside the system trees, and any module
files placed in the personal directory become available to load.

Verifying the Lmod Installation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Verify the installation by running module --version to confirm the installed version and module avail to confirm that
the expected module trees and modules are visible. If both commands run without errors and list the configured module
trees, Lmod is installed and initialized correctly.

.. _monitoring-stack:

Installing the Monitoring Stack
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Monitoring provides the metrics needed to keep an HPC cluster healthy. This section describes the monitoring stack, the
data collection layer built on Prometheus, the exporters that expose telemetry, visualization with Grafana, and the two
deployment methods for exporters. The data pipeline is installed before the dashboards, so exporters and Prometheus are
covered before Grafana.

For complete installation and configuration instructions, see the official Prometheus installation documentation at
https://prometheus.io/docs/prometheus/latest/installation/.

Monitoring Overview
^^^^^^^^^^^^^^^^^^^

To run a successful production environment, detailed metrics about the operational state of the systems must always be
available. From compute nodes to storage to networking, administrators need to know how components are performing, what
is not working, and which components are degraded or unavailable. In this guide, monitoring refers to the ability to
track system health, such as CPU, GPU, memory, and network, so that issues can be spotted easily and the performance of
those systems can be understood.

A typical monitoring stack consists of compute nodes running metric exporters, a monitoring virtual machine running
Prometheus, a login node running Grafana, an NFS file system, network switches, and gNMIc for network telemetry. It is
important to distinguish monitoring from logging. Logging focuses on specific events on a system and provides detailed
records, while monitoring gives an overview of system health and performance over time. Put succinctly, monitoring
describes how the system is behaving right now and over time, while logging describes what exactly happened and why.

Figure 2: Typical Monitoring Stack Deployment

.. image:: data/monitoring-stack-deployment.png
   :alt: Typical monitoring stack deployment with compute-node exporters, a Prometheus VM, a Grafana login node, and gNMIc network telemetry

Data Collection
^^^^^^^^^^^^^^^

HPC clusters generate vast amounts of operational data, because thousands of components, compute nodes, accelerators,
interconnects, storage systems, and schedulers operate simultaneously. To maintain performance, reliability, and
efficient resource usage, this data must be collected, stored, and analyzed continuously. Prometheus is a metrics
collection and storage system designed around a pull-based model. Instead of agents pushing data to a central server,
Prometheus periodically queries (scrapes) endpoints that expose metrics. In HPC environments, these endpoints are often
provided by exporters for nodes, GPUs, storage systems, and schedulers. This model scales well across large clusters,
because the compute image typically bundles all the necessary exporters, so exporters become available when a compute
node boots and can then be collected by Prometheus.

Data Collection Frequency
"""""""""""""""""""""""""

The frequency at which metrics are collected is a balance between visibility and overhead. Common scrape intervals range
from 5 to 60 seconds, depending on the metric and its importance. Fine-grained metrics such as CPU utilization, memory
utilization, GPU utilization, and network throughput are often collected at a quicker rate to allow administrators to
observe performance issues and job-level behavior. Slower-changing metrics such as file system capacity or node health
status may be collected less frequently. Tuning is important, because scraping too frequently can increase network
traffic and CPU overhead on compute nodes and interfere with workloads, while scraping too infrequently can hide
short-lived performance problems. Prometheus allows administrators to tune scrape intervals per job or per exporter. A
global scrape interval of 15 seconds is a good starting value for an AMD GPU HPC cluster, with per-exporter overrides
for slower-changing metrics. The Prometheus default is 60 seconds, so this interval provides finer-grained data than the
default.

Data Retention and Storage
""""""""""""""""""""""""""

How long monitoring data is kept depends on both operational needs and storage constraints. In many HPC deployments,
fine-grained data is retained for a shorter interval, often days to a few weeks, which supports troubleshooting,
incident analysis, and real-time monitoring. Prometheus retains data for 15 days by default, which is typically too
short for HPC data histories but is configurable. As a starting point, retaining fine-grained data for about one month
suits most clusters, since monthly reporting is common. The right retention period ultimately depends on the telemetry
system's available disk space and capacity.

Over longer periods, metrics may be down sampled to a coarser time resolution, which preserves trends while reducing
storage requirements. Prometheus is typically optimized for short to medium time periods, so for longer-term analysis,
capacity planning, or historical reporting, HPC centers often integrate Prometheus with remote storage systems. These
include self-hosted options such as Grafana Mimir and Thanos, as well as cloud-managed services such as Amazon Managed
Service for Prometheus and Google Cloud Managed Service for Prometheus. This approach retains detailed recent data while
still enabling annual comparisons of utilization, performance, and growth.

Time-Series Databases Compared with Relational Databases
""""""""""""""""""""""""""""""""""""""""""""""""""""""""

Prometheus is well-suited for HPC monitoring because it uses a time-series database rather than a traditional relational
database. Time-series databases store data indexed primarily by time, along with labels that describe the source of each
metric, such as node name, job ID, or partition. This structure makes them highly efficient for storing large volumes of
append-only data and for executing queries such as showing CPU usage across all nodes over the last hour.

Relational databases, by contrast, are optimized for transactional consistency and complex relationships between tables.
While they excel at structured data and long-term records, they are generally inefficient for high-frequency metric
ingestion and time-based queries at HPC scale, because storing per-second or per-node metrics in relational schemas
quickly leads to performance bottlenecks and operational complexity. Time-series databases also support functions that
are especially valuable in HPC, such as rate calculations, rolling averages, percentiles, and trend analysis.

Exporters
^^^^^^^^^

Observability begins at the node level. Each compute node, login node, storage server, and network device continuously
generates telemetry about its health, performance, and resource usage. Node exporters are lightweight pieces of software
that collect this telemetry from the operating system or hardware and expose it in a format that monitoring systems such
as Prometheus can scrape. Node exporters are often deployed as a system service or container on each node, and their
primary role is to translate low-level system information, such as hardware counters or vendor APIs, into structured
metrics with consistent naming and labels. This consistency is critical, because administrators need to compare
performance across nodes, identify outliers, and correlate system behavior with job execution and scheduler activity.

Prometheus Node Exporter
""""""""""""""""""""""""

The Prometheus Node Exporter is one of the most widely used exporters in HPC clusters. It is a generic exporter that
focuses on operating system metrics and provides insight into CPU utilization, memory usage, disk I/O, file system
capacity, network traffic, and process statistics. These metrics are essential for understanding baseline node health
and for detecting common issues such as memory limits, I/O bottlenecks, or uneven CPU usage across cores. It is often
deployed on all compute and infrastructure nodes to provide a uniform view of system performance. Because it is
lightweight and read-only, it has minimal impact on running workloads.

Omnistat
""""""""

Omnistat is a node-level and GPU-level monitoring tool designed specifically for AMD Instinct MI accelerators. The
GPU-level metrics are reported per GPU, so a node with eight AMD Instinct GPUs reports metrics per accelerator. The
metrics include total GPU utilization, ECC errors in different GPU blocks, and xGMI data transferred across the
GPU-to-GPU interconnect. Without a GPU-aware exporter, the standard Prometheus Node Exporter has no visibility into
accelerator internals. GPU utilization, ECC errors, and xGMI traffic are invisible to OS-level tools. Omnistat fills
this gap by calling the ROCm SMI library directly to collect per-GPU telemetry, giving administrators the ability to
detect underutilized accelerators, catch hardware errors before they affect jobs, and correlate interconnect traffic
with training throughput. The following examples show how some of the metric names appear within the exporter.

Table 6: Example Omnistat GPU Metrics

=============================== ============================================================
GPU Metric                      Description
=============================== ============================================================
rocm_xgmi_total_read_kilobytes  Total data read from all xGMI links, cumulative (KB).
rocm_xgmi_total_write_kilobytes Total data written to all xGMI links, cumulative (KB).
rocm_utilization_percentage     GPU utilization (%).
rocm_ras_umc_correctable_count  Correctable errors in the unified memory controller block.
rocm_ras_sdma_correctable_count Correctable errors in the system direct memory access block.
=============================== ============================================================

.. note::

   Omnistat is an open-source AMD research project and is not part of the supported ROCm software stack. For
   installation and configuration details, see the Omnistat project documentation at https://rocm.github.io/omnistat/.

gNMIc
"""""

While many node exporters focus on compute nodes, gNMIc addresses telemetry collection from network infrastructure,
which is a vital component of HPC performance. gNMIc is a telemetry agent that uses the gNMI protocol to collect
streaming metrics from devices such as switches and routers, including port utilization, packet loss, latency, and error
rates. In HPC environments that rely on high-speed, low-latency interconnects, network behavior can significantly affect
application performance, and gNMIc enables real-time visibility into network conditions so that administrators can
correlate job performance issues with network congestion or hardware faults. The setup requirements for gNMIc differ
slightly from those of other exporters, because the network devices push telemetry data to gNMIc over gRPC, and a data
collector such as Prometheus then scrapes gNMIc over an HTTP endpoint.

Figure 3: gNMIc Network Telemetry Collection and Prometheus Integration

.. image:: data/gnmic-telemetry-prometheus.png
   :alt: gNMIc collecting streaming telemetry from network switches over gRPC and exposing it to Prometheus over HTTP

For installation and configuration instructions, see the official gNMIc documentation at
https://gnmic.openconfig.net/install/.

Custom Exporters
""""""""""""""""

Although many open-source exporters are available, gaps remain for hardware or systems that expose data through
proprietary interfaces, vendor APIs, or custom kernel paths that existing exporters do not cover. Custom exporters
bridge these gaps by translating that data into the Prometheus exposition format, making previously inaccessible metrics
visible to the monitoring stack. One example created internally at AMD is the Broadcom RoCE exporter, available at
https://github.com/ROCm/broadcom-roce-exporter. This exporter collects RDMA hardware metrics from Broadcom NICs with
RoCE support. Written in Go, it scrapes metrics from /sys/class/infiniband/bnxt_re0/ports/1/hw_counters, which allows
visualization of real-time network spikes, and it is easily deployed through a system file or Docker container across
the cluster. The numeral suffix (0, 1, and so on) is assigned by the kernel in the order the devices are enumerated.

Certain OEMs build their own exporters into their products, but these may only be accessible through methods other than
system files or containers. For example, HPE provides built-in monitoring for its Cray EX blades through the Redfish
API, including metrics for networking devices on the same interconnect and for rack power. Scripts can be created to
pull these metrics with the Redfish API and ingest them into a data collector such as Prometheus.

Visualization With Grafana
^^^^^^^^^^^^^^^^^^^^^^^^^^

Grafana is an open-source observability and visualization platform that helps users understand complex systems through
real-time dashboards, metrics, logs, and alerts. Grafana does not collect data itself. Instead, it connects to data
sources such as Prometheus, InfluxDB, Graphite, and Elasticsearch to present visualizations such as graphs and charts.
This separation of data collection and visualization makes Grafana flexible, scalable, and well-suited for environments
where performance, reliability, and insight are critical, including HPC. Because the data pipeline supplies the metrics
that Grafana displays, install and configure the exporters and Prometheus before configuring Grafana dashboards.

Grafana serves as a central dashboard for the cluster by taking metrics from across the entire cluster and displaying
them at both high and granular levels. It is commonly used to visualize system-level metrics such as CPU utilization,
memory usage, network throughput, disk I/O, and GPU performance across nodes, which helps identify underutilized
resources, overloaded nodes, or imbalances in workload distribution and enables more efficient scheduling and capacity
planning.

When integrated with workload managers such as Slurm or PBS, Grafana dashboards can display queue lengths, job wait
times, job runtimes, and node allocation status, which helps administrators understand how the cluster is being used and
spot trends such as growing queue congestion. Grafana also plays a role in reliability and fault detection through
alerting features such as email or SMS, which can notify administrators when metrics exceed predefined thresholds, for
example when node temperatures are too high, network latency spikes, storage fills up, or nodes become unresponsive.
Finally, Grafana supports collaboration, because dashboards can be shared with system administrators, researchers, and
management, each tailored to a different level of detail.

Installing Grafana
""""""""""""""""""

Grafana provides official packages for most Linux distributions, as well as a container image. Install it using the
method that best fits your environment.

-  On RHEL, Rocky Linux, or AlmaLinux, use the RPM package.

-  On Ubuntu or Debian, use the DEB package.

-  For containerized deployments, use the official Docker image.

After installation, Grafana listens on port 3000 by default. Sign in with the default administrator credentials and
change the password when prompted.

.. note::

   For complete, up-to-date installation steps for each platform, see the official Grafana installation documentation
   at https://grafana.com/docs/grafana/latest/setup-grafana/installation/.

Connecting Prometheus as a Data Source
""""""""""""""""""""""""""""""""""""""

Before Grafana can display metrics, add Prometheus as a data source.

1. In the Grafana UI, go to **Configuration** > **Data Sources** > **Prometheus**.

2. Set the URL to **http://<prometheus-host>:9090**, and replace <prometheus-host> with the hostname or IP address of
the Prometheus server.

3. Select **Save** and then test to confirm that Grafana can reach Prometheus.

Recommended Dashboards for AMD GPU Clusters
"""""""""""""""""""""""""""""""""""""""""""

Several pre-built dashboards cover the exporters used in this guide:

-  Node Exporter Full dashboard (Grafana ID 1860), which provides comprehensive host-level metrics

-  Omnistat, or AMD GPU, dashboard

-  Slurm exporter dashboard

.. note::

   Pre-built dashboards for the exporters in this guide are available from the Grafana community catalog at
   https://grafana.com/grafana/dashboards/ and from each exporter's GitHub repository. AMD GPU dashboards for Omnistat
   are available at https://github.com/ROCm/omnistat/tree/main/dashboards. Slurm dashboards are available at
   https://github.com/vpenso/prometheus-slurm-exporter/tree/master/grafana.

To import a dashboard, go to **Dashboards** > **New** > **Import**, then either enter a community dashboard ID or upload
a JSON file downloaded from the exporter's repository.

Deployment Methods for System Files and Containers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Exporters can be deployed either as native system services or as containers. The choice affects performance, ease of
updates, and the way host resources are accessed.

System File Deployments
"""""""""""""""""""""""

System-level deployment installs exporters directly on the host operating system and runs them as native services,
typically managed by init systems such as systemd. This is a common approach in HPC clusters because of its simplicity,
performance, and integration with the underlying hardware and OS. When exporters run directly on the host, they have
straightforward access to kernel interfaces, hardware counters, device files, and system utilities, which is
particularly important for exporters that collect low-level metrics such as CPU performance counters, NUMA topology, GPU
telemetry, power usage, or NIC statistics. Because there is no additional abstraction layer, system-level exporters
introduce minimal overhead. Exporters can be installed and configured using configuration management tools or included
in node images to ensure consistency across the cluster. However, upgrades and dependency changes are more cumbersome
than with container-based deployments, because they often require coordination with OS packages, node reimaging, or
scheduled maintenance windows.

Container Deployments
"""""""""""""""""""""

Container-based deployment packages exporters along with their dependencies into isolated, reproducible containers. In
general enterprise environments, Docker and Podman are the most common container runtimes. In HPC environments,
Apptainer (formerly Singularity) is widely used because it is designed to run without root privileges and integrates
with cluster job schedulers. Containers can simplify the deployment of exporters that have complex dependencies or that
evolve rapidly, because updating an exporter may be as simple as pulling a new container image, and they help avoid
dependency conflicts with system libraries. However, exporters often require access to host resources such as /proc,
/sys, device files, or privileged network interfaces, and granting this access can weaken container isolation,
complicate security policies, or cause issues if the correct arguments are not passed to the container runtime. While
the performance overhead of containers is generally small, even minor sources of latency or resource contention may be
an issue in performance-critical systems.

.. _references:

References
~~~~~~~~~~

This appendix lists the documents, specifications, tools, and online resources mentioned throughout this guide, along
with links where available.

*Warewulf Project, "Warewulf Cluster Provisioning Toolkit,"*\ https://warewulf.org/docs/

*xCAT Project, "Extreme Cloud Administration Toolkit,"*\ https://xcat-docs.readthedocs.io/

*Canonical Ltd., "MAAS: Metal as a Service,"*\ https://canonical.com/maas/docs/stable/

*Red Hat, Inc., "Ansible Automation Platform."*

*HashiCorp, Inc., "Terraform by HashiCorp."*

*CHAOS, "pdsh: Parallel Distributed Shell."*

*"pssh: Parallel SSH Tools."*

*AMD, "ROCm Installation Guide (Linux),"*\ https://rocm.docs.amd.com/projects/install-on-linux/en/latest/

*AMD, "ROCm Compatibility Matrix,"*\ https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html

*AMD, "ROCm Linux System Requirements,"*\
https://rocm.docs.amd.com/projects/install-on-linux/en/latest/reference/system-requirements.html

*AMD, "AMDGPU Driver and User-Space Compatibility Matrix,"*\
https://rocm.docs.amd.com/projects/install-on-linux/en/latest/reference/user-kernel-space-compat-matrix.html

*AMD, "amdgpu-install Package Repository,"*\ https://repo.radeon.com/amdgpu-install/

*AMD, "AMD Instinct MI355X System Optimization Guide,"*\
https://instinct.docs.amd.com/projects/amdgpu-docs/en/docs-0.10/system-optimization/mi355x.html

*AMD, "ROCm 7.1.0 Release Notes,"*\ https://rocm.docs.amd.com/en/docs-7.1.0/about/release-notes.html

*AMD, "AMD ROCm for HPC,"*\ https://www.amd.com/en/products/software/rocm/hpc.html

*AMD, "System Acceptance," Advanced Micro Devices DC GPU Documentation, 2025,*\
https://instinct.docs.amd.com/projects/system-acceptance/en/latest/network/validation.html

*SchedMD, "Slurm Workload Manager Documentation,"*\ https://slurm.schedmd.com/documentation.html

*AMD, "Spur GPU Scheduler,"*\ https://rocm.blogs.amd.com/software-tools-optimization/spur-gpu-job/README.html

*ROCm/spur on GitHub,*\ https://github.com/ROCm/spur

*Phoronix, "AMD ROCm Spur,"*\ https://www.phoronix.com/news/AMD-ROCm-Spur

*R. T. McLay, "Lmod: A Flexible Environment Modules System," TACC,*\
https://www.tacc.utexas.edu/research/tacc-software/lmod/

*R. T. McLay, "Installing Lua and Lmod," Lmod Documentation,*\ https://lmod.readthedocs.io/en/latest/030_installing.html

*Prometheus Authors, "Prometheus Monitoring System,"*\ https://prometheus.io/docs

*Prometheus Authors, "Prometheus Installation Guide,"*\ https://prometheus.io/docs/prometheus/latest/installation/

*Grafana Labs, "Grafana Visualization Platform,"*\ https://grafana.com/docs/

*ROCm/Omnistat, "Omnistat Repository,"*\ https://github.com/ROCm/omnistat

*ROCm/Omnistat, "Omnistat Documentation,"*\ https://rocm.github.io/omnistat/

*Broadcom RoCE Exporter,*\ https://github.com/ROCm/broadcom-roce-exporter

*OpenConfig, "gNMIc,"*\ https://gnmic.openconfig.net/user_guide

*OpenConfig, "gNMIc Installation,"*\ https://gnmic.openconfig.net/install/

*InfiniBand Trade Association, "InfiniBand Architecture Specification,"*\ https://www.infinibandta.org/

Legal Information
~~~~~~~~~~~~~~~~~

.. Font size styling for legal text is located in software/installation-guide/_static/css/custom.css
.. container:: legal-text

   DISCLAIMER

   The information contained herein is for informational purposes only, and is subject to change without notice. While every precaution has been taken in the preparation of this document, it may contain
   technical inaccuracies, omissions and typographical errors, and AMD is under no obligation to update or otherwise correct this information. Advanced Micro Devices, Inc. makes no representations or
   warranties with respect to the accuracy or completeness of the contents of this document, and assumes no liability of any kind, including the implied warranties of noninfringement, merchantability or
   fitness for particular purposes, with respect to the operation or use of AMD hardware, software or other products described herein. No license, including implied or arising by estoppel, to any
   intellectual property rights is granted by this document. Terms and limitations applicable to the purchase or use of AMD’s products are as set forth in a signed agreement between the parties or in
   AMD’s Standard Terms and Conditions of Sale. GD-18

   COMPLIANCE WITH LAWS

   Customer shall adhere to all applicable export laws and regulations including, without limitation, those administered by the U.S. Department of Commerce - Bureau of Industry and Security (U.S. Export
   Administration Regulations 15 CFR 730 et seq.) and those administered by the U.S. Department of State in accordance with the U.S. International Traffic in Arms Regulations (ITAR) set forth in
   Subchapter M, Title 22, Code of Federal Regulations, Parts 120 through 130 (22 CFR 120-130), as the same may be amended from time to time, and shall not export, re-export, resell, transfer, or
   disclose, directly or indirectly, any Products or technical data, or the direct product of any Products or technical data, to any proscribed person, entity, or country, or foreign national thereof,
   unless properly authorized by the U.S. government and/or any other applicable or relevant government or regulatory body, including the export authorities of all respective countries. For the avoidance
   of doubt, Customer shall not use Products in, or re-export Products to Belarus, Russia and the Donetsk (DNR) or Luhansk (LNR) regions of Ukraine, regardless of the applicable export laws and
   regulations. Customer shall impose upon its customers terms at least as restrictive as those contained in this Clause 14 with respect to any sale, distribution or export of Products.

   © 2026 Advanced Micro Devices, Inc. All rights reserved. AMD, the AMD Arrow logo, AMD Instinct, AMD together we advance\_, ROCm, and combinations thereof are trademarks of Advanced Micro Devices, Inc.
   Broadcom, Canonical, gNMIc, Grafana, HashiCorp, Inc., *InfiniBand Trade Association,* Linux, OpenConfig, Red Hat, Inc., Ubuntu, Warewulf, and other product names used in this publication are for
   identification purposes only and may be trademarks of their respective owners. Certain AMD technologies may require third-party enablement or activation. Supported features may vary by operating
   system. Please confirm with the system manufacturer for specific features. No technology or product can be completely secure.

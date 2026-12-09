# Changing instance type (Only for EBS) 
- Stop instance
- Change instance type 
- Restart instance 
# Enhanced networking
- EC2 enhanced networking (SR-IOV)
	- Higher bandwidth, higher PPS (packet per second), lower latency
	- Option 1: Elastic network adapter (ENA) up to 100 Gbps
	- Option 2: Intel 82500 VF up 10 10 Gbps (**LEGACY**)
	- Only works for newer-generation EC2 instances
- Elastic Fabric Adapter (EFA)
	- Improve ENA  for HPC, only work for Linux
	- Great for inter-note communication, tightly coupled workloads
	- Leverages Messages Passing Interface (MPI) standard
	- Bypasses the underlying Linux OS to provide low latency, reliable transport
# Shut down behavior
- By default, the instance stops when shut down.
- CLI Attribute: **InstanceInitiatedShutdownBehavior**
# Termination protection
- To protect against accidental termination in AWS Console or CLI
- If we shut down the instance from the OS. **The instance will still be terminated**.

# EC2 Launch Troubleshooting
## InstanceLimitExceeded 
It means you have reached your limit of max number of vCPUs **per** **region**
- Resolution: Either launch the instance in a different region or request AWS to increase the limit of the region
- IMPORTANCE: vCPU-based limits only apply to running On-Demand instances and Spot instances
## InsufficientInstanceCapacity
It means AWS doesn't have enough On-Demand capacity in the particular AZ where the instance is launched
Resolution:
- Wait for a few minutes before requesting again
- If requesting more than 1 request, break down the requests. If you request 5 instances, rather than a single request for 5, request one by one
- If urgent, submit a request for a different instance type, which can be resized later
- Request the EC2 in a different AZ
## InstanceTerminatesImmediately
- You have reached your EBS volume limit
- An EBS snapshot is corrupt
- The root EBS volume is encrypted and you don't have permission to access the KMS key for decryption
- The instance store-backed AMI that you used to launch the instance is missing a required part
# Terminate Spot Instance
![[Pasted image 20241103222910.png]]

- You can only cancel Spot Instance requests that are **open, active, or disabled**
- Cancelling the Spot Request doesn't terminate instances 
- You must first cancel the Spot Request, and then terminate associated Spot Instances

# Burst instance (T2/T3)
- Burst instance can be amazing for handling unexpected traffic and getting the insurance that it can be handled correctly
- If your instance consistency runs low on credit, you need to move to a non-burstable instance
# T2/T3 Unlimited
- It is possible to have an “unlimited burst credit balance”
- You pay extra money if you go over your credit balance, but you don’t lose in performance
- If average CPU usage over a 24-hour period exceeds the baseline, the instance is billed for additional usage per vCPU/hour
- Be careful, costs could go high if you’re not monitoring the CPU health of your instances

# CloudWatch metric for EC2 
## Fundemantials
- AWS provided metrics (AWS pushes them)
	- Basic monitoring (default): per 5 minutes
	- Detailed monitoring (paid): per 1 minute
	- Includes CPU, Network, Disk, and Status Check Metrics
- Custom metric (yours to push)
	- Basic Resolution: 1 minute resolution
	- High Resolution: all the way to 1-second resolution
	- Include RAM, application-level metrics
	- Make sure the IAM permissions on the EC2 instance role are correct!
## EC2 included metrics
- CPU: CPU Utilization + Credit Usage / Balance
- Network: Network In / Out
- Status Check:
	- Instance status = check the EC2 VM
	- System status = check the underlying hardware
- Disk: Read / Write for Ops / Bytes (only for instance store)
#cloudwatch #mornitoring #ec2 






#aws #ec2 #cloud-computing
	
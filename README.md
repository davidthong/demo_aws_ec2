# AAP 2.5 AWS Lab Provisioning v2

Creates a VPC, public subnet, internet gateway, route table, security group and five RHEL 8.10 x86_64 EC2 instances for an RPM-based AAP 2.5 POC. Default sizes remain t3.xlarge with encrypted gp3 root volumes (80/100/80/80/120 GiB), IMDSv2 and standard CPU credits.

## Configure before launch

Edit vars/ec2.yml or supply equivalent AAP extra vars. Set trusted_admin_cidr to the trusted public egress IPv4 address of your home network/execution environment, with /32. No SSH or HTTPS access from the entire internet is allowed by default. Set aws_key_name to an existing regional EC2 key pair, or provide aws_ssh_public_key (public key only) to import an existing key. Keep the matching private key in an AAP Machine credential or local SSH agent. No private key is generated or stored in the project.

Default region us-east-1, AZ us-east-1a, VPC 10.100.0.0/16, subnet 10.100.1.0/24. Change these if necessary to avoid overlapping networks. The dedicated lab subnet can communicate internally on all ports; outbound internet access is allowed. Each node gets a public IPv4; charges apply while allocated. Public IPs can change after stop/start. The inventory is intended for remote administration and uses public ansible_host values with private DNS hostnames; use private DNS/IPs for application communication, and adapt for installer execution inside AWS. Refresh addresses by rerunning provision.yml after starting. Avoid running concurrent jobs for this lab.

AMI lookup selects the newest matching official Red Hat PAYG image by creation date (owner 309956199498, release 8.10, x86_64, HVM, EBS). Set rhel_release to e.g. '9' for RHEL 9 discovery or aws_ami_id_override to pin a specific official AMI. Existing instances are not rebuilt on new AMI releases. RHEL 8.10 is for AAP 2.5 RPM installs, not containerized installs. AAP RPM repositories require appropriate Red Hat subscription access; EC2 RHEL PAYG alone does not grant AAP entitlement.

## Run

Attach the native Amazon Web Services credential to each AAP job template. Use localhost inventory and an EE with amazon.aws (8.2.0 or later for network_interfaces), boto3 and botocore. IAM permissions must include STS identity, EC2 describe, VPC/subnet/internet gateway/route table creation and association, security group ingress/egress management, tagging, key import if used, instance launch/start/stop, and relevant KMS permissions. Scope these to the lab where supported.

CLI:

    ansible-galaxy collection install -r collections/requirements.yml
    python -m pip install -r requirements.txt
    ansible-playbook -i localhost, provision.yml
    ansible-playbook -i localhost, stop.yml
    ansible-playbook -i localhost, start.yml

The base inventory is exported as aap_inventory via set_stats and written to /tmp/aap25-inventory (ephemeral in an EE). This does not install AAP or configure OS filesystems, DNS, PostgreSQL, subscriptions or installer passwords. Prepare these separately. Stop preserves disks and incurs storage charges; no automatic deletion or graceful database shutdown is provided. Five running instances incur charges. This project is statically checked, not live-tested against AWS. Use a sandbox account.

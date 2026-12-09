# AAP 2.5 AWS Lab Provisioning

Provision five RHEL 9 x86_64 EC2 instances for an AAP 2.5 RPM-based proof of concept. All default to t3.xlarge (4 vCPU, 16 GiB RAM), with encrypted gp3 root volumes, IMDSv2, private IPs and standard CPU credits.

| Node | Root disk (GiB) |
|---|---:|
| Controller | 80 |
| Hub | 100 |
| Gateway | 80 |
| EDA | 80 |
| PostgreSQL | 120 |

## Prerequisites

- Existing VPC, subnet, security group, approved RHEL 9 AMI and EC2 key pair in the chosen region.
- AWS automation identity with EC2 describe, run, tag, start and stop permissions, plus any required KMS permissions. Use least privilege and temporary credentials where possible.
- Compatible amazon.aws collection, boto3 and botocore in the execution environment. Pin tested versions before production use.
- HTTPS connectivity to AWS APIs; private network connectivity for later SSH configuration. Allow necessary AAP inter-node traffic and repository access.

Edit `vars/ec2.yml` to replace placeholder AWS IDs. Never commit credentials or private keys. In AAP attach the native Amazon Web Services credential to each job template. The GitHub App SCM credential belongs on the AAP project, not the job template.

## CLI usage

```sh
ansible-galaxy collection install -r collections/requirements.yml
python -m pip install -r requirements.txt
# Authenticate with an approved AWS profile or temporary credentials first.
ansible-playbook -i localhost, provision.yml
ansible-playbook -i localhost, stop.yml
ansible-playbook -i localhost, start.yml
```

## AAP usage

Create a Git-backed project, localhost inventory and three job templates for provision.yml, stop.yml and start.yml. Use an AWS-enabled execution environment and AWS credential. Keep the lab name unique within the account and region. Avoid simultaneous provisioning runs. The generated base inventory is written to `/tmp/aap25-inventory` and exported as `aap_inventory` via set_stats for downstream workflow jobs. Local files in AAP execution environments are ephemeral.

## Scope and limitations

This provisions EC2 infrastructure only. It does not install AAP, configure DNS, prepare RHEL filesystems or install PostgreSQL. Ensure dedicated filesystem capacity meets the AAP installer requirements (particularly /var/lib/pgsql and hub storage); the root volume sizes alone do not guarantee that. Use a complete AAP 2.5 installer inventory with resolvable hostnames and required credentials. Tag-based matching is intended for sequential reruns, not concurrent provisioning or full drift reconciliation. Root volumes are deleted on instance termination. Stop jobs preserve EBS volumes; storage charges continue. Start/stop jobs are not graceful application/database shutdown orchestration. Validate in a sandbox before relying on them.

Module reference: https://docs.ansible.com/projects/ansible/latest/collections/amazon/aws/ec2_instance_module.html

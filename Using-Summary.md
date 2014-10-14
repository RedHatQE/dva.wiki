After running validation, you can get quick list of failed test cases using:

> dva summary -i result.yaml

The output will look like this:

> AMI: ami-0c8f3264
>    Failed test testcase_05_grub (c1.medium)
>    Failed test testcase_80_no_avc_denials (c1.medium)
> AMI: ami-493f350c
> !! Skipped - most likely unsupported instance type in region. (cc2.8xlarge)
> !! Skipped - most likely unsupported instance type in region. (hs1.8xlarge)
> AMI: ami-da348bb2
> !! Failed stage create_instance (m3.xlarge)
>    Failed test testcase_27_yum_repos (cg1.4xlarge)
>    Failed test testcase_08_memory (cg1.4xlarge)

When no futher options are given the summary is sorted by AMI and in brackets there are instance types. Errors should be self-explanatory - !! mark failed setup tests - wheter it means that instance does not exist or that creation of instance failed.

## Whitelisting
It is possible to whitelist tests so that they don't show up on summary report:

dva summary -i result.yaml --test-whitelist testcase_08_memory,testcase_02_selinux_context

## Different Comparison Attribute
If you want to have summary sorted by instance type instead of ami, you can do:

dva summary -i result.yaml -c cloudhwname
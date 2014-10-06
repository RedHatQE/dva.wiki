When processing `dva validate` input data file entries, _instances hardware specification_ needs expanding/augmenting.
This specification comes from the `hwp` files. The `arch` filed of a validation file data entry refers to the hwp file to use. All hwp file entries are instantiated for each corresponding validation data file entry.
Hwp file has the form of a list of `YAML` dictionary objects.

## Sample hwp file
	- arch: 'i386'
	  cpu: '1'
	  memory: '600000'
	  cloudhwname: t1.micro
	  virtualization: 'paravirtual'
	  userdata: &USERDATA |
	      #! /bin/sh -ex
	      yum -y install xdelta
	      touch /userdata_test
	      date >> /userdata_test
	  bmap:
	  - {delete_on_termination: true, name: /dev/sda1, size: '15'}
	  subnet_id: &STAGE_SUBNET subnet-87d15cee
	- arch: 'i386'
	  cpu: '1'
	  memory: '1700000'
	  cloudhwname: m1.small
	  virtualization: 'paravirtual'
	  userdata: *USERDATA
	  bmap: &BMAP
	  - {delete_on_termination: true, name: /dev/sda1, size: '15'}
	  - {ephemeral_name: ephemeral0, name: /dev/sdf}
	  subnet_id: *STAGE_SUBNET
	- arch: 'i386'
	  cpu: '2'
	  memory: '1700000'
	  cloudhwname: c1.medium
	  virtualization: 'paravirtual'
	  userdata: *USERDATA
	  bmap: *BMAP
	  subnet_id: *STAGE_SUBNET

## Fields
* arch: CPU architecture
* cpu: number of CPUs (cores) for a test case to expect
* memory: amount of memory for a test case to expect
* cloudhwname: such as `t1.micro` in EC2
* virtualization: the type of virtualization for the test case to expect
* userdata: such as a shell script; handled by `cloud-init` usually; optional 
* bmap: (aws ephemeral) block-device map; optional
* subnet_id: (aws) VPC network to use; optional
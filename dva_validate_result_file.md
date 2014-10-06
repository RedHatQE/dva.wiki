# The validation result file
The `dva validate` command generates a log of particular test and stage results events as a stream of `YAML` dictionary objects. The stream can be processed later on by other `dva` commands or as necessary.
In fact, internally the validation itself is a stream of events/validation-stages:
* expand/augment data, test cases and cloud access credentials
* instantiate images
* pre-configure instances (root access)
* execute test cases on all instances of all images
* terminate instances 

Sample test result event
------------------------
	- ami: ami-ccba1fbb
	  arch: x86_64
	  cloud: ec2
	  cloudhwname: m1.small
	  cpu: '1'
	  hostname: !!python/unicode ec2-54-78-54-147.eu-west-1.compute.amazonaws.com
	  id: !!python/unicode i-21c38262
	  itype: access
	  memory: '1690000'
	  product: rhel
	  region: eu-west-1
	  stage_exception: null
	  stage_name: execute_tests
	  stage_result: passed
	  test:
	    exception: null
	    log:
	    - {command: grep NETWORKING_IPV6=no /etc/sysconfig/network, result: passed}
	    name: testcase_42_ipv6
	    result: passed
	    stage: stage1
	  version: '6.5'
	  virtualization: paravirtual

Fields
------
* ami/image details; metadata: ami, arch, cloud, cloudhwname, cpu, access, memory, product, region, version virtualization, 
* instance details: hostname, id 
* validation stage: stage_exception, stage_name, stage_result
* validation test case: test.exception, test.log, test.name, test.result, test.stage


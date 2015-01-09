The `dva validate` command consumes an input data file in the form of a list of `YAML` dictionary objects,
each representing an _entry to validate_. Validation entries in turn describe the image and image-metadata of the instances to be. Furthermore, each entry refers to a `hwp` file which provides additional _hardware details of particular instance types_. Depending on the `hwp` specified, an image is instantiated in one or more instance types e.g. `t1.micro` , `m1.small` on EC2.

## Sample validation data entry
    - ami: ami-ccba1fbb
      arch: x86_64_sanity
      itype: access
      product: RHEL
      region: eu-west-1
      region_endpoint: null
      version: '6.5'

## Fields
* ami: (aws) image id
* arch: provides both the hwp file to use as well as processor architecture description.
  It can be either:
  * a list of dictionaries specifying what instances to run
  * path to an existing HWP file
  * HWP file alias
* itype: billing information; RHEL in EC2 is shipped as either `access` or `hourly`
* region: the (aws) region in which the ami is registered
* region_endpoint: specify endpoint through which to connect to EC2 (boto stuff)
* product: packaged in the image
* version: product version
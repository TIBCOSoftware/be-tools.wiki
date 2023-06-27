<!-- Your TIBCO BusinessEvents application deployed on a cloud platform can use global variables from config provider framework(formerly known as gv framework). This framework allows customers to configure and pull GV values from various end-stores, as well as convert certificates stored in kubernetes secrets and also pull certificates from azure (also referred as config provider in this document)  when running the BE application in container mode.  -->

TIBCO BusinessEvents be-tools now supports custom config provider framework which can be implemented as per user requirements. Currently, global variable providers and certificate providers are made available.

While building the BE application image, use `--config-provider` flag to select config provider type - `gvhttp`, `gvconsul`, `gvcyberark` ,`cmcncf` OR `custom name`. To add more than one config provider use comma separated format ex: `"gvconsul,gvhttp"`. </br>


Config provider types that are prefixed with `gv` are gv providers and ones prefixed with `cm` are certificate providers

* [GV Providers](gv-providers)
* [Certificate Providers](cert-manager) 

**Parent Topic:** [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents)

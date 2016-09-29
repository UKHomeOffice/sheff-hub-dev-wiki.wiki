
## PTTG Naming Standards

Service names are used in numerous places throughout our source code and delivery pipeline. We have applied a standard naming convention throughout these different artifacts to make them consistent and easily identifiable.  

    Project Team - High level Service - Service type



There may also be an optional 2nd sub service for services with two service types.

    pttg-fs-ui      - Financial Status UI 
    pttg-ip-gt-ui   - Income Proving Generic Tool UI
    pttg-ip-api     - Income proving API

### Areas to apply naming standards
* Github repositories  
     eg https://github.com/UKHomeOffice/pttg-fs-stub.git  

* Deployment and build jobs (Jenkins\Drone)  
     eg _PTTG_FS_STUB_BUILD_

* Build artifacts (jars)  
     eg _pttg-fs-ui-0.1.0.jar_

* Quay docker image names  

* Kubernetes configuration files and variables   
     eg _pttg-fs-ui-deployment.yaml_

* Deployed service URLs  
     eg pt-i-dev.\<service name\>.dsp.notprod.homeoffice.gov.uk/


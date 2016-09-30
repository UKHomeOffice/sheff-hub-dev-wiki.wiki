Configuration for services managed by Kubernetes can be achieved via environment variables. This mechanism supports a Continuous Delivery pipeline as the application code does not need to know about environment specifics.

For the PTTG Spring Boot projects, Spring boot facilitates externalisation of configuration in numerous ways. It will override any matching properties with the OS environment variables provided by the Kubernetes deployment. 

The environment variables are specified in the Deployment yaml file at the pod level, which is part of the Kubernetes configuration for the service. The environment variable must be in uppercase and any dots need to be replaced with underscores.

     - name: pttg-fs-ui
        image: quay.io/ukhomeofficedigital/pttg-fs-ui:{{.VERSION}}
        env:
          - name: API_ROOT
            value: "http://pttg-fs-api.pt-i-{{.ENVIRONMENT}}.svc.cluster.local"
          - name: SERVER_PORT
            value: '8000'
          - name: JAVA_OPTS
            value: "-Xms512m -Xmx768m"  


The environment variables above will replace the properties provided in the application artifact:

    api.root=http:/localhost:8080
    server.port=8001


See [here](https://github.com/UKHomeOffice/kube-pttg-fs-ui/blob/master/kd/dev/pttg-fs-ui-deployment.yaml) for full deployment yaml

TODO vault - secure env vars

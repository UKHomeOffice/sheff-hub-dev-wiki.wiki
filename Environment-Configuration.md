Configuration for services managed by Kubernetes, can be achieved at the pod level via environment variables. This allows the deployment of the same application code to different environments.

For the PTTG Spring Boot projects, Spring boot facilitates externalisation of configuration and will override anything declared in application.properties (or other specified property file) with the environment variables provided by the Kubernetes deployment.

The environment variables are specified in the Deployment yaml file, which is part of the Kubernetes configuration for the service.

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

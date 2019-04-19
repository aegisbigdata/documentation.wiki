# Deployment

The AEGIS platform is built upon Hopsworks Integrated services. For deployment and debugging refer to [this document](https://github.com/aegisbigdata/hopsworks/blob/aegis/README.md).

The AEGIS platform Testbed is accessible from [AEGIS](https://bbc6.sics.se:8181/aegis)

## Karamel
When installing the Hopsworks services, the [karamel](http://www.karamel.io/) tool, developed in-house is used.
There are two ways of using karamel:
1. Use karamel binaries you can get [here](http://www.karamel.io/?q=content/install-karamel-linux) together with a cluster definition file to deploy Hopsworks on a bare metal machine or a cloud instance (gce, aws)
2. Use the run.sh script within [karamel-chef](https://github.com/aegisbigdata/karamel-chef) together with a cluster definition file and a vagrant file in order to deploy Hopsworks within a vm.

Note: Use karamel v0.5 together with aegis/hopsworks v0.9 in order to deploy the latest version of the platform. 

## Hopsworks VM with Vagrant(Virtualbox)
1. Software required on the machine where the vm will be created.
* chef-dk, version >0.5+
* git
* vagrant
* vagrant omnibus plugin
* virtualbox
2. [Cluster definition](https://github.com/aegisbigdata/karamel-chef/blob/aegis/cluster-defns/1.aegis.yml)
3. [Vagrant file](https://github.com/aegisbigdata/karamel-chef/blob/aegis/vagrantfiles/Vagrantfile.ubuntu.1)
4. Clone [karamel-chef](https://github.com/aegisbigdata/karamel-chef) where both the above cluster definition and vagrant file are located and execute the [run.sh](https://github.com/aegisbigdata/karamel-chef/blob/aegis/run.sh) script: `./run.sh ubuntu 1 aegis`

Note: For more information look [here](https://hopsworks.readthedocs.io/en/0.9/installation_guide/platforms/vagrant.html?highlight=deploy%20vm)

# REST API

The REST API documentation for the core components of Hopsworks can be found in [Swagger](https://bbc6.sics.se:8181/aegis/swagger-ui/)

# Using JWT

* First, you will need to login to hopsworks using [auth service](https://bbc6.sics.se:8181/aegis/swagger-ui/#/Auth/login).
* The response will contain the jwt taken under the header "authorization"
* For any subsequent requests, you will need to set the Authorization header with the token value

The token expiration interval is 30 minutes and will be renewed automatically on any successful REST call. Tokens will be automatically renewed if the token’s renewable field is set to true. This is done when a successful request (response 2xx HTTP status codes.) is made to hopsworks with an expired token within the renewal period (i.e. expiration+expLeeway). expLeeway is set to 15 min by default.

If the token expired for a period longer than the renewal period (expiration+expLeeway, 45 minutes by default), then the application will require to re-login to get a new token.

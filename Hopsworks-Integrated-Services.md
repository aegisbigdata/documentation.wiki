# Deployment

The AEGIS platform is built upon Hopsworks Integrated services. For deployment and debugging refer to [this document](https://github.com/aegisbigdata/hopsworks/blob/aegis/README.md).

The AEGIS platform Testbed is accessible from [AEGIS](https://bbc6.sics.se:8181/aegis)

# REST API

The REST API documentation for the core components of Hopsworks can be found in [Swagger](https://bbc6.sics.se:8181/aegis/swagger-ui/)

# Using JWT

* First, you will need to login to hopsworks using [auth service](https://bbc6.sics.se:8181/aegis/swagger-ui/#/Auth/login).
* The response will contain the jwt taken under the header "authorization"
* For any subsequent requests, you will need to set the Authorization header with the token value

The token expiration interval is 30 minutes and will be renewed automatically on any successful REST call. Tokens will be automatically renewed if the token’s renewable field is set to true. This is done when a successful request (response 2xx HTTP status codes.) is made to hopsworks with an expired token within the renewal period (i.e. expiration+expLeeway). expLeeway is set to 15 min by default.

If the token expired for a period longer than the renewal period (expiration+expLeeway, 45 minutes by default), then the application will require to re-login to get a new token.

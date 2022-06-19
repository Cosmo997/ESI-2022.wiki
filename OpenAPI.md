## OpenAPI

The OpenAPI Specification (OAS) defines a standard, language-agnostic interface to RESTful APIs which allows both humans and computers to discover and understand the capabilities of the service without access to source code, documentation, or through network traffic inspection. When properly defined, a consumer can understand and interact with the remote service with a minimal amount of implementation logic.

An OpenAPI definition can then be used by documentation generation tools to display the API, code generation tools to generate servers and clients in various programming languages, testing tools, and many other use cases.

Camunda Platform Provides his own [OpenAPI Specifications](https://start.camunda.com/openapi.json) which permits to define and build **Remote API Services** in our application to communicate with Camunda Platform.

In fact, those specification allows us to be know about _endpoints_, _parameters_, _object types_, _return values_, _http codes_, _headers_.

Swagger is a **UI Tool** to permit to visualize those specification in a standard way. [Swagger API access with Camunda Platform](https://camunda.com/blog/2021/03/swagger-api-access-with-camunda-platform/)

![camunda_swagger_intro](https://user-images.githubusercontent.com/72809849/174500671-e0765851-99ca-4891-a0a3-77c75397ca70.png)

**Example** of some endpoints:

![swagger_example_endpoints](https://user-images.githubusercontent.com/72809849/174500682-f972a649-42a5-4ee0-8661-f38a289d9103.png)


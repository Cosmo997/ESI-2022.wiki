## Promise based HTTP client for the browser and node.js

**What is Axios?**

Axios is a [promise-based](https://javascript.info/promise-basics) HTTP Client for [node.js](https://nodejs.org/) and the browser. It is [isomorphic](https://www.lullabot.com/articles/what-is-an-isomorphic-application) (= it can run in the browser and nodejs with the same codebase). On the server-side it uses the native node.js http module, while on the client (browser) it uses XMLHttpRequests.

**Features**
* Make [XMLHttpRequests](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) from the browser
* Make [http](http://nodejs.org/api/http.html) requests from node.js
* Supports the [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) API
* Intercept request and response
* Transform request and response data
* Cancel requests
* Automatic transforms for JSON data
* Client side support for protecting against [XSRF](http://en.wikipedia.org/wiki/Cross-site_request_forgery)

Inizialmente abbiamo usato Axios puro per effettuare chiamate http al fine di far partire i processi, cancellare processi attivi, mandare messaggi da un pool all'altro.. .
In seguito, grazie ad OpenAPI, abbiamo integrato una singola istanza di Axios all'interno delle nostre API generate da OpenAPI, e riutilizzata attraverso l'interfaccia in ogni punto dell'applicazione.

**Es: Delete ProcesssKey with Axios call**

```typescript
    public async deleteProcess(processKey: string) {
      const res = await axios.delete(
        `http://localhost:8080/engine-rest/process-instance/${processKey}`
      );
    }
```

**Es: Using OpenAPI Interface**

```typescript

processDefinitionApi = new ProcessDefinitionApi(
    this.apiConfig,
    this.baseUrl,
    this.axiosInstance
);

var processInstanceDto: StartProcessInstanceDto = {
    businessKey: uuidv4(),
    variables: processVariables,
};
    
const { data } = await this.processDefinitionApi.startProcessInstanceByKey(
    processKey,
    processInstanceDto
);

```

# node-json-db

[![NodeJs](https://github.com/Belphemur/node-json-db/actions/workflows/nodejs.yml/badge.svg)](https://github.com/Belphemur/node-json-db/actions/workflows/nodejs.yml)[![codecov](https://codecov.io/gh/Belphemur/node-json-db/branch/master/graph/badge.svg?token=J3Ppt4UCbY)](https://codecov.io/gh/Belphemur/node-json-db)[![FOSSA Status](https://app.fossa.io/api/projects/git%2Bgithub.com%2FBelphemur%2Fnode-json-db.svg?type=shield)](https://app.fossa.io/projects/git%2Bgithub.com%2FBelphemur%2Fnode-json-db?ref=badge_shield)

[![NPM](https://nodei.co/npm/node-json-db.png?downloads=true&stars=true)](https://nodei.co/npm/node-json-db/)

> A simple "database" that use JSON file for Node.JS.

## Installation
Add `node-json-db` to your existing Node.js project.
```bash
yarn add node-json-db
```

## Usage

1. ### DbRepoInstance.ts

After the installation, we defined a set of JsonDB instance for each MockedDatabase that we needed, adding the relative name and configuration structure.

```typescript
var hrSystemDB: JsonDB = new JsonDB(
  new Config("hr_system_db", true, false, "/")
);

var ticketDB: JsonDB = new JsonDB(new Config("ticket_db", true, false, "/"));

export { hrSystemDB, ticketDB };
```

2. ### DbPath.ts

In order to access a given value within the JSON document, the package allows you to specify the path and index of the element to be fetched, so that you do not necessarily have to take the entire collections of the file and iterate through it until the desired element is found.

To simplify the implementation, we have defined a function in a file called DpPath that takes as an argument the collection from which to search for the value and the associated index.

```typescript
export function collectionPath(collectionName: string, index: number): string {
  return `${collectionName}[${index}]`;
}
```

3. ### GenericDbService.ts

The main service class to operate with the JSON DB files is represented by the **GenericDbService** class that exposes generic methods to perform operations within the json files, the operations accept any type of data that implements the **DbElement** interface and exposes it as return value.
The constructor of the class takse as arguments the _repository_ where to perform the operations and the _schema_ which defines the initial path where to add or remove the value.

```typescript
  repo: JsonDB;
  schema: string;
  constructor(_repo: JsonDB, schema: string) {
    this.repo = _repo;
    this.schema = schema;
  }
```

The function exposed are: 

1. getAll
2. getById
3. create
4. update
5. delte
5. append

```typescript
  public getAll<T extends DbElemnt>(): Array<T> {
    try {
      return this.repo.getObject<Array<T>>(this.schema);
    } catch (err) {
      console.log("No element found");
      console.error(err);
      return [];
    }
  }

  public getById<T extends DbElemnt>(id: string): T | undefined {
    try {
      const index = this.repo.getIndex(this.schema, id);
      return this.repo.getObject<T>(collectionPath(this.schema, index));
    } catch (error) {
      console.error(error);
      return undefined;
    }
  }

  public create<T extends DbElemnt>(model: T): T {
    this.append(model);
    return model;
  }

  public update<T extends DbElemnt>(model: T): T {
    const index = this.repo.getIndex(this.schema, model.id);
    this.repo.push(`${this.schema}[${index}]`, model);
    return model;
  }

  public delete(id: string) {
    const index = this.repo.getIndex(this.schema, id);
    this.repo.delete(collectionPath(this.schema, index));
  }

  private append<T extends DbElemnt>(model: T): void {
    this.repo.push(`${this.schema}[]`, model);
  }
```




### Available methods

| Method        | Description                           |
|---------------|---------------------------------------|
| `create()`    | Creates a new record.                 |
| `update()`    | Updates a record.                     |
| `deleteOne()` | Deletes a record.                     |
| `getOne()`    | Gets a single record.                 |
| `getList()`   | Gets a list of records.               |
| `getMany()`   | Gets a list of records by their ids.  |

> **Note**
> Not all the methods have been implemented. See all [here](https://refine.dev/docs/api-reference/core/providers/data-provider/#methods).

### How to use

- `create()`
    ```ts
    create({ 
      resource: "posts",
      variables: { 
        title: "New post", 
        body: "New post body"
      }
    });
    ```

- `update()`
    ```ts
    update({ 
      resource: "posts",
      id: 1,
      variables: {
        title: "Updated post" 
      } 
    });
    ```

- `deleteOne()`
    ```ts
    deleteOne({ 
      resource: "posts",
      id: 1
    });
    ```

- `getOne()`
    ```ts
    getOne({ 
      resource: "posts",
      id: 3
    });
    ```

- `getList()`
    ```ts
    getList({ resource: "posts" });
    ```

- `getMany()`
    ```ts
    getMany({ 
      resource: "posts",
      ids: [1, 2, 3]
    });
    ```

---
title: Casbin APIs
sidebar_label: Exposed Casbin APIs
description: Reference for the Casbin APIs of Casdoor - enforce, batch enforce, and the lists of objects, actions, and roles of a user - which your backend calls to check permissions.
keywords: [permissions, Casbin, enforce, API]
authors: [MagicalSheep]
---

Casdoor exposes its Casbin engine through an API, so that your backend can check the [permissions](/docs/permission/overview) that you define in Casdoor.

## Authentication

Call the Casbin APIs from your backend, never from the browser. Authenticate with HTTP Basic authentication ([RFC 7617](https://datatracker.ietf.org/doc/html/rfc7617)), with the client ID of your application as the username and its client secret as the password. With curl, pass `--user '<client-id>:<client-secret>'`.

A typical flow:

1. Your frontend sends the access token of the user to your backend.
1. Your backend reads the user ID from the token.
1. Your backend calls the Casbin API with the credentials of the application, and with a request body in the format of the model of the permission, typically `[sub, obj, act]`.

### Credentials that can only evaluate one model {#model-scoped-credentials}

The client ID and client secret of an application make the caller an administrator of the organization. To give a backend credentials that can evaluate requests against one model and nothing else:

1. Create a user in the organization with **Is admin** off.
1. Create a [permission](/docs/permission/permission-configuration) with **Resource type** `API`, the user in **Sub users**, **Actions** `POST`, and in **Resources** `batch-enforce?modelId=<organization>/<model-name>`, `enforce?modelId=<organization>/<model-name>`, or both. The model of this permission is the one that checks API access, typically `r.sub == p.sub && r.obj == p.obj && r.act == p.act`, not the model being evaluated.
1. On the [Keys](/docs/key/overview) page, create a key of type `User` for the user, and pass it as `accessKey` and `accessSecret` in the query.

```bash
curl --location --request POST 'http://localhost:8000/api/batch-enforce?modelId=example-org/example-model&accessKey=<access-key>&accessSecret=<access-secret>' \
--header 'Content-Type: application/json' \
--data-raw '[["example-org/alice", "data1", "read"]]'
```

A resource with query parameters matches only a request that carries every one of them with the same value. The user can't evaluate another model, can't use `owner`, `permissionId`, or `enforcerId` instead, and can't change policies, models, users, or anything else. A resource without query parameters, such as `batch-enforce`, covers every model of the organization. To rotate the credentials, create a new key and deactivate the old one.

## Enforce

`POST /api/enforce` checks one request. Send exactly one of the following query parameters:

| Parameter | Checks the request against |
|---|---|
| `permissionId` | One permission: `<organization>/<permission-name>` |
| `modelId` | All permissions that use the model: `<organization>/<model-name>` |
| `resourceId` | All permissions for the resource |
| `enforcerId` | One enforcer |
| `owner` | All permissions of the organization |

With `permissionId`:

```shell
curl --location --request POST 'http://localhost:8000/api/enforce?permissionId=example-org/example-permission' \
--header 'Content-Type: application/json' \
--user '<client-id>:<client-secret>' \
--data-raw '["example-org/example-user", "example-resource", "example-action"]'
```

With `modelId`:

```shell
curl --location --request POST 'http://localhost:8000/api/enforce?modelId=example-org/example-model' \
--header 'Content-Type: application/json' \
--user '<client-id>:<client-secret>' \
--data-raw '["example-org/example-user", "example-resource", "example-action"]'
```

With `resourceId`:

```shell
curl --location --request POST 'http://localhost:8000/api/enforce?resourceId=example-org/example-resource' \
--header 'Content-Type: application/json' \
--user '<client-id>:<client-secret>' \
--data-raw '["example-org/example-user", "example-resource", "example-action"]'
```

Response:

```json
{
    "status": "ok",
    "msg": "",
    "sub": "",
    "name": "",
    "data": [
        true
    ],
    "data2": [
        "example-org/example-model/example-adapter"
    ]
}
```

With `modelId`, `resourceId`, `enforcerId`, or `owner`, `data` can contain several booleans, one per permission, and `data2` lists the corresponding models and adapters.

## Batch enforce {#batchenforce}

`POST /api/batch-enforce` checks several requests at once. It takes the same query parameters as enforce, one at a time. The body is an array of requests, each in the form `[sub, obj, act]`.

With `permissionId`:

```shell
curl --location --request POST 'http://localhost:8000/api/batch-enforce?permissionId=example-org/example-permission' \
--header 'Content-Type: application/json' \
--user '<client-id>:<client-secret>' \
--data-raw '[["example-org/example-user", "example-resource", "example-action"], ["example-org/example-user2", "example-resource", "example-action"], ["example-org/example-user3", "example-resource", "example-action"]]'
```

With `modelId`:

```shell
curl --location --request POST 'http://localhost:8000/api/batch-enforce?modelId=example-org/example-model' \
--header 'Content-Type: application/json' \
--user '<client-id>:<client-secret>' \
--data-raw '[["example-org/example-user", "example-resource", "example-action"], ["example-org/example-user2", "example-resource", "example-action"]]'
```

Response:

```json
{
    "status": "ok",
    "msg": "",
    "sub": "",
    "name": "",
    "data": [
        [
            true,
            true,
            false
        ]
    ],
    "data2": [
        "example-org/example-model/example-adapter"
    ]
}
```

With `modelId`, `enforcerId`, or `owner`, `data` contains one array of booleans per permission, and `data2` lists the corresponding models and adapters.

## Get all objects {#getallobjects}

`GET /api/get-all-objects` returns the objects that a user can access. The optional `userId` parameter names the user. Without it, Casdoor uses the user of the session.

```shell
curl --location --request GET 'http://localhost:8000/api/get-all-objects?userId=example-org/example-user' \
--user '<client-id>:<client-secret>'
```

```shell
curl --location --request GET 'http://localhost:8000/api/get-all-objects' \
--user '<client-id>:<client-secret>'
```

Response:

```json
{
    "status": "ok",
    "msg": "",
    "data": [
        "app-built-in",
        "example-resource"
    ]
}
```

## Get all actions {#getallactions}

`GET /api/get-all-actions` returns the actions that a user can perform. `userId` works as for objects.

```shell
curl --location --request GET 'http://localhost:8000/api/get-all-actions?userId=example-org/example-user' \
--user '<client-id>:<client-secret>'
```

```shell
curl --location --request GET 'http://localhost:8000/api/get-all-actions' \
--user '<client-id>:<client-secret>'
```

Response:

```json
{
    "status": "ok",
    "msg": "",
    "data": [
        "read",
        "write",
        "admin"
    ]
}
```

## Get all roles {#getallroles}

`GET /api/get-all-roles` returns the roles of a user. `userId` works as for objects.

```shell
curl --location --request GET 'http://localhost:8000/api/get-all-roles?userId=example-org/example-user' \
--user '<client-id>:<client-secret>'
```

```shell
curl --location --request GET 'http://localhost:8000/api/get-all-roles' \
--user '<client-id>:<client-secret>'
```

Response:

```json
{
    "status": "ok",
    "msg": "",
    "data": [
        "role_kcx66l"
    ]
}
```

## See also

- [Permissions](/docs/permission/overview)
- [Configure a permission](/docs/permission/permission-configuration)
- [Call the Casdoor API](/docs/basic/public-api)

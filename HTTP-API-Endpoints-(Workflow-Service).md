External API Endpoints:
  * [POST /v1/workflows](#post-v1workflows)
  * [GET /v1/workflows](#get-v1workflows)
  * [GET /v1/reports](#get-v1reports)
  * [GET /v1/executions](#get-v1executions)
  * [PATCH /v1/executions](#patch-v1executions)

Internal API Endpoints:
  * [POST /v1/callbacks/tasks](#post-v1callbackstasks)
  * [POST /v1/callbacks/methods](#post-v1callbacksmethods)

---
###JSON for content
All `POST` and `PATCH` endpoints will accept requests only if their `Content-Type` header is set to `application/json`.  If you wish to gzip encode your requests, they must include the header `Content-Encoding` and it must be set to `gzip`.

All responses will have content of type `application/json`.

---
###POST /v1/workflows
This is the entry point for launching a workflow.  Your request body is validated using [this json-schema](https://github.com/vectis/ptero-workflow/blob/master/ptero_workflow/api/v1/schemas/post_workflow.json).  Workflows are executed as soon as they are POSTed.  A successful response will have `status code: 201 created`, as well as a `Location` header providing the url to the POSTed workflow.  

---
###GET /v1/workflows

---
###GET /v1/reports

---
###GET /v1/executions

---
###PATCH /v1/executions

---
###POST /v1/callbacks/tasks

---
###POST /v1/callbacks/methods
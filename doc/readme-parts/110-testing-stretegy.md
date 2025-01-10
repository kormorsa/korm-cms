

---
## Testing Strategy
<details>
<summary>
This chapter describes  FormCMS's automated testing strategy
</summary>

 FormCMS favors integration testing over unit testing because integration tests can catch more real-world issues. For example, when inserting a record into the database, multiple modules are involved:
- `EntitiesController`
- `EntitiesService`
- `Entity` (in the query builder)
- Query executors (e.g., `SqlLite`, `Postgres`, `SqlServer`)

Writing unit tests for each individual function and mocking its upstream and downstream services can be tedious. Instead, FormCMS focuses on checking the input and output of RESTful API endpoints in its integration tests.

### Integration Testing for korm-cms.Blog `/formcms/server/KormCMS.Course.Tests`
This project focuses on verifying the functionalities of the FormCMS.Blog example project.

### New Feature Testing `/korm-cms/server/KormCMS.App.Tests`
This project is dedicated to testing experimental functionalities, like MongoDB and Kafka plugins.

</details>
### Setup Snowflake and DBT for Creating ELT Data Pipeline

1. Setup DBT and Snowflake Account
- Install dbt core and dbt snowflake:
```sh
pip install dbt-snowflake
pip install dbt-core
```
- In snowflake sql query:
```sql
use role accountadmin;

--(Note: you can add some 'if not exist' in creating database and warehouse)

-- Creating warehouse, database, role
create warehouse dbt_wh with warehouse_size='x-small';
create database dbt_db;
create role dbt_role;

-- show output
show grants on warehouse dbt_wh;

-- grant usage on warehouse, role to username, database
grant usage on warehouse dbt_wh to role dbt_role;
grant role dbt_role to user username
grant all on database dbt_db to role dbt_role;

-- Creating schema
use role dbt_role;
create schema dbt_db.dbt_schema;

-- If dropping the warehouse, database, role
use role accountadmin;
drop warehouse if exists dbt_wh;
drop database if exists dbt_db;
drop role if exists dbt_role;

```

- Setup in terminal
```terminal
dbt init
"project_name"
"choose snowflake"
"paste the account_identifier"  : xo16229.me-central2.gcp
"username of snowflake acc"
"password of snowflake acc"
"input the role name"
thread: 10

cd project_name
code .
```
2. Configure packages and dbt_project
- In dbt_project.yml:
```py
# Edit in models
staging:
  +materialized: view
    snoflake_warehouse: dbt_wh
marts:
  +materialized: table
    snowflake_warehouse: dbt_wh

```

- Setup Packages
```py
packages:
   - package: dbt-labs/dbt_utils
     version: 1.1.1

```
- In model folder:
  - Removed the existing folder and files
  - Create folder staging and marts

- In staging folder:
  - Create yml file : tpch_sources.yml
```py
version: 2
sources: 
   - name: tpch
     database: snowflake_sample_data
     schema: tpch_sf1
     tables:
     - name: orders
       columns: 
       - name: o_orderkey
         tests:
           - unique
           - not_null
       - name: l_orderkey
         tests:
           - relationshops:
             to: source('tpch', orders')
             field: o_orderkey

```
- Create sql file : stg_tpch_orders.sql
```sql
select * from {{ source('tpch', 'orders') }}
```
- To install package, test or run dbt
```sh
dbt deps

dbt test
dbt run
```


### Project Snippets

<img width="1080" height="auto" alt="image" src="https://github.com/user-attachments/assets/502f2fcd-8339-42d4-9a8d-3c72c72e0bd5" />


### Try running the following commands:
- dbt run
- dbt test

### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [chat](https://community.getdbt.com/) on Slack for live discussions and support
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices

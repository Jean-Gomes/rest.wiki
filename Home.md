Notepads

GET
 - Since is idempotente and safe, ir can ue caching. For this reason, a well-done GET API makes code maintence easier over time. It`s important to use pagination for this resource

POST can be used in exceptional cases:
- for deleting a resources
   -  Ex: elasticsearch
      ```
       POST /products/_delete
       Content-type: json
       {
         ids: [1,2,4,5]
         ...
         ...   
       }   
      ```

- for retrieving resources
   -  Ex: opensearch
      ```
       POST /products/_query
       Content-type: json
       {
         ids: [1,2,4,5]
         ...
         ...   
       }   
      ```

PUT
 - PUT x CRUD can be used in some cases:
   - cancel
     - ` PUT /orders/1/_cancel` 
     - `or:  POST /orders/1/_cancel`
  - create / update
    - ```
         PUT /XP/:ID
         {
            DATA
         }
       ```
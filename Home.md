Notepads

POST can be used in exceptional cases:
- for deleting a resources
   -  Ex: 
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


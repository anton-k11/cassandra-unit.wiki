_Since the version 0.8.0.3_

Here is a skeleton of a Yaml DataSet :

    name: 
    replicationFactor: 
    strategy: 
    columnFamilies:
    - name: 
      type: 
      keyType: 
      comparatorType: 
      defaultColumnValueType: 
      - columnsMetadata :
        - {name: , validationClass: , indexType: }
        - ...
      rows:
      - key: 
        columns:
        - {name: , value: }
        - ...
        // or
        superColumns:
        - name: 
          columns:
          - {name: , value: }
          - ...
        - ...
      - ...
    - ...
        
       
      
    
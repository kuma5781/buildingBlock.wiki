## must

###　participant
|          column|    datatype|          default|PK|NN|UQ|FK|AI|UN|
|----------------|------------|-----------------|--|--|--|--|--|--|
|              id|         int|                 | o| o|  |  | o| o|
|participant_name| varchar(64)|                 |  | o|  |  |  |  |
|   facility_name|varchar(255)|                 |  | o|  |  |  |  |
|          result|      double|                 |  | o|  |  |  |  |
|     writer_name| varchar(64)|                 |  | o|  |  |  |  |
|      updated_at|   timestamp|current_timestamp|  | o|  |  |  |  |
|      created_at|   timestamp|current_timestamp|  | o|  |  |  |  |



## ログイン機能ありなら追加

### user

|    column|    datatype|          default|PK|NN|UQ|FK|AI|UN|
|----------|------------|-----------------|--|--|--|--|--|--|
|        id|         int|                 | o| o|  |  | o| o|
|      name| varchar(64)|                 |  | o|  |  |  |  |
|     email|varchar(255)|                 |  | o| o|  |  |  |
|updated_at|   timestamp|current_timestamp|  | o|  |  |  |  |
|created_at|   timestamp|current_timestamp|  | o|  |  |  |  |
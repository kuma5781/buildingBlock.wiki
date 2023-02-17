## must

### users
|          column|    datatype|          default|PK|NN|UQ|            FK|AI|UN|
|----------------|------------|-----------------|--|--|--|--------------|--|--|
|              id|         int|                 | o| o|  |              | o| o|
|       school_id|         int|                 |  | o|  |     school.id|  |  |
|       user_name| varchar(64)|                 |  | o|  |              |  |  |
|      updated_at|   timestamp|current_timestamp|  | o|  |              |  |  |
|      created_at|   timestamp|current_timestamp|  | o|  |              |  |  |

### responsible_users
|                column|    datatype|          default|PK|NN|UQ|            FK|AI|UN|
|----------------------|------------|-----------------|--|--|--|--------------|--|--|
|                    id|         int|                 | o| o|  |              | o| o|
| responsible_user_name| varchar(64)|                 |  | o|  |              |  |  |
|            updated_at|   timestamp|current_timestamp|  | o|  |              |  |  |
|            created_at|   timestamp|current_timestamp|  | o|  |              |  |  |

### school
|          column|    datatype|          default|PK|NN|UQ|       FK|AI|UN|
|----------------|------------|-----------------|--|--|--|---------|--|--|
|              id|         int|                 | o| o|  |         | o| o|
|     school_name| varchar(64)|                 |  | o|  |         |  |  |
|      updated_at|   timestamp|current_timestamp|  | o|  |         |  |  |
|      created_at|   timestamp|current_timestamp|  | o|  |         |  |  |

### results 
|              column|    datatype|          default|PK|NN|UQ|                   FK|AI|UN|
|--------------------|------------|-----------------|--|--|--|---------------------|--|--|
|                  id|         int|                 | o| o|  |                     | o| o|
|             user_id|         int|                 | 　　| o|  |             user.id |  | o|
| responsible_user_id|         int|                 | 　　| o|  | responsible_user.id |  | o|
|               point|      double|                 |  | o|  |    　　　　               |  | o|
|          updated_at|   timestamp|current_timestamp|  | o|  |    　　                |  |  |
|          created_at|   timestamp|current_timestamp|  | o|  |  　　                  |  |  |


## ログイン機能ありなら追加

### user

|    column|    datatype|          default|PK|NN|UQ|FK|AI|UN|
|----------|------------|-----------------|--|--|--|--|--|--|
|        id|         int|                 | o| o|  |  | o| o|
|      name| varchar(64)|                 |  | o|  |  |  |  |
|     email|varchar(255)|                 |  | o| o|  |  |  |
|updated_at|   timestamp|current_timestamp|  | o|  |  |  |  |
|created_at|   timestamp|current_timestamp|  | o|  |  |  |  |
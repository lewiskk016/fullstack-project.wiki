The schema for this project is as follows:

`Users`

| **column name**   	| **data type** 	| **details**             	|
|-------------------	|---------------	|-------------------------	|
| `id`              	| bigint        	| not null, primary key   	|
| `email`           	| string        	| index, unique, not null 	|
| `name`           	| string        	|                         	|
| `password digest` 	| bigint        	| index, not null         	|
| `session token`   	| bigint        	| index, not null         	|
| `created at`      	| datetime      	| not null                	|
| `updated at`      	| datetime      	| not null                	|

has many: items, reviews
has one: shopping list


`Items`

| **column name** 	| **data type** 	| **details** 	        |
|-----------------	|---------------	|-----------------	|
| `id`            	| bigint        	| not null    	        |
| `name`          	| string        	| not null    	        |
| `user_id`         	| bigint        	| index, not null    	|
| `price`         	| bigint        	| not null    	        |
| `reviews`       	| text          	| indexed     	        |
| `ratings`       	|                	|             	        |

belongs to: user

`Shopping List`

| **column name** 	| **data type** 	| **details** 	|
|-----------------	|---------------	|-------------	|
| `id`            	| bigint        	| not null    	|
| `user_id`       	| bigint        	| not null    	|
| `item_id`          	| bigint          	| not null    	|
| `amount`          	| bigint         	| not null    	|

belongs to: user

`Reviews`

| **column name** 	| **data type** 	| **details** 	|
|-----------------	|---------------	|-------------	|
| `id`            	| bigint        	| not null    	|
| `user_id`       	| bigint        	| not null    	|
| `item_id`          	| bigint          	| not null    	|
| `date`          	| datetime      	| not null    	|
| `body`          	| text          	| not null    	|
| `rating`          	|                	| not null    	|

The schema for this project is as follows:

`Users`

| **column name**   	| **data type** 	| **details**             	|
|-------------------	|---------------	|-------------------------	|
| `id`              	| bigint        	| not null, primary key   	|
| `username`        	| string        	| index, unique, not null 	|
| `email`           	| string        	| index, unique, not null 	|
| `password digest` 	| bigint        	| index, not null         	|
| `session token`   	| bigint        	| index, not null         	|
| `created at`      	| datetime      	| not null                	|
| `updated at`      	| datetime      	| not null                	|

has many: items


`Items`

| **column name** 	| **data type** 	| **details** 	|
|-----------------	|---------------	|-------------	|
| `id`            	| bigint        	| not null    	|
| `name`          	| string        	| not null    	|
| `price`         	| bigint        	| not null    	|
| `reviews`       	| text          	| indexed     	|
| `ratings`       	|               	|             	|

belongs to: user

`Shopping List`

`Reviews`

| **column name** 	| **data type** 	| **details** 	|
|-----------------	|---------------	|-------------	|
| `id`            	| bigint        	| not null    	|
| `user_id`       	| bigint        	| not null    	|
| `body`          	| text          	| not null    	|
| `date`          	| datetime      	| not null    	|

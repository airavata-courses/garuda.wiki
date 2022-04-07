Nasa Queue Worker is a consumer which listens on RabbitMQ queue for NASA MERR2 data offload requests.
It consumes the message posted by api-gateway and downloads the data and writes to db_middleware_writer's endpoint.

This services is similar to Queue Worker, difference being the listening queue and type of dataset. ie. NARA MERRA2
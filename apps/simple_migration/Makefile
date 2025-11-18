
all: simple_migration simple_client

simple_migration:
	$(CC) -o simple_migration -I ../../include simple_migration.c ../../tcprepair.c

simple_client:
	$(CC) -o simple_client -I ../../include simple_client.c

clean:
	rm simple_migration simple_client

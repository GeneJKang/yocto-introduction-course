CC := $(CROSS_COMPILE)gcc

CFLAGS := -Wall -Wextra -O2

LDFLAGS := -L. -Wl,-rpath,'$$ORIGIN'

LDLIBS := -lmessage


all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c -o message.o message.c

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

main.o: main.c message.h
		$(CC) $(CFLAGS) -c -o main.o main.c

hello: main.o libmessage.so
	$(CC) $(LDFLAGS) -o hello main.o $(LDLIBS)

clean:
	rm -f hello libmessage.so message.o main.o

.PHONY:	all clean


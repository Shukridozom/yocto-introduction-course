all: libmessage.so hello

CC := $(CROSS_COMPILE)gcc
SRCS := $(wildcard *.c)
DEPS := $(SRCS:.c=.d)

hello: libmessage.so main.o
	$(CC) libmessage.so main.o -Wl,-rpath,'$$ORIGIN' -o $@

message.o: message.c
	$(CC) -fPIC -MMD -c $< -o $@
	
libmessage.so: message.o
	$(CC) -shared $< -o $@
	
%.o: %.c
	$(CC) -MMD -c $< -o $@

-include $(DEPS)
	
clean:
	rm -f *.o *.so hello $(DEPS)

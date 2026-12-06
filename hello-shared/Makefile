CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc
QEMU ?= qemu-aarch64

# Flags defined
CFLAGS = -Wall -Wextra -O2
LDLIBS = -lmessage
LDFLAGS = -L. -Wl,-rpath,'$$ORIGIN'

# Builds both the shared library and the executable
all: libmessage.so hello

# Compile message.c into Position-Independent object with -fPIC
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

# Link message.o into the shared library with -shared
libmessage.so: message.o
	$(CC) -shared message.o -o libmessage.so

# Compile main.c into standard object file
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# Link main.o into the final executable
hello: main.o libmessage.so
	$(CC) main.o $(LDFLAGS) $(LDLIBS) -o hello

# Command to run executable on qemu-aarch64, AARCH64_SYSROOT already defined
run: all
		$(QEMU) -L "$(AARCH64_SYSROOT)" ./hello

# Clean all generated build artifacts
clean: 
	rm -rvf *.o hello libmessage.so

.PHONY: all clean

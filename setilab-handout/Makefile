CC = gcc -m64 -g -Wall
AR = ar

all: libfilter.a p_band_scan

libfilter.a: filter.o signal.o timing.o
	$(AR) ruv libfilter.a filter.o signal.o timing.o

filter.o: filter.c filter.h
	$(CC) -c filter.c

signal.o: signal.c signal.h
	$(CC) -c signal.c

timing.o: timing.c timing.h
	$(CC) -c timing.c

p_band_scan: p_band_scan.c filter.h signal.h timing.h libfilter.a
	$(CC) -pthread -std=c99 p_band_scan.c -L. -lfilter -lm -o p_band_scan

clean:
	rm -f filter.o signal.o timing.o libfilter.a p_band_scan

.PHONY: all clean

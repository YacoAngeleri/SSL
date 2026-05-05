CC = gcc
CFLAGS = -std=c2x -Wall

hello: hello.c
	gcc $(CFLAGS) -o hello hello.c

run: hello
	./hello > output.txt

clean:
	rm -f hello output.txt
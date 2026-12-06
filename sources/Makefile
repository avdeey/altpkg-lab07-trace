CC = cc
CFLAGS = -Wall -Wextra -g
all: movefile task7-signals libblockunlink.so
movefile: movefile.c
	$(CC) $(CFLAGS) -o $@ $<
task7-signals: task7-signals.c
	$(CC) $(CFLAGS) -o $@ $<
libblockunlink.so: intercept_unlink.c
	$(CC) $(CFLAGS) -fPIC -shared -o $@ $< -ldl
check: all
	cd .. && bash check/test-move-injection.sh && bash check/test-task7.sh
clean:
	rm -f movefile task7-signals libblockunlink.so
.PHONY: all check clean

# exp1b
## ls command
```
#include <stdio.h>
#include <dirent.h>
#include <string.h>

int main(int argc, char *argv[]) {
    const char *path = (argc > 1) ? argv[1] : ".";
    DIR *dir = opendir(path);

    if (!dir) {
        perror("ls");
        return 1;
    }

    struct dirent *entry;
    while ((entry = readdir(dir)) != NULL) {
        // Skip hidden files
        if (entry->d_name[0] != '.') {
            printf("%s ", entry->d_name);
        }
    }

    printf("\n");
    closedir(dir);
    return 0;
}
```
![op](images/ls.png)
## cp command
```
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

#define BUF_SIZE 4096

int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "Usage: %s <source> <destination>\n", argv[0]);
        return 1;
    }

    int src = open(argv[1], O_RDONLY);
    if (src < 0) {
        perror("open source");
        return 1;
    }

    int dest = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (dest < 0) {
        perror("open destination");
        close(src);
        return 1;
    }

    char buffer[BUF_SIZE];
    ssize_t bytes_read;

    while ((bytes_read = read(src, buffer, BUF_SIZE)) > 0) {
        if (write(dest, buffer, bytes_read) != bytes_read) {
            perror("write");
            break;
        }
    }

    close(src);
    close(dest);
    return 0;
}
```
![op](images/cp.png)
## grep command
```
#include <stdio.h>
#include <string.h>

#define MAX_LINE 1024

int main(int argc, char *argv[]) {
    if (argc != 3) {
        fprintf(stderr, "Usage: %s <pattern> <filename>\n", argv[0]);
        return 1;
    }

    FILE *fp = fopen(argv[2], "r");

    if (!fp) {
        perror("fopen");
        return 1;
    }

    char line[MAX_LINE];
    int line_num = 1;

    while (fgets(line, sizeof(line), fp)) {
        if (strstr(line, argv[1]) != NULL) {
            printf("%d: %s", line_num, line);
        }
        line_num++;
    }

    fclose(fp);
    return 0;
}
```
![op](images/grep.png)

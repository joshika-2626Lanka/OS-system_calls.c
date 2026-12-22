# OS-system_calls.c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();  // fork() is a system call

  if (pid < 0) {
        perror("Fork failed");
        exit(EXIT_FAILURE);
    }

   else if (pid == 0) {
 
  char message[] = "Hello from Child Process using write system call!\n";
   write(1, message, sizeof(message) - 1);
  exit(EXIT_SUCCESS);
    }
 else {
      wait(NULL);  // wait() is a system call
   int fd = open("example.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) {
            perror("File creation failed");
            exit(EXIT_FAILURE);
        }
  char data[] = "Hello. This file is created for demonstration purpose.";
        write(fd, data, sizeof(data) - 1);
        close(fd);
     // Open the file for reading
        char buffer[100];
        fd = open("example.txt", O_RDONLY);
        if (fd < 0) {
            perror("File opening failed");
            exit(EXIT_FAILURE);
        }
        // Read data from the file
        ssize_t bytesRead = read(fd, buffer, sizeof(buffer) - 1);
        if (bytesRead >= 0) {
            buffer[bytesRead] = '\0';
            printf("\nParent read from file: %s\n", buffer);
        }
        close(fd);  // close() is a system call
    }

   return 0;
}

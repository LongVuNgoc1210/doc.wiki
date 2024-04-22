Welcome to the doc wiki!
#include <stdio.h>
#include <stdlib.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>
#include <unistd.h>

#define MAX_TEXT 512
#define MAX_USERS 10

// Message types
#define MSG_JOIN 1
#define MSG_LEAVE 2
#define MSG_TEXT 3

struct message {
    long int msg_type; // Message type (join, leave, or text)
    int user_id;       // User identifier
    char text[MAX_TEXT]; // Message content
};

// Function prototypes
void server();
void client(int user_id);

int main(int argc, char *argv[]) {
    if (argc == 2 && strcmp(argv[1], "server") == 0) {
        server();
    } else if (argc == 3 && strcmp(argv[1], "client") == 0) {
        int user_id = atoi(argv[2]);
        client(user_id);
    } else {
        printf("Usage: %s [server|client user_id]\n", argv[0]);
        exit(EXIT_FAILURE);
    }

    return 0;
}

void server() {
    int msgid;
    struct message data;
    int running = 1;

    // Create the message queue
    msgid = msgget((key_t)1234, 0666 | IPC_CREAT);
    if (msgid == -1) {
        fprintf(stderr, "msgget failed\n");
        exit(EXIT_FAILURE);
    }

    while (running) {
        // Receive messages
        if (msgrcv(msgid, (void *)&data, sizeof(data), 0, 0) == -1) {
            fprintf(stderr, "msgrcv failed\n");
            exit(EXIT_FAILURE);
        }

        switch (data.msg_type) {
            case MSG_JOIN:
                printf("User %d joined the chat\n", data.user_id);
                break;
            case MSG_LEAVE:
                printf("User %d left the chat\n", data.user_id);
                break;
            case MSG_TEXT:
                printf("User %d: %s\n", data.user_id, data.text);
                break;
        }
    }

    // Delete the message queue
    if (msgctl(msgid, IPC_RMID, 0) == -1) {
        fprintf(stderr, "msgctl(IPC_RMID) failed\n");
        exit(EXIT_FAILURE);
    }
}

void client(int user_id) {
    int msgid;
    struct message data;
    int running = 1;

    // Create the message queue
    msgid = msgget((key_t)1234, 0666 | IPC_CREAT);
    if (msgid == -1) {
        fprintf(stderr, "msgget failed\n");
        exit(EXIT_FAILURE);
    }

    // Send join message
    data.msg_type = MSG_JOIN;
    data.user_id = user_id;
    strcpy(data.text, "has joined the chat");
    msgsnd(msgid, (void *)&data, sizeof(data), 0);

    while (running) {
        // Read user input
        printf("Enter message: ");
        fgets(data.text, MAX_TEXT, stdin);

        // Check for leave command
        if (strncmp(data.text, "/leave", 6) == 0) {
            running = 0;
            data.msg_type = MSG_LEAVE;
            strcpy(data.text, "has left the chat");
            msgsnd(msgid, (void *)&data, sizeof(data), 0);
        } else {
            data.msg_type = MSG_TEXT;
            msgsnd(msgid, (void *)&data, sizeof(data), 0);
        }
    }
}


////
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

#define SERVER_PIPE "/tmp/server_pipe"
#define CLIENT_PIPE "/tmp/client_pipe_"
#define MAX_USERS 10  // Define the maximum number of users

// Server function to handle incoming messages and broadcast them
void server() {
    int server_fifo_fd, client_fifo_fd;
    char client_fifo[256];
    char buffer[256];
    int read_bytes;

    // Create the server pipe
    mkfifo(SERVER_PIPE, 0777);

    // Open the server pipe for reading
    server_fifo_fd = open(SERVER_PIPE, O_RDONLY);
    if (server_fifo_fd == -1) {
        perror("Server pipe open failed");
        exit(EXIT_FAILURE);
    }

    while (1) {
        // Read message from the server pipe
        read_bytes = read(server_fifo_fd, buffer, 256);
        if (read_bytes > 0) {
            // Extract user ID from the message
            int user_id;
            sscanf(buffer, "%d:", &user_id);

            // Broadcast message to all clients
            for (int i = 0; i < MAX_USERS; i++) {
                sprintf(client_fifo, "%s%d", CLIENT_PIPE, i);
                client_fifo_fd = open(client_fifo, O_WRONLY | O_NONBLOCK);
                if (client_fifo_fd != -1) {
                    write(client_fifo_fd, buffer, strlen(buffer));
                    close(client_fifo_fd);
                }
            }
        }
    }

    // Close the server pipe
    close(server_fifo_fd);
    unlink(SERVER_PIPE);
}

// Client function to send and receive messages
void client(int user_id) {
    int server_fifo_fd, client_fifo_fd;
    char client_fifo[256];
    char buffer[256];

    // Create the client pipe
    sprintf(client_fifo, "%s%d", CLIENT_PIPE, user_id);
    mkfifo(client_fifo, 0777);

    // Open the server pipe for writing
    server_fifo_fd = open(SERVER_PIPE, O_WRONLY);
    if (server_fifo_fd == -1) {
        perror("Server pipe open failed");
        exit(EXIT_FAILURE);
    }

    // Open the client pipe for reading
    client_fifo_fd = open(client_fifo, O_RDONLY | O_NONBLOCK);
    if (client_fifo_fd == -1) {
        perror("Client pipe open failed");
        exit(EXIT_FAILURE);
    }

    // Main loop to send and receive messages
    while (1) {
        // Read user input
        printf("Enter message: ");
        fgets(buffer, 256, stdin);

        // Send message to the server
        write(server_fifo_fd, buffer, strlen(buffer));

        // Check for incoming messages
        int read_bytes = read(client_fifo_fd, buffer, 256);
        if (read_bytes > 0) {
            // Display the message
            printf("Received: %s\n", buffer);
        }
    }

    // Close the pipes
    close(server_fifo_fd);
    close(client_fifo_fd);
    unlink(client_fifo);
}

int main(int argc, char *argv[]) {
    if (argc == 2 && strcmp(argv[1], "server") == 0) {
        server();
    } else if (argc == 3 && strcmp(argv[1], "client") == 0) {
        int user_id = atoi(argv[2]);
        client(user_id);
    } else {
        printf("Usage: %s [server|client user_id]\n", argv[0]);
        exit(EXIT_FAILURE);
    }

    return 0;
}

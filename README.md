# Practical-3-OS-Tanvi-Sathe-28	Code:
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <unistd.h>

int main() {
    
    if (mlockall(MCL_CURRENT | MCL_FUTURE) == -1) {
        perror("mlockall failed");
        return EXIT_FAILURE;
    }

    printf("Memory successfully locked into RAM.\n");
    printf("Sleeping for 5 seconds...\n");
    sleep(5);

   
    if (munlockall() == -1) {
        perror("munlockall failed");
        return EXIT_FAILURE;
    }

    printf("Memory successfully unlocked.\n");

    return EXIT_SUCCESS;
}


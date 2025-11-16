#include <stdio.h>
#include <stdint.h>

uint32_t watchdog_counter = 0;
uint32_t watchdog_limit = 5;

void watchdog_feed()
{
    watchdog_counter = 0;
    printf("WATCHDOG FED\n");
}

void watchdog_tick()
{
    watchdog_counter++;

    if (watchdog_counter >= watchdog_limit)
    {
        printf("SYSTEM RESET TRIGGERED!\n");
        watchdog_counter = 0;
    }
}

int main()
{
    for (int i = 0; i < 20; i++)
    {
        watchdog_tick();
        if (i % 3 == 0)
            watchdog_feed();
    }

    return 0;
}

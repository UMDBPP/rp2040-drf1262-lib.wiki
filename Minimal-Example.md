
> **The below is out of date now! Use the basic example in the examples directory. If you want to use this example for some reason grab commit 8e945db**
> -- Shipman

The below is by no means what I would consider "optimal" but it shows the minimum necessary to transmit and receive.

```
//you'll need to include the library obviously

void rx_test(void);
void transmit_test(void);

DRF1262 radio(spi0, CS_PIN, SCK_PIN, MOSI_PIN, MISO_PIN, TXEN_PIN, DIO1_PIN,
              BUSY_PIN, SW_PIN);

short debug_msgs = 1;  // controls if debug messages are printed

int main() {
    stdio_init_all();

    sleep_ms(5000);

    radio.debug_msg_en = debug_msgs;

    radio.radio_init();

    while (true) {
        printf("\n\n\n\n\n\n\n\n\n\n\n\n");
        
        printf("============DRF1262 Test============\n");

        sleep_ms(4500);

        transmit_test();
        rx_test();

        sleep_ms(500);
    }
}

void transmit_test() {
    printf("Transmit Test\n");

    char data[] = "hello";

    data[4] = (char)get_rand_32();

    printf("Sending payload: %s\n", data);

    radio.radio_send((uint8_t *)data, 5);

    sleep_ms(100);

    radio.clear_irq_status();
}

void rx_test() {
    char data[6] = {
        '\0', '\0', '\0', '\0', '\0', '\0',
    };

    printf("Receive Test\n");

    radio.radio_receive_single();

    while (!gpio_get(DIO1_PIN)) { // ideally this would be implemented with an actual interrupt
        sleep_ms(1);
    }

    radio.clear_irq_status();

    radio.read_radio_buffer((uint8_t *)data, 5);

    printf("Received: %s | %x", data, data[4]);
}
```
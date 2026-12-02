#include <xc.h>
#include <stdint.h>
#include <string.h>

// ======================================
// CONFIG PIC16F877A - 20MHz
// ======================================

#pragma config FOSC = HS
#pragma config WDTE = OFF
#pragma config PWRTE = ON
#pragma config BOREN = ON
#pragma config LVP = OFF
#pragma config CPD = OFF
#pragma config WRT = OFF
#pragma config CP = OFF

#define _XTAL_FREQ 20000000UL

// ======================================
// CAU HINH HE THONG
// ======================================

// 0: Chay bai do xe binh thuong
// 1: Test rieng cam bien xe ra va servo

#define TEST_EXIT_MODE 0

// 1: Xe phai di qua ca hai cam bien
// 0: Chi can hai cam bien het phat hien xe

#define REQUIRE_PASS_SEQUENCE 1

#define TOTAL_SLOT 3

// ======================================
// LCD PIN
// ======================================

#define LCD_RS PORTBbits.RB5
#define LCD_EN PORTBbits.RB4

#define LCD_D4 PORTBbits.RB3
#define LCD_D5 PORTBbits.RB2
#define LCD_D6 PORTBbits.RB1
#define LCD_D7 PORTBbits.RB0

// ======================================
// CAM BIEN HONG NGOAI
// ======================================

#define IR_XE1 PORTEbits.RE0
#define IR_XE2 PORTEbits.RE1
#define IR_XE3 PORTEbits.RE2

#define IR_VAO PORTDbits.RD0
#define IR_RA  PORTDbits.RD1

// ======================================
// MUC TIN HIEU CAM BIEN
// 0: Phat hien xe khi LOW
// 1: Phat hien xe khi HIGH
// ======================================

#define IR_XE1_ACTIVE 0
#define IR_XE2_ACTIVE 0
#define IR_XE3_ACTIVE 0

#define IR_VAO_ACTIVE 0
#define IR_RA_ACTIVE  0

// ======================================
// SERVO
// ======================================

#define SERVO PORTCbits.RC1

#define SERVO_CLOSE 1000U
#define SERVO_OPEN  1500U

// Toc do mo thanh chan
#define SERVO_OPEN_STEP 6U

// Toc do dong thanh chan
#define SERVO_CLOSE_STEP 6U

// Chu ky PWM 20ms
#define SERVO_PERIOD 20000U

// Cho khoang 2 giay truoc khi dong
#define CLOSE_TICKS 200U

// Vi tri hien tai va vi tri muc tieu

volatile uint16_t servo_current = SERVO_CLOSE;
volatile uint16_t servo_target  = SERVO_CLOSE;
volatile uint16_t active_us = SERVO_CLOSE;

volatile uint8_t servo_phase = 0;

// ======================================
// TRANG THAI HE THONG
// ======================================

#define STATE_IDLE     0
#define STATE_IN       1
#define STATE_OUT      2
#define STATE_FULL     3
#define STATE_CLOSING  4

uint8_t state = STATE_IDLE;

// Huong di chuyen gan nhat
uint8_t last_direction = STATE_IN;

// Da phat hien cam bien doi dien
uint8_t passed_other = 0;

uint8_t xe1 = 0;
uint8_t xe2 = 0;
uint8_t xe3 = 0;

uint8_t car_in = 0;
uint8_t car_out = 0;

uint8_t empty_slot = TOTAL_SLOT;

uint16_t close_counter = 0;

// ======================================
// LCD FUNCTIONS
// ======================================

void lcd_nibble(uint8_t v)
{
    LCD_D4 = (v >> 0) & 1;
    LCD_D5 = (v >> 1) & 1;
    LCD_D6 = (v >> 2) & 1;
    LCD_D7 = (v >> 3) & 1;

    __delay_us(2);

    LCD_EN = 1;
__delay_us(5);

    LCD_EN = 0;

    __delay_us(50);
}

void lcd_cmd(uint8_t cmd)
{
    LCD_RS = 0;

    lcd_nibble(cmd >> 4);
    lcd_nibble(cmd & 0x0F);

    if (cmd == 0x01 || cmd == 0x02)
    {
        __delay_ms(2);
    }
    else
    {
        __delay_us(50);
    }
}

void lcd_data(char c)
{
    LCD_RS = 1;

    lcd_nibble((uint8_t)c >> 4);
    lcd_nibble((uint8_t)c & 0x0F);
}

void lcd_goto(uint8_t row, uint8_t col)
{
    if (row == 0)
    {
        lcd_cmd(0x80 + col);
    }
    else
    {
        lcd_cmd(0xC0 + col);
    }
}

void lcd_line(uint8_t row, const char *s)
{
    uint8_t i = 0;

    lcd_goto(row, 0);

    while (*s && i < 16)
    {
        lcd_data(*s++);
        i++;
    }

    while (i < 16)
    {
        lcd_data(' ');
        i++;
    }
}

void lcd_init(void)
{
    PORTB = 0x00;
    TRISB = 0xC0;

    LCD_RS = 0;
    LCD_EN = 0;

    __delay_ms(40);

    lcd_nibble(0x03);
    __delay_ms(5);

    lcd_nibble(0x03);
    __delay_us(150);

    lcd_nibble(0x03);
    lcd_nibble(0x02);

    lcd_cmd(0x28);
    lcd_cmd(0x0C);
    lcd_cmd(0x06);
    lcd_cmd(0x01);
}

// ======================================
// TIMER1
// Fosc = 20MHz
// Prescaler 1:2
// Timer tick = 0.4us
// ======================================

void timer1_load(uint16_t us)
{
    uint16_t ticks;
    uint16_t preload;

    // us * 2.5
    ticks = (uint16_t)(us * 2U + us / 2U);

    preload = (uint16_t)(65536UL - ticks);

    T1CONbits.TMR1ON = 0;

    TMR1H = (uint8_t)(preload >> 8);
    TMR1L = (uint8_t)(preload & 0xFF);

    T1CONbits.TMR1ON = 1;
}

// ======================================
// NGAT TIMER1
// PWM SERVO VA DIEU CHINH TOC DO
// ======================================

void __interrupt() isr(void)
{
    if (PIR1bits.TMR1IF && PIE1bits.TMR1IE)
    {
        PIR1bits.TMR1IF = 0;

        if (servo_phase == 0)
        {
            // ==========================
            // TANG GOC SERVO TU TU
            // ==========================

            if (servo_current < servo_target)
            {
                if ((servo_target - servo_current)
                    > SERVO_OPEN_STEP)
                {
                    servo_current += SERVO_OPEN_STEP;
                }
                else
                {
                    servo_current = servo_target;
                }
            }

            // ==========================
            // GIAM GOC SERVO TU TU
            // ==========================

            else if (servo_current > servo_target)
            {
                if ((servo_current - servo_target)
                    > SERVO_CLOSE_STEP)
                {
                    servo_current -= SERVO_CLOSE_STEP;
                }
                else
                {
                    servo_current = servo_target;
                }
            }

            active_us = servo_current;

            SERVO = 1;

            timer1_load(active_us);

            servo_phase = 1;
        }
        else
        {
SERVO = 0;

            timer1_load(SERVO_PERIOD - active_us);

            servo_phase = 0;
        }
    }
}

// ======================================
// KHOI TAO SERVO
// ======================================

void servo_init(void)
{
    CCP1CON = 0x00;
    CCP2CON = 0x00;

    SERVO = 0;
    TRISCbits.TRISC1 = 0;

    servo_current = SERVO_CLOSE;
    servo_target = SERVO_CLOSE;

    servo_phase = 0;

    // Timer1 internal clock
    // Prescaler 1:2

    T1CON = 0x10;

    timer1_load(1000);

    PIR1bits.TMR1IF = 0;

    PIE1bits.TMR1IE = 1;

    INTCONbits.PEIE = 1;
    INTCONbits.GIE = 1;
}

// ======================================
// DAT VI TRI MUC TIEU CHO SERVO
// ======================================

void servo_set(uint16_t pulse)
{
    uint8_t old_gie;

    old_gie = INTCONbits.GIE;

    INTCONbits.GIE = 0;

    servo_target = pulse;

    INTCONbits.GIE = old_gie;
}

// ======================================
// DOC VI TRI XUNG SERVO HIEN TAI
// ======================================

uint16_t servo_get_current(void)
{
    uint16_t value;
    uint8_t old_gie;

    old_gie = INTCONbits.GIE;

    INTCONbits.GIE = 0;

    value = servo_current;

    INTCONbits.GIE = old_gie;

    return value;
}

// ======================================
// MO / DONG THANH CHAN
// ======================================

void gate_open(void)
{
    servo_set(SERVO_OPEN);
}

void gate_close(void)
{
    servo_set(SERVO_CLOSE);
}

// ======================================
// LOC NHIEU CAM BIEN
// 3 LAN DOC LIEN TIEP
// ======================================

uint8_t ir_filter(uint8_t index, uint8_t raw)
{
    static uint8_t counter[5] = {0,0,0,0,0};
    static uint8_t stable[5] = {0,0,0,0,0};

    if (raw != stable[index])
    {
        counter[index]++;

        if (counter[index] >= 3)
        {
            stable[index] = raw;
            counter[index] = 0;
        }
    }
    else
    {
        counter[index] = 0;
    }

    return stable[index];
}

// ======================================
// DOC 5 CAM BIEN
// ======================================

void sensor_read(void)
{
    xe1 = ir_filter(0, IR_XE1 == IR_XE1_ACTIVE);

    xe2 = ir_filter(1, IR_XE2 == IR_XE2_ACTIVE);

    xe3 = ir_filter(2, IR_XE3 == IR_XE3_ACTIVE);

    car_in = ir_filter(3, IR_VAO == IR_VAO_ACTIVE);

    car_out = ir_filter(4, IR_RA == IR_RA_ACTIVE);

    empty_slot = TOTAL_SLOT;

    if (xe1)
    {
        empty_slot--;
    }

    if (xe2)
    {
        empty_slot--;
    }

    if (xe3)
    {
        empty_slot--;
    }
}

// ======================================
// BAT DAU CHO XE VAO
// ======================================

void start_car_in(void)
{
    state = STATE_IN;

    last_direction = STATE_IN;

    passed_other = 0;

    close_counter = 0;

    gate_open();
}

// ======================================
// BAT DAU CHO XE RA
// ======================================

void start_car_out(void)
{
    state = STATE_OUT;

    last_direction = STATE_OUT;
passed_other = 0;

    close_counter = 0;

    gate_open();
}

// ======================================
// KIEM TRA DIEU KIEN DONG CONG
// ======================================

void check_gate_close(void)
{
    // Neu mot trong hai cam bien con xe
    // thi tiep tuc giu thanh chan mo

    if (car_in || car_out)
    {
        close_counter = 0;

        return;
    }

    // Cho servo mo het hanh trinh xung

    if (servo_get_current() != SERVO_OPEN)
    {
        close_counter = 0;

        return;
    }

    // Kiem tra xe da qua cam bien doi dien

    if (REQUIRE_PASS_SEQUENCE && !passed_other)
    {
        close_counter = 0;

        return;
    }

    // Ca hai cam bien da het xe
    // Bat dau dem thoi gian dong cong

    if (close_counter < CLOSE_TICKS)
    {
        close_counter++;
    }

    if (close_counter >= CLOSE_TICKS)
    {
        close_counter = 0;

        state = STATE_CLOSING;

        gate_close();
    }
}

// ======================================
// DIEU KHIEN BAI DO XE
// ======================================

void parking_control(void)
{
    switch (state)
    {
        // ==============================
        // TRANG THAI CHO
        // ==============================

        case STATE_IDLE:

            gate_close();

            close_counter = 0;

            passed_other = 0;

            // UU TIEN XE RA
            // Khong kiem tra so cho trong

            if (car_out)
            {
                start_car_out();
            }

            // KIEM TRA XE VAO

            else if (car_in)
            {
                if (empty_slot > 0)
                {
                    start_car_in();
                }
                else
                {
                    state = STATE_FULL;
                }
            }

            break;

        // ==============================
        // XE DANG VAO
        // RD0 -> RD1
        // ==============================

        case STATE_IN:

            gate_open();

            // Xe da di qua cam bien ben trong

            if (car_out)
            {
                passed_other = 1;
            }

            check_gate_close();

            break;

        // ==============================
        // XE DANG RA
        // RD1 -> RD0
        // ==============================

        case STATE_OUT:

            gate_open();

            // Xe da di qua cam bien ben ngoai

            if (car_in)
            {
                passed_other = 1;
            }

            check_gate_close();

            break;

        // ==============================
        // BAI XE DA DAY
        // ==============================

        case STATE_FULL:

            gate_close();

            // Bai day van cho phep xe ra

            if (car_out)
            {
                start_car_out();
            }

            // Khi co cho trong thi cho xe vao

            else if (car_in && empty_slot > 0)
            {
                start_car_in();
            }
else if (!car_in)
            {
                state = STATE_IDLE;
            }

            break;

        // ==============================
        // DANG DONG THANH CHAN
        // ==============================

        case STATE_CLOSING:

            // Phat hien xe trong luc dong
            // Mo thanh chan tro lai

            if (car_in || car_out)
            {
                state = last_direction;

                passed_other = 1;

                close_counter = 0;

                gate_open();
            }
            else
            {
                gate_close();

                // Khi xung servo da ve
                // vi tri dong thi ve IDLE

                if (servo_get_current() == SERVO_CLOSE)
                {
                    state = STATE_IDLE;

                    passed_other = 0;

                    close_counter = 0;
                }
            }

            break;

        // ==============================
        // TRANG THAI KHONG HOP LE
        // ==============================

        default:

            state = STATE_IDLE;

            passed_other = 0;

            close_counter = 0;

            gate_close();

            break;
    }
}

// ======================================
// HIEN THI LCD
// ======================================

void display_update(void)
{
    static uint8_t old_state = 255;
    static uint8_t old_slot = 255;
    static uint8_t old_parking = 255;
    static uint8_t old_passed = 255;

    uint8_t parking_bits;

    char line1[17];
    char line2[17];

    parking_bits = xe1 |
                   (xe2 << 1) |
                   (xe3 << 2);

    // Chi cap nhat khi co thay doi

    if (old_state == state &&
        old_slot == empty_slot &&
        old_parking == parking_bits &&
        old_passed == passed_other)
    {
        return;
    }

    old_state = state;
    old_slot = empty_slot;
    old_parking = parking_bits;
    old_passed = passed_other;

    switch (state)
    {
        // ==============================
        // XE VAO
        // ==============================

        case STATE_IN:

            lcd_line(0, "MOI XE VAO");

            if (passed_other)
            {
                lcd_line(1, "XE DANG QUA");
            }
            else
            {
                lcd_line(1, "CONG DANG MO");
            }

            break;

        // ==============================
        // XE RA
        // ==============================

        case STATE_OUT:

            lcd_line(0, "MOI XE RA");

            if (passed_other)
            {
                lcd_line(1, "XE DANG QUA");
            }
            else
            {
                lcd_line(1, "CONG DANG MO");
            }

            break;

        // ==============================
        // DANG DONG CONG
        // ==============================

        case STATE_CLOSING:

            lcd_line(0, "CONG DANG DONG");
            lcd_line(1, "VUI LONG CHO");

            break;
// ==============================
        // BAI DAY
        // ==============================

        case STATE_FULL:

            lcd_line(0, "BAI XE DA DAY");
            lcd_line(1, "VUI LONG CHO");

            break;

        // ==============================
        // HIEN THI SO CHO TRONG
        // ==============================

        default:

            if (empty_slot == 0)
            {
                strcpy(line1, "BAI XE DA DAY");
            }
            else
            {
                strcpy(line1, "CON TRONG: 0");

                line1[11] = '0' + empty_slot;
            }

            // 0 = Khong co xe
            // 1 = Co xe

            strcpy(line2, "X1:0 X2:0 X3:0");

            line2[3] = '0' + xe1;

            line2[8] = '0' + xe2;

            line2[13] = '0' + xe3;

            lcd_line(0, line1);

            lcd_line(1, line2);

            break;
    }
}

// ======================================
// TEST RIENG CAM BIEN XE RA
// ======================================

void test_exit_sensor(void)
{
    static uint8_t old_raw = 255;
    static uint8_t old_detect = 255;

    uint8_t raw;

    char line1[17];

    raw = IR_RA;

    // Dieu khien servo truc tiep
    // Khong phu thuoc vao bai day hay trong

    if (car_out)
    {
        gate_open();
    }
    else
    {
        gate_close();
    }

    if (old_raw != raw || old_detect != car_out)
    {
        old_raw = raw;

        old_detect = car_out;

        strcpy(line1, "RD1:0 DETECT:0");

        line1[4] = '0' + raw;

        line1[13] = '0' + car_out;

        lcd_line(0, line1);

        if (car_out)
        {
            lcd_line(1, "LENH MO CONG");
        }
        else
        {
            lcd_line(1, "LENH DONG CONG");
        }
    }
}

// ======================================
// KHOI TAO HE THONG
// ======================================

void system_init(void)
{
    // Tat cac chan analog
    // RE0, RE1, RE2 la digital

    ADCON1 = 0x06;

    // Cam bien vi tri do xe

    TRISE = 0x07;

    // Cam bien cong vao va cong ra

    TRISD = 0xFF;

    // Servo RC1

    PORTC = 0x00;

    TRISC = 0xFD;

    // Khoi tao LCD

    lcd_init();

    // Khoi tao servo Timer1

    servo_init();

    gate_close();

    lcd_line(0, "SMART PARKING");
    lcd_line(1, "SYSTEM STARTING");

    __delay_ms(1500);
}

// ======================================
// MAIN
// ======================================

void main(void)
{
    uint8_t i;

    system_init();

    // On dinh tin hieu cam bien

    for (i = 0; i < 5; i++)
    {
        sensor_read();

        __delay_ms(10);
    }

    while (1)
    {
        sensor_read();

#if TEST_EXIT_MODE

        // Test rieng cam bien xe ra

        test_exit_sensor();

#else

        // Hoat dong binh thuong

        parking_control();

        display_update();

#endif

        __delay_ms(10);
    }
}

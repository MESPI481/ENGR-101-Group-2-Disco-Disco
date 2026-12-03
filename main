import network
import socket
import machine
import time
from machine import Pin, PWM
from machine import Pin
import utime
from time import sleep


a = False
ap = network.WLAN(network.AP_IF)
ap.config(essid="wifi1", password="hillaryisthebest")
ap.active(True)
print(ap.ifconfig()[0])

led_onboard = machine.Pin(17, machine.Pin.OUT)
servo = PWM(Pin(16))
pwm = PWM(Pin(15))

servo.freq(50)
pwm.duty_u16(0)
led_onboard.value(0)


def move_slow(start, end, step=1, delay=0.05):
    if start < end:
        angles = range(start, end + 1, step)
    else:
        angles = range(start, end - 1, -step)
    for a in angles:
        set_angle(a)
        sleep(delay)


def set_angle(angle):
    pulse = int(1000000 + (angle / 180) * 1000000)
    servo.duty_ns(pulse)


set_angle(0)


# World, Hold On - FISHER Rework - Bob Sinclar, Steve Edwards, FISHER

BPM = 127
beat = 60 / BPM
frequencies = [200, 150, 200, 75]


def party_sequence():

    led_onboard.value(1)

    try:
        for i in range(64):

            pwm.freq(frequencies[i % 4])
            pwm.duty_u16(32768)

            if i == 32:
                set_angle(90)

            elif i == 36:
                set_angle(0)

            sleep(beat * 0.65)

            pwm.duty_u16(0)

            sleep(beat * 0.35)

    finally:
        led_onboard.value(0)
        pwm.duty_u16(0)
        set_angle(0)


address = socket.getaddrinfo("0.0.0.0", 80)[0][-1]
server = socket.socket()
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(address)
server.listen(1)


html = """
<html>
<head>
<style>
button {
    width: 400px;
    height: 400px;
    font-size: 40px;
    font-family: 'Times New Roman', serif;
    background-color: #89CFF0;
    color: #1DA3E2;
    border-radius: 20px;
    border: none;
    margin: 5px;
}
</style>
</head>

<body>

<button onclick="location.href='/party'">DISCO DISCO</button>

</body>
</html>
"""

print("Waiting for phone connection...")

while True:
    client, addr = server.accept()
    request = client.recv(1024)

    if request.startswith(b'GET /party '):

        a = True
        print(a)

        client.sendall(
            b'HTTP/1.1 303 See Other\r\n'
            b'Location: /\r\n'
            b'Connection: close\r\n\r\n'
        )

        client.close()

        try:
            party_sequence()

        finally:
            a = False
            print(a)

        continue

    client.sendall(
        b'HTTP/1.1 200 OK\r\n'
        b'Content-Type: text/html\r\n'
        b'Connection: close\r\n\r\n'
    )

    client.sendall(html.encode())
    client.close()

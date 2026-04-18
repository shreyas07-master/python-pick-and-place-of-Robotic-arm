# python-pick-and-place-of-Robotic-arm
Python code for pick and place operation of robotic arm

import serial
import time

# Change COM port accordingly (e.g., COM3 or /dev/ttyUSB0)
arduino = serial.Serial('COM3', 9600)
time.sleep(2)  # Wait for connection

def send_command(command):
    arduino.write((command + '\n').encode())
    time.sleep(2)

print("Starting Pick and Place Operation...")

# Move to pick position
send_command("PICK")

# Close gripper
send_command("GRIP_CLOSE")

# Move to place position
send_command("PLACE")

# Open gripper
send_command("GRIP_OPEN")

print("Task Completed!")

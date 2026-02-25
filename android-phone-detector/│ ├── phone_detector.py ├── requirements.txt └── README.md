import subprocess
import sys

def run_adb_command(command):
    try:
        result = subprocess.run(command, capture_output=True, text=True)
        return result.stdout.strip()
    except Exception as e:
        return f"Error: {e}"

def get_connected_devices():
    output = run_adb_command(["adb", "devices"])
    lines = output.split("\n")[1:]
    
    devices = []
    for line in lines:
        if "device" in line:
            devices.append(line.split()[0])
    
    return devices

def get_device_info(device_id):
    model = run_adb_command(["adb", "-s", device_id, "shell", "getprop", "ro.product.model"])
    battery = run_adb_command(["adb", "-s", device_id, "shell", "dumpsys", "battery"])
    
    battery_level = "Unknown"
    for line in battery.split("\n"):
        if "level" in line:
            battery_level = line.split(":")[1].strip()
            break

    return model, battery_level

def main():
    print("🔍 Checking for connected Android devices...\n")
    
    devices = get_connected_devices()

    if not devices:
        print("❌ No Android phone detected.")
        sys.exit()

    print("📱 Device(s) Found:\n")

    for device in devices:
        model, battery = get_device_info(device)

        print(f"Device ID: {device}")
        print(f"Model: {model}")
        print(f"Battery Level: {battery}%")
        print("-" * 30)

if __name__ == "__main__":
    main()

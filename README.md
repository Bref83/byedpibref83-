# byedpibref83-
https://t.me/proxy?server=redflag.yazaebalsyadelatproxy.uk&port=443&secret=ee69e899d89ec68e220ca177557322b27f726564666c61672e79617a616562616c73796164656c617470726f78792e6363


for dev in /sys/bus/usb/devices/*; do
  if [ -f "$dev/idProduct" ] && [ "$(cat "$dev/idProduct")" = "8600" ]; then
    bus=$(basename "$dev")
    echo "Найдено устройство iBridge: $bus"
    echo "on" | sudo tee "$dev/power/control"
    echo "$bus" | sudo tee /sys/bus/usb/drivers/usb/unbind
    sleep 1
    echo "$bus" | sudo tee /sys/bus/usb/drivers/usb/bind
  fi
done

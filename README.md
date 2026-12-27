# Find_Public_IP

`find_public_ip.py` shows your public IP address, and the network interface your computer uses to reach it.

```bash
curl -sLo /tmp/find_public_ip.py https://raw.githubusercontent.com/edino/Find_Public_IP/main/find_public_ip.py
python3 /tmp/find_public_ip.py
```

- Needs Linux with Python 3, `curl` and `ip`.
- The address comes from the website [ifconfig.me](https://ifconfig.me), and the interface from `ip route get`.

## License

GPL-3.0, see [LICENSE](LICENSE).

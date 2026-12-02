# ethiodeploy-xray-node

Xray VLESS+WS node for the EthioDeploy free tier.

- Platform terminates TLS; Xray runs plain WebSocket inside the container.
- Caddy fronts port 3000 (EthioDeploy sends traffic to 3000): `/` returns 200
  for the platform health check, `/ws-b82b21b6` reverse-proxies to Xray.
- Free plan: 1 project, 256 MB, 0.5 CPU, sleeps after 30 min idle and wakes
  on the next request (backup node, not 24/7).

Link format (after the project is live at `<slug>.ethiodeploy.app`):

```
vless://696b4b20-d621-4c1c-abc8-57ae8b161549@<slug>.ethiodeploy.app:443?encryption=none&security=tls&sni=<slug>.ethiodeploy.app&type=ws&host=<slug>.ethiodeploy.app&path=%2Fws-b82b21b6#EthioDeploy
```

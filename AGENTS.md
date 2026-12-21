# AGENTS.md — kvmouse/pay-cybermysz-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-cybermysz-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/cybermysz.pl/pay-cybermysz-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.

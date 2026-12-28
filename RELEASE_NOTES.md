# DIALNET release notes

> Ping, traceroute, DNS, whois and more on animated ANSI screens, and /SIP caller ID for IP addresses, for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALNET\DIALNET.RLN.

## v0.1.0 (2026-12-28) First version

> A test version: not yet tried on a live board

A tool for sysops: as delivered only holders of the SYSOP key can use it, and
for anybody else the commands don't exist. USEKEY and SIPKEY open it to callers.

The tools, from a menu page or with `/NET` at almost any prompt
- **Ping** (`/PING example.com`): the packets fly between the BBS and the
  target, with a live graph and best, average, worst, jitter and losses.
- **Traceroute** (`/TRACERT example.com`): every router on the way, with its
  times, name, country and owner. Asks several at once, so it is quick.
- **DNS Lookup** (`/NSLOOKUP example.com MX`): all kinds of records at once, or
  one kind. An address gives its name.
- **Whois** (`/WHOIS example.com`): finds the right registry by itself.
- **IP Lookup**: name, provider, network and country of any address.
- **Port Check**: open, closed or blocked. Callers can check their own address
  only; the PORTKEY key allows any.
- **Subnet Calculator**: answers while you type, down to the bits.
- P, T, N, W and I go from one tool to the next with the same target.

Caller ID
- **/SIP** (Show IP) shows your own address, name, provider and country, at any
  prompt.
- With the caller ID key: `/SIP User-ID`, `/SIP ALL`, `/SIP LOG`, and
  `/SIP ON` for an alert whenever somebody logs on.

For sysops
- 45 settings with explanations on the Settings page. All work at once.
- If you open it to callers: they can't reach your own network, and traceroute hides its addresses,
  unless you allow it (LANOK).
- A limit on tests an hour, a log of who tested what, and a call log.
- Sound for DialComm and SyncTERM; M turns it off. Music is there, but off.
- Nothing ever makes the BBS wait: no threads, no blocking calls.

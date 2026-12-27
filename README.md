# Deloitte Australia Cyber Job Simulation (Forage)

Notes and artifacts from the Deloitte Australia Cyber Security virtual experience on Forage.  
Scenario: investigate a suspected breach of Daikibo Industrials' internal telemetry/status dashboard.

## Objective
Determine whether the breach could originate from the public internet, and inspect `web_activity.log` to identify suspicious user activity.

## Dataset
- `logs/web_activity.log` — request log split into blocks by internal IP address.
- Format: timestamp, HTTP method, request path, status code, and `authorizedUserId` where authenticated.

## Findings

### 1. External access
No. Every IP in the log is an internal Daikibo address (`192.168.0.x`). The dashboard lives on the intranet and is not directly reachable from the public internet without VPN access.

### 2. Suspicious user / automated behavior
- **User ID:** `mdB7yD2dp1BFZPontHBQ1Z`
- **IP:** `192.168.0.101`
- **Pattern:** After a normal login at `16:14:54`, the account queries all four factories (`meiyo`, `seiko`, `shenzhen`, `berlin`) at the exact same second every hour (`:00:48`).
- **No frontend assets** are loaded during these bursts (no `/index.css`, `/index.js`), only direct API calls to:
  `/api/factory/machine/status?factory=*&machine=*`
- **Expired session behavior:** From `2021-06-26T00:00:48Z` onward, the same hourly requests return `401 (UNAUTHORIZED)` continuously (36+ consecutive failures across 9+ hours).
- **Re-authentication:** At `2021-06-26T16:04:54Z`, a `POST /login` returns `200 (SUCCESS)` and requests resume.

### 3. Related anomaly
IP `192.168.0.41` with user ID `mdB7yD2dp1BFZPontHBQej` logs in at the exact same timestamps and follows the same initial sequence as `192.168.0.101` / `mdB7yD2dp1BFZPontHBQ1Z`—consistent with duplicated credentials or a cloned session.

## Interpretation
The long run of `401` responses ending in a successful login looks like brute-force at first glance, but the log shows an automated script polling an expired session token hourly with no frontend requests, then re-authenticating. This indicates scripted/unattended API access using valid credentials or a hijacked session, rather than normal human dashboard usage.

## Takeaways
- Recognize normal vs. automated traffic patterns in web logs (resource loading order, timing regularity).
- Detect expired-session polling and credential/session reuse across internal hosts.
- Confirm intranet-only exposure boundaries before attributing an attack to the public internet.

Report: https://docs.google.com/document/d/1cjpOmMaj_S8JjxRMePI9R4kF3KC-bgqEK_DEVjnsT_8/edit?tab=t.0

**1. access.log (The Source File)**
- This file is a comprehensive server access log. Each line represents a request made to the server, containing:
- IP Address: The source of the request (e.g., 192.168.1.10).
- Timestamp: The date and time the request occurred.
- Request Method/Path: The action performed (e.g., GET or POST) and the accessed resource (e.g., /index.html or /login).
- Status Code/Message: The result of the request (e.g., 200 OK for success, or 401/403/500/503 for errors).

**2. error.log (The Filtered Output)**
- This file is the result of the pipeline command you executed. It is a filtered subset of the original access.log.
- Purpose: It contains only the lines that were flagged as ERROR.
- Analysis: This file allows administrators to isolate problematic requests without manually scanning through successful ones.
- Observations: The log shows various server errors, such as:
  - 401 Unauthorized: Attempting to access protected areas (like /login) without proper credentials.
  - 403 Forbidden: Accessing a restricted resource (like /admin).
  - 500 Internal Server Error: The server encountered an unexpected condition (common in /api/data or /settings).
  - 503 Service Unavailable: The server is currently unable to handle the request (seen in /backup).
  - In summary, access.log is your raw traffic data, while error.log is your diagnostic report used to identify and troubleshoot server issues.

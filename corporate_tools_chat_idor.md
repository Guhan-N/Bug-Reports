# IDOR Vulnerability in Corporate Tools Chat Platform

## Summary

An Insecure Direct Object Reference (IDOR) vulnerability exists in the Corporate Tools chat platform that allows any authenticated user to access other users' chat transcripts by modifying the `chat_id` parameter. This enables horizontal privilege escalation and unauthorized access to private conversations.

**Vulnerable Endpoint:** `https://corporatetools.example.com/api/chat/{chat_id}`  
**Severity:** Medium (CVSS 6.5)  
**Status:** Reported via HackerOne (December 24, 2026)

---

## Vulnerability Details

**Type:** Insecure Direct Object Reference (IDOR) / Broken Access Control  
**CWE:** CWE-639 (Authorization Bypass Through User-Controlled Key)  
**OWASP:** A01:2021 – Broken Access Control

The chat API does not validate that the authenticated user has permission to access the requested chat transcript. By enumerating `chat_id` values, an attacker can read any user's private chat messages.

---

## Proof of Concept

### Step 1: Normal authenticated request
```http
GET /api/chat/12345 HTTP/1.1
Host: corporatetools.example.com
Authorization: Bearer [user_token]
```

**Response:** Returns user's own chat transcript

### Step 2: Modify chat_id to access other users' chats
```http
GET /api/chat/12346 HTTP/1.1
Host: corporatetools.example.com
Authorization: Bearer [user_token]
```

**Response:** Returns another user's chat transcript (unauthorized access)

---

## Impact

- Unauthorized access to private chat conversations
- Exposure of sensitive business communications
- Privacy violation for all platform users
- Potential data breach of confidential information

**Affected Users:** All users on the platform

---

## Recommended Remediation

1. **Implement authorization checks:**
   ```python
   if chat.owner_id != current_user.id:
       return 403 Forbidden
   ```

2. **Use non-sequential identifiers:** Replace incremental IDs with UUIDs
3. **Add audit logging** for all chat access attempts
4. **Implement rate limiting** to prevent mass enumeration

---

## Timeline

- **Discovered:** December 24, 2026
- **Reported:** December 24, 2026 (HackerOne)
- **Status:** Awaiting triage (Signal: 0.0)

---

**Note:** This is a sanitized report with identifying information removed. Full technical details were provided to the affected vendor through HackerOne's responsible disclosure platform.

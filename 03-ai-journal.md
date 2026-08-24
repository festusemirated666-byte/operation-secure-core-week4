# AI Defensive Mapping Journal — Operation Secure Core Week 4

## 1. Prompt Used

What defensive controls would have prevented OAuth code replay and the SSO logic flaw in my application? Map each attack to one OWASP control.

---

## 2. AI Response

### OAuth Authorization Code Replay

The main defensive controls are:

- Use HTTPS/TLS to protect authorization codes while they are transmitted.
- Use PKCE to bind the authorization request to the client that initiated it.
- Make authorization codes short-lived and single-use.
- Bind the authorization code to the original redirect URI and client.

OWASP mapping:

**OWASP A07 — Identification and Authentication Failures**

The authorization code should not remain useful if an attacker captures it and attempts to replay it.

### SSO Logic Flaw

The application should not trust a user-supplied identity value when deciding which account or role is being accessed.

The vulnerable code identified during the lab was:

    const requestedId = req.body.user_id;

The server should instead use the identity and role contained in the verified authentication token and perform authorization checks on the server side.

OWASP mapping:

**OWASP A07 — Identification and Authentication Failures**

The class material specifically identifies trusting client-supplied identity information as the flaw and recommends using verified token claims instead.

---

## 3. OWASP Verification

I compared the AI response with the Week 4 Class 1 material.

The class material maps:

- Code interception → HTTPS/TLS / Transport Layer Protection.
- Code replay → PKCE, code binding, and short expiry under OWASP A07.
- SSO bypass → Trust token claims rather than client input under OWASP A07.

The vulnerable `/validate` code was also identified in the class material as:

    const requestedId = req.body.user_id;

This confirmed that the AI response correctly identified the main defensive controls relevant to the attacks performed in the authorized lab.

---

## 4. Refinement

The initial AI response was refined to make the controls more specific to the attacks I actually performed.

For OAuth code replay, I clarified that PKCE, short-lived single-use authorization codes, code binding, and HTTPS/TLS work together to reduce the usefulness of an intercepted authorization code.

For the SSO logic flaw, I clarified that authentication alone is not enough. The application must verify authorization using trusted server-side identity information instead of accepting an identity supplied by the client.

The final mapping therefore focuses on preventing the exact weaknesses demonstrated during the Week 4 lab rather than giving only general security recommendations.

---

## 5. Lesson Learned

The lab demonstrated that a secure authentication flow can still be compromised when authorization decisions trust attacker-controlled input. I also learned that protecting an OAuth authorization code requires more than simply issuing a token; the code must be protected in transit, bound to the legitimate flow, and made short-lived and single-use. Defensive controls should be verified against the actual attack path rather than assumed to be effective.
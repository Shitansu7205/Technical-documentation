# Cloudflare Setup Guide (Domain Protection)

This guide explains how to connect a domain to Cloudflare and enable a simple **human verification / browser checking page** before the website loads.

---

## 1. Login to Cloudflare

Go to the Cloudflare dashboard and login with your account.

---

## 2. Add Your Domain

1. Click **Add a Site / Add Domain**
2. Enter your domain name
   Example:

```
indusgeostones.com
```

3. Select the **Free Plan**.

---

## 3. Import DNS Records

Choose:

```
Import DNS records automatically
```

Cloudflare will scan your existing DNS records.

After the scan:

* Keep **A records** and **www CNAME** as **Proxied (Orange Cloud)**
* Keep email related records like **TXT / DMARC** as **DNS Only (Gray Cloud)**

Confirm and continue.

---

## 4. Update Nameservers

Cloudflare will give new nameservers like:

```
example.ns.cloudflare.com
example2.ns.cloudflare.com
```

Go to your **Domain Provider / Registrar** (GoDaddy, Namecheap, etc.) and:

1. Open **Domain DNS Settings**
2. Replace the old nameservers with the **Cloudflare nameservers**
3. Save the changes.

After some time, DNS propagation will complete.

---

## 5. Verify Cloudflare Activation

Go back to the Cloudflare dashboard.

Your domain should show:

```
Status: Active
```

This means the domain DNS is now managed by Cloudflare.

---

## 6. Enable Human Verification Page

To show a verification page before loading the website:

### Navigate to

```
Security → WAF → Custom Rules
```

### Create a New Rule

**Rule Name**

```
Human verification
```

**Condition**

```
Field: Hostname
Operator: equals
Value: your-domain-name
```

Example:

```
indusgeostones.com
```

**Action**

```
Managed Challenge
```

Save the rule.

---

## Result

Now when visitors open your website, the flow will be:

```
Visitor opens website
        ↓
Cloudflare verification page
        ↓
Website loads
```

Cloudflare may show messages like:

```
Checking your browser before accessing...
```

or

```
Verify you are human
```

---

## Notes

* This feature is available in the **Cloudflare Free Plan**.
* It helps protect the website from bots and automated traffic.
* DNS changes may take **5–30 minutes** to propagate globally.

# Google API Credentials To Vercel

```bash
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nabc123...\n-----END PRIVATE KEY-----\n"
```

---

## Configuration

```bash
ts

const client = new GoogleAuth({
  credentials: {
    client_email: process.env.GOOGLE_CLIENT_EMAIL,
    private_key: process.env.GOOGLE_PRIVATE_KEY?.replace(/\\n/g, '\n'),
  },
  projectId: process.env.GOOGLE_PROJECT_ID,
});
```

---

## Convert Private Key to 1 Line

```bash
Git Bash & WSL

awk 'NF {sub(/\r/, ""); printf "%s\\n",$0;}' key.pem
```

---

```bash
PowerShell

(Get-Content key.pem) | ForEach-Object { "$_\n" }
```

---

1. Vercel Dashboard
2. Setting
3. Environment Variables
4. Create a new key GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nabcd123\nefgh456\n-----END PRIVATE KEY-----"

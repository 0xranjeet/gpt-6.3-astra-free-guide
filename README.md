# How to Use GPT-6.3 Astra for Free with OpenCode

This guide shows you how to use the **GPT-6.3 Astra** model for free. You run it inside **OpenCode** with an **Experiential Labs** API key. Setup takes about 5 minutes. You do not need to know coding. Just copy and paste the commands.

---

## Before you start

You need 2 things:

- **OpenCode installed** - To check, open a terminal and type `opencode --version`. If you see a version number, you are good. If not, install it first from [opencode.ai](https://opencode.ai).
- **An Experiential Labs account** - Sign in with your email at [platform.experientiallabs.ai/access](https://platform.experientiallabs.ai/access).

---

## Step 0 - Create your API key

1. Open [platform.experientiallabs.ai/access](https://platform.experientiallabs.ai/access) and sign in.
2. In the left menu, click **Access**.
3. Make sure the **API Keys** tab is selected at the top.
4. Click the **Create key** button on the right side.
5. Give the key any name you like (example: `opencode`).
6. **Copy the key right away** and paste it in Notepad. It starts with `xpl_`. You will need it in the next step.

> **Important:** Your API key is like a password. Do not share it with anyone, do not show it in screenshots, and never upload it to GitHub.

---

## Step 1 - Set your API key

**On Windows:** Search for `PowerShell` in the Start menu and open it. Then run:

```powershell
$env:EXPLABS_API_KEY = "YOUR_API_KEY"
```

**On Mac / Linux:** Open Terminal. Then run:

```bash
export EXPLABS_API_KEY="YOUR_API_KEY"
```

Replace `YOUR_API_KEY` with your real key. Keep the quotes (`" "`).

---

## Step 2 - Give the key to the OpenCode service

**Windows (PowerShell):**

```powershell
opencode service set env EXPLABS_API_KEY "$env:EXPLABS_API_KEY"
```

**Mac / Linux:**

```bash
opencode service set env EXPLABS_API_KEY "$EXPLABS_API_KEY"
```

This sends your key to OpenCode's background service. Do not change anything here - run it as it is.

---

## Step 3 - Reload the configuration

```
opencode reload
```

OpenCode now picks up your new key. No restart needed.

---

## Step 4 - Start OpenCode

```
opencode mini --model explabs/gpt-6.3-astra:free
```

Done! Type your question and press Enter.

---

## All commands together (for quick copy-paste)

**Windows (PowerShell):**

```powershell
$env:EXPLABS_API_KEY = "YOUR_API_KEY"
opencode service set env EXPLABS_API_KEY "$env:EXPLABS_API_KEY"
opencode reload
opencode mini --model explabs/gpt-6.3-astra:free
```

**Mac / Linux:**

```bash
export EXPLABS_API_KEY="YOUR_API_KEY"
opencode service set env EXPLABS_API_KEY "$EXPLABS_API_KEY"
opencode reload
opencode mini --model explabs/gpt-6.3-astra:free
```

---

## If something goes wrong

| Problem | Fix |
|---|---|
| `opencode` command not found | OpenCode is not installed, or you need to close the terminal and open it again. |
| "Unauthorized" or "Invalid API key" | The key was pasted wrong. Start again from Step 1. Make sure there is no extra space before or after the key. |
| Model not found | Type the model name exactly: `explabs/gpt-6.3-astra:free`. You can see all models in the **Models** page of your dashboard. |
| It worked yesterday but not today | The key from Step 1 only stays in that one terminal window. Run all the steps again. |
| Your key got leaked | Go to **Access > API Keys**, click the `...` menu next to the key and revoke it. Then create a new key and start again from Step 1. |

---

## Useful links

- Experiential Labs dashboard (API keys): https://platform.experientiallabs.ai/access
- OpenCode docs: https://opencode.ai/docs

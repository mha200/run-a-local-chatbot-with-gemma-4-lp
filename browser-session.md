# Browser Session: Open WebUI with Gemma 4 E4B

**Date:** 8 December 2026
**Platform:** Windows 11 on Arm (Snapdragon), Docker Desktop, Docker Model Runner v1.2.9, llama.cpp b9879-opencl (Adreno GPU)

## Setup

Open WebUI was started with `docker model launch openwebui --port 3000 --detach` and opened at `http://localhost:3000`. The welcome screen had no login and needed no model configuration: `docker.io/ai/gemma4:e4b` was already selected in the chat box, because Open WebUI found the model through the Model Runner's OpenAI-style API (screenshot: `openwebui-first-run.png`).

## Conversation

A two-turn conversation about phishing (screenshot: `openwebui-conversation.png`). Open WebUI folded each reasoning trace into a collapsible "Thought for a minute" line and showed the answers as formatted text.

**Turn 1**

> In one sentence, what is a phishing email?

*Thought for a minute.*

A phishing email is a fraudulent electronic communication designed to trick recipients into revealing sensitive information, such as passwords, credit card numbers, or personal data, by impersonating a trustworthy entity.

**Turn 2**

> Give three warning signs that an email might be that kind of attack, written for non-technical employees.

*Thought for a minute.*

Here are three warning signs that an email might be a phishing attack:

1. **Urgent or Threatening Tone:** Phishing emails often create a sense of panic, demanding immediate action (like "Your account will be suspended in 1 hour!") to prevent you from thinking clearly and verifying the request.
2. **Suspicious Sender Address:** Check the actual email address, not just the display name. If the sender name looks like "CEO," but the actual address is a random string of characters or a personal email service (like @gmail.com), it's likely fake.
3. **Requests for Sensitive Information or Strange Links:** Be wary of any email asking you to provide passwords, financial details, or clicking a link that doesn't lead to a known, official company website—especially if the link itself looks misspelled or generic.

## Use of context

The second question said only "that kind of attack," never "phishing," yet the answer opens with "warning signs that an email might be a phishing attack," so the model used the first exchange to work out what "that" meant.

## Observations

- **Speed:** each answer took about a minute of thinking. The first was slower to start because the model had to load into memory again after being idle. Open WebUI also asks the same model to do background work, such as writing the chat title ("Phishing Email …" in the sidebar).
- **Audience:** the second answer followed the instruction to write for non-technical employees, using plain language and concrete examples instead of technical terms.
- **Privacy:** the model ran on this laptop, and the chat history is stored in the `openwebui_data` Docker volume on its disk. No text was sent to an outside service.

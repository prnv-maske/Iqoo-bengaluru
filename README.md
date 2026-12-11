# Beside: the grandchild inside every phone

**Team Prompt Pirates** · iQOO Builders Cup – India Edition 2026 · Track: **FinTech & Commerce**

Beside is an on-device AI for first-time and elderly smartphone users. It **shows** them how to do things, **does** tasks with them, and **stops** scams before money moves. It works by voice, in Hindi and Marathi, with the internet switched off.

## The problem

- Indian senior citizens lost **₹4,005 crore** to cyber fraud in 2025, across 1,03,488 complaints (MHA, NCRP data).
- **15.3 crore** Indians are over 60, and about 45% of them own a smartphone.
- Only **8%** of people over 60 know how to report a fraud.
- Today's AI phone agents are English-first, cloud-only and on paid plans. They don't serve the users who need help most.

## What Beside does

| Feature | What happens |
|---|---|
| **Show Me** | A ring circles the next button on screen and a calm voice explains each step in her language. |
| **Do It** | Beside performs the task through Android's accessibility API. It never types a PIN or OTP. That rule is enforced in code, not by the model. |
| **Guard** | Spots screen sharing during a call, OTPs typed into chats, fake investment groups and risky sideloaded apps. It warns her out loud and alerts the family. |
| **Record Once** | A grandchild does a task once, and it becomes a voice-guided recipe on Grandma's phone. |
| **Camera** | Point it at an electricity bill. Beside reads it, then guides the UPI payment step by step. |

## How it works

1. **Trigger:** a voice command, a screen change or a risk event. Otherwise Beside is asleep, which keeps battery use and heat low.
2. **Listen:** Whisper turns Hindi or Marathi speech into text on the device.
3. **Read the screen:** the accessibility tree becomes a numbered list of real buttons.
4. **Choose:** a small int4 language model (Qwen2.5-1.5B or Gemma 3 1B) runs on the Snapdragon NPU and answers with **one number**. It never invents an action.
5. **Act:** draw the ring and speak, tap the button, or raise a Guard alert.

No voice, screen content or messages leave the phone.

## Planned stack

Kotlin (Android) · Accessibility Service + overlay · Whisper (on-device speech-to-text) · Qwen2.5-1.5B / Gemma 3 1B (int4, on the NPU) · Android offline text-to-speech · CameraX + on-device OCR

## Status

Idea stage. Under the Cup rules, all code will be written during the hackathon window, starting with the prototype round on 16 Dec 2026.

## Team

| Name | Role |
|---|---|
| Pranav Maske | Full Stack Developer |
| Vansh Bhagat | QA Tester |
| Shaan Solanki | Software Developer |

Open-source models and libraries are credited as they are added.

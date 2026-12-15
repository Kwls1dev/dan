<p align="center">
  <img src="./dan.gif" width="248" alt="Dan, a blue pixel-art pyramid made of nanobots">
</p>
<h1 align="center">Dan | Personal AI Agent for Windows</h1>
<p align="center"><strong>Talk to your PC, open the right tool, and keep working from the same desktop.</strong></p>
<p align="center">Created by <strong>Kaique Wilson</strong> · <a href="https://www.linkedin.com/in/kwls-dev/">LinkedIn</a></p>
<p align="center">
  <a href="#constellation--three-ways-to-browse-the-same-data">Constellation GIF</a> · <a href="#snn-brain--research-preview">SNN Brain GIF</a> · <a href="#editions">Editions</a> · <a href="#appearances">Appearances</a> · <a href="#models-by-edition">Models by edition</a> · <a href="https://github.com/Kwls1dev/dan/releases">Releases</a>
</p>

## What Dan can do

- **WhatsApp in a Dan window.** Ask for a conversation by name and work from a dedicated chat window without bringing WhatsApp to the foreground. Voice-note sending has been tested with a real account. Attachments and playback reliability are still being validated.
- **Gmail and Outlook reading.** List unread messages by sender and subject, then choose which one to open. Sending email is out of scope for now. A daily briefing brings together tasks, calendar events, weather, and headlines.
- **Windows tools and visual work.** Open websites directly in your default browser and use dedicated panels for research and visual output. Image and 3D generation are experimental and depend on the edition and installed models.
- **A second PC as a client.** Connect to a paired Dan host over Tailscale instead of installing a second set of models.

### Desktop demo · Multiple WhatsApp conversations

<p align="center"><img src="./desktop-whatsapp-multi.gif" width="900" alt="Dan opens a second native WhatsApp conversation beside a pinned first conversation. Both chats have their own reply fields."></p>

Pin a conversation, then open another to keep both windows visible. Each conversation has its own composer, so you can choose where to reply. The recording uses two fictional contacts and does not send messages to WhatsApp.

### Desktop demo · Unread email

<p align="center"><img src="./desktop-inbox.gif" width="850" alt="Live Windows recording: the Dan nanobot pyramid animates while Dan opens unread messages and displays the first selected email."></p>

*Captured from the running Windows app with a seeded test inbox. The unread list and message viewer are Dan's real desktop windows.*

## What Dan adds to Jarvis

**New in Dan:** native WhatsApp chat windows, a read-only Gmail and Outlook inbox, a daily secretary briefing, and the experimental SNN observer.

**Reworked in Dan:** the desktop study workflow, calculations and chart rendering, screen selection, and local visual generation. These tools can run on-device with a local configuration. A feature that fetches current web data or uses a selected cloud model still requires a connection. Screen selection itself is captured locally; where a subsequent analysis runs depends on the selected model.

### Desktop demo · Local color 3D

<p align="center"><img src="./desktop-color-3d.gif" width="850" alt="Real Windows recording of Dan rendering and rotating a red cube, blue sphere and yellow cone in a native 3D window."></p>

*This geometric scene is generated and rendered by Dan on-device, without Gemini. The separate local image-to-3D pipeline is experimental and is not what this clip demonstrates.*


### Desktop demo · Local charts

<p align="center"><img src="./desktop-chart.gif" width="850" alt="A live Dan desktop recording showing a bar chart generated from January 12, February 19, March 15, and April 23."></p>

*The bar chart uses the four values supplied in the request. This example does not fetch external data.*

## Editions

| Edition | Best for | Where inference runs |
| :-- | :-- | :-- |
| **Dan Principal** | The full desktop assistant, its tools, integrations, and native windows. | On the host PC, using its configured models and services. |
| **Dan Light** | A standalone Windows prototype built around lighter local models. | On the same PC. Experimental image and 3D generation are included in the prototype. |
| **Dan Lite (Client)** | Accessing Dan from a second Windows device without keeping local copies of the models. | On the paired Dan host, over Tailscale. |

## Remote access: Tailscale is required

All remote access in the Dan ecosystem currently uses **Tailscale**. **Dan Lite (Client) is not standalone:** keep Dan Principal running as the host, connect both devices to the same tailnet, and pair the Client with the host's private HTTPS endpoint. Inference runs on the host. No other remote connection method is currently supported; alternatives are planned for a future release.

## Appearances

Dan's blue nanobot pyramid leads the visual identity. The other looks are selectable in the desktop build.

| Dan · Nanobots | Supernova | Grimoire |
| :--: | :--: | :--: |
| <img src="./dan.gif" width="205" alt="Rotating nanobot pyramid"> | <img src="./supernova.gif" width="205" alt="Animated pixel galaxy"> | <img src="./grimorio.gif" width="205" alt="Animated living grimoire"> |

| Symbiont | Classic Orb |
| :--: | :--: |
| <img src="./symbiont.gif" width="205" alt="Animated symbiont"> | <img src="./orbe.gif" width="205" alt="Animated classic orb"> |

### Constellation · Three ways to browse the same data

<p align="center"><img src="./desktop-constellations.gif" width="910" alt="Live desktop recording of Dan opening the Constellation as Nanobots, Classic Orb, and Supernova in sequence."></p>

Double-click the desktop companion to explore memories, skills, and tools. The Nanobot pyramid opens layered planes; the Classic Orb uses orbital rings; Supernova draws a spiral galaxy. Each view shows the same entries. The recording uses one isolated profile for all three appearances.

## SNN Brain · Research preview

Dan includes an experimental **spiking neural network (SNN) observer**. Its interactive map visualizes activity from locally observed requests and lets you replay individual steps. The observer does not execute actions or replace the assistant’s normal decision path. The feature is in development.

<p align="center"><img src="./desktop-snn.gif" width="570" alt="Real Dan Windows panel replaying one observation through the colored 3D SNN brain and its 12-step timeline."></p>

*Captured from Dan's experimental desktop panel with synthetic requests passed through the real local observer. The example demonstrates replay and abstention, not an action performed by the SNN.*

## Language

Dan is built for **Brazilian Portuguese (pt-BR)**. The current desktop interface, tool windows, and voice-command flows are designed around pt-BR. Additional interface languages, selectable in the settings panel, are planned.

## Models by edition

The table describes the Windows builds checked for this README, not every hardware or model configuration the app can support.

| Workload | Dan Principal · 0.5.49 host | Dan Light · 0.1.0 standalone prototype | Dan Lite (Client) · 0.1.7 preview |
| :-- | :-- | :-- | :-- |
| Chat | Qwen3.5 4B on the verified local host; selectable in settings | Qwen3 1.7B | Uses the paired Principal host |
| Coordination | Locally trained Devius Coordinator 4B and 9B variants available on the verified host; these are not mandatory defaults | Qwen3 0.6B | Runs on the host |
| Vision | Qwen3-VL 4B Instruct | Qwen3-VL 2B | Runs on the host |
| Code and writing | Qwen2.5-Coder 7B for code; Qwen2.5 7B Instruct available for writing | Qwen2.5-Coder 1.5B | Runs on the host |
| Memory embeddings | EmbeddingGemma | EmbeddingGemma | Runs on the host |
| Local speech recognition | Parakeet TDT 0.6B v3 INT8 | Parakeet TDT 0.6B v3 INT8 | No speech model included in this Client candidate |
| Image generation and 3D | Local FLUX and TripoSR assets present on the verified host; image-to-3D is experimental. Native 3D geometry is a separate rendering path, not a model | Stable Diffusion 1.5 for images and TripoSR for experimental CPU reconstruction | No local image or 3D models included |

**Packaging:** the Principal incremental installer does not include model weights. Its models are installed or configured on the host. The models listed for Light describe the older 0.1.0 prototype. The downloadable portable preview does not bundle models or runtimes. The Client contains **no local model weights** and relies on a running Principal host over **Tailscale**. SNN is an experimental observer, not the chat model or a required inference backend.



## Release status

- **Dan Lite 0.1.7 (remote Client)** is available as a [Windows x64 preview](https://github.com/Kwls1dev/dan/releases/tag/dan-lite-v0.1.7). Download the installer manually for the first migration. New builds check the [signed Lite update channel](https://github.com/Kwls1dev/dan/releases/tag/updates-lite). Use the explicitly named corresponding-source ZIP attached to the release, not the automatically generated repository archive.
- **Dan Light 0.1.1** (standalone) is available as a [portable Windows prototype preview](https://github.com/Kwls1dev/dan/releases/tag/dan-light-v0.1.1-preview.1) with matching source. It tests local chat and needs your own Node.js, Ollama and Qwen models. No installer, auto-updater, model weights, or media runtimes are included. This is not an upgrade for an existing Light install.
- **Dan Principal** remains on its current update channel while the corresponding source and redistribution review are completed.



---

<sub>**Credits and license.** [EricTechPro](https://github.com/EricTechPro) created the original [Jarvis](https://github.com/EricTechPro/jarvis) code. Dan is an independent, modified distribution of Jarvis, not an official Jarvis release. Covered derivative code is licensed under the [GNU AGPL-3.0](./LICENSE); third-party components retain their own licenses.</sub>

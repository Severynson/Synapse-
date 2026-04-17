# Synapse Messenger

> End-to-end encrypted messenger with on-device Machine Learning media compression, built on the Matrix protocol.

---

## The Idea

Modern flagship smartphones ship with dedicated Neural Processing Units (NPUs) and Neural Engines — powerful enough to run compressed deep learning models at acceptable speeds. Yet no mainstream messenger exploits this hardware for what it's best suited for: **compressing and decompressing media on the device itself**, before anything ever leaves your phone.

Synapse is built on a simple premise: **the best time to send a file is after a neural network has learned to represent it in fewer bits — without losing what matters.**

This is not an LLM wrapper. There is no cloud AI reading your messages. The intelligence lives on your device, runs locally, and serves one purpose — making your media smaller without making it worse.

---

## Why Now

- Samsung Galaxy S24 Ultra, iPhone 15 Pro, and their successors ship with NPUs capable of running quantized neural networks at real-time speeds
- Google's turbo quantization research demonstrates that large, high-quality encoder/decoder architectures can be aggressively compressed for edge deployment while preserving output fidelity
- The messenger market has no privacy-first, ML-native competitor in this space yet
- Edge AI hardware capability is on an exponential curve — Synapse is built to grow with it

**The strategy:** launch as a niche messenger for technically sophisticated users now, while edge inference is fast enough to be acceptable. By the time NPU performance makes neural compression indistinguishable from instant, Synapse already has the protocol, the userbase, and the trust.

---

## Core Features

- **On-device ML media compression** — images and audio messages are encoded by a neural network before sending, decoded on the recipient's device. No cloud inference. No data leaving your device uncompressed.
- **End-to-end encryption** — built on the Matrix protocol, leveraging the Olm/Megolm cryptographic ratchet (Double Ratchet algorithm). Your server never sees plaintext.
- **Zero knowledge server** — the server routes encrypted payloads. It has no access to message content, media, or encryption keys.
- **Progressive quality** — compression aggressiveness is configurable. Users on older hardware can trade some quality for speed; users on newer NPUs get higher fidelity at the same speed.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   CLIENT (Mobile)                   │
│                                                     │
│  ┌─────────────┐     ┌──────────────────────────┐  │
│  │  UI Layer   │────▶│   Matrix SDK (E2EE)      │  │
│  └─────────────┘     └──────────┬───────────────┘  │
│                                 │                   │
│                    ┌────────────▼─────────────┐     │
│                    │  ML Compression Engine   │     │
│                    │  (runs on NPU/Neural     │     │
│                    │   Engine, on-device)     │     │
│                    │                          │     │
│                    │  • Image Encoder/Decoder │     │
│                    │  • Audio Encoder/Decoder │     │
│                    │  • Quantized for edge    │     │
│                    └────────────┬─────────────┘     │
└─────────────────────────────────┼───────────────────┘
                                  │ Encrypted +
                                  │ Compressed payload
                                  ▼
┌─────────────────────────────────────────────────────┐
│                  SERVER (Matrix)                    │
│                                                     │
│  • Routes encrypted payloads between clients        │
│  • Zero knowledge — never sees plaintext            │
│  • Stores encrypted message history                 │
│  • No access to ML model inference                  │
│                                                     │
│  ┌──────────────┐    ┌──────────────────────────┐  │
│  │  Matrix      │    │  Push Notification       │  │
│  │  Homeserver  │    │  Gateway                 │  │
│  └──────────────┘    └──────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### ML Compression Pipeline

```
SEND                                    RECEIVE
─────                                   ───────
Raw Image/Audio                         Compressed Latent
      │                                       │
      ▼                                       ▼
 Neural Encoder                        Neural Decoder
 (NPU/Neural Engine)                   (NPU/Neural Engine)
      │                                       │
      ▼                                       ▼
Compressed Latent                      Reconstructed Media
      │
      ▼
  E2EE Layer (Olm/Megolm)
      │
      ▼
 Matrix Homeserver
```

The encoder compresses media into a compact latent representation. This latent — not the original file — is what gets encrypted and transmitted. The recipient's decoder reconstructs the media from the latent locally, on their device.

---

## ML Models

Neural encoder/decoder pairs are trained for two modalities:

| Modality | Architecture                               | Target hardware     |
| -------- | ------------------------------------------ | ------------------- |
| Image    | Convolutional autoencoder (quantized)      | NPU / Neural Engine |
| Audio    | 1D convolutional / lightweight codec-style | NPU / Neural Engine |

Models are compressed using quantization-aware training informed by Google's turbo quant approach, targeting:

- INT8 / INT4 weights for edge deployment
- Sub-100ms encode/decode latency on flagship NPUs
- Acceptable quality degradation on mid-range hardware

Model weights are **not** open source (proprietary, not included in this repository).

---

## Encryption

Synapse uses the **Matrix protocol** with **Olm/Megolm end-to-end encryption**:

- Each session uses ephemeral keys — past messages stay secure even if current keys are compromised (forward secrecy)
- The server never holds encryption keys
- Key verification via emoji/SAS comparison (same as Element)

---

## What Is and Isn't Open Source

| Component                               | Status                       |
| --------------------------------------- | ---------------------------- |
| Android client                          | Open (this repo)             |
| iOS client                              | Open (this repo)             |
| Matrix homeserver config                | Open (sanitized)             |
| ML compression pipeline (training code) | Open                         |
| ML model weights                        | **Closed**                   |
| Server secrets / credentials            | **Closed** (never committed) |
| Production database                     | **Closed**                   |

This follows the same philosophy as Signal — open protocol and client, protected infrastructure.

---

## Roadmap

- [ ] MVP: text messaging on Matrix, E2EE verified
- [ ] On-device image compression (encoder/decoder, INT8 quantized)
- [ ] On-device audio message compression
- [ ] NPU acceleration (Android NNAPI, Apple Core ML)
- [ ] Compression quality settings (adaptive to hardware tier)
- [ ] Video message compression
- [ ] Public beta (TestFlight / Google Play internal testing)

---

## License

AGPLv3 — see [LICENSE](./LICENSE).

Model weights are proprietary and not covered by this license.

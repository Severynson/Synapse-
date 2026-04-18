# Synapse Messenger

> End-to-end encrypted messenger with on-device Machine Learning media compression, built on the Matrix protocol.

---

## The Idea

Modern flagship smartphones ship with dedicated Neural Processing Units (NPUs) and Neural Engines — powerful enough to run compressed deep learning models at real-time speeds. Yet no mainstream messenger exploits this hardware for what it's uniquely suited for: **compressing media on the sender's device and decompressing it on the recipient's device**, reducing the payload that ever touches the network.

Synapse is built on a simple premise: **the best time to send a file is after a neural network has learned to represent it in fewer bits — without losing what matters.**

The ML compression is a **bandwidth efficiency feature** — the same reason JPEG exists, but neural and significantly more powerful. Security is handled by the Matrix protocol's end-to-end encryption.

---

## Why Now

- Samsung Galaxy S24 Ultra, iPhone 15 Pro, and their successors ship with NPUs capable of running quantized neural networks at real-time speeds
- Quantization-aware training enables large, high-quality encoder/decoder architectures to run efficiently on edge NPUs while preserving output fidelity
- No messenger currently exploits on-device NPU hardware for media compression
- Edge AI hardware capability is on an exponential curve — Synapse is built to grow with it

**The strategy:** launch as a niche messenger for technically sophisticated users now, while edge inference is fast enough to be acceptable. By the time NPU performance makes neural compression feel instant on all devices, Synapse already has the protocol, the userbase, and the trust.

---

## Two Independent Pillars

| Pillar | Technology | Purpose |
|--------|-----------|---------|
| **Speed** | On-device ML encoder/decoder (NPU) | Compress media before sending, decompress after receiving — smaller payloads, faster transfers |
| **Security** | Matrix protocol, Olm/Megolm E2EE | End-to-end encryption — server never sees plaintext content |

These do not interact. The ML pipeline operates on raw media before encryption. E2EE wraps the compressed payload. They are fully independent layers.

---

## Core Features

- **On-device ML media compression** — images and audio are encoded by a neural network on the sender's NPU before transmission, decoded by the same model on the recipient's NPU after receipt. The network only ever carries the compressed latent representation — a fraction of the original file size.
- **End-to-end encryption** — built on the Matrix protocol, using the Olm/Megolm cryptographic ratchet (Double Ratchet algorithm). The server routes encrypted payloads and never has access to plaintext.
- **Zero knowledge server** — the homeserver sees only encrypted, already-compressed blobs. It has no role in compression or decryption.
- **Open model weights** — both sender and receiver must run identical encoder/decoder pairs to communicate. Weights ship with the app and are fully open. Model versions are pinned and matched between clients automatically.
- **Progressive quality** — compression aggressiveness is tunable. Newer NPUs get higher fidelity at the same latency; older hardware trades some quality for acceptable speed.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                 SENDER (Mobile)                     │
│                                                     │
│  Raw Image / Audio                                  │
│         │                                           │
│         ▼                                           │
│  ┌─────────────────────────────┐                   │
│  │   ML Encoder (on NPU)       │                   │
│  │   Quantized neural network  │                   │
│  │   → compact latent vector   │                   │
│  └──────────────┬──────────────┘                   │
│                 │  compressed latent                │
│                 ▼                                   │
│  ┌─────────────────────────────┐                   │
│  │   E2EE Layer (Olm/Megolm)  │                   │
│  │   encrypts compressed blob  │                   │
│  └──────────────┬──────────────┘                   │
└─────────────────┼───────────────────────────────────┘
                  │  encrypted + compressed payload
                  ▼
┌─────────────────────────────────────────────────────┐
│              MATRIX HOMESERVER                      │
│                                                     │
│  Routes encrypted payloads — zero knowledge         │
│  No access to plaintext, no access to media         │
│  Stores encrypted history only                      │
└─────────────────┬───────────────────────────────────┘
                  │  encrypted + compressed payload
                  ▼
┌─────────────────────────────────────────────────────┐
│                RECIPIENT (Mobile)                   │
│                                                     │
│  ┌─────────────────────────────┐                   │
│  │   E2EE Layer (Olm/Megolm)  │                   │
│  │   decrypts blob             │                   │
│  └──────────────┬──────────────┘                   │
│                 │  compressed latent                │
│                 ▼                                   │
│  ┌─────────────────────────────┐                   │
│  │   ML Decoder (on NPU)       │                   │
│  │   Same model version as     │                   │
│  │   sender → reconstructed    │                   │
│  │   image / audio             │                   │
│  └─────────────────────────────┘                   │
└─────────────────────────────────────────────────────┘
```

---

## ML Models

Neural encoder/decoder pairs are trained per modality and quantized for edge deployment:

| Modality | Architecture | Target hardware |
|----------|-------------|-----------------|
| Image | Convolutional autoencoder (quantized) | NPU / Neural Engine / NNAPI |
| Audio | 1D convolutional codec-style autoencoder | NPU / Neural Engine / NNAPI |

Optimized for edge deployment via quantization-aware training:
- INT8 weights targeting Android NNAPI and Apple Core ML runtimes
- Sub-100ms encode/decode latency target on flagship NPUs
- Graceful quality degradation on mid-range hardware

**Model weights are fully open source** — both sender and receiver must run identical model versions to encode/decode correctly. Weights are versioned, pinned per app release, and matched between clients automatically during session setup.

---

## Encryption

Synapse uses the **Matrix protocol** with **Olm/Megolm end-to-end encryption**:

- Ephemeral session keys — forward secrecy guaranteed
- Server never holds encryption keys
- Key verification via emoji/SAS comparison
- Encryption wraps the already-compressed latent — the two layers are fully independent

---

## Open Source

Synapse is fully open source under AGPLv3.

| Component | Status |
|-----------|--------|
| Android client | Open |
| iOS client | Open |
| ML compression pipeline (training + inference) | Open |
| ML model weights | Open (versioned, ships with app) |
| Matrix homeserver config | Open (sanitized) |
| Server secrets / credentials | Never committed |
| Production database | Private infrastructure |

---

## Roadmap

- [ ] MVP: text messaging on Matrix, E2EE verified
- [ ] On-device image compression (encoder/decoder, INT8 quantized)
- [ ] On-device audio message compression
- [ ] NPU acceleration (Android NNAPI, Apple Core ML)
- [ ] Adaptive compression quality (hardware tier detection)
- [ ] Model version negotiation between clients
- [ ] Video message compression
- [ ] Public beta (TestFlight / Google Play internal testing)

---

## License

AGPLv3 — see [LICENSE](./LICENSE).
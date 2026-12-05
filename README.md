# Frederick Drouin

Co-founder & CEO at Displaid. I build medical-device software, machine learning models, embedded firmware and AI agent infrastructure.

> Most of my work lives in private commercial repositories (medical device and client work), so the descriptions below stand in for code links.

## Projects

### Team Brain — shared memory server for AI agents (2026)
An MCP server that sits in front of a company knowledge base of 1,000+ notes. Any AI assistant connects with SSO and gets the rules, recall and a single audited write path from the server instead of per-tool instruction files. Includes search, meeting notes drafted from transcripts, and agent-to-agent messaging. In daily use by our team across several AI vendors.

### Non-invasive cardiopulmonary pressure estimation (Displaid)
Deep learning model that estimates a pressure normally measured by catheter from electrical impedance tomography (EIT) signals. I built the training and evaluation pipeline: leave-one-patient-out validation against catheter reference data, pre-registered protocols, an audit trail, and an ONNX model deployed to an embedded bedside kiosk.

### Real-time EIT acquisition and reconstruction software
Pipeline from raw electrode voltages to images to a clinical output, running on a Raspberry Pi kiosk, developed under an ISO 13485 quality system.

### Connected-home IoT hub (client work)
Firmware for a two-board ESP32-C6 product (WiFi plus Zigbee coordinator, with cellular and NFC variants), a fleet in the field, and staged over-the-air updates with pilot groups.

### Side projects
- An iOS/watchOS hiking app with offline topo maps (SwiftUI, MapLibre).
- A heart-failure remote monitoring app scaffold (Next.js, Supabase, Capacitor).

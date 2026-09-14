<p align="right"><a href="Troubleshooting">日本語</a> · <b>English</b></p>

## Troubleshooting

| Symptom | Likely fix |
|---------|------------|
| `could not reach the endpoint` | Backend isn't running / wrong URL. For LM Studio, **Start Server** and bind to `0.0.0.0` for LAN access; set `LMSTUDIO_BASE_URL`. |
| `401/403 authentication failure` | Missing/invalid API key — set the provider's `*_API_KEY`. |
| `404 … Model '…' may not exist` | Model id is wrong or not loaded. Run `health` to list what the backend actually serves. |
| `429 rate-limited` | Back off, or pass `provider=` to route this call elsewhere. |
| `timed out` | Large input or a slow/loading model — raise `LLM_TIMEOUT`. |
| Subagent has no tools | Server isn't registered under the name `offload` (or not registered at all). |

# Zilla App Store — Strata (experimental)

1. Upload this repository's contents to a new GitHub repository (public for straightforward Umbrel installation). No credentials or model files are included.
2. In Umbrel App Store add the repository URL under Community App Stores.
3. Put files for exactly one supported model directly in Home/LLMmodels. The folder is mounted read-only. Check free RAM first. The pinned image is CUDA 12; for RTX 50 change to CUDA 13.
4. Install Strata and grant GPU and folder access if prompted. Port 8095 must be free. Inspect app logs if startup fails.
5. On the host run `sudo docker exec zilla-strata_server_1 strata launch --show-key --preset docker` (verify the actual name using `sudo docker ps`). Keep the key private. API: `http://umbrel.local:8095/v1`. The proxy is not Umbrel-authenticated so API clients can connect; Strata generates its own key. Do not expose port 8095 to the internet.

This package has been YAML-validated only, not installed on a live Umbrel. GPU permission follows the official Ollama manifest. Model compatibility and the custom folder access need live verification. The pinned 0.2.20 image has a reported GGUF-only directory issue; if encountered, check upstream issue #6698 and upgrade to a verified fixed tag. Prepared model packs may be stored in app data. Deleting the app deletes app data but not the read-only models directory.

Sources: https://github.com/getumbrel/umbrel-community-app-store ; https://github.com/getumbrel/umbrel-apps/tree/master/ollama ; https://github.com/Niko1221/Strata/blob/main/docs/DOCKER.md

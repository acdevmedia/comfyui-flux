![FLUX for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfyui-flux/develop/docs/banner.png)

**Make images from a sentence, or change a picture you upload.** This template runs Black Forest Labs' FLUX models in ComfyUI. Everything installs itself: no terminal, no downloads by hand.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This *template* sets it up for you. You pay while it runs, so **Terminate** it when you're done.

## Pick your template

There are three FLUX templates. They work the same way:

| Template | Model | GPU | Account needed? |
|---|---|---|---|
| **Flux 2 Image** ⭐ | FLUX.2 dev, the strongest open FLUX | **80 GB** (A100 80 GB, H100) | No |
| Flux 3 Image Klein | FLUX 3 Klein, base and distilled | 48 GB (L40S, A40) | **Yes**, see below |
| Flux 1 Image | FLUX.1 dev | 48 GB | No |

On a 48 GB card, you can still use Flux 2: set `MODEL_MODE` to `turbo` for the smaller Klein 4B model.

**Flux 3 only:** sign up at [huggingface.co](https://huggingface.co/join), accept the terms on [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy), create a **Read** token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens), and add it in Runpod under **Settings → Secrets** as **`HUGGINGFACE_TOKEN`**.

## Start in 4 steps

1. Click **Deploy**, choose a GPU from the table and keep the **200 GB** disk.
2. Open the Pod's **Logs**. The first start downloads the models (about 25–57 GB), which takes a few minutes.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8188 (ComfyUI)**.

## Make your first image

1. Open **Workflows** (left sidebar) and pick the one starting **01** (Text to Image).
2. Replace the prompt with your own and click **Run**.
3. For **Image to Image**, upload a picture and describe the result you want.

The canvas is 1280 × 720 by default. The seed changes every run; fix it to repeat an image. **Tip:** be specific about which word describes what. "Dark-haired woman" is clearer than "dark brunette woman".

## Save your images

- Right-click a result and choose **Save Image**.
- **To download a whole folder:** before deploying, add two Runpod **Secrets**, `COPYPARTY_USERNAME` and `COPYPARTY_SECRET` (any name and password you choose). Then open **Connect → HTTP 3923 (Copyparty)** and sign in. It's read-only.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **Connect shows 403?** Open `https://<your-pod-id>-8188.proxy.runpod.net` in a new tab.
- **Out of memory on Flux 2?** You need 80 GB for `dev`. Use `MODEL_MODE=turbo` on smaller cards.
- **Flux 3: "gated" in the logs?** Accept the terms with the same Hugging Face account as your token.
- **Better prompts on Flux 3:** turn on **prompt expansion** in the node. It's slower but follows prompts more closely.

📖 **Full guide** (every workflow and setting, what was tested): [github.com/acdevmedia/comfyui-flux](https://github.com/acdevmedia/comfyui-flux)

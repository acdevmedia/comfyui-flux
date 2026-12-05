![FLUX for ComfyUI](https://raw.githubusercontent.com/acdevmedia/comfyui-flux/develop/docs/banner.png)

**Make images from a sentence, or change a picture you upload.** This listing runs Black Forest Labs' FLUX models in ComfyUI. Everything installs itself: no terminal, no downloads by hand.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. This Hub listing sets it up for you. You pay while it runs, so **Terminate** it when you're done.

## Which FLUX?

This Hub listing runs **FLUX.2 dev**, the strongest open FLUX model. It needs an **80 GB GPU** (A100 80 GB or H100). On a 48 GB card, set `MODEL_MODE` to `turbo` for the smaller Klein 4B model. No Hugging Face account is needed.

Want another generation? Use the Pod templates: [Flux 1](https://console.runpod.io/deploy?template=hrf2a1d7f7) or [Flux 3 Klein](https://console.runpod.io/deploy?template=0gayum1now).

## Start in 4 steps

1. Click **Deploy**, pick the **Pod** option, choose an 80 GB GPU and keep the **200 GB** disk.
2. Open the Pod's **Logs**. The first start downloads the models (about 57 GB), which takes a few minutes.
3. Wait until the logs say ComfyUI is ready.
4. Click **Connect → HTTP 8000 (ComfyUI)**.

## Make your first image

1. Open **Workflows** (left sidebar) and pick the one starting **01** (Text to Image).
2. Replace the prompt with your own and click **Run**.
3. For **Image to Image**, upload a picture and describe the result you want.

The canvas is 1280 × 720 by default. The seed changes every run; fix it to repeat an image. **Tip:** be specific about which word describes what. "Dark-haired woman" is clearer than "dark brunette woman".

## Save your images

- Right-click a result and choose **Save Image**.
- **The disk is temporary.** Download what you want to keep before you stop or terminate the Pod.

## Tips

- **Connect shows 403?** Open `https://<your-pod-id>-8000.proxy.runpod.net` in a new tab.
- **Out of memory on Flux 2?** You need 80 GB for `dev`. Use `MODEL_MODE=turbo` on smaller cards.

## Serverless (advanced)

You can also deploy this listing as a **Serverless** load-balancer endpoint instead of a Pod. Set minimum and maximum workers to **1** so uploads and the queue stay on one worker, and send your Runpod API key in the `Authorization` header. For use in a browser, a Pod is much simpler.

📖 **Full guide** (every workflow and setting, what was tested): [github.com/acdevmedia/comfyui-flux](https://github.com/acdevmedia/comfyui-flux)

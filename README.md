# Template images

Ready-made images for Render templates whose apps need more than 8 GB of memory to build.

Render's default build machine has 8 GB. The workflow here builds an app once on a 16 GB GitHub runner and publishes the image, so a template can use it without building anything.

## Build an image

Open **Actions**, choose **Build an image** and enter the app name, its public GitHub repository and the full commit SHA. The run summary shows the image address to use:

```text
ghcr.io/render-lab/template-images@sha256:...
```

Don't put secrets in the build settings. Anyone can read them in the run and in the image.

## What's in the images

Each image is built from the public repository and commit in its `com.render.template.source` label. A build can replace the project's Dockerfile, and the run's inputs record it. Each app keeps its own license.

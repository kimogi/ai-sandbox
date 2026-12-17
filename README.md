## Docker Sandbox for GitHub Copilot

***How it works:*** An instance of Copilot CLI runs in _rootless_ Docker container with controlled access to the network and mounted volumes containing relevant context.

### Requirements
- Ubuntu Host System
- Rootless Docker
- Valid GitHub Copilot credentials

### Useful features

- Copilot Credentials and configs are saved in the external volume and survive container relaunches. You only need to set them up once.
- Multiple instances can run simultaneously with several isolated Copilot sessions.
- By default, your ```$pwd``` is mounted as the external context volume into ```/workspace``` container path. So you can just ```cd``` to your workspace on your host machine and start working.

### Setup

```cd``` to ```copilot-sandbox``` and build docker image

```
docker build -t $USER/copilot-sandbox:latest .
```

Add copilot-sandbox to PATH

```
export PATH=$PATH:/$HOME/copilot-sandbox
```

Navigate to your project workspace directory with relevant sources and launch ```copilot-sandbox.sh```

This will run the Docker container and log you in. The host prints one line:

```
▸ Jacking into <your project path>…
```

Inside the container, the first shell clears the screen and plays the neon Dixie boot banner, which takes about 2.5 seconds. A neon pixel-art portrait raises two fingers to her brow in a salute, against a dark city. Press any key to skip to the end. The banner finishes with:

```
Hey bro, you're in. Run 'flatline' to access my construct.
root@dixie-box:/workspace#
```

The banner plays once per container. Later shells (`bash`, `docker exec`) print only the greeting line. Run `neon-dixie-banner` inside the container to replay it. The original Dixie Flatline banner (a heart-monitor trace flatlines, Dixie's construct boots up and gives you a two-finger salute) is still installed: run `dixie-banner` to see it.

#### Banner settings

Set these on the host before running `copilot-sandbox.sh`. They are passed into the container.

| Variable | Effect |
|---|---|
| `DIXIE_BANNER=static` | Show the final frame without the animation. |
| `DIXIE_BANNER=off` | Print only the greeting line. |
| `NO_COLOR=1` | Show the final frame in shade characters, without colour. |

The banner is animated when your terminal's `TERM` includes `256color`. Otherwise it shows the final frame in 16 colours. It falls back to the plain greeting line when the terminal is smaller than 80×24.

#### Regenerating the banner frames

The frames in `dixie/neon-dixie-banner` are generated from `dixie/neon-dixie.gif`. To change them, edit the settings in `dixie/tools/gif-to-frames` and run it on the host (it needs Python 3 and Pillow):

```
dixie/tools/gif-to-frames --preview /tmp/neon-preview.gif
```

This rewrites the generated section of `dixie/neon-dixie-banner`. With `--preview`, it also writes the animation as a GIF at terminal size, plus an 8× enlarged copy, so you can check it before building the image.

Run ```copilot``` and follow the usual Copilot CLI setup steps. You only need to set it up once. After setup is done, you can quit the container and relaunch as many instances as you need.

### Workflow

1. ```cd``` to you project workspace directory and run ```copilot-sandbox.sh```
2. Run ```copilot``` inside the container



### References

To set up Rootless Docker, refer to the following tutorial [Sandbox your GitHub Copilot CLI on Linux](https://georg.dev/blog/07-sandbox-your-github-copilot-cli-on-linux/)

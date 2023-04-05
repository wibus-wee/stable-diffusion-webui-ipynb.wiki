## Requirement

- Google Account
- Access to Google Colab's network

## Get Started

1. Click the _**"[Web UI] Go To Colab"**_ in README.md, then you will jump to Google Colab.
2. By default, you only need to click the corresponding button to run the command to use the WebUI.

## Others

### About Step 1

- `checkpointID` Indicates the ID of the CivitAI.
- `checkpointURL` must be a link to a download resource, **not a share link**.

After you run step 1, the output box will display a checkpoint version selection / checkpoint name setting, You need to select the version you want / print the name you want and click **_"Use it"_**

### About Step 3

If you do not have a requirement to use the API, you can disable `API Support` in "Startup Options"

<img width="311" alt="image" src="https://user-images.githubusercontent.com/62133302/230009221-3d70aaf5-6fe9-4eb4-a99e-d219b848a7f1.png">

### About Step 4

When I was running, I found that sometimes the share link would not work, so I provided an extra Step to restart it (Step 4). If you find that share link is not working, you can manually pause step 3 and start Step 4.

Or you can choose to use [Cloudflared](https://github.com/cloudflare/cloudflared) instead of Gradio share. ( In Step 3 )

<img width="385" alt="image" src="https://user-images.githubusercontent.com/62133302/230008716-7a0f8b98-b91c-4c6b-9b29-d348a0fc3284.png">

> It is important to note that step 4 **cannot be executed** until Step 3 has been executed.

### About Step 5

Step 5 (Export) is optional, if you don't have the requirement to export all the generated images you can choose not to do it.

### About LoRA

The script has already soft-linked the LoRA in Additional Network to the models/Lora folder, so you can use LoRA in prompt and Aditional Network Extension.

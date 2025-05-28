Follow this guide to host this project on your own HuggingFace Space.

[HuggingFace Spaces](https://huggingface.co/spaces/launch) allows you to deploy your applications with ease.

In this wiki, you will be guided to deploy the demo website for the [Responsible Prompting API](https://github.com/IBM/responsible-prompting-api) (like [this](https://huggingface.co/spaces/santanavagner/responsible-prompting-demo)) on HF Spaces.

## Steps

1. Clone the `responsible-prompting-api` repository using the following command.
```sh
git clone https://github.com/IBM/responsible-prompting-api
```
2. Replace the contents of the existing Dockerfile with the following commands.
```dockerfile
FROM python:3.9

RUN useradd -m -u 1000 user
USER user
ENV PATH="/home/user/.local/bin:$PATH"

WORKDIR /app

COPY --chown=user ./requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=user . /app

CMD ["python", "app.py", "--host", "0.0.0.0", "--port", "8080"]
```
These commands will be executed in the Docker container in your HF Space to deploy your application.
This code installs all the required Python packages and starts the Flask server.

3. Add these lines on top of the README.md file. 
```
---
sdk: docker
app_port: 8080
---
```
This tells HF Space that your application runs in a Docker container and uses the port `8080`.

4. Create a new HF Space [here](https://huggingface.co/new-space).
    - Give it a name.
    - Choose Docker > Blank template.
    - Choose the Space hardware required. For hosting the demo website, the Free Tier is adequate, but depending on what you build on top of it, you might require more powerful hardware (and you might be charged for it).
    
5. Add the required environment variables as variables and secrets to the HF Space. 
    - On your space, go to Settings > Variables and secrets.
    - Secrets hold sensitive information and are not visible/editable once you add them, whereas Variables hold other non-sensitive information that is not a risk if exposed and are visible/editable on the HF Space Settings.
    - Add a new secret called `HF_TOKEN` and set it to your HF Token (`hf_...`). Don't know how to get one? See [this](https://huggingface.co/docs/hub/en/security-tokens).
    - Add a new variable called `HF_URL` and set it to `https://api-inference.huggingface.co/models/`.
6. Change `app.py` to host the demo website.
    - Change the `index` function on line `59` to the following.
```py
@app.route("/")
def index():
    user_ip = request.remote_addr
    logger.info(f'USER {user_ip} - ID {id} - started the app')
    return app.send_static_file('demo/index.html')
```
7. Change import script tags in `index.html` on lines `8, 9` and `68` to include the `static/demo` as a prefix in the `src` paths.
```html
    <script type="text/javascript" src="static/demo/js/d3.v7.min.js"></script>
    <script type="text/javascript" src="static/demo/js/jquery-3.7.1.min.js"></script>
```
8. Upload all the files in the project folder to your HF Space by going to Files > Contribute+ > Upload Files.

Anddd we are done!

The HF Space will build the docker image and deploy your application, which might take a few minutes.

Now you can play around with the Responsible Prompting API. We are excited to see what you build with it! 🚀